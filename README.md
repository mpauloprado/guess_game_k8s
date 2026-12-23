# Jogo de adivinhação no Kubernetes (k3d)

Trabalho prático da Unidade 2: o [trabalho da Unidade 1](https://github.com/mpauloprado/guess_game), que rodava com Docker
Compose, agora em Kubernetes. As imagens são as mesmas e já estão no meu Docker Hub, não precisa reconstruir.

![Arquitetura](docs/arquitetura.png)

## Como rodar

Precisa de Docker, [k3d](https://k3d.io), `kubectl` e `helm`. Se faltar o Helm:

```bash
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Criar o cluster e instalar o jogo:

```bash
git clone https://github.com/mpauloprado/guess_game_k8s.git
cd guess_game_k8s
k3d cluster create guess-game --agents 1
helm install guess-game k8s/guess-game
```

Esperar ficar pronto. Na primeira vez pode levar alguns minutos, porque o cluster baixa as imagens. Se der timeout, é só
repetir o comando:

```bash
kubectl rollout status deployment backend --timeout=600s
kubectl rollout status deployment frontend --timeout=600s
```

Conferir os componentes (pods `Running`, PVC `Bound` e o HPA mostrando a CPU):

```bash
kubectl get pods,svc,pvc,hpa
```

Liberar a porta do frontend (o comando fica preso no terminal) e abrir **http://localhost:8080**. Se o cluster estiver em
outra máquina, como a VM do curso, abrir **http://IP-DA-VM:8080**:

```bash
kubectl port-forward --address 0.0.0.0 svc/frontend 8080:80
```

Em **Maker** você cria um jogo com uma palavra e recebe o `game_id`. Em **Breaker** você informa o `game_id` e tenta
adivinhar.

## Componentes

Os objetos estão em `k8s/guess-game/templates`, um arquivo por componente. Imagens, réplicas e limites do HPA ficam no
`values.yaml`.

| Componente | Objeto | O que faz |
|---|---|---|
| Frontend | Deployment | NGINX com as páginas do React; manda `/api` para o backend |
| | ConfigMap | Configuração do NGINX, montada no container: porta 8080 e o endereço do backend (`backend:5000`) |
| | Service | Entrada do jogo |
| Backend | Deployment | API Flask do jogo |
| | HPA | Mantém de 2 a 5 réplicas, com alvo de 70% de CPU |
| | Service | Distribui as chamadas entre os pods do backend |
| Banco | StatefulSet | PostgreSQL 16, com um volume de 1 Gi (PVC) que guarda as partidas |
| | Secret | Nome do banco, usuário e senha |
| | Service | Nome fixo (`postgres`) para o backend achar o banco |

O backend só inicia depois que o banco responde (`initContainer`). A readiness tira do Service o pod que ainda não está pronto, e
a liveness reinicia o container que travar. Nenhum pod roda como root.

## Testar o HPA

Em um terminal:

```bash
kubectl get hpa backend -w
```

Em outro, gerar carga (4 laços de requisições ao mesmo tempo, direto no Service do backend):

```bash
kubectl run carga --image=busybox:1.36 --restart=Never -- sh -c "for i in 1 2 3 4; do (while true; do wget -q -O /dev/null http://backend:5000/health; done) & done; wait"
```

Em cerca de um minuto o backend passa de 70% de CPU e as réplicas aumentam. Quanto sobe depende da CPU da máquina: no meu
teste, numa máquina com 4 CPUs, foi de 2 para 5; na VM do curso, com 2 CPUs, foi de 2 para 3. Para parar a carga:

```bash
kubectl delete pod carga --now
```

Uns 5 minutos depois, volta para 2 réplicas.

## Acesso pela Gateway API (opcional)

O jogo já funciona sem esta parte. Aqui a entrada é pelo NGINX Gateway Fabric, com o Gateway e a HTTPRoute de
`k8s/gateway.yaml`:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.0/standard-install.yaml
kubectl apply -f https://raw.githubusercontent.com/nginxinc/nginx-gateway-fabric/v1.4.0/deploy/crds.yaml
kubectl apply -f https://raw.githubusercontent.com/nginxinc/nginx-gateway-fabric/v1.4.0/deploy/default/deploy.yaml
kubectl rollout status deployment nginx-gateway -n nginx-gateway --timeout=300s
kubectl apply -f https://raw.githubusercontent.com/mpauloprado/guess_game_k8s/main/k8s/gateway.yaml
```

O primeiro comando pode mostrar avisos de `last-applied-configuration`; pode ignorar. Depois, liberar a porta e abrir
**http://localhost:8081** (ou **http://IP-DA-VM:8081**):

```bash
kubectl port-forward --address 0.0.0.0 svc/nginx-gateway -n nginx-gateway 8081:80
```

## Atualizar um componente

Dentro da pasta `guess_game_k8s`, é só trocar a versão da imagem. Exemplo com o banco:

```bash
helm upgrade guess-game k8s/guess-game --set postgres.image=postgres:16.8-alpine
```

Para voltar à versão anterior:

```bash
helm rollback guess-game
```

Na troca do banco o jogo para até a imagem nova baixar e o banco subir (uns 3 minutos no meu teste). As partidas continuam
salvas.

## Remover

```bash
k3d cluster delete guess-game
```

Testado no Kali Linux com k3d 5.9.0 (k3s 1.35).
