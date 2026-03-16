# 💳 Payment Services
 
Tài liệu tổng hợp về các service xử lý thanh toán, ví điện tử và tài chính.
 
---
 
## Tổng quan hệ thống Payment
 
```
                        ┌─────────────────┐
                        │   Client/App    │
                        └────────┬────────┘
                                 │
                        ┌────────▼────────┐
                        │  gateway-api    │
                        └────────┬────────┘
                                 │
          ┌──────────────────────┼───────────────────────┐
          │                      │                       │
 ┌────────▼────────┐   ┌────────▼────────┐   ┌─────────▼────────┐
 │ payment_service │   │ wallet-service  │   │  billing-service │
 └────────┬────────┘   └────────┬────────┘   └──────────────────┘
          │                      │
 ┌────────▼────────┐   ┌────────▼────────┐
 │ integrated-     │   │ payment-wallet  │
 │ payment-service │   │ service         │
 └────────┬────────┘   └─────────────────┘
          │
 ┌────────▼──────────────────────────┐
 │  3rd Party Gateways               │
 │  (VNPay, Momo, Stripe, PayPal...) │
 └───────────────────────────────────┘
```
 
---
 
## `payment_service`
 
Service cốt lõi xử lý các giao dịch thanh toán.
 
**Chức năng:**
- Tạo lệnh thanh toán (payment order)
- Xác nhận & ghi nhận giao dịch
- Xử lý hoàn tiền (refund)
- Quản lý trạng thái giao dịch
 
**Trạng thái giao dịch:**
```
PENDING → PROCESSING → SUCCESS
                     ↘ FAILED
                     ↘ CANCELLED
       SUCCESS → REFUND_REQUESTED → REFUNDED
```
 
**Endpoints:**
```
POST /payment/create          → Tạo giao dịch mới
POST /payment/confirm/{id}    → Xác nhận thanh toán
POST /payment/refund/{id}     → Yêu cầu hoàn tiền
GET  /payment/status/{id}     → Kiểm tra trạng thái
GET  /payment/history         → Lịch sử giao dịch
```
 
---
 
## `wallet-service` & `payment-wallet-service`
 
Ví điện tử đa tiền tệ.
 
**Tính năng:**
- Nạp tiền vào ví (top-up)
- Rút tiền (withdrawal)
- Chuyển khoản giữa ví
- Xem số dư & lịch sử
- Hỗ trợ đa tiền tệ (VND, USD...)
 
**Luồng nạp tiền:**
```
User → [Chọn phương thức nạp] → integrated-payment-service
     → [Thanh toán 3rd party] → Callback webhook
     → wallet-service → [Cộng số dư] → notification_service
```
 
---
 
## `banking-service`
 
Tích hợp API ngân hàng — kết nối trực tiếp với core banking system.
 
**Tính năng:**
- Tra cứu thông tin tài khoản ngân hàng
- Chuyển khoản liên ngân hàng (Napas/SWIFT)
- Xác minh số tài khoản (account verification)
- Nhận webhook realtime từ ngân hàng
 
---
 
## `integrated-payment-service`
 
Adapter tổng hợp tích hợp nhiều cổng thanh toán.
 
**Các cổng được hỗ trợ (ví dụ):**
 
| Cổng | Phương thức |
|---|---|
| VNPay | QR, ATM, Internet Banking |
| MoMo | Ví điện tử |
| ZaloPay | Ví điện tử |
| Stripe | Card quốc tế |
| PayPal | Tài khoản PayPal |
 
**Design Pattern:** Strategy Pattern — mỗi cổng là một implementation của `PaymentGateway` interface:
 
```go
type PaymentGateway interface {
    CreatePayment(req PaymentRequest) (*PaymentResponse, error)
    VerifyPayment(txnID string) (*PaymentStatus, error)
    Refund(txnID string, amount int64) error
}
```
 
---
 
## `automatic-payment-service`
 
Xử lý thanh toán định kỳ (recurring/subscription).
 
**Tính năng:**
- Lên lịch thanh toán tự động (daily, weekly, monthly)
- Retry khi thanh toán thất bại
- Thông báo trước khi trừ tiền
- Cancel subscription
 
**Luồng:**
```
Scheduler (cron) → [Trigger payment job]
→ automatic-payment-service → payment_service
→ [Thành công] → notification_service (email receipt)
→ [Thất bại]   → Retry sau 24h → Retry lần 3 → Suspend account
```
 
---
 
## `billing-service`
 
Tạo và quản lý hóa đơn.
 
**Tính năng:**
- Tạo hóa đơn PDF tự động
- Gửi hóa đơn qua email
- Quản lý chu kỳ thanh toán
- Xuất báo cáo doanh thu
 
---
 
## `account-transaction-service` & `transaction_service`
 
Ghi nhận và quản lý lịch sử giao dịch.
 
- `transaction_service`: Xử lý và validate từng giao dịch
- `account-transaction-service`: Lưu trữ và truy vấn lịch sử theo tài khoản
 
**Tính năng:**
- Double-entry bookkeeping (kế toán hai bên)
- Immutable transaction log
- Reconciliation (đối soát)
- Export CSV/Excel
 
---
 
## `payer-service`
 
Quản lý thông tin người thanh toán.
 
- Lưu phương thức thanh toán (thẻ, tài khoản ngân hàng)
- Tokenization số thẻ (không lưu số thật — PCI DSS compliance)
- Quản lý địa chỉ thanh toán
 
---
 
## `subsidies-service`
 
Quản lý trợ cấp và ưu đãi thanh toán.
 
- Hỗ trợ phí ship, giảm giá theo đối tượng
- Tích hợp với `coupon-service` và `offer-range-service`
- Báo cáo hiệu quả chương trình trợ cấp
 
---
 
## Bảo mật trong Payment
 
| Yêu cầu | Giải pháp |
|---|---|
| Mã hóa số thẻ | Tokenization + `kms-service` |
| Chống replay attack | Idempotency key trên mỗi request |
| Xác thực webhook | HMAC signature verification |
| Audit trail | Immutable transaction log |
| Rate limiting | Max N giao dịch/phút/user |
| 3DS / OTP | Tích hợp OTP qua `notification_service` |
 