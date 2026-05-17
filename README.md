<div align="center">

<h1>🔗 URL Shortener API</h1>

<p>API rút gọn link được xây dựng bằng Spring Boot 3 — tích hợp JWT Authentication, phân quyền theo role, theo dõi lượt click và custom alias.</p>

[![Java](https://img.shields.io/badge/Java-17-orange?style=flat-square&logo=openjdk)](https://openjdk.org/projects/jdk/17/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2-brightgreen?style=flat-square&logo=springboot)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring_Security-6-brightgreen?style=flat-square&logo=springsecurity)](https://spring.io/projects/spring-security)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-blue?style=flat-square&logo=mysql)](https://www.mysql.com/)
[![Docker](https://img.shields.io/badge/Docker-ready-2496ED?style=flat-square&logo=docker)](https://www.docker.com/)
[![Swagger](https://img.shields.io/badge/Swagger-OpenAPI_3-85EA2D?style=flat-square&logo=swagger)](http://localhost:8080/swagger-ui.html)

</div>

---

## 📌 Mục lục

- [Tổng quan](#-tổng-quan)
- [Tính năng](#-tính-năng)
- [Tech Stack](#-tech-stack)
- [Kiến trúc hệ thống](#-kiến-trúc-hệ-thống)
- [Bắt đầu nhanh](#-bắt-đầu-nhanh)
- [API Reference](#-api-reference)
- [Luồng JWT](#-luồng-jwt-authentication)
- [Database Schema](#-database-schema)
- [Biến môi trường](#-biến-môi-trường)
- [Chạy với Docker](#-chạy-với-docker)
- [Chạy Test](#-chạy-test)
- [Cấu trúc thư mục](#-cấu-trúc-thư-mục)

---

## 🧭 Tổng quan

**URL Shortener API** là một dịch vụ backend cho phép người dùng rút gọn đường dẫn dài, đặt ngày hết hạn, tạo alias tùy chỉnh và theo dõi thống kê lượt click — tất cả được bảo mật bằng JWT và phân quyền theo role.

Dự án được xây dựng với mục tiêu thể hiện các kỹ năng Spring Boot thực tế bao gồm: JWT Security, thiết kế database, xử lý bất đồng bộ với `@Async`, và thiết kế REST API chuẩn.

> 🌐 **Live Demo:** `https://url-shortener.up.railway.app`
> 📄 **Swagger UI:** `https://url-shortener.up.railway.app/swagger-ui.html`

---

## ✨ Tính năng

### 🔐 Xác thực & Bảo mật

- Đăng ký / đăng nhập với **JWT Access Token + Refresh Token**
- Phân quyền theo role: `USER` và `ADMIN`
- Đăng xuất thật sự — Refresh Token bị thu hồi và lưu vào DB
- Validate dữ liệu đầu vào với Spring Validation

### 🔗 Quản lý URL

- Rút gọn bất kỳ URL nào bằng mã Base62 tự sinh
- Đặt **custom alias** tùy chỉnh (ví dụ `/github-cua-toi` thay vì `/xK3p2`)
- Đặt **ngày hết hạn** — link tự động hết hiệu lực sau ngày được chọn
- Bật / tắt link mà không cần xóa
- CRUD đầy đủ: tạo, xem, sửa, xóa link của chính mình

### 📊 Thống kê lượt click

- Mỗi lần redirect được ghi log: IP, loại thiết bị, referer, quốc gia
- Ghi log **bất đồng bộ** (`@Async`) — người dùng được redirect ngay lập tức
- Xem thống kê theo link: tổng click, click theo ngày, breakdown theo thiết bị
- Admin xem được analytics của toàn bộ link trong hệ thống

### ⚙️ Quản trị Admin

- Xem và quản lý toàn bộ tài khoản người dùng
- Kích hoạt / vô hiệu hóa tài khoản bất kỳ
- Truy cập analytics của mọi link

---

## 🛠 Tech Stack

| Tầng             | Công nghệ                             |
| ---------------- | ------------------------------------- |
| Ngôn ngữ         | Java 17                               |
| Framework        | Spring Boot 3.2                       |
| Bảo mật          | Spring Security 6 + JWT (jjwt 0.12.3) |
| ORM              | Spring Data JPA + Hibernate           |
| Cơ sở dữ liệu    | MySQL 8.0                             |
| Validation       | Spring Boot Validation (Jakarta)      |
| Tài liệu API     | SpringDoc OpenAPI 3 (Swagger UI)      |
| Testing          | JUnit 5 + Mockito                     |
| Build tool       | Maven                                 |
| Containerization | Docker + Docker Compose               |
| Deployment       | Railway                               |

---

## 🏗 Kiến trúc hệ thống

```
Request từ Client
       │
       ▼
┌──────────────────────────────┐
│        JwtAuthFilter         │  ← Kiểm tra JWT ở mỗi request
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│      REST Controllers        │  ← Định tuyến đến handler phù hợp
│  Auth · URL · Analytics      │
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│       Service Layer          │  ← Xử lý nghiệp vụ, @Transactional
│  UrlService · ClickService   │
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│      Repository Layer        │  ← Spring Data JPA
└─────────────┬────────────────┘
              │
              ▼
┌──────────────────────────────┐
│           MySQL              │
└──────────────────────────────┘
```

**Luồng redirect (tối ưu tốc độ):**

```
GET /{shortCode}
      │
      ├─ Tìm URL theo shortCode hoặc customAlias
      ├─ Kiểm tra is_active và expires_at
      ├─ Trả về 302 redirect → originalUrl     ← tức thì
      └─ @Async: lưu ClickLog ở background     ← không chặn response
```

---

## 🚀 Bắt đầu nhanh

### Yêu cầu hệ thống

- Java 17+
- Maven 3.8+
- MySQL 8.0+
- Docker & Docker Compose (tuỳ chọn)

### 1. Clone dự án

```bash
git clone https://github.com/yourusername/url-shortener.git
cd url-shortener
```

### 2. Tạo database

```sql
CREATE DATABASE url_shortener CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

Chạy file SQL mẫu:

```bash
mysql -u root -p url_shortener < database/schema.sql
```

### 3. Cấu hình biến môi trường

```bash
cp src/main/resources/application.yml.example src/main/resources/application.yml
```

Chỉnh sửa `application.yml` với thông tin database và JWT secret của bạn.

### 4. Chạy ứng dụng

```bash
./mvnw spring-boot:run
```

- API: `http://localhost:8080`
- Swagger UI: `http://localhost:8080/swagger-ui.html`

---

## 📡 API Reference

### Xác thực (Auth)

| Method | Endpoint             | Auth | Mô tả                    |
| ------ | -------------------- | :--: | ------------------------ |
| `POST` | `/api/auth/register` |  ❌  | Đăng ký tài khoản mới    |
| `POST` | `/api/auth/login`    |  ❌  | Đăng nhập, nhận token    |
| `POST` | `/api/auth/refresh`  |  ❌  | Lấy Access Token mới     |
| `POST` | `/api/auth/logout`   |  ✅  | Đăng xuất, thu hồi token |

### Quản lý URL

| Method   | Endpoint         | Auth | Mô tả                          |
| -------- | ---------------- | :--: | ------------------------------ |
| `POST`   | `/api/urls`      |  ✅  | Tạo link rút gọn               |
| `GET`    | `/api/urls`      |  ✅  | Danh sách link (có phân trang) |
| `GET`    | `/api/urls/{id}` |  ✅  | Chi tiết một link              |
| `PUT`    | `/api/urls/{id}` |  ✅  | Cập nhật link                  |
| `DELETE` | `/api/urls/{id}` |  ✅  | Xóa link                       |
| `GET`    | `/{shortCode}`   |  ❌  | Redirect đến URL gốc           |

### Thống kê (Analytics)

| Method | Endpoint                       | Auth | Mô tả                   |
| ------ | ------------------------------ | :--: | ----------------------- |
| `GET`  | `/api/urls/{id}/stats`         |  ✅  | Thống kê tổng quan      |
| `GET`  | `/api/urls/{id}/stats/daily`   |  ✅  | Click theo từng ngày    |
| `GET`  | `/api/urls/{id}/stats/devices` |  ✅  | Breakdown theo thiết bị |

### Quản trị (Admin)

| Method | Endpoint                       | Auth | Mô tả                             |
| ------ | ------------------------------ | :--: | --------------------------------- |
| `GET`  | `/api/admin/users`             |  🔑  | Danh sách tất cả người dùng       |
| `PUT`  | `/api/admin/users/{id}/status` |  🔑  | Kích hoạt / vô hiệu hóa tài khoản |
| `GET`  | `/api/admin/urls`              |  🔑  | Danh sách tất cả link             |

### Ví dụ — Tạo link rút gọn

**Request:**

```http
POST /api/urls
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "originalUrl": "https://github.com/spring-projects/spring-boot",
  "customAlias": "springboot",
  "title": "Spring Boot Repository",
  "expiresAt": "2026-12-31T23:59:59"
}
```

**Response:**

```json
{
  "status": 201,
  "message": "Tạo link thành công",
  "data": {
    "id": 1,
    "shortUrl": "https://yourdomain.com/springboot",
    "originalUrl": "https://github.com/spring-projects/spring-boot",
    "shortCode": "xK3p2A",
    "customAlias": "springboot",
    "title": "Spring Boot Repository",
    "isActive": true,
    "expiresAt": "2026-12-31T23:59:59",
    "createdAt": "2025-01-15T10:30:00"
  }
}
```

---

## 🔐 Luồng JWT Authentication

```
1. Đăng nhập
   POST /api/auth/login
   → Nhận về: { accessToken (15 phút), refreshToken (7 ngày) }

2. Gọi API cần xác thực
   Header: Authorization: Bearer <accessToken>

3. Access Token hết hạn → lấy token mới
   POST /api/auth/refresh
   Body: { "refreshToken": "..." }
   → Nhận về: { accessToken mới }

4. Đăng xuất
   POST /api/auth/logout
   Body: { "refreshToken": "..." }
   → refreshToken bị đánh dấu is_revoked = true trong DB
```

> **Tại sao lưu Refresh Token vào DB?**
> Để đăng xuất có hiệu lực thật sự — dù token chưa hết hạn, khi đã bị thu hồi thì hệ thống từ chối ngay lập tức.

---

## 🗄 Database Schema

```
users                    refresh_tokens
──────────────────       ─────────────────────
id            PK         id            PK
email         UNIQUE      user_id       FK → users
password                 token         UNIQUE
full_name                expires_at
role                     is_revoked
is_active
created_at

urls                     click_logs
──────────────────       ─────────────────────
id            PK         id            PK
user_id       FK         url_id        FK → urls
original_url             ip_address
short_code    UNIQUE      user_agent
custom_alias  UNIQUE      referer
title                    country
is_active                device_type
expires_at               clicked_at
created_at
```

> Xem đầy đủ tại: [`database/schema.sql`](database/schema.sql)

---

## ⚙️ Biến môi trường

```yaml
# application.yml

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/url_shortener
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}

  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false

app:
  jwt:
    secret: ${JWT_SECRET} # Tối thiểu 256-bit
    access-token-expiry: 900000 # 15 phút (ms)
    refresh-token-expiry: 604800000 # 7 ngày (ms)
  base-url: ${BASE_URL:http://localhost:8080}
```

| Biến          | Mô tả                                   | Bắt buộc |
| ------------- | --------------------------------------- | :------: |
| `DB_USERNAME` | Tên đăng nhập MySQL                     |    ✅    |
| `DB_PASSWORD` | Mật khẩu MySQL                          |    ✅    |
| `JWT_SECRET`  | Chuỗi bí mật ký JWT (tối thiểu 256-bit) |    ✅    |
| `BASE_URL`    | Domain của ứng dụng                     |    ✅    |

---

## 🐳 Chạy với Docker

```bash
# Khởi động app + MySQL
docker-compose up -d

# Dừng
docker-compose down

# Xem log
docker-compose logs -f app
```

`docker-compose.yml`:

```yaml
version: "3.8"
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_DATABASE: url_shortener
      MYSQL_ROOT_PASSWORD: ${DB_PASSWORD}
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      DB_USERNAME: root
      DB_PASSWORD: ${DB_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
      BASE_URL: http://localhost:8080
    depends_on:
      - db

volumes:
  mysql_data:
```

---

## 🧪 Chạy Test

```bash
# Chạy toàn bộ test
./mvnw test

# Chạy một class test cụ thể
./mvnw test -Dtest=UrlServiceTest

# Sinh báo cáo coverage (JaCoCo)
./mvnw verify
# Xem tại: target/site/jacoco/index.html
```

Mục tiêu coverage:

| Tầng       | Coverage             |
| ---------- | -------------------- |
| Service    | > 80%                |
| Repository | Các query quan trọng |
| Controller | Integration tests    |

---

## 📁 Cấu trúc thư mục

```
src/
├── main/java/com/yourname/urlshortener/
│   ├── config/          # SecurityConfig, JwtAuthFilter, SwaggerConfig, AsyncConfig
│   ├── controller/      # AuthController, UrlController, AnalyticsController, AdminController
│   ├── service/         # AuthService, JwtService, UrlService, ClickService, AnalyticsService
│   ├── repository/      # UserRepository, UrlRepository, ClickLogRepository, RefreshTokenRepository
│   ├── entity/          # User, Url, ClickLog, RefreshToken
│   ├── dto/
│   │   ├── request/     # LoginRequest, RegisterRequest, UrlRequest
│   │   └── response/    # ApiResponse, AuthResponse, UrlResponse, AnalyticsResponse
│   ├── enums/           # Role, DeviceType
│   └── exception/       # GlobalExceptionHandler, ResourceNotFoundException, UrlExpiredException
│
├── main/resources/
│   └── application.yml
│
└── test/java/
    └── service/         # UrlServiceTest, AuthServiceTest
```

---

## 🙋 Tác giả

**Tên của bạn**

- GitHub: [@yourusername](https://github.com/yourusername)
- LinkedIn: [linkedin.com/in/yourusername](https://linkedin.com/in/yourusername)
- Email: your.email@gmail.com

---

## 📄 Giấy phép

Dự án được phân phối dưới giấy phép [MIT](LICENSE).

---

<div align="center">
  <p>Được xây dựng với ☕ Java và 💚 Spring Boot</p>
</div>
#   s h o r t u r l  
 