# PROJECT CONTEXT: FITGEAR E-COMMERCE & SYNC SYSTEM

Tài liệu này đóng vai trò là "bộ nhớ trung tâm" lưu trữ kiến trúc, cấu trúc thư mục thực tế, luồng dữ liệu và trạng thái phát triển của dự án **Fitgear**.

## 1. Tổng quan Hệ thống & Hạ tầng Docker

Hệ thống vận hành theo mô hình **Headless E-Commerce** kết hợp **Sync Engine**, toàn bộ các container giao tiếp nội bộ và public qua mạng dùng chung **`npm_proxy_network`** (được điều phối bởi Nginx Proxy Manager).

| Thành phần | Repo / Thư mục | Container Name | Công nghệ cốt lõi | Vai trò chính |
| :--- | :--- | :--- | :--- | :--- |
| **Backend (CMS)** | `fitgear-cms` (`backend/`) | `fitgear-wp` & `fitgear-db` | WordPress (PHP 8.3), MariaDB 10.11, WooCommerce, WPGraphQL, WooGraphQL, ACF, CPT UI | Lưu trữ dữ liệu sản phẩm, biến thể, thương hiệu, danh mục, tin tức và cung cấp GraphQL API. |
| **Server (Sync/API)** | `fitgear-manage` (`server/`) | `fitgear-server` | Node.js, Express.js, Socket.IO, GraphQL Client | Đồng bộ dữ liệu từ hệ thống web cũ (Legacy) sang WordPress qua pipeline nhiều bước; phát tiến độ real-time. |
| **Frontend (Web)** | `fitgear-app` (`frontend/`) | `fitgear-frontend` | Next.js (App Router, TypeScript, Tailwind CSS), Socket.IO Client | Giao diện người dùng cuối & trang quản trị/theo dõi sync, tối ưu SEO (SSR/ISR) lấy dữ liệu qua WPGraphQL/WooGraphQL. |

## 2. Cấu trúc Thư mục Thực tế

### A. Tổng thể Workspace (`Desktop\www\fitgear`)

```text
fitgear/
├── backend/                  # Mapping từ repo tieuquetuu/fitgear-cms
├── server/                   # Mapping từ repo tieuquetuu/fitgear-manage
├── frontend/                 # Mapping từ repo tieuquetuu/fitgear-app
├── docker-compose.yml        # Điều phối toàn bộ stack chung npm_proxy_network
├── .env                      # Biến môi trường hệ thống
└── PROJECT_CONTEXT.md        # Tài liệu ngữ cảnh dự án (file này)
```

### B. Chi tiết `server/` (`tieuquetuu/fitgear-manage`)

Mã nguồn hiện tại được tổ chức theo kiến trúc **Modular Pipeline** rất bài bản để xử lý ETL (Extract - Transform - Load) dữ liệu từ web cũ sang WordPress:

```text
server/
├── index.js                              # Entry point (CLI / Server khởi chạy các module đồng bộ)
├── package.json
├── .env.example
├── .gitignore
├── README.md
└── src/
    ├── config/
    │   └── env.js                        # Quản lý & validate biến môi trường
    ├── core/
    │   ├── cli.js                        # Xử lý tham số dòng lệnh khi chạy đồng bộ thủ công
    │   ├── logger.js                     # Ghi log quá trình sync
    │   ├── retry.js                      # Cơ chế thử lại (Retry) khi gọi API lỗi/timeout
    │   └── transform.js                  # Các hàm chuẩn hóa dữ liệu dùng chung
    ├── services/
    │   ├── legacy-http.js                # HTTP Client giao tiếp với API/Database của web cũ
    │   ├── wp-graphql.js                 # GraphQL Client đẩy/truy vấn dữ liệu sang WordPress
    │   └── media-sync.js                 # Tải ảnh từ web cũ và upload lên WP Media Library
    └── modules/                          # 5 module đồng bộ độc lập theo quy trình từng bước (steps)
        ├── newCategories/                # 1. Đồng bộ Danh mục tin tức
        │   ├── index.js
        │   ├── new-category-client.js
        │   ├── new-category-mapper.js
        │   └── steps/ (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        ├── news/                         # 2. Đồng bộ Bài viết / Tin tức
        │   ├── index.js
        │   ├── news-client.js
        │   ├── news-mapper.js
        │   └── steps/ (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        ├── productBrands/                # 3. Đồng bộ Thương hiệu sản phẩm (Taxonomy/CPT)
        │   ├── index.js
        │   ├── product-brand-client.js
        │   ├── product-brand-mapper.js
        │   └── steps/ (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        ├── productCategories/            # 4. Đồng bộ Danh mục sản phẩm WooCommerce
        │   ├── index.js
        │   ├── product-category-client.js
        │   ├── product-category-mapper.js
        │   └── steps/ (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        └── products/                     # 5. Đồng bộ Sản phẩm & Biến thể (Variations)
            ├── index.js
            ├── product-client.js
            ├── product-mapper.js
            └── steps/
                ├── 01-fetch-legacy.js
                ├── 02-enrich-variations.js # Bổ sung dữ liệu biến thể sản phẩm từ web cũ
                ├── 03-fetch-wp.js
                ├── 04-diff.js              # So sánh thay đổi (giá, tồn kho, thuộc tính)
                └── 05-push-wp.js           # Cập nhật/Tạo mới lên WooCommerce qua GraphQL/REST
```

### C. Chi tiết `backend/` (`tieuquetuu/fitgear-cms`)

Hiện tại repo mới khởi tạo khung cơ bản:

```text
backend/
├── .gitignore                # Đã cấu hình loại trừ core WordPress, giữ lại themes/plugins custom
├── README.md
└── wp-content/               # (Sẽ mount volume khi chạy Docker)
    ├── themes/               # Theme headless tối giản
    ├── plugins/              # WooCommerce, WPGraphQL, WooGraphQL, ACF, CPT UI
    └── uploads/              # Thư mục chứa media được media-sync.js đẩy sang
```

### D. Chi tiết `frontend/` (`tieuquetuu/fitgear-app`)

Hiện tại repo mới khởi tạo khung cơ bản:

```text
frontend/
├── .gitignore                # Đã cấu hình loại trừ node_modules, .next, file build & env
├── README.md
└── (Dự kiến khởi tạo Next.js App Router)
    ├── Dockerfile            # Build image Next.js chế độ standalone
    ├── next.config.mjs       # Cấu hình domain ảnh từ fitgear-wp / cms.fitgear.vn
    └── src/
        ├── app/              # Pages & API Route Handlers (/api/revalidate)
        ├── lib/              # GraphQL client (WPGraphQL/WooGraphQL) & Socket.IO client
        └── components/       # UI Components
```

## 3. Luồng Dữ liệu & Kết nối Giữa Các Repo

1. **Luồng Đồng bộ (`fitgear-manage` -> `fitgear-cms`):**
   * Tuân theo thứ tự phụ thuộc khóa ngoại:
     1. `productBrands` & `productCategories`
     2. `products` (`01-fetch-legacy` -> `02-enrich-variations` -> `03-fetch-wp` -> `04-diff` -> `05-push-wp` kết hợp `media-sync.js` & `wp-graphql.js`)
     3. `newCategories` -> `news`
2. **Luồng Giao tiếp Real-time (`fitgear-manage` <-> `fitgear-app`):**
   * `fitgear-app` gửi lệnh kích hoạt đồng bộ tới Express API trên `fitgear-server` và lắng nghe tiến độ từng bước qua Socket.IO (`npm_proxy_network` / `api.fitgear.vn`).
3. **Luồng Hiển thị Dữ liệu (`fitgear-cms` -> `fitgear-app`):**
   * Server-side (SSR/ISR) của `fitgear-app` gọi trực tiếp nội bộ qua `http://fitgear-wp/graphql`.
   * Client-side gọi qua domain public `https://cms.fitgear.vn/graphql`.

## 4. Trạng thái Hiện tại & Kế hoạch Tiếp theo (Roadmap)

### Đã hoàn thành

* [x] Thiết kế xong core sync engine trong `fitgear-manage` với đầy đủ 5 modules (`newCategories`, `news`, `productBrands`, `productCategories`, `products`) theo cơ chế `Fetch -> Diff -> Push` và `Retry`.
* [x] Khởi tạo đầy đủ 3 repository trên GitHub: `fitgear-cms` (Backend), `fitgear-manage` (Server) và `fitgear-app` (Frontend).

### Đang triển khai / Cần làm tiếp

* [ ] **Dockerize toàn bộ hệ thống:** Tạo `Dockerfile` cho `server` (`fitgear-manage`), `Dockerfile` cho `frontend` (`fitgear-app`) và `docker-compose.yml` ở thư mục gốc để chạy `fitgear-wp`, `fitgear-db`, `fitgear-server`, `fitgear-frontend` trên cùng mạng `npm_proxy_network`.
* [ ] **Tích hợp Express.js & Socket.IO vào `fitgear-manage`:** Bọc các module CLI hiện tại trong `src/modules/*` thành các API endpoint (`POST /api/sync/:module`) và phát sự kiện tiến độ (`logger.js` -> `io.emit`) qua Socket.IO.
* [ ] **Thiết lập WordPress (`fitgear-cms`):** Cài đặt các plugin (`woocommerce`, `wp-graphql`, `wp-graphql-woocommerce`, `advanced-custom-fields`, `custom-post-type-ui`) và cấu hình schema khớp với `wp-graphql.js` trong `server`.
* [ ] **Khởi tạo source Next.js trong `fitgear-app`:** Dựng dự án Next.js App Router, cấu hình GraphQL client, Socket.IO client và giao diện thương mại điện tử.

## 5. Quy tắc Đồng bộ Ngữ cảnh với AI

* Mỗi khi cập nhật code mới ở `server` (`fitgear-manage`), `backend` (`fitgear-cms`) hoặc `frontend` (`fitgear-app`), chạy lệnh `git diff | clip` (hoặc gửi file đã sửa) kèm yêu cầu cập nhật mục **4. Trạng thái Hiện tại** trong file này.