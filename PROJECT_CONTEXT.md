# PROJECT CONTEXT: FITGEAR E-COMMERCE & SYNC SYSTEM

Tài liệu này đóng vai trò là "bộ nhớ trung tâm" lưu trữ kiến trúc, cấu trúc thư mục thực tế, cấu hình mạng/domain và trạng thái phát triển của dự án **Fitgear** (`tieuquetuu/fitgear`).

## 1. Tổng quan Hệ thống & Hạ tầng Docker

Hệ thống vận hành theo mô hình **Headless E-Commerce** kết hợp **Sync Engine**, toàn bộ container giao tiếp nội bộ và qua Nginx Proxy Manager trên mạng dùng chung **`npm_proxy_network`**.

| Thành phần | Repo / Thư mục | Container Name | Domain Local | Công nghệ cốt lõi | Vai trò chính |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Backend (CMS)** | `fitgear-cms` (`backend/`) | `fitgear-wp` & `fitgear-db` | `http://fitgearshopcms.local` (alias nội bộ: `fitgearshopcms.local`) | WordPress (`latest`), MariaDB 10.11, WooCommerce, WPGraphQL, WooGraphQL, ACF, CPT UI | Lưu trữ sản phẩm, biến thể, thương hiệu, danh mục, tin tức và cung cấp GraphQL API. |
| **Server (Sync/API)** | `fitgear-manage` (`server/`) | `fitgear-manage` | `http://api.fitgearshop.local` | Node.js, Express.js, Socket.IO, GraphQL Client | Đồng bộ dữ liệu từ web cũ (`fitgearshop.vn`) sang WordPress theo pipeline; phát tiến độ real-time. |
| **Frontend (Web)** | `fitgear-app` (`frontend/`) | `fitgear-app` | `http://fitgearshop.local` | Next.js (App Router, TypeScript, Tailwind CSS), Socket.IO Client | Giao diện người dùng cuối & dashboard theo dõi đồng bộ, lấy dữ liệu qua WPGraphQL/WooGraphQL. |

## 2. Cấu trúc Thư mục Thực tế

### A. Tổng thể Workspace (`Desktop\www\fitgear`)

```text
fitgear/                              # Root repo: tieuquetuu/fitgear (SHA-256)
├── backend/                          # Git Submodule -> tieuquetuu/fitgear-cms
├── server/                           # Git Submodule -> tieuquetuu/fitgear-manage
├── frontend/                         # Git Submodule -> tieuquetuu/fitgear-app
├── docker/
│   └── wordpress/
│       └── uploads.ini               # Cấu hình PHP (memory_limit=4096M, upload_max_filesize=2048M)
├── docker-compose.yml                # Điều phối toàn bộ stack chung mạng npm_proxy_network
├── .env                              # Biến môi trường hệ thống (không commit)
├── .env.example                      # Mẫu biến môi trường
├── .gitmodules                       # Khai báo 3 submodules (backend, frontend, server)
├── .gitignore
├── PROJECT_CONTEXT.md                # Tài liệu ngữ cảnh dự án (file này)
└── README.md                         # Hướng dẫn cài đặt & vận hành
```

### B. Chi tiết `server/` (`tieuquetuu/fitgear-manage`)

Kiến trúc **Modular Pipeline** thực thi ETL (Extract - Transform - Load) từ `fitgearshop.vn` sang WordPress:

```text
server/
├── index.js                              # Entry point CLI điều phối 5 modules & chế độ all
├── package.json
├── .env.example
├── .gitignore
├── README.md
└── src/
    ├── config/
    │   └── env.js                        # Nạp .env, alias module & đường dẫn cache/checkpoints/data/logs
    ├── core/
    │   ├── cli.js                        # Parse tham số CLI (--step, --dry-run, --mode, --id, --limit, --reset...)
    │   ├── logger.js                     # Ghi log màu ra console & lưu file vào logs/<module>/ + logs/errors.log
    │   ├── retry.js                      # Cơ chế thử lại khi lỗi mạng/session
    │   └── transform.js                  # Chuẩn hóa HTML, slug, số, đọc/ghi JSON an toàn
    ├── services/
    │   ├── legacy-http.js                # Quản lý session cookie & gọi API POST phân trang từ web cũ
    │   ├── wp-graphql.js                 # Xác thực JWT/App Password, gọi WPGraphQL & lookup taxonomy
    │   └── media-sync.js                 # Tải ảnh nội dung từ web cũ -> upload lên WP Media Library (/wp/v2/media)
    └── modules/                          # 5 module đồng bộ độc lập theo từng bước (steps)
        ├── productCategories/            # 1. Danh mục sản phẩm (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        ├── productBrands/                # 2. Thương hiệu sản phẩm (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        ├── products/                     # 3. Sản phẩm & biến thể (01-fetch-legacy -> 02-enrich-variations -> 03-fetch-wp -> 04-diff -> 05-push-wp)
        ├── newCategories/                # 4. Danh mục tin tức (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        └── news/                         # 5. Bài viết / tin tức (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
```

### C. Chi tiết `backend/` (`tieuquetuu/fitgear-cms`)

```text
backend/
├── .gitignore                                # Loại trừ core WordPress & uploads, giữ lại custom theme/plugin
├── README.md
└── wp-content/
    ├── themes/
    │   └── custom-theme/                     # Bind-mount vào /var/www/html/wp-content/themes/custom-theme
    │       ├── style.css
    │       ├── index.php                     # Redirect truy cập trực tiếp về FRONTEND_URL
    │       └── functions.php
    ├── plugins/
    │   └── custom-plugin/                    # Bind-mount vào /var/www/html/wp-content/plugins/custom-plugin
    │       └── custom-plugin.php             # Khai báo CPT, ACF hooks & mở rộng WPGraphQL
    │       └── acf-fields.json               # Khai báo ACF Fields mở rộng WPGraphQL    
    └── uploads/                              # Bind-mount vào /var/www/html/wp-content/uploads
```

### Quản lý Schema & Custom Fields (`backend`)
- Toàn bộ cấu hình trường dữ liệu mở rộng (ACF Field Groups) được lưu trữ tập trung tại `backend/wp-content/plugins/custom-plugin/acf-fields.json` và expose qua WPGraphQL (ví dụ: nhóm `Fitgear Legacy Product Brand Meta` với field `thongTin`).
- Mọi thay đổi về cấu trúc meta field phục vụ đồng bộ dữ liệu từ `fitgear-manage` (modules `products`, `productBrands`, `productCategories`, `newCategories`, `news`) phải được export cập nhật vào `acf-fields.json` và commit đồng thời ở cả submodule `backend` lẫn repo gốc `fitgear`.

*(Lưu ý hạ tầng: Các plugin bên thứ ba như WooCommerce, WPGraphQL, WooGraphQL, ACF, CPT UI chạy trực tiếp trong volume Linux nội bộ của container `fitgear-wp` để tối ưu tốc độ I/O trên Windows.)*

### Đồng bộ Metadata Thương hiệu (`product_brand` — `backend`)
- **Endpoint & Mutation:** `createProductBrand` và `updateProductBrand` hỗ trợ truyền trực tiếp nhóm ACF `fitgearLegacyProductBrandMeta` (`info` và `google`) trong một request duy nhất.
- **Quy ước dữ liệu Radio nhị phân:** Toàn bộ trường radio trạng thái (`published`, `isSale`) thống nhất dùng chuỗi `"0"` (Ẩn / Không) và `"1"` (Hiện / Có) xuyên suốt từ pipeline đồng bộ tới WPGraphQL và ACF (`acf-fields.json`).
- **Cơ chế lưu & đọc:** Dữ liệu được lưu theo từng sub-field key của `group_6b0b8a2609179` xuống `wp_termmeta`, kết hợp filter `graphql_resolve_field` làm tầng dự phòng đọc trực tiếp từ `term_meta` khi resolver mặc định của `wp-graphql-acf` trả về `null` trên `ProductBrand`.

### Truy vấn & Lọc Thương hiệu theo ACF Meta (`productBrands` — `backend`)
- Query `productBrands(where: { fitgearLegacyProductBrandMeta: ... })` được xử lý tại `wp-content/plugins/custom-plugin/includes/graphql-product-brand-where.php` thông qua filter `graphql_term_object_connection_query_args`.
- Toàn bộ tham số lọc (`search`, `name`, `nameLike`, `parent`, `slug`, `include`, `exclude`) được ánh xạ trực tiếp sang `WP_Term_Query` `meta_query` trên các khóa `fg_info_name`, `fg_info_parent`, `fg_info_key` và `fg_info_id`.

### Tra cứu Thương hiệu theo ID Hệ thống cũ (`LEGACY_BRAND_ID` — `backend`)
- Enum `ProductBrandIdType` được mở rộng thêm giá trị `LEGACY_BRAND_ID` tại `wp-content/plugins/custom-plugin/includes/graphql-product-brand-id-type.php`.
- Cho phép pipeline đồng bộ (`fitgear-manage`) gọi thẳng `productBrand(id: "...", idType: LEGACY_BRAND_ID)` để kiểm tra tồn tại hoặc lấy chi tiết thương hiệu theo `fg_info_id` trong một truy vấn đơn thay vì phải duyệt connection `productBrands`.


### D. Chi tiết `frontend/` (`tieuquetuu/fitgear-app`)

```text
frontend/
├── .gitignore                # Loại trừ node_modules, .next, file build & .env
├── README.md
└── (Dự kiến khởi tạo Next.js App Router)
    ├── Dockerfile            # Build image Next.js chế độ standalone
    ├── next.config.mjs       # Khai báo images.remotePatterns cho fitgearshopcms.local
    └── src/
        ├── app/              # Pages & API Route Handlers (/api/revalidate)
        ├── lib/              # GraphQL client (WPGraphQL/WooGraphQL) & Socket.IO client
        └── components/       # UI Components
```

## 3. Luồng Dữ liệu & Kết nối Mạng Local

1. **Phân giải tên miền nội bộ (`hosts` + Docker Network Alias):**
   * Windows `hosts` trỏ `fitgearshop.local`, `api.fitgearshop.local`, `fitgearshopcms.local` về `127.0.0.1` (qua Nginx Proxy Manager).
   * Trong Docker network `npm_proxy_network`, container `fitgear-wp` được gán network alias `fitgearshopcms.local` để `fitgear-manage` và `fitgear-app` gọi trực tiếp `http://fitgearshopcms.local/graphql` nội bộ mà không cần đi vòng qua host Windows.
2. **Luồng Đồng bộ (`fitgear-manage` -> `fitgear-wp`):**
   * Thực thi theo thứ tự phụ thuộc: `productCategories` -> `productBrands` -> `products` -> `newCategories` -> `news`.
   * Giao tiếp qua `http://fitgearshopcms.local/graphql` và REST Media `http://fitgearshopcms.local/wp-json/wp/v2/media`.
3. **Luồng Hiển thị & Real-time (`fitgear-wp` & `fitgear-manage` <-> `fitgear-app`):**
   * Server-side (SSR/ISR) của `fitgear-app` gọi `WP_INTERNAL_GRAPHQL_URL=http://fitgearshopcms.local/graphql`.
   * Client-side gọi `NEXT_PUBLIC_WP_GRAPHQL_URL=http://fitgearshopcms.local/graphql` và kết nối Socket.IO tới `NEXT_PUBLIC_SOCKET_URL=http://api.fitgearshop.local`.

## 4. Trạng thái Hiện tại & Kế hoạch Tiếp theo (Roadmap)

### Đã hoàn thành

* [x] Thiết kế xong core sync engine trong `server` (`fitgear-manage`) với 5 modules (`productCategories`, `productBrands`, `products`, `newCategories`, `news`) theo quy trình `Fetch -> Diff -> Push`.
* [x] Chuẩn hóa toàn bộ 4 repository sang thuật toán băm **SHA-256** và liên kết 3 submodules (`backend`, `frontend`, `server`) vào root repo `tieuquetuu/fitgear`.
* [x] Hoàn thiện cấu hình hạ tầng gốc (`docker-compose.yml`, `docker/wordpress/uploads.ini`, `.env.example`, `.gitmodules`, `README.md`) với 3 domain local (`fitgearshop.local`, `api.fitgearshop.local`, `fitgearshopcms.local`).
* [x] Cấu hình bind-mount riêng cho `custom-theme` và `custom-plugin` trong `backend/` và `docker-compose.yml` để tách biệt mã nguồn tùy chỉnh khỏi plugin bên thứ ba.

### Đang triển khai / Cần làm tiếp

* [ ] **Tạo `Dockerfile` & bọc Express.js + Socket.IO cho `server` (`fitgear-manage`):** Mở API điều khiển sync (`POST /api/sync/:module`) và stream log tiến độ real-time qua Socket.IO.
* [ ] **Khởi tạo source Next.js & `Dockerfile` cho `frontend` (`fitgear-app`):** Dựng Next.js App Router, cấu hình `next.config.mjs`, GraphQL client và Socket.IO client.
* [ ] **Cài đặt WordPress & Plugins trong `backend` (`fitgear-cms`):** Khởi chạy container, kích hoạt `custom-theme` & `custom-plugin`, cài đặt `woocommerce`, `wp-graphql`, `wp-graphql-woocommerce`, `advanced-custom-fields`, `custom-post-type-ui` và kiểm thử đồng bộ thực tế.

## 5. Quy tắc Đồng bộ Ngữ cảnh với AI

* Sau khi `git push` cả repo con lẫn repo gốc, đính kèm lại repository `tieuquetuu/fitgear` ở lượt chat tiếp theo để AI đọc bản chụp commit mới nhất cùng file `PROJECT_CONTEXT.md` này.