# 🚀 Getting Started
 
Hướng dẫn cài đặt và chạy các service trong `store-service`.
 
---
 
## Yêu cầu hệ thống
 
| Công cụ | Phiên bản tối thiểu | Ghi chú |
|---|---|---|
| **Go** | 1.19+ | Cho hầu hết các service |
| **Rust** | 1.65+ | Cho rust-based services |
| **Node.js** | 18+ | Cho `node-service` |
| **Docker** | 20+ | Chạy infrastructure |
| **Docker Compose** | 2.x | Orchestrate local stack |
| **kubectl** | 1.25+ | Deploy lên Kubernetes |
| **Helm** | 3.x | Helm charts (`chart-k8s/`) |
 
---
 
## Cài đặt nhanh — Chạy một service
 
### Bước 1: Clone repo
 
```bash
git clone https://github.com/JieeiroSst/store-service.git
cd store-service
```
 
### Bước 2: Chọn service muốn chạy
 
```bash
cd user_service   # hoặc bất kỳ service nào khác
```
 
### Bước 3: Cấu hình
 
Hầu hết các service có file `.env.example` hoặc `config.yaml`. Sao chép và chỉnh sửa:
 
```bash
cp .env.example .env
# Chỉnh sửa các biến môi trường (DB, Redis, JWT secret...)
```
 
### Bước 4: Chạy dependencies với Docker
 
```bash
docker-compose up -d postgres redis
```
 
### Bước 5: Chạy service
 
```bash
go run cmd/main.go
# hoặc
make run
```
 
### Bước 6: Truy cập Swagger UI
 
```
http://localhost:1234/swagger/index.html
http://localhost:1235/swagger/index.html
```
 
---
 
## Chạy với Docker Compose (toàn stack)
 
Một số service có `docker-compose.yml` riêng:
 
```bash
cd shop-service
docker-compose up --build
```
 
---
 
## Chạy lên Kubernetes
 
Sử dụng Helm charts trong thư mục `chart-k8s/`:
 
```bash
cd chart-k8s
 
# Cài đặt một service
helm install user-service ./user-service \
  --namespace store \
  --create-namespace \
  -f values.yaml
 
# Xem trạng thái
kubectl get pods -n store
```
 
---
 
## Cấu trúc thư mục điển hình của một service Go
 
```
my-service/
├── cmd/
│   └── main.go          # Entry point
├── internal/
│   ├── delivery/
│   │   └── http/        # HTTP handlers
│   ├── usecase/         # Business logic
│   └── repository/      # DB access
├── pkg/
│   ├── middleware/      # JWT, logging...
│   └── utils/
├── docs/                # Swagger docs
├── config/
│   └── config.go
├── Dockerfile
├── docker-compose.yml
├── Makefile
└── go.mod
```
 
---
 
## Biến môi trường phổ biến
 
| Biến | Mô tả | Ví dụ |
|---|---|---|
| `DB_HOST` | PostgreSQL host | `localhost` |
| `DB_PORT` | PostgreSQL port | `5432` |
| `DB_NAME` | Tên database | `store_db` |
| `DB_USER` | User database | `postgres` |
| `DB_PASSWORD` | Password database | `secret` |
| `REDIS_ADDR` | Redis address | `localhost:6379` |
| `JWT_SECRET` | Secret key JWT | `your-secret-key` |
| `PORT` | Port service lắng nghe | `8080` |
| `ENV` | Môi trường | `development` |
 
---
 
## Makefile targets phổ biến
 
```bash
make run        # Chạy service
make build      # Build binary
make test       # Chạy tests
make swagger    # Generate Swagger docs
make docker     # Build Docker image
make migrate    # Chạy database migrations
```
 
---
 
## Troubleshooting
 
**Lỗi kết nối database:**
```bash
# Kiểm tra PostgreSQL đang chạy
docker ps | grep postgres
 
# Kiểm tra connection string
psql -h localhost -U postgres -d store_db
```
 
**Lỗi Swagger không load:**
```bash
# Regenerate swagger docs
swag init -g cmd/main.go
```
 
**Port bị chiếm:**
```bash
# Tìm process đang dùng port
lsof -i :8080
kill -9 <PID>
```
 
---
 
## Tài liệu thêm
 
- [Architecture](Architecture) — Hiểu kiến trúc tổng thể
- [Services Catalog](Services-Catalog) — Xem tất cả service
- [Infrastructure](Infrastructure) — Kubernetes & Docker chi tiết
 