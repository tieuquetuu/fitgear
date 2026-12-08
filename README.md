# Fitgear Ecosystem (`fitgear`)

Repository gốc điều phối hạ tầng Docker và kết nối 3 thành phần của hệ thống **FitgearShop**:

1. **`backend/` (`fitgear-cms`):** WordPress (`latest`) + WooCommerce + WPGraphQL + WooGraphQL + ACF + CPT UI.
2. **`server/` (`fitgear-manage`):** Công cụ CLI & Server (Node.js / Express / Socket.IO) đồng bộ dữ liệu từ `fitgearshop.vn` sang WordPress.
3. **`frontend/` (`fitgear-app`):** Website thương mại điện tử viết bằng Next.js.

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

## 2. Cấu hình Domain Local (`hosts` & `.env`)

1. Thêm 3 dòng sau vào file `C:\Windows\System32\drivers\etc\hosts` (mở bằng quyền Administrator):
   ```text
   127.0.0.1     fitgearshop.local
   127.0.0.1     api.fitgearshop.local
   127.0.0.1     fitgearshopcms.local
   ```

2. Tạo file `.env` từ `.env.example` và kiểm tra thông số kết nối:
   ```bash
   cp .env.example .env
   ```
   Đảm bảo 3 biến domain trong `.env` khớp với file `hosts`:
   ```env
   FRONTEND_URL=[http://fitgearshop.local](http://fitgearshop.local)
   CMS_URL=[http://fitgearshopcms.local](http://fitgearshopcms.local)
   API_URL=[http://api.fitgearshop.local](http://api.fitgearshop.local)
   ```

---

## 3. Khởi chạy Docker

1. Đảm bảo mạng dùng chung `npm_proxy_network` đã tồn tại:
   ```bash
   docker network inspect npm_proxy_network || docker network create npm_proxy_network
   ```
2. Khởi chạy toàn bộ containers:
   ```bash
   docker compose up -d --build
   ```

---

## 4. Cấu hình định tuyến trên Nginx Proxy Manager

Truy cập Nginx Proxy Manager (`http://localhost:81`) và tạo 3 Proxy Host (để trống SSL, chạy HTTP nội bộ):

| Domain | Scheme | Forward Hostname / IP | Forward Port | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| `fitgearshop.local` | `http` | `fitgear-app` | `3000` | Frontend Next.js |
| `fitgearshopcms.local` | `http` | `fitgear-wp` | `80` | WordPress Admin & `/graphql` |
| `api.fitgearshop.local` | `http` | `fitgear-manage` | `4000` | Bật **Websockets Support** cho Socket.IO |

---

## 5. Cập nhật code mới nhất từ các repo con

```bash
git submodule update --remote --merge
```