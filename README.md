# Omnibid – Deployment Repo (Docker Compose + Ubuntu Server)

Repo cá nhân tổng hợp **Frontend** và **Backend** bằng Git Submodule để triển khai thử Omnibid lên **Ubuntu Server** (tối ưu cho laptop Lenovo IdeaPad S340 – RAM 4 GB, CPU i5-1035G4).

## Cấu trúc thư mục

```text
omnibid/
├── frontend/                              # Submodule -> tuananhit68/omnibid-frontend (main)
├── backend/                               # Submodule -> Kiii0512/omnibid-backend (main)
├── docker/
│   ├── frontend.Dockerfile                # Multi-stage Dockerfile cho Next.js 16 (Node 22 Alpine)
│   └── frontend.Dockerfile.dockerignore   # Giảm kích thước build context cho Frontend
├── docker-compose.yml                     # MySQL 8.0 + Spring Boot 4 + Next.js 16 (tối ưu RAM 4 GB)
├── .env.example                           # Mẫu biến môi trường dùng chung
├── .gitignore
└── README.md
```

> Không chỉnh sửa trực tiếp file trong `frontend/` hoặc `backend/` để tránh xung đột khi đồng bộ từ hai repo gốc. Backend tái sử dụng `backend/Dockerfile` có sẵn; cấu hình Docker riêng cho Frontend nằm ở `docker/`.

---

## 1. Đồng bộ code mới từ 2 repo gốc (thực hiện trên Windows)

Mỗi khi `omnibid-frontend` hoặc `omnibid-backend` có commit mới trên nhánh `main`:

```powershell
git submodule update --remote --merge
git add frontend backend
git commit -m "chore: sync frontend and backend submodules"
git push origin main
```

---

## 2. Chuẩn bị Ubuntu Server (chỉ làm 1 lần)

SSH vào Ubuntu Server từ Windows:

```powershell
ssh <user>@<IP_UBUNTU_SERVER>
```

### 2.1. Tạo Swap 4 GB (rất quan trọng với RAM 4 GB)

```bash
sudo swapon --show
# Nếu chưa có swap (hoặc ít hơn 4 GB):
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
free -h
```

### 2.2. Cài Git, Docker Engine và Docker Compose plugin

```bash
sudo apt update
sudo apt install -y git ca-certificates curl

# Cài Docker Engine + Compose plugin từ repo chính thức của Docker
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER

# Đăng xuất rồi SSH lại để nhận quyền nhóm docker
exit
```

Sau khi SSH lại, kiểm tra:

```bash
docker --version
docker compose version
```

---

## 3. Triển khai lần đầu trên Ubuntu Server (mạng LAN)

### 3.1. Clone repo kèm submodule

```bash
git clone --recurse-submodules https://github.com/duongncg/omnibid.git
cd omnibid
```

### 3.2. Xem IP LAN của Ubuntu Server và tạo file `.env`

```bash
hostname -I
cp .env.example .env
openssl rand -base64 48   # copy chuỗi này dán vào JWT_SECRET
nano .env
```

Các biến **bắt buộc phải sửa** trong `.env`:

- `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD`
- `JWT_SECRET` (tối thiểu 32 ký tự)
- `ADMIN_INITIAL_PASSWORD` (bắt buộc đổi khỏi `CHANGE_ME_TO_A_STRONG_PASSWORD`, nếu không backend sẽ tự dừng khi khởi động)
- `CORS_ALLOWED_ORIGINS` (ví dụ: `http://192.168.1.50:3000,http://localhost:3000`)
- `NEXT_PUBLIC_API_URL` (ví dụ: `http://192.168.1.50:8080/api/v1`)
- `NEXT_PUBLIC_WS_URL` (ví dụ: `ws://192.168.1.50:8080/ws`)

> Tùy chọn: nếu muốn nạp dữ liệu đấu giá mẫu khi khởi động lần đầu, đặt `SPRING_PROFILES_ACTIVE=demo`.

### 3.3. Build tuần tự từng service (tránh thiếu RAM khi build song song)

```bash
docker compose build backend
docker compose build frontend
docker compose up -d
```

### 3.4. Kiểm tra trạng thái & tài nguyên

```bash
docker compose ps
docker compose logs -f --tail=100 backend
docker compose logs -f --tail=100 frontend
docker stats
free -h
```

Truy cập từ trình duyệt trên Windows (cùng mạng LAN):

- Frontend: `http://<IP_UBUNTU_SERVER>:3000`
- Backend Health: `http://<IP_UBUNTU_SERVER>:8080/actuator/health`
- Swagger UI (khi `SWAGGER_ENABLED=true`): `http://<IP_UBUNTU_SERVER>:8080/swagger-ui.html`

> Nếu bật tường lửa `ufw` trên Ubuntu Server, chỉ mở cổng 22, 3000, 8080 (không mở 3306):
> ```bash
> sudo ufw allow OpenSSH
> sudo ufw allow 3000/tcp
> sudo ufw allow 8080/tcp
> ```

---

## 4. Quy trình cập nhật sau này

Trên Ubuntu Server:

```bash
cd ~/omnibid
git pull --recurse-submodules

# Khuyên dùng với RAM 4 GB (build tuần tự):
docker compose build backend
docker compose build frontend
docker compose up -d

# Dọn image cũ để tiết kiệm ổ đĩa
docker image prune -f
```

> Lưu ý: nếu bạn đổi `NEXT_PUBLIC_API_URL` hoặc `NEXT_PUBLIC_WS_URL` trong `.env` (ví dụ khi chuyển sang Tailscale IP), cần build lại frontend:
> ```bash
> docker compose build frontend && docker compose up -d frontend
> ```

---

## 5. Bảo mật & Tối ưu RAM đã cấu hình sẵn

- **MySQL 8.0** (`mem_limit: 512m`): không công khai cổng `3306` ra LAN/Internet; tắt `performance-schema`, giới hạn `innodb-buffer-pool-size=128M`, `max-connections=30`.
- **Backend** (`mem_limit: 896m`): `UseSerialGC`, `Xss512k`, Hikari pool `max=5 / min-idle=2`.
- **Frontend** (`mem_limit: 512m`): Node runtime giới hạn `--max-old-space-size=384`; build time mặc định `1536` MB (dùng kèm Swap 4 GB).
- **Logging**: xoay vòng tối đa `10m x 3` file/container để tránh đầy ổ đĩa.

---

## 6. Lộ trình tiếp theo (sau khi chạy ổn trong mạng LAN)

1. Cài **Tailscale** trên Ubuntu Server và Windows để truy cập từ xa an toàn (cập nhật `CORS_ALLOWED_ORIGINS`, `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_WS_URL` theo IP Tailscale rồi rebuild frontend).
2. Tự động đồng bộ submodule và triển khai bằng **GitHub Actions** (có thể build image trên GitHub runner rồi pull về Ubuntu Server để tiết kiệm RAM/CPU).
