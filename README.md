# Guess Game — Kubernetes com Helm Chart

Implementação do [guess_game](https://github.com/fams/guess_game) em Kubernetes usando **k3d**, com **Helm Chart**, **NodePort** para acesso ao frontend e **HPA** (Horizontal Pod Autoscaler) no backend.

---

## Arquitetura

```
  Usuário
    │
    ▼
 NodePort :30080
    │
    ▼
┌─────────────────────────────────────────────┐
│           Namespace: default                │
│                                             │
│  ┌──────────────────────────────────────┐   │
│  │  Pod: frontend (NGINX + React)       │   │
│  │  Service: NodePort 30080 → 80        │   │
│  └──────────────┬───────────────────────┘   │
│                 │ /api/* → proxy             │
│                 ▼                            │
│  ┌──────────────────────────────────────┐   │
│  │  Deployment: backend (Flask)         │   │
│  │  Pods: 2–5 réplicas (via HPA)        │   │
│  │  Service: ClusterIP :5000            │   │
│  └──────────────┬───────────────────────┘   │
│                 │                            │
│                 ▼                            │
│  ┌──────────────────────────────────────┐   │
│  │  Deployment: postgres                │   │
│  │  Service: ClusterIP :5432            │   │
│  │  PVC: 1Gi (local-path)               │   │
│  └──────────────────────────────────────┘   │
│                                             │
│  HPA: backend 2–5 réplicas (CPU > 70%)      │
└─────────────────────────────────────────────┘
```

---

## Componentes Instalados

| Componente | Tipo K8s | Descrição |
|---|---|---|
| `guess-game-postgres` | Deployment + Service (ClusterIP) | Banco de dados PostgreSQL 16. Um único pod com volume persistente. |
| `guess-game-postgres-pvc` | PersistentVolumeClaim | Volume de 1Gi para persistência dos dados do banco. Usa `local-path` (padrão k3d). |
| `guess-game-backend` | Deployment + Service (ClusterIP) | Aplicação Flask. Inicia com 2 réplicas, escala até 5 via HPA. |
| `guess-game-backend-hpa` | HorizontalPodAutoscaler | Escala o backend quando CPU média ultrapassa 70%. |
| `guess-game-frontend` | Deployment + Service (NodePort) | NGINX servindo o React. Expõe a porta 30080 no host. |
| `guess-game-backend-config` | ConfigMap | Variáveis de ambiente não-secretas do backend (DB_HOST, DB_TYPE, etc). |
| `guess-game-db-secret` | Secret | Credenciais do PostgreSQL (usuário e senha). |

---

## Pré-requisitos

- [Docker](https://docs.docker.com/get-docker/)
- [k3d](https://k3d.io/) (disponível na OVA do curso)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Helm 3](https://helm.sh/docs/intro/install/)
- Conta no [Docker Hub](https://hub.docker.com/)

---

## Passo 1 — Build e Push das Imagens para o Docker Hub

> As imagens precisam estar no Docker Hub para que o k3d possa baixá-las.

```bash
# Na raiz do guess_game (onde estão os Dockerfiles)
cd guess_game

# Faça login no Docker Hub
docker login

# Defina seu usuário
export DOCKER_USER=SEU_USUARIO_DOCKERHUB

# Build e push do backend
docker build -f Dockerfile.backend -t $DOCKER_USER/guess-game-backend:1.0.0 .
docker push $DOCKER_USER/guess-game-backend:1.0.0

# Build e push do frontend
# O ARG BACKEND_SERVICE deve apontar para o Service do backend no k8s
docker build -f Dockerfile.frontend \
  --build-arg BACKEND_SERVICE=guess-game-backend:5000 \
  -t $DOCKER_USER/guess-game-frontend:1.0.0 .
docker push $DOCKER_USER/guess-game-frontend:1.0.0
```

---

## Passo 2 — Criar o Cluster k3d

```bash
# Cria o cluster com mapeamento de porta para o NodePort do frontend
k3d cluster create guess-cluster \
  --port "30080:30080@loadbalancer"
```

Verifique:
```bash
kubectl get nodes
```

---

## Passo 3 — Instalar com Helm

### 3a. Edite o values.yaml com seu usuário do Docker Hub

No arquivo `helm/guess-game/values.yaml`, substitua `SEU_USUARIO_DOCKERHUB`:

```yaml
backend:
  image:
    repository: meu_usuario/guess-game-backend   # ← altere aqui

frontend:
  image:
    repository: meu_usuario/guess-game-frontend  # ← altere aqui
```

Ou passe os valores diretamente no comando de instalação (veja abaixo).

### 3b. Instalar o Chart

```bash
helm install guess-game ./helm/guess-game \
  --set backend.image.repository=$DOCKER_USER/guess-game-backend \
  --set frontend.image.repository=$DOCKER_USER/guess-game-frontend
```

### 3c. Acompanhar a inicialização

```bash
kubectl get pods -w
```

Aguarde todos os pods estarem `Running` e `1/1 Ready`.

---

## Passo 4 — Acessar o Jogo

Abra o navegador em:

```
http://localhost:30080
```

---

## Passo 5 — Verificar o HPA

```bash
# Ver status do autoscaler
kubectl get hpa

# Monitorar em tempo real
kubectl get hpa -w

# Ver detalhes
kubectl describe hpa guess-game-backend-hpa
```

Saída esperada:
```
NAME                      REFERENCE                   TARGETS   MINPODS   MAXPODS   REPLICAS
guess-game-backend-hpa    Deployment/guess-game-backend  10%/70%    2         5         2
```

---

## Alternativa: Port-Forward (sem NodePort)

Se preferir acessar via port-forward em vez de NodePort:

```bash
kubectl port-forward svc/guess-game-frontend 8080:80
```

Acesse em `http://localhost:8080`.

---

## Como Atualizar Componentes

A atualização de qualquer componente é feita apenas trocando a tag da imagem, sem alterar código:

### Atualizar o backend

```bash
# 1. Build e push da nova imagem com nova tag
docker build -f Dockerfile.backend -t $DOCKER_USER/guess-game-backend:1.1.0 .
docker push $DOCKER_USER/guess-game-backend:1.1.0

# 2. Atualizar o chart via helm upgrade
helm upgrade guess-game ./helm/guess-game \
  --set backend.image.tag=1.1.0
```

### Atualizar o frontend

```bash
docker build -f Dockerfile.frontend \
  --build-arg BACKEND_SERVICE=guess-game-backend:5000 \
  -t $DOCKER_USER/guess-game-frontend:1.1.0 .
docker push $DOCKER_USER/guess-game-frontend:1.1.0

helm upgrade guess-game ./helm/guess-game \
  --set frontend.image.tag=1.1.0
```

### Atualizar o PostgreSQL

No `values.yaml`, troque a tag:
```yaml
postgres:
  image:
    tag: "17-alpine"   # ← nova versão
```
```bash
helm upgrade guess-game ./helm/guess-game
```

---

## Remover a Instalação

```bash
# Remove o chart (mantém o PVC com os dados)
helm uninstall guess-game

# Remove também o PVC (apaga os dados do banco)
kubectl delete pvc guess-game-postgres-pvc

# Destroi o cluster
k3d cluster delete guess-cluster
```

---

## Decisões de Design

### NodePort em vez de Ingress Controller
O enunciado aceita NodePort como forma de acesso ao frontend. O Service do frontend é do tipo `NodePort` na porta `30080`, mapeada para o host via `k3d cluster create --port "30080:30080@loadbalancer"`. Isso elimina a necessidade de instalar um ingress-controller como Traefik ou NGINX Ingress.

### NGINX como proxy reverso dentro do container frontend
O pod de frontend contém NGINX que, além de servir os arquivos estáticos do React, faz proxy de `/api/*` para o Service `guess-game-backend:5000` via DNS interno do Kubernetes (CoreDNS). O nome do Service é definido em build-time via `ARG BACKEND_SERVICE`.

### Secret e ConfigMap separados
As credenciais do banco (usuário e senha) ficam em um `Secret` Kubernetes. As demais variáveis de ambiente (DB_HOST, DB_TYPE, FLASK_APP) ficam em um `ConfigMap`. Essa separação segue boas práticas de segurança.

### initContainer no backend
O Deployment do backend usa um `initContainer` (busybox) que aguarda o PostgreSQL aceitar conexões antes de iniciar o Flask, evitando falhas de conexão na inicialização por race condition.

### HPA com autoscaling/v2
O HPA usa a API `autoscaling/v2` (disponível a partir do Kubernetes 1.23, padrão no k3d atual). Monitora CPU média dos pods de backend e escala entre 2 e 5 réplicas quando a utilização ultrapassa 70%. O k3s/k3d já inclui o metrics-server por padrão.

### PVC com storageClass local-path
O k3d/k3s usa o provisioner `local-path` como StorageClass padrão. O PVC do PostgreSQL usa esta classe para garantir compatibilidade sem configuração adicional.

### Helm Chart parametrizado
Todos os valores configuráveis (tags de imagem, credenciais, réplicas, recursos, portas) estão no `values.yaml`. Para atualizar qualquer componente basta trocar a tag e rodar `helm upgrade`.
