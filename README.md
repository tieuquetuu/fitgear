# Fitgear Ecosystem (`fitgear`)

Repository gốc điều phối toàn bộ hạ tầng Docker và kết nối 3 thành phần của hệ thống **FitgearShop**:

1. **`fitgear-cms`**: Backend WordPress Headless + WooCommerce + WPGraphQL + WooGraphQL + ACF + CPT UI.
2. **`fitgear-manage`**: Công cụ CLI & Server (Node.js / Express / Socket.IO) đồng bộ dữ liệu từ `fitgearshop.vn` sang WordPress.
3. **`fitgear-app`**: Frontend Website thương mại điện tử viết bằng Next.js.

---

## 1. Clone dự án (kèm toàn bộ Submodules)

```bash
git clone --recurse-submodules [https://github.com/tieuquetuu/fitgear.git](https://github.com/tieuquetuu/fitgear.git)
cd fitgear
```

Nếu đã clone trước đó mà chưa tải code 3 thư mục con:
```bash
git submodule update --init --recursive
```

---

## 2. Cấu hình & Khởi chạy Docker

1. Tạo file `.env` từ mẫu:
   ```bash
   cp .env.example .env
   ```
2. Đảm bảo mạng dùng chung `npm_proxy_network` đã tồn tại (được tạo từ project `nginxproxymanager`):
   ```bash
   docker network inspect npm_proxy_network || docker network create npm_proxy_network
   ```
3. Khởi chạy toàn bộ containers:
   ```bash
   docker compose up -d --build
   ```

---

## 3. Cấu hình định tuyến trên Nginx Proxy Manager

| Domain | Scheme | Forward Hostname / IP | Forward Port | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `fitgear.vn` | `http` | `fitgear-app` | `3000` | Frontend Next.js |
| `cms.fitgear.vn` | `http` | `fitgear-wp` | `80` | WordPress Admin & `/graphql` |
| `api.fitgear.vn` | `http` | `fitgear-manage` | `4000` | Bật **Websockets Support** cho Socket.IO |

---

## 4. Cập nhật code mới nhất từ các repo con

```bash
git submodule update --remote --merge
```