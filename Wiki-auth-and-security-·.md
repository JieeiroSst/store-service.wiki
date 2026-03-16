# 🔐 Auth & Security
 
Tài liệu về các service xác thực và bảo mật trong `store-service`.
 
---
 
## Tổng quan
 
Hệ thống xác thực hỗ trợ nhiều chiến lược:
 
```
┌─────────────────────────────────────────────────┐
│                   Client                        │
└──────────────┬──────────────────────────────────┘
               │
    ┌──────────▼───────────┐
    │     gateway-api      │  ← Tất cả request đều qua đây
    └──────────┬───────────┘
               │ Verify token
    ┌──────────▼───────────┐
    │   authorize_service  │  ← Xác thực JWT
    └──────────┬───────────┘
               │
    ┌──────────▼──────────────────────────────────┐
    │  sso-service / oauth2-service / session-auth │
    └─────────────────────────────────────────────┘
```
 
---
 
## Các service Auth
 
### `authorize_service`
 
Service trung tâm xác thực JWT. Mọi request từ client đều được gateway chuyển qua đây để verify.
 
**Chức năng chính:**
- Tạo JWT access token & refresh token
- Verify & decode token
- Phân quyền theo role (RBAC)
- Blacklist token (logout)
 
**Endpoints:**
```
POST /auth/login      → Đăng nhập, trả về JWT
POST /auth/refresh    → Làm mới access token
POST /auth/logout     → Thu hồi token
GET  /auth/verify     → Kiểm tra token hợp lệ
```
 
---
 
### `oauth2-service`
 
Authorization server chuẩn OAuth 2.0, hỗ trợ tích hợp với các bên thứ 3 (Google, Facebook...).
 
**Grant types được hỗ trợ:**
- Authorization Code (với PKCE)
- Client Credentials
- Refresh Token
 
**Flow:**
```
Client → /oauth2/authorize → [User Login] → Authorization Code
      → /oauth2/token      → Access Token + Refresh Token
      → /oauth2/userinfo   → User profile
```
 
---
 
### `sso-service`
 
Single Sign-On — cho phép người dùng đăng nhập một lần, dùng được toàn bộ hệ thống.
 
**Tính năng:**
- Centralized session management
- Cross-domain cookie sharing
- SAML 2.0 / OpenID Connect support
- Đồng bộ logout (Single Logout)
 
---
 
### `session-cookie-auth-service`
 
Auth truyền thống dựa trên server-side session và HTTP cookie. Phù hợp cho web app.
 
**Cấu hình:**
```yaml
session:
  store: redis          # Lưu session trên Redis
  ttl: 3600             # Timeout: 1 giờ
  cookie:
    secure: true        # Chỉ HTTPS
    http_only: true     # Chặn XSS
    same_site: strict   # Chặn CSRF
```
 
---
 
### `ekyc-service`
 
Xác minh danh tính điện tử (eKYC) — dùng cho onboarding người dùng trong fintech/banking.
 
**Luồng eKYC:**
```
1. User upload CMND/CCCD (ảnh mặt trước & sau)
2. ekyc-service → OCR trích xuất thông tin
3. face-service → So khớp khuôn mặt với ảnh CMND
4. Kết quả: VERIFIED / PENDING / REJECTED
```
 
---
 
### `face-service` & `face-recognition-service`
 
**`face-service`**: API đơn giản để detect và so khớp khuôn mặt.
 
**`face-recognition-service`**: Engine nâng cao với:
- Phát hiện khuôn mặt (face detection)
- So sánh độ tương đồng (face comparison)
- Anti-spoofing (chống ảnh in, video replay)
- Liveness detection
 
---
 
### `kms-service`
 
Key Management Service — quản lý tập trung các khóa mã hóa.
 
**Tính năng:**
- Tạo, lưu trữ và xoay vòng (rotate) khóa mã hóa
- Mã hóa/giải mã data-at-rest
- Audit log mọi thao tác với khóa
- Tích hợp với các service khác qua gRPC
 
---
 
## Bảo mật middleware
 
Các middleware phổ biến được dùng trong hệ thống:
 
```go
// JWT Middleware
func JWTMiddleware(secret string) gin.HandlerFunc {
    return func(c *gin.Context) {
        token := c.GetHeader("Authorization")
        // Verify với authorize_service...
    }
}
 
// Rate Limiting
func RateLimitMiddleware(limit int) gin.HandlerFunc { ... }
 
// CORS
func CORSMiddleware() gin.HandlerFunc { ... }
```
 
---
 
## Best Practices trong repo
 
| Thực hành | Mô tả |
|---|---|
| **Secrets trong env** | Không hard-code secret vào code |
| **HTTPS only** | Tất cả communication qua TLS |
| **Short-lived tokens** | Access token TTL ngắn (15 phút) |
| **Refresh token rotation** | Mỗi lần dùng refresh token tạo token mới |
| **Audit logging** | Log mọi hành động xác thực |
| **eKYC trước khi giao dịch lớn** | Verify danh tính cho high-value transactions |
 