# 🚀 Hướng Dẫn Vận Hành - Full Stack FastAPI Deployment

## 📋 Mục lục

- [Tổng quan kiến trúc](#tổng-quan-kiến-trúc)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Yêu cầu hệ thống](#yêu-cầu-hệ-thống)
- [Cách start service](#-cách-start-service)
- [Cách stop service](#-cách-stop-service)
- [Cách xem log](#-cách-xem-log)
- [Cách kiểm tra healthcheck](#-cách-kiểm-tra-healthcheck)
- [Kiểm tra bằng curl](#-kiểm-tra-bằng-curl)
- [Quản lý dữ liệu](#-quản-lý-dữ-liệu)
- [Lỗi thường gặp và cách debug](#-lỗi-thường-gặp-và-cách-debug)
- [Lưu ý bảo mật](#-lưu-ý-bảo-mật)

---

## Tổng quan kiến trúc

```
                    ┌─────────────────────────────────────────┐
                    │              NGINX (port 80)            │
                    │          Reverse Proxy / Entry Point    │
                    └──────────┬──────────────┬───────────────┘
                               │              │
                    ┌──────────▼────┐   ┌─────▼──────────┐
                    │   Backend     │   │   Frontend     │
                    │   FastAPI     │   │   React/Vite   │
                    │   :8000       │   │   (Nginx :80)  │
                    └──────────┬────┘   └────────────────┘
                               │
                    ┌──────────▼────┐
                    │  PostgreSQL   │
                    │  Database     │
                    │  :5432        │
                    └───────────────┘
```

**Luồng request:**
1. Client gửi request tới `http://localhost` (port 80)
2. Nginx nhận request và route:
   - `/api/*` → Backend FastAPI (port 8000)
   - `/docs`, `/redoc` → Backend FastAPI (Swagger UI)
   - `/*` → Frontend React (port 80 internal)
3. Backend kết nối PostgreSQL qua internal network

---

## Cấu trúc thư mục

```
deploy/
├── docker-compose.yml      # File compose chính, định nghĩa tất cả services
├── .env.example            # Template biến môi trường (AN TOÀN để commit)
├── .env                    # Biến môi trường thực tế (KHÔNG commit)
├── nginx/
│   └── default.conf        # Cấu hình Nginx reverse proxy
└── README.md               # File này
```

---

## Yêu cầu hệ thống

| Phần mềm | Phiên bản tối thiểu | Kiểm tra |
|-----------|---------------------|----------|
| Docker Engine | 20.10+ | `docker --version` |
| Docker Compose | 2.0+ (plugin) | `docker compose version` |
| curl | bất kỳ | `curl --version` |

> **Lưu ý:** Đảm bảo port 80 trên máy chưa bị chiếm bởi service khác.

---

## ▶️ Cách start service

### Bước 1: Tạo file `.env`

```bash
cd deploy
cp .env.example .env
```

Mở file `.env` và thay đổi các giá trị cần thiết (đặc biệt là passwords):
```bash
nano .env
# Hoặc: vim .env
```

### Bước 2: Build và khởi động tất cả services

```bash
# Build images và start ở chế độ background
docker compose up -d --build
```

### Bước 3: Theo dõi quá trình khởi động

```bash
# Xem log realtime trong lúc khởi động
docker compose logs -f

# Hoặc chỉ xem trạng thái
docker compose ps
```

### Bước 4: Kiểm tra tất cả service đã healthy

```bash
docker compose ps
```

Kết quả mong đợi — tất cả service phải ở trạng thái `Up (healthy)`:

```
NAME                SERVICE     STATUS                 PORTS
deploy-db-1         db          Up (healthy)
deploy-backend-1    backend     Up (healthy)
deploy-frontend-1   frontend    Up (healthy)
deploy-nginx-1      nginx       Up (healthy)           0.0.0.0:80->80/tcp
deploy-prestart-1   prestart    Exited (0)
```

> **Lưu ý:** `prestart` sẽ có trạng thái `Exited (0)` — đây là bình thường vì nó chỉ chạy migration một lần rồi thoát.

---

## ⏹️ Cách stop service

### Dừng tất cả services (giữ data)

```bash
docker compose down
```

### Dừng và XÓA toàn bộ data (volumes)

```bash
# ⚠️ CẢNH BÁO: Lệnh này sẽ xóa toàn bộ database!
docker compose down -v
```

### Restart lại service cụ thể

```bash
# Restart backend
docker compose restart backend

# Restart nginx (nếu thay đổi config)
docker compose restart nginx
```

### Dừng một service cụ thể

```bash
docker compose stop backend
```

---

## 📜 Cách xem log

### Xem log tất cả services

```bash
docker compose logs
```

### Xem log realtime (follow)

```bash
# Tất cả services
docker compose logs -f

# Chỉ backend
docker compose logs -f backend

# Chỉ database
docker compose logs -f db

# Chỉ nginx
docker compose logs -f nginx
```

### Xem N dòng log cuối cùng

```bash
# 50 dòng cuối của backend
docker compose logs --tail=50 backend

# 100 dòng cuối của tất cả
docker compose logs --tail=100
```

### Xem log với timestamp

```bash
docker compose logs -t backend
```

### Xem log của container đã dừng (prestart)

```bash
docker compose logs prestart
```

### Xem log trực tiếp từ file (trên host)

```bash
# Tìm vị trí log file
docker inspect deploy-backend-1 | grep LogPath

# Đọc log file
sudo cat $(docker inspect --format='{{.LogPath}}' deploy-backend-1)
```

---

## 🏥 Cách kiểm tra healthcheck

### Kiểm tra trạng thái tổng quan

```bash
docker compose ps
```

### Kiểm tra healthcheck từng service

```bash
# Backend healthcheck
curl -f http://localhost/api/v1/utils/health-check/
# Kết quả mong đợi: true

# Nginx healthcheck
curl -f http://localhost/nginx-health
# Kết quả mong đợi: healthy

# Frontend healthcheck (qua nginx)
curl -f http://localhost/
# Kết quả mong đợi: HTML page (status 200)
```

### Xem chi tiết healthcheck của container

```bash
# Xem health status chi tiết
docker inspect --format='{{json .State.Health}}' deploy-backend-1 | python3 -m json.tool
docker inspect --format='{{json .State.Health}}' deploy-db-1 | python3 -m json.tool
docker inspect --format='{{json .State.Health}}' deploy-nginx-1 | python3 -m json.tool
```

### Kiểm tra database connectivity

```bash
docker compose exec db pg_isready -U postgres -d app
# Kết quả mong đợi: /var/run/postgresql:5432 - accepting connections
```

---

## 🔍 Kiểm tra bằng curl

### Health check cơ bản

```bash
# Backend API health
curl -s http://localhost/api/v1/utils/health-check/
# → true

# Nginx health
curl -s http://localhost/nginx-health
# → healthy
```

### Truy cập API Documentation

```bash
# Swagger UI (trả về HTML)
curl -s -o /dev/null -w "%{http_code}" http://localhost/docs
# → 200

# ReDoc (trả về HTML)
curl -s -o /dev/null -w "%{http_code}" http://localhost/redoc
# → 200

# OpenAPI schema (trả về JSON)
curl -s http://localhost/api/v1/openapi.json | head -c 200
```

### Đăng nhập và lấy access token

```bash
# Đăng nhập với superuser (xem .env để biết credentials)
curl -s -X POST http://localhost/api/v1/login/access-token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin@example.com&password=changethis-to-a-real-password"

# Kết quả mong đợi: {"access_token":"eyJ...","token_type":"bearer"}
```

### Sử dụng API với token

```bash
# Lưu token vào biến
TOKEN=$(curl -s -X POST http://localhost/api/v1/login/access-token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=admin@example.com&password=changethis-to-a-real-password" \
  | python3 -c "import sys,json; print(json.load(sys.stdin)['access_token'])")

# Xem thông tin user hiện tại
curl -s http://localhost/api/v1/users/me \
  -H "Authorization: Bearer $TOKEN" | python3 -m json.tool

# Xem danh sách users
curl -s http://localhost/api/v1/users/ \
  -H "Authorization: Bearer $TOKEN" | python3 -m json.tool
```

### Kiểm tra Frontend

```bash
# Truy cập trang chủ
curl -s -o /dev/null -w "%{http_code}" http://localhost/
# → 200
```

---

## 💾 Quản lý dữ liệu

### Backup database

```bash
# Export database sang file SQL
docker compose exec db pg_dump -U postgres app > backup_$(date +%Y%m%d_%H%M%S).sql
```

### Restore database

```bash
# Import từ file backup
cat backup_20260529_120000.sql | docker compose exec -T db psql -U postgres app
```

### Truy cập database trực tiếp

```bash
docker compose exec db psql -U postgres -d app
```

---

## 🐛 Lỗi thường gặp và cách debug

### 1. Port 80 đã bị chiếm

**Triệu chứng:**
```
Error: Bind for 0.0.0.0:80 failed: port is already allocated
```

**Cách fix:**
```bash
# Tìm process đang dùng port 80
sudo lsof -i :80
# Hoặc
sudo netstat -tlnp | grep :80

# Dừng process đó, hoặc đổi port trong docker-compose.yml:
# ports:
#   - "8080:80"    # Đổi sang port 8080
```

---

### 2. Database không khởi động được

**Triệu chứng:**
```
deploy-db-1  | FATAL: password authentication failed for user "postgres"
```

**Cách fix:**
```bash
# Xóa volume database cũ và tạo lại
docker compose down -v
docker compose up -d --build
```

> ⚠️ Lệnh này sẽ xóa toàn bộ data trong database!

---

### 3. Prestart thất bại (migration lỗi)

**Triệu chứng:**
```
deploy-prestart-1 exited with code 1
```

**Cách debug:**
```bash
# Xem log chi tiết của prestart
docker compose logs prestart

# Chạy lại prestart
docker compose up prestart
```

---

### 4. Backend không connect được database

**Triệu chứng:**
```
sqlalchemy.exc.OperationalError: could not connect to server
```

**Cách debug:**
```bash
# Kiểm tra DB đã healthy chưa
docker compose ps db

# Kiểm tra network
docker compose exec backend ping db

# Kiểm tra biến môi trường
docker compose exec backend env | grep POSTGRES
```

---

### 5. Nginx trả về 502 Bad Gateway

**Triệu chứng:**
```
curl: (52) Empty reply from server
# Hoặc: 502 Bad Gateway
```

**Cách debug:**
```bash
# Kiểm tra backend có đang chạy không
docker compose ps backend

# Kiểm tra Nginx log
docker compose logs nginx

# Kiểm tra backend log
docker compose logs backend

# Test backend trực tiếp (bypass nginx)
docker compose exec nginx curl http://backend:8000/api/v1/utils/health-check/
```

---

### 6. Build image thất bại

**Triệu chứng:**
```
ERROR: failed to solve: failed to compute cache key
```

**Cách fix:**
```bash
# Xóa cache và build lại
docker compose build --no-cache

# Hoặc xóa tất cả images và build lại
docker compose down --rmi all
docker compose up -d --build
```

---

### 7. Container restart liên tục

**Cách debug:**
```bash
# Xem log gần nhất
docker compose logs --tail=50 <service_name>

# Xem exit code
docker compose ps -a

# Xem chi tiết container
docker inspect deploy-<service_name>-1
```

---

### 8. Hết dung lượng disk

**Triệu chứng:**
```
no space left on device
```

**Cách fix:**
```bash
# Xem dung lượng Docker đang dùng
docker system df

# Dọn dẹp resources không dùng
docker system prune -a

# Dọn dẹp volumes không dùng
docker volume prune
```

---

## 🔒 Lưu ý bảo mật

1. **KHÔNG commit file `.env`** vào git repository. File `.env.example` là template an toàn.
2. **THAY ĐỔI tất cả password mặc định** trước khi deploy lên môi trường production:
   - `SECRET_KEY`
   - `POSTGRES_PASSWORD`
   - `FIRST_SUPERUSER_PASSWORD`
3. **Sử dụng HTTPS** cho môi trường production (cấu hình thêm SSL certificate cho Nginx).
4. **Giới hạn network** — Chỉ port 80 được expose ra ngoài, tất cả service khác đều dùng internal network.
5. **Log rotation** — Đã cấu hình `max-size: 10m` và `max-file: 3` để tránh đầy disk.

---

## 📚 Tham khảo

- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Nginx Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [PostgreSQL Docker Image](https://hub.docker.com/_/postgres)
