# Jogo de adivinhação no Kubernetes (k3d)

Trabalho prático da Unidade 2 (Kubernetes). É o [trabalho da Unidade 1](https://github.com/mpauloprado/guess_game)
refeito com objetos do Kubernetes: o NGINX serve o frontend React e encaminha a API para o backend Flask, o backend
escala sozinho com HPA e o PostgreSQL guarda os jogos num volume persistente.

As imagens são as mesmas da Unidade 1 e estão no meu Docker Hub, então não precisa reconstruir nada:

- `marcospaulo1991/guess-game-backend:1.0.0`
- `marcospaulo1991/guess-game-frontend:1.0.0`

Tudo o que é aplicado no cluster está em [`k8s/`](k8s): o Helm Chart da aplicação (`k8s/guess-game/`) e a entrada pela
Gateway API (`k8s/gateway.yaml`).

## O que precisa

- Docker
- [k3d](https://k3d.io) (já vem na máquina OVA do curso)
- `kubectl`
- `helm`. Se não tiver, a instalação oficial é:

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

## Como rodar

```bash
git clone https://github.com/mpauloprado/guess_game_k8s.git
cd guess_game_k8s

k3d cluster create guess-game --agents 1
helm install guess-game k8s/guess-game
```

Acompanhe até os 4 pods ficarem `Running` e `1/1` (na primeira vez o cluster baixa as imagens, pode levar alguns
minutos):

```bash
kubectl get pods -w
```

Depois libere a porta do frontend e acesse **http://localhost:8080**:

```bash
kubectl port-forward svc/frontend 8080:80
```

O terminal fica preso enquanto o port-forward estiver aberto. Para jogar: em **Maker** você cria um jogo com uma
palavra e recebe o `game_id`; em **Breaker** você informa o `game_id` e tenta adivinhar a palavra.

## Acesso pela Gateway API

O acesso acima já basta. Esta é uma segunda entrada, pela Gateway API, com o NGINX Gateway Fabric como controller
(mesmas versões do lab da disciplina). Em outro terminal:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.0/standard-install.yaml
kubectl apply -f https://raw.githubusercontent.com/nginxinc/nginx-gateway-fabric/v1.4.0/deploy/crds.yaml
kubectl apply -f https://raw.githubusercontent.com/nginxinc/nginx-gateway-fabric/v1.4.0/deploy/default/deploy.yaml
kubectl wait --for=condition=Ready pod --all -n nginx-gateway --timeout=300s

kubectl apply -f k8s/gateway.yaml
kubectl get gateway,httproute
```

O primeiro comando pode mostrar avisos de `last-applied-configuration`, porque o k3d já traz alguns desses CRDs; é
normal. Quando o Gateway estiver com `PROGRAMMED True`, libere a porta do gateway e acesse **http://localhost:8081**:

```bash
kubectl port-forward svc/nginx-gateway -n nginx-gateway 8081:80
```

No k3d o Service `nginx-gateway` é do tipo LoadBalancer e não ganha IP externo, por isso o acesso também é por
port-forward.

## Componentes instalados

```
navegador -> port-forward :8080 -> Service frontend -> pod frontend (NGINX)
                                                          /       -> arquivos do React
                                                          /api/*  -> Service backend -> pods backend (2 a 5, HPA)
                                                                                           -> Service postgres -> pod postgres-0 (PVC)
navegador -> port-forward :8081 -> NGINX Gateway Fabric -> HTTPRoute -> Service frontend
```

| Objeto | Nome | Para que serve |
|---|---|---|
| Deployment | `frontend` | NGINX com o React, 1 réplica |
| ConfigMap | `frontend-nginx` | `nginx.conf` do Kubernetes, montado no lugar do arquivo da imagem |
| Service (ClusterIP) | `frontend` | Porta 80 do frontend (8080 no pod), usada pelo port-forward e pelo Gateway |
| Deployment | `backend` | API Flask do jogo; o número de réplicas fica com o HPA |
| Service (ClusterIP) | `backend` | Porta 5000; o NGINX manda `/api` para ele e ele distribui entre os pods |
| HorizontalPodAutoscaler | `backend` | Mantém de 2 a 5 réplicas do backend, mirando 70% de CPU |
| StatefulSet | `postgres` | PostgreSQL 16, 1 réplica |
| Service (headless) | `postgres` | Nome `postgres` para o backend achar o banco |
| PersistentVolumeClaim | `dados-postgres-0` | 1 Gi no StorageClass `local-path` do k3d, onde ficam os dados |
| Secret | `postgres` | Nome do banco, usuário e senha, lidos pelo banco e pelo backend |
| Gateway | `guess-game` | Listener HTTP na porta 80 do NGINX Gateway Fabric |
| HTTPRoute | `guess-game` | Manda todo o tráfego do Gateway para o Service `frontend` |

## Decisões

**Helm.** A aplicação inteira é um chart, então sobe e é removida com um comando, e dá para voltar uma versão com
`helm rollback`. Os templates são os manifestos normais com poucas variáveis, que ficam no
[`values.yaml`](k8s/guess-game/values.yaml): imagens, réplicas, limites do HPA, tamanho do volume e dados do banco.

**Frontend.** A imagem da Unidade 1 tem um `nginx.conf` que usa o DNS do Docker (`127.0.0.11`) para achar as réplicas
do backend. Esse DNS não existe no Kubernetes, então um ConfigMap substitui o arquivo e o `/api` vai para o Service
`backend`. Assim a imagem continua a mesma. Como o nginx precisa achar esse nome ao iniciar, um `initContainer` com a
própria imagem roda `nginx -t` até o DNS do cluster responder; sem isso, num cluster recém-criado, o frontend
reiniciava algumas vezes antes de subir.

**Balanceamento.** No Docker quem balanceava era o NGINX. Aqui é o Service `backend`: o NGINX manda tudo para o nome
`backend` e o Kubernetes distribui as conexões entre os pods que estão prontos (`readinessProbe`).

**Autoscale.** O backend tem `requests` de CPU (250m), que é a base do cálculo do HPA. Acima de 70% de uso médio o HPA
cria réplicas, até 5; quando a carga passa, volta para 2. O Deployment não define `replicas`, para não brigar com o
HPA a cada `helm upgrade`. O k3d já vem com o metrics-server, que fornece as métricas. Usei 70% e não 50%, porque com
alvo baixo o número de réplicas fica subindo e descendo à toa.

**Banco.** StatefulSet com `volumeClaimTemplates`, como no lab da disciplina, para o volume ficar ligado ao
`postgres-0`. Usuário e senha ficam num Secret. O backend tem um `initContainer` que espera o banco responder antes
de subir, porque ele abre a conexão só uma vez ao iniciar.

**Resiliência.** A `livenessProbe` do backend roda o mesmo script de healthcheck da Unidade 1 (já está na imagem): ele
joga uma partida de teste e, se o backend perdeu a conexão com o banco, o container é reiniciado. Se um pod cair, o
Deployment cria outro.

**Sem root.** Nenhum pod roda como root (`runAsNonRoot`). O backend já usa o usuário 10001 da imagem, o banco usa o
usuário `postgres` (70) e o frontend usa o usuário `nginx` (101). Sem root o nginx não pode abrir a porta 80 nem
escrever nas pastas da imagem, então ele escuta na 8080 e usa dois volumes `emptyDir`; o Service continua na porta 80.

## Testar o autoscale (HPA)

Em um terminal, acompanhe o HPA:

```bash
kubectl get hpa backend -w
```

Em outro, gere carga com alguns clientes chamando a API pelo frontend:

```bash
kubectl run carga --rm -it --image=busybox:1.36 --restart=Never -- /bin/sh -c \
  'for i in 1 2 3 4 5 6 7 8; do (while true; do wget -q -O /dev/null --header "Content-Type: application/json" --post-data "{\"password\":\"teste\"}" http://frontend/api/create; done) & done; wait'
```

Em menos de um minuto o uso passa de 70% e o número de réplicas sobe. Pare a carga com `Ctrl+C`; uns 5 minutos depois
o HPA volta para 2 réplicas.

## Atualizar uma versão

Para trocar a versão de um componente basta mudar a imagem no `values.yaml` (ou passar com `--set`) e rodar o
`helm upgrade`. O Deployment troca os pods aos poucos (rolling update), sem derrubar o jogo. Por exemplo, quando
existir uma versão 1.0.1 do backend no Docker Hub:

```bash
helm upgrade guess-game k8s/guess-game --set backend.image=marcospaulo1991/guess-game-backend:1.0.1
kubectl rollout status deployment backend

helm history guess-game
helm rollback guess-game 1      # volta para a revisão 1
```

## Remover

```bash
helm uninstall guess-game                  # remove a aplicação (o volume do banco fica)
kubectl delete pvc dados-postgres-0        # apaga os dados do banco
k3d cluster delete guess-game              # remove o cluster inteiro
```

## Testes que fiz

No Kali, com k3d 5.9.0 (k3s 1.35), partindo de um clone limpo e seguindo este README (testei com Helm 3 e Helm 4):

- jogo pelo port-forward (`/`, `/maker` e `/breaker` abrindo, partida criada e acertada) e pela Gateway API;
- requisições divididas entre os pods do backend (vistas nos logs de cada pod);
- HPA: com a carga acima, o uso foi a mais de 100% e o backend subiu para 5 réplicas; sem carga, voltou para 2;
- apaguei um pod do backend e o `postgres-0`: o Deployment e o StatefulSet recriaram os pods, os backends sem conexão
  foram reiniciados pela `livenessProbe` e a partida criada antes continuou lá;
- `helm upgrade`, `helm rollback` e a remoção com `helm uninstall`.
- usuário de cada pod com `kubectl exec ... -- id -u`: 101 no frontend, 10001 no backend e 70 no banco.
