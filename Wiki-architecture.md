# 🏗️ Architecture
 
## Kiến trúc tổng thể
 
`store-service` được tổ chức theo mô hình **Microservice Monorepo** — mỗi service là một đơn vị độc lập, có thể deploy riêng lẻ, nhưng được lưu trữ chung trong một repository để dễ dàng tham chiếu và học hỏi.
 
```
store-service/
├── gateway-api/              ← Cổng vào public (external clients)
├── gateway-internal-api/     ← Cổng nội bộ (service-to-service)
├── authorize_service/        ← Auth & JWT
├── sso-service/              ← Single Sign-On
│
├── user_service/             ← Domain: Users
├── shop-service/             ← Domain: Shop
├── basket-service/           ← Domain: Cart
├── order-processing-service/ ← Domain: Orders
├── payment_service/          ← Domain: Payments
├── shipping-service/         ← Domain: Shipping
│
├── notification_service/     ← Async events
├── chat_service/             ← Real-time
├── search-service/           ← Elasticsearch
│
├── chart-k8s/                ← Kubernetes Helm
└── ...90+ more services
```
 
---
 
## Các pattern kiến trúc được áp dụng
 
### 1. Clean Architecture
 
Hầu hết các service Go đều tuân theo cấu trúc phân tầng:
 
```
service/
├── cmd/           # Entry point (main.go)
├── internal/
│   ├── delivery/  # HTTP handlers / gRPC server
│   ├── usecase/   # Business logic
│   ├── repository/# Database access
│   └── entity/    # Domain models
├── pkg/           # Shared utilities
└── config/        # Configuration
```
 
### 2. API Gateway Pattern
 
```
Client → [gateway-api] → Route → [target-service]
                               → [authorize_service] (auth check)
```
 
- `gateway-api`: xử lý traffic từ client bên ngoài
- `gateway-internal-api`: routing nội bộ giữa các service
 
### 3. Event-Driven / Async
 
Một số service sử dụng message queue (Kafka / Redis Pub-Sub) để giao tiếp bất đồng bộ, ví dụ:
 
```
order-processing-service
    → [Kafka topic: order.created]
        → payment_service (charge user)
        → notification_service (send email)
        → shipping-service (prepare shipment)
```
 
### 4. CQRS (Command Query Responsibility Segregation)
 
Áp dụng trong các service có tải đọc cao:
 
```
Write path: API → Command Handler → PostgreSQL (write DB)
Read path:  API → Query Handler  → Elasticsearch (read DB)
 
sync-mysql-elasticsearch-service  ← syncs write DB to read DB
sync-postgresql-with-elasticsearch
```
 
---
 
## Giao tiếp giữa các service
 
| Loại | Công nghệ | Trường hợp dùng |
|---|---|---|
| **Synchronous REST** | HTTP/JSON + Swagger | Client ↔ API |
| **Synchronous RPC** | gRPC + Protobuf | Service ↔ Service |
| **Async Messaging** | Kafka / Redis | Event-driven flows |
| **Real-time** | WebSocket | Chat, notifications |
| **P2P** | WebRTC | Video call |
| **XMPP** | ejabberd (Erlang) | Instant messaging |
 
---
 
## Lớp dữ liệu
 
```
┌─────────────────────────────────────────────┐
│              Services Layer                 │
└──────────┬──────────────────────────────────┘
           │
    ┌──────┴───────┐──────────────┐──────────────┐
    ▼              ▼              ▼              ▼
 PostgreSQL      MySQL          Redis       Elasticsearch
 (primary DB) (some services) (cache/queue) (search/analytics)
```
 
---
 
## Deployment
 
```
┌──────────────────────────────────────────────┐
│              Kubernetes Cluster              │
│                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Pod     │  │  Pod     │  │  Pod     │   │
│  │ gateway  │  │ user-svc │  │ payment  │   │
│  └──────────┘  └──────────┘  └──────────┘   │
│                                              │
│  chart-k8s/ ← Helm charts cho tất cả        │
└──────────────────────────────────────────────┘
```
 
Xem thêm: [Infrastructure](Infrastructure)
 
---
 
## Sơ đồ luồng chính — E-Commerce Flow
 
```
1. User đăng nhập
   → authorize_service → JWT token
 
2. Tìm kiếm sản phẩm
   → gateway-api → catalogues-service
                 → search-service (Elasticsearch)
 
3. Thêm vào giỏ hàng
   → basket-service → Redis (session)
 
4. Đặt hàng
   → order-processing-service
     → payment_service (charge)
     → shipping-service (dispatch)
     → notification_service (email confirm)
 
5. Theo dõi đơn hàng
   → real-time-service → WebSocket → Client
```