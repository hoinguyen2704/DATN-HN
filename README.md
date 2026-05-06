# Hozitech E-Commerce Platform

Nền tảng thương mại điện tử fullstack gồm storefront cho khách hàng, trang quản trị, backend Spring Boot và chatbot AI hỗ trợ tư vấn sản phẩm, voucher, flash sale và tra cứu đơn hàng.

## Tổng quan

- `Client`: giao diện người dùng và admin xây bằng React 19 + TypeScript + Vite.
- `server`: REST API chính xây bằng Spring Boot, JPA, JWT, WebSocket và PostgreSQL.
- `chatbot`: service AI độc lập xây bằng Express, PostgreSQL và OpenAI/Gemini.
- `images`: ảnh minh họa UI, use case và ERD dùng cho tài liệu dự án.

## Tính năng chính

### Phía khách hàng

- Đăng ký, đăng nhập, quên mật khẩu, đăng nhập Google.
- Xem danh mục, tìm kiếm, xem chi tiết sản phẩm, wishlist, so sánh sản phẩm.
- Giỏ hàng, checkout, theo dõi đơn hàng, lịch sử đơn và yêu cầu trả hàng.
- Quản lý hồ sơ, địa chỉ, voucher, thông báo và ticket hỗ trợ.
- Realtime notification và hỗ trợ qua WebSocket.

### Phía quản trị

- Dashboard doanh thu, đơn hàng, danh mục và chỉ số vận hành.
- Quản lý người dùng, sản phẩm, danh mục, thương hiệu, đơn hàng và đổi trả.
- Quản lý voucher, flash sale, CMS, thông báo và ticket hỗ trợ.
- Cấu hình chatbot, widget và model AI.

### Chatbot AI

- Tư vấn sản phẩm theo ngữ cảnh hội thoại.
- Tra cứu flash sale, voucher công khai và cấu hình widget chat.
- Có thể cá nhân hóa trả lời khi người dùng đã đăng nhập.
- Sử dụng read-model PostgreSQL để phản hồi nhanh và bám sát dữ liệu hệ thống.

## Công nghệ sử dụng

| Khối | Công nghệ |
| --- | --- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS 4, React Router v7, Zustand, React Query, i18next, Framer Motion, Recharts |
| Backend | Java 25, Spring Boot 4.0.3, Spring Data JPA, Spring Security, JWT, WebSocket, Thymeleaf |
| Chatbot | Node.js, Express, PostgreSQL, OpenAI API, Google Gemini API |
| Hạ tầng dữ liệu | PostgreSQL, AWS S3, email SMTP, PDF/Excel export |

## Kiến trúc hệ thống

```text
Client (http://localhost:3000)
  |- gọi public API    -> Server (http://localhost:8080/api/v1)
  |- gọi admin API     -> Server (http://localhost:8080/admin/api/v1)
  |- gọi chatbot API   -> Chatbot (http://localhost:6969/api/v1/chatbot)
  |- websocket support -> ws://localhost:8080/ws/support

Server
  |- PostgreSQL chính
  |- JWT auth / Google login
  |- Email / S3 / Payment webhook / Report export

Chatbot
  |- PostgreSQL read-model
  |- OpenAI hoặc Gemini
  |- Admin config API / Widget config API
```

## Cấu trúc thư mục

```text
.
├── Client/     # Frontend người dùng + admin
├── server/     # Spring Boot API chính
├── chatbot/    # AI chatbot service
├── images/     # Screenshot, use case, ERD
└── README.md
```

## Giao diện minh họa

### Người dùng

<p>
  <img src="images/HomePage.png" alt="Home page" width="48%" />
  <img src="images/Product_Details.png" alt="Product details" width="48%" />
</p>
<p>
  <img src="images/Order_detais_User.png" alt="User order details" width="48%" />
  <img src="images/Profile.png" alt="User profile" width="48%" />
</p>
<p>
  <img src="images/Notification.png" alt="Notification management" width="48%" />
  <img src="images/Change_Pass.png" alt="Change password" width="48%" />
</p>

### Quản trị

<p>
  <img src="images/DashBoard.png" alt="Admin dashboard" width="48%" />
  <img src="images/Orders_manage.png" alt="Orders management" width="48%" />
</p>
<p>
<img src="images/Product_List.png" alt="Product list" width="48%" />
  <img src="images/Category_manage.png" alt="Category management" width="48%" />
</p>
<p>
  <img src="images/Voucher_manage.png" alt="Voucher management" width="48%" />
  <img src="images/FlashSale_manage.png" alt="Flash sale management" width="48%" />
</p>
<p>
  <img src="images/Account_manage.png" alt="Account management" width="48%" />
  <img src="images/ChatBot.png" alt="Chatbot management" width="48%" />
</p>

### Phân tích hệ thống

<p>
  <img src="images/Usecase.png" alt="Use case diagram" width="48%" />
  <img src="images/ERD.png" alt="ERD" width="48%" />
</p>

## Yêu cầu môi trường

- Node.js `>= 18`
- npm `>= 9`
- Java `25`
- PostgreSQL

## Hướng dẫn cài đặt và chạy local

### 1. Cài dependency

```bash
cd Client
npm install
```

```bash
cd chatbot
npm install
```

Backend đã có Maven Wrapper nên không cần cài Maven global nếu dùng `./mvnw`.

### 2. Chuẩn bị cơ sở dữ liệu

Tạo database PostgreSQL, ví dụ:

```sql
CREATE DATABASE hozitech_db;
```

Sau đó import dữ liệu khởi tạo từ:

- `server/src/main/resources/hozitech_db.sql`
- `server/src/main/resources/seed-spec-templates.sql` nếu cần seed thêm template

Với chatbot, nếu thiếu read-model views thì chạy:

```bash
cd chatbot
npm run db:init-read-models
```

### 3. Tạo file cấu hình môi trường

#### `Client/.env.development`

```env
VITE_BACKEND_URL=http://localhost:8080/api/v1
VITE_ADMIN_URL=http://localhost:8080/admin/api/v1
VITE_CHATBOT_URL=http://localhost:6969/api/v1/chatbot
VITE_GOOGLE_CLIENT_ID=your_google_client_id
```

#### `server/.env.dev`

```env
DB_URL=jdbc:postgresql://localhost:5432/hozitech_db
DB_USERNAME=your_db_user
DB_PASSWORD=your_db_password
JWT_SECRET_KEY=replace_with_a_long_secret_key
SERVER_PORT=8080
URL_FRONTEND=http://localhost:3000
ALLOWED_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

#### `chatbot/.env`

```env
PORT=6969
CORS_ORIGINS=http://localhost:3000,http://127.0.0.1:3000
JWT_SECRET_KEY=replace_with_the_same_secret_as_server

DB_HOST=localhost
DB_PORT=5432
DB_NAME=hozitech_db
DB_USER=your_chatbot_db_user
DB_PASSWORD=your_chatbot_db_password

OPENAI_API_KEY=
OPENAI_MODEL=gpt-5.4-mini
GEMINI_API_KEY=
GEMINI_MODEL=gemini-3-flash-preview
```

### 4. Chạy từng service

Mở 3 terminal:

```bash
cd server
./mvnw spring-boot:run
```

```bash
cd Client
npm run dev
```

```bash
cd chatbot
npm run dev
```

### 5. Truy cập ứng dụng

- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:8080`
- Chatbot health check: `http://localhost:6969/health`

## Scripts quan trọng

### Client

- `npm run dev`: chạy Vite dev server.
- `npm run build`: build production.
- `npm run preview`: preview bản build.
- `npm run lint`: chạy TypeScript check.

### Server

- `./mvnw spring-boot:run`: chạy backend local.
- `./mvnw clean package`: build artifact.

### Chatbot

- `npm run dev`: chạy chatbot service.
- `npm run db:init-read-models`: tạo/cập nhật read-model views cho chatbot.

## API và luồng tích hợp chính

- Client public API dùng base URL: `VITE_BACKEND_URL`
- Client admin API dùng base URL: `VITE_ADMIN_URL`
- Client chatbot API dùng base URL: `VITE_CHATBOT_URL`
- Server public prefix: `/api/v1`
- Server admin prefix: `/admin/api/v1`
- Chatbot public endpoint: `POST /api/v1/chatbot`
- Chatbot admin config: `GET/PUT /api/v1/chatbot/admin/config`

## Lưu ý triển khai

- Spring Boot đang đọc env từ `.env`, `.env.dev`, `server/.env`, `server/.env.dev`.
- `chatbot` runtime đang đọc mặc định từ `chatbot/.env`; script `db:init-read-models` có thể đọc thêm `chatbot/.env.development` khi cần tìm DB bootstrap.
- `JWT_SECRET_KEY` của `server` và `chatbot` nên đồng bộ nếu chatbot cần xác thực người dùng từ token hiện tại.
- Nếu gặp lỗi CORS, kiểm tra `ALLOWED_ORIGINS` của server và `CORS_ORIGINS` của chatbot.
- Nếu chatbot báo thiếu schema/read-model, chạy lại `npm run db:init-read-models`.

## Tài liệu thành phần

- [Frontend README](Client/README.md)
- [Backend README](server/README.md)
- [Chatbot README](chatbot/README.md)

## Trạng thái repository

`.gitignore` ở root đã được cấu hình để bỏ qua:

- file môi trường như `.env`, `.env.dev`, `.env.development`
- thư mục build như `node_modules`, `dist`, `target`, `coverage`
- file sinh ra bởi IDE/editor và công cụ local
