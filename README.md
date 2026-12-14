# Fitgear Ecosystem (`fitgear`)

Repository gốc điều phối hạ tầng Docker và kết nối 3 thành phần của hệ thống **FitgearShop**:

1. **`backend/` (`fitgear-cms`):** WordPress (`latest`) + WooCommerce + WPGraphQL + WooGraphQL + ACF + CPT UI + Fitgear Custom Plugin (PHP `>= 8.3`).
2. **`server/` (`fitgear-manage`):** Công cụ CLI & Server (Node.js `>= 26.0.0` / Express / Socket.IO) đồng bộ dữ liệu từ `fitgearshop.vn` và kho Tuki sang WordPress.
3. **`frontend/` (`fitgear-app`):** Website thương mại điện tử và dashboard quản lý đồng bộ viết bằng Next.js (App Router, TypeScript).

---

## 1. Clone dự án (kèm toàn bộ Submodules)

```bash
git clone --recurse-submodules https://github.com/tieuquetuu/fitgear.git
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
   Đảm bảo 3 biến domain và khóa bảo mật `SYNC_SECRET_TOKEN` (bọc trong dấu nháy đơn `'...'` để tránh Docker Compose diễn giải ký tự `$`) trong `.env`:
   ```env
   FRONTEND_URL=http://fitgearshop.local
   CMS_URL=http://fitgearshopcms.local
   API_URL=http://api.fitgearshop.local
   SYNC_SECRET_TOKEN='your_strong_secret_token'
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

## 5. Thiết lập nhanh Backend CMS (`fitgear-cms`)

Sau khi container `fitgear-wp` khởi chạy lần đầu:
1. Cài đặt và kích hoạt các plugin: **WooCommerce**, **Advanced Custom Fields (ACF)**, **Custom Post Type UI**, **WPGraphQL**, **WPGraphQL for ACF**, **WPGraphQL WooCommerce** và **Fitgear Custom Plugin** (`custom-plugin`).
2. Import `backend/wp-content/plugins/custom-plugin/config/cpt.json` vào **CPT UI → Tools → Import Post Types**.
3. Import `backend/wp-content/plugins/custom-plugin/config/acf-fields.json` vào **ACF → Tools → Import Field Groups** (gồm **6 field group** cho `category`, `post`, `product`, `product_brand`, `product_cat` và `tuki_item`).
4. Vào **GraphQL → Settings** và nhấn **Save Changes** để làm mới GraphQL Schema (chi tiết xem tại `backend/README.md`).

---

## 6. Đồng bộ dữ liệu (`fitgear-manage`)

Thứ tự đồng bộ 5 module từ `fitgearshop.vn` sang `fitgearshopcms.local`:
`productCategories` → `productBrands` → `products` → `newCategories` → `news`.

```bash
cd server
node index.js all --dry-run
node index.js all
```

*(Chi tiết toàn bộ tham số CLI và quy tắc mapping xem tại `server/README.md`.)*

---

## 7. Cập nhật code & Submodules

### Kéo code mới nhất từ các repo con
```bash
git submodule update --remote --merge
```

### Đẩy thay đổi từ repo con lên repo gốc
```bash
# 1. Commit & push bên trong từng submodule (backend / server)
cd backend
git add -A
git commit -m "feat(graphql-post): support PostImageInput for featured image sync"
git push

cd ../server
git add -A
git commit -m "feat(news): sync post featured image via PostImageInput"
git push

# 2. Cập nhật tham chiếu submodules và tài liệu tại repo gốc
cd ..
git add backend server PROJECT_CONTEXT.md README.md
git commit -m "chore(sync): update submodules and project documentation"
git push
```