# 🛠️ Infrastructure
 
Hướng dẫn triển khai hạ tầng cho `store-service` sử dụng Docker, Kubernetes và Helm.
 
---
 
## Docker
 
### Dockerfile điển hình
 
```dockerfile
# Build stage
FROM golang:1.21-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o service ./cmd/main.go
 
# Run stage
FROM alpine:3.18
WORKDIR /app
COPY --from=builder /app/service .
COPY --from=builder /app/config ./config
EXPOSE 8080
CMD ["./service"]
```
 
### Docker Compose (local dev)
 
```yaml
version: "3.9"
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - DB_HOST=postgres
      - REDIS_ADDR=redis:6379
    depends_on:
      - postgres
      - redis
 
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: store_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: secret
    volumes:
      - pg_data:/var/lib/postgresql/data
 
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
 
  elasticsearch:
    image: elasticsearch:8.10.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
 
volumes:
  pg_data:
```
 
---
 
## Kubernetes
 
### Cấu trúc `chart-k8s/`
 
```
chart-k8s/
├── user-service/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml
│       └── configmap.yaml
├── payment-service/
│   └── ...
└── ...
```
 
### Deploy với Helm
 
```bash
# Tạo namespace
kubectl create namespace store
 
# Install một service
helm install user-service chart-k8s/user-service \
  --namespace store \
  -f chart-k8s/user-service/values.yaml
 
# Upgrade sau khi update
helm upgrade user-service chart-k8s/user-service \
  --namespace store
 
# Xem status
helm list -n store
kubectl get pods -n store
kubectl get svc -n store
```
 
### Deployment manifest mẫu
 
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: user-service
  namespace: store
spec:
  replicas: 2
  selector:
    matchLabels:
      app: user-service
  template:
    metadata:
      labels:
        app: user-service
    spec:
      containers:
        - name: user-service
          image: store-service/user:latest
          ports:
            - containerPort: 8080
          env:
            - name: DB_HOST
              valueFrom:
                secretKeyRef:
                  name: db-secret
                  key: host
          resources:
            requests:
              memory: "64Mi"
              cpu: "250m"
            limits:
              memory: "128Mi"
              cpu: "500m"
          livenessProbe:
            httpGet:
              path: /health
              port: 8080
            initialDelaySeconds: 10
```
 
---
 
## Infrastructure phụ trợ
 
### PostgreSQL
 
```bash
# Local
docker run -d \
  --name postgres \
  -e POSTGRES_PASSWORD=secret \
  -p 5432:5432 \
  postgres:15
 
# Kubernetes (StatefulSet)
helm install postgres bitnami/postgresql \
  --namespace store \
  --set auth.password=secret
```
 
### Redis
 
```bash
# Local
docker run -d \
  --name redis \
  -p 6379:6379 \
  redis:7-alpine
 
# Kubernetes
helm install redis bitnami/redis \
  --namespace store \
  --set auth.enabled=false
```
 
### Elasticsearch
 
```bash
# Local
docker run -d \
  --name elasticsearch \
  -e discovery.type=single-node \
  -e xpack.security.enabled=false \
  -p 9200:9200 \
  elasticsearch:8.10.0
```
 
### Kafka (cho event-driven services)
 
```bash
# Dùng Confluent platform (local dev)
docker-compose -f docker-compose-kafka.yml up -d
 
# Kubernetes
helm install kafka bitnami/kafka \
  --namespace store
```
 
---
 
## Ingress & Load Balancing
 
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: store-ingress
  namespace: store
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
    - host: api.store.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: gateway-api
                port:
                  number: 80
```
 
---
 
## CI/CD (`.github/`)
 
Repo có cấu hình GitHub Actions trong `.github/`. Workflow điển hình:
 
```yaml
# .github/workflows/build.yml
name: Build & Test
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-go@v4
        with:
          go-version: '1.21'
      - run: go build ./...
      - run: go test ./...
      - name: Build Docker image
        run: docker build -t store-service/${{ matrix.service }}:${{ github.sha }} .
```
 
---
 
## Monitoring & Observability
 
| Komponen | Tool |
|---|---|
| Metrics | Prometheus + Grafana |
| Logging | ELK Stack (Elasticsearch, Logstash, Kibana) |
| Tracing | Jaeger / OpenTelemetry |
| Health checks | `/health` endpoint trên mỗi service |
| Alerting | Alertmanager |
 
### Health check endpoint
 
```go
router.GET("/health", func(c *gin.Context) {
    c.JSON(200, gin.H{
        "status":  "ok",
        "service": "user-service",
        "version": "1.0.0",
    })
})
```
 