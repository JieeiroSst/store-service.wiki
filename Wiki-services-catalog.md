# 📦 Services Catalog
 
Danh sách đầy đủ tất cả các microservice trong monorepo `store-service`, được phân nhóm theo domain nghiệp vụ.
 
---
 
## 🔐 Auth & Identity
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `authorize_service` | Xác thực & phân quyền cơ bản (JWT) | Go |
| `oauth2-service` | OAuth2 authorization server | Go |
| `sso-service` | Single Sign-On tập trung | Go |
| `session-cookie-auth-service` | Auth dựa trên session & cookie | Go |
| `identified_service` | Định danh người dùng | Go |
| `ekyc-service` | eKYC — xác minh danh tính điện tử | Go |
| `face-service` | Nhận dạng khuôn mặt cho xác thực | Go |
| `face-recognition-service` | Engine nhận dạng khuôn mặt nâng cao | Go/Python |
| `kms-service` | Key Management Service — quản lý khóa mã hóa | Go |
 
---
 
## 💳 Payment & Finance
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `payment_service` | Xử lý thanh toán cơ bản | Go |
| `payment-wallet-service` | Ví điện tử & quản lý số dư | Go |
| `automatic-payment-service` | Thanh toán tự động / recurring | Go |
| `integrated-payment-service` | Tích hợp cổng thanh toán bên thứ 3 | Go |
| `payer-service` | Quản lý thông tin người thanh toán | Go |
| `billing-service` | Tạo và quản lý hóa đơn | Go |
| `banking-service` | Tích hợp API ngân hàng | Go |
| `wallet-service` | Ví đa tiền tệ | Go |
| `account-transaction-service` | Lịch sử giao dịch tài khoản | Go |
| `transaction_service` | Xử lý & ghi nhận giao dịch | Go |
| `subsidies-service` | Quản lý trợ cấp & ưu đãi | Go |
 
---
 
## 🛒 E-Commerce & Retail
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `shop-service` | Quản lý cửa hàng | Go |
| `basket-service` | Giỏ hàng người dùng | Go |
| `order-processing-service` | Xử lý đơn hàng | Go |
| `catalogues-service` | Danh mục sản phẩm | Go |
| `coupon-service` | Mã giảm giá & voucher | Go |
| `voucher-service` | Hệ thống voucher nâng cao | Go |
| `offer-range-service` | Quản lý chương trình khuyến mãi | Go |
| `shipping-service` | Vận chuyển & giao hàng | Go |
| `shopify-service` | Tích hợp Shopify API | Go |
| `wishlists-service` | Danh sách yêu thích | Go |
| `point-service` | Hệ thống điểm tích lũy | Go |
| `reward-service` | Phần thưởng & loyalty program | Go |
| `bonuslink-serivce` | Liên kết bonus giữa các đối tác | Go |
| `recompense-service` | Hoàn tiền & bồi thường | Go |
| `vending-machine-service` | Quản lý máy bán hàng tự động | Go |
 
---
 
## 📦 Booking & Rental
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `booking-mini-service` | Đặt lịch hẹn cơ bản | Go |
| `car-rental-servcie` | Thuê xe tự lái | Go |
| `rent_house_service` | Cho thuê nhà / phòng | Go |
| `room-service` | Quản lý phòng (khách sạn, văn phòng) | Go |
| `parking-lot-service` | Quản lý bãi đỗ xe | Go |
 
---
 
## 💬 Communication & Messaging
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `chat_service` | Chat real-time WebSocket | Go |
| `message-service` | Hệ thống tin nhắn chung | Go |
| `notification_service` | Push notification (email, SMS, app) | Go |
| `real-time-service` | Pub/Sub real-time events | Go |
| `bot-service` | Tích hợp bot tự động | Go |
| `chatbot-system` | Hệ thống chatbot AI | Go |
| `ejabberd` | XMPP server với Erlang/ejabberd | Erlang |
| `webrtc-service` | Video call / P2P WebRTC | Go/JS |
| `livestream_service` | Livestream video | Go |
| `threads-service` | Luồng thảo luận (tương tự Threads) | Go |
 
---
 
## 🧠 AI & Machine Learning
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `ollama-service` | Tích hợp LLM local qua Ollama | Go |
| `call_center_ai` | AI hỗ trợ tổng đài | Go/Python |
| `movie-recommendation-service` | Gợi ý phim theo sở thích | Go |
| `draw-image-service` | Tạo ảnh bằng AI | Go |
| `face-recognition-service` | Nhận dạng khuôn mặt | Go |
 
---
 
## 🏥 Healthcare & Specialized Domains
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `medical-service` | Quản lý hồ sơ y tế | Go |
| `hospital-patientm-anagement-service` | Quản lý bệnh nhân bệnh viện | Go |
| `food-service` | Quản lý thực đơn & đặt đồ ăn | Go |
| `restaurant` | Hệ thống nhà hàng đầy đủ | Go |
| `doordash-service` | Giao đồ ăn (clone DoorDash) | Go |
| `book-srvice` | Thư viện sách | Go |
| `bookStore_service` | Cửa hàng bán sách | Go |
| `keikiapp` | Ứng dụng Keiki | Go |
| `keikibook` | Keiki sách | Go |
 
---
 
## 🌐 Infrastructure & Platform
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `gateway-api` | API Gateway public | Go |
| `gateway-internal-api` | API Gateway nội bộ (service-to-service) | Go |
| `cdn-service` | Content Delivery Network service | Go |
| `upload_service` | Upload file / media | Go |
| `media-service` | Xử lý và phân phối media | Go |
| `video-service` | Streaming video | Go |
| `search-service` | Full-text search (Elasticsearch) | Go |
| `filter_service` | Lọc & phân trang dữ liệu | Go |
| `sync-mysql-elasticsearch-service` | Đồng bộ MySQL → Elasticsearch | Go |
| `sync-postgresql-with-elasticsearch` | Đồng bộ PostgreSQL → Elasticsearch | Go |
| `airflow-service` | Quản lý pipeline dữ liệu với Airflow | Python |
| `goflow-service` | Workflow engine bằng Go | Go |
| `woker_service` | Background worker & job queue | Go |
| `manage_service` | Admin management service | Go |
| `tool-service` | Các tiện ích & helper tools | Go |
 
---
 
## 🔗 Blockchain & Web3
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `solana-service` | Tích hợp Solana blockchain | Go/Rust |
| `starton-service` | Tích hợp Starton Web3 API | Go |
| `sard-service` | SARD token / asset service | Go |
 
---
 
## 📊 Business & CRM
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `customer-relationship-service` | CRM — quản lý quan hệ khách hàng | Go |
| `partner-service` | Quản lý đối tác kinh doanh | Go |
| `admanagement-service` | Quản lý quảng cáo | Go |
| `post_service` | Đăng bài / content management | Go |
| `user_service` | Quản lý người dùng & profile | Go |
| `address-country-service` | Địa chỉ & quốc gia | Go |
| `networking-service` | Mạng kết nối người dùng (social) | Go |
| `share-service` | Chia sẻ nội dung | Go |
| `ticket-service` | Hệ thống ticket / vé | Go |
 
---
 
## 🔧 Tiện ích
 
| Service | Mô tả | Công nghệ |
|---|---|---|
| `calculate-service` | Tính toán giá / phí | Go |
| `arrange-service` | Sắp xếp & lên lịch | Go |
| `toggle-service` | Feature flag / A-B testing | Go |
| `qr-service` | Tạo & đọc mã QR | Go |
| `shortlink-service` | Rút gọn URL | Go |
| `node-service` | Node.js utility service | Node.js |
| `chart` | Biểu đồ & báo cáo | Go |
| `chart-k8s` | Helm charts Kubernetes | YAML |
 
---
 
> Tổng cộng: **90+ services** trải rộng trên nhiều domain nghiệp vụ.