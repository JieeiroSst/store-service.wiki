# 🤝 Contributing
 
Hướng dẫn đóng góp vào dự án `store-service`.
 
---
 
## Nguyên tắc chung
 
- Mỗi service là một thư mục độc lập — đừng tạo dependency chéo giữa các service
- Tuân thủ Clean Architecture: tách biệt `delivery`, `usecase`, `repository`
- Viết test cho business logic (usecase layer)
- Thêm Swagger doc cho tất cả HTTP endpoints
- Mỗi service phải có `Dockerfile` và `Makefile`
 
---
 
## Tạo service mới
 
### 1. Tạo thư mục theo quy ước đặt tên
 
```
my-domain-service/   # dùng kebab-case hoặc snake_case
```
 
### 2. Khởi tạo module Go
 
```bash
cd my-domain-service
go mod init github.com/JieeiroSst/store-service/my-domain-service
```
 
### 3. Cấu trúc thư mục chuẩn
 
```
my-domain-service/
├── cmd/
│   └── main.go
├── internal/
│   ├── delivery/http/
│   │   └── handler.go
│   ├── usecase/
│   │   └── usecase.go
│   └── repository/
│       └── repository.go
├── pkg/
├── docs/          # swagger
├── config/
├── Dockerfile
├── docker-compose.yml
├── Makefile
└── go.mod
```
 
### 4. Thêm Swagger
 
```bash
# Cài swag
go install github.com/swaggo/swag/cmd/swag@latest
 
# Generate docs
swag init -g cmd/main.go
```
 
### 5. Thêm vào `chart-k8s/` nếu cần deploy K8s
 
---
 
## Git workflow
 
```bash
# 1. Fork và clone
git clone https://github.com/YOUR_USERNAME/store-service.git
 
# 2. Tạo branch mới
git checkout -b feature/add-xyz-service
 
# 3. Commit
git add .
git commit -m "feat(xyz-service): add initial implementation"
 
# 4. Push và tạo PR
git push origin feature/add-xyz-service
```
 
### Commit message convention
 
```
feat(service-name): mô tả tính năng mới
fix(service-name): mô tả bug đã sửa
docs(service-name): cập nhật tài liệu
refactor(service-name): refactor code
test(service-name): thêm/sửa tests
chore: việc không liên quan đến code
```
 
---
 
## Code style
 
### Go
 
```bash
# Format code
gofmt -w .
# hoặc
goimports -w .
 
# Lint
golangci-lint run
```
 
### Nguyên tắc:
- Không export những gì không cần thiết
- Error handling rõ ràng — không bỏ qua error
- Context phải được truyền xuống toàn bộ call chain
- Sử dụng interface để dễ test (dependency injection)
 
---
 
## Viết test
 
```go
// usecase_test.go
func TestCreateOrder(t *testing.T) {
    mockRepo := mocks.NewOrderRepository(t)
    uc := usecase.NewOrderUsecase(mockRepo)
 
    mockRepo.On("Create", mock.Anything, mock.Anything).
        Return(&entity.Order{ID: "123"}, nil)
 
    order, err := uc.CreateOrder(context.Background(), CreateOrderRequest{...})
 
    assert.NoError(t, err)
    assert.Equal(t, "123", order.ID)
    mockRepo.AssertExpectations(t)
}
```
 
```bash
# Chạy test
go test ./... -v -cover
```
 
---
 
## Pull Request checklist
 
Trước khi tạo PR, kiểm tra:
 
- [ ] Code build thành công (`go build ./...`)
- [ ] Tất cả tests pass (`go test ./...`)
- [ ] Swagger docs đã được generate
- [ ] Dockerfile hoạt động (`docker build .`)
- [ ] Không có secret/password hard-code trong code
- [ ] README trong thư mục service đã được cập nhật
 
---
 
## Liên hệ
 
- Xem Trello board để biết task đang cần làm
- Mở Issue trên GitHub nếu phát hiện bug
- Discussion tab để thảo luận về kiến trúc
 