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

## 6. Tự động hóa CI/CD (GitHub Actions + GHCR + Tailscale)

Hệ thống đã có sẵn 2 workflow trong `.github/workflows/`:

- **`sync-submodules.yml`**: tự động kiểm tra commit mới từ `omnibid-frontend` và `omnibid-backend` mỗi **30 phút** (hoặc chạy tay). Nếu có commit mới → tự cập nhật submodule, commit/push lên `main` và gọi `deploy.yml`.
- **`deploy.yml`**: chạy khi `push` vào `main`, khi được `sync-submodules.yml` gọi, hoặc chạy tay. **Build Docker image trên GitHub runner** (không tốn RAM laptop 4 GB), đẩy lên **GHCR** (`ghcr.io/duongncg/omnibid-backend` và `omnibid-frontend`), sau đó kết nối vào `duong-lab` qua **Tailscale** + **SSH** để chạy `docker compose pull && docker compose up -d --no-build`.

### 6.1. Tạo SSH Deploy Key trên Ubuntu Server (`duongadmin@duong-lab`)

```bash
ssh-keygen -t ed25519 -f ~/.ssh/github_deploy -C "github-actions-omnibid" -N ""
cat ~/.ssh/github_deploy.pub >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
cat ~/.ssh/github_deploy   # copy toàn bộ private key -> secret SSH_PRIVATE_KEY
```

### 6.2. Cấu hình Tailscale ACL & OAuth Client

Vào **Tailscale Admin Console → Access controls**, thêm `tagOwners` và rule cho phép node CI (`tag:ci`) SSH tới `duong-lab` (cổng `22`):

```json
"tagOwners": {
  "tag:ci": ["autogroup:admin"]
},
"acls": [
  { "action": "accept", "src": ["autogroup:member"], "dst": ["*:*"] },
  { "action": "accept", "src": ["tag:ci"], "dst": ["duong-lab:22"] }
]
```

*(Nếu ACL hiện tại của bạn đang để mặc định `src: ["*"] -> dst: ["*:*"]` thì chỉ cần thêm `"tagOwners"` hoặc giới hạn chặt như trên.)*

Sau đó vào **Tailscale Admin Console → Settings → OAuth clients → Generate OAuth client**:
- Scope: **Devices → Core: Write** và **Auth Keys: Write**
- Tag: **`tag:ci`**
- Lưu lại **Client ID** (`TS_OAUTH_CLIENT_ID`) và **Client Secret** (`TS_OAUTH_SECRET`).

### 6.3. Thêm Secrets & Variables trên GitHub repo (`duongncg/omnibid`)

Vào **Settings → Secrets and variables → Actions**:

**Repository secrets (bắt buộc):**
| Tên | Giá trị |
| --- | --- |
| `TS_OAUTH_CLIENT_ID` | Client ID từ Tailscale OAuth |
| `TS_OAUTH_SECRET` | Client Secret từ Tailscale OAuth |
| `SSH_PRIVATE_KEY` | Nội dung `~/.ssh/github_deploy` |

**Repository variables (tùy chọn – nếu không đặt sẽ dùng mặc định bên phải):**
| Tên | Mặc định |
| --- | --- |
| `DEPLOY_HOST` | `duong-lab` |
| `DEPLOY_USER` | `duongadmin` |
| `DEPLOY_PATH` | `~/omnibid` |
| `NEXT_PUBLIC_API_MODE` | `live` |
| `NEXT_PUBLIC_API_URL` | `http://duong-lab:8080/api/v1` |
| `NEXT_PUBLIC_WS_URL` | `ws://duong-lab:8080/ws` |
| `NEXT_PUBLIC_DEMO_MODE` | `false` |

### 6.4. Chuẩn bị `~/omnibid` trên Ubuntu Server trước lần auto-deploy đầu

Đảm bảo `~/omnibid` không còn chỉnh sửa dở dang (để `git pull --ff-only origin main` không bị chặn):

```bash
cd ~/omnibid
git status
# Nếu có sửa docker-compose.yml thủ công trước đó:
# git stash
git pull --ff-only origin main
```

Sau đó đẩy code lên `main` hoặc vào **Actions → Build & Deploy → Run workflow** để chạy thử lần đầu!

> **Mẹo tiết kiệm thời gian:** trong `deploy.yml` có cơ chế chỉ build lại service có thay đổi (`backend` hoặc `frontend`). Nếu bạn chỉ sửa `docker-compose.yml`, workflow sẽ bỏ qua bước build và chỉ pull cấu hình rồi `docker compose up -d --no-build`.
