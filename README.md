# EVRPS

Hệ thống phân bổ đơn hàng và đề xuất tuyến đường cho xe tải điện.

Stack: Spring Boot 4.2 (Java 21) · React + Vite + TypeScript · PostgreSQL 16.

## Chạy môi trường phát triển

```bash
# 1. Cơ sở dữ liệu
docker compose up -d db

# 2. Backend (cổng 8080)
cd backend
./mvnw.cmd spring-boot:run

# 3. Frontend (cổng 5173, proxy /api -> 8080)
cd frontend
npm install
npm run dev
```

## Cấu trúc

- `backend/` — Spring Boot (package `com.evrps`), Flyway migration trong `src/main/resources/db/migration`
- `frontend/` — React + TypeScript + Vite
- `data/` — dữ liệu mẫu (CSV, seed)

## Ghi chú

- Java: dùng JDK 22 hiện tại, biên dịch target 21.
- Biến môi trường DB (mặc định): `localhost:5432/evrps`, user/pass `evrps`.
