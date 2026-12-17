# PROJECT CONTEXT: FITGEAR E-COMMERCE & SYNC SYSTEM

Tài liệu này đóng vai trò là "bộ nhớ trung tâm" lưu trữ kiến trúc, cấu trúc thư mục thực tế, cấu hình mạng/domain, các điểm lệch cấu hình cần lưu ý và trạng thái phát triển của dự án **Fitgear** (`tieuquetuu/fitgear`).

> **Lần cập nhật đối chiếu:** 17/12/2026 — đối chiếu trực tiếp từ snapshot `tieuquetuu/fitgear` (root) và `tieuquetuu/fitgear-manage` (`server/`). Phần `backend/` (`tieuquetuu/fitgear-cms`) và `frontend/` (`tieuquetuu/fitgear-app`) giữ theo ghi nhận đã xác minh trước đó vì chưa đính kèm snapshot submodule tương ứng trong đợt kiểm tra này.

## 1. Tổng quan Hệ thống & Hạ tầng Docker

Hệ thống vận hành theo mô hình **Headless E-Commerce** kết hợp **Sync Engine**, toàn bộ container giao tiếp nội bộ và qua Nginx Proxy Manager trên mạng dùng chung **`npm_proxy_network`**.

| Thành phần | Repo / Thư mục | Container Name | Domain Local | Trạng thái Docker hiện tại | Công nghệ cốt lõi | Vai trò chính |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Backend (CMS)** | `fitgear-cms` (`backend/`) | `fitgear-wp` & `fitgear-db` | `http://fitgearshopcms.local` (alias nội bộ: `fitgearshopcms.local`) | **Đang hoạt động** | WordPress (`latest`), MariaDB `10.11`, WooCommerce, WPGraphQL, WooGraphQL, ACF, CPT UI, Fitgear Custom Plugin | Lưu trữ sản phẩm, biến thể, thương hiệu, danh mục, tin tức, tồn kho Tuki và cung cấp GraphQL API. |
| **Server (Sync/API)** | `fitgear-manage` (`server/`) | `fitgear-manage` | `http://api.fitgearshop.local` | **Đang comment** trong `docker-compose.yml` (chờ `Dockerfile` & Express/Socket.IO) | Node.js `>= 26.0.0` (CommonJS), `xlsx` `^0.18.5`; dự kiến bọc Express.js, Socket.IO | CLI đồng bộ dữ liệu từ web cũ (`fitgearshop.vn`) và kho Tuki sang WordPress, kèm module đối soát biến thể/tồn kho cục bộ (`tukiReconcile`). |
| **Frontend (Web)** | `fitgear-app` (`frontend/`) | `fitgear-app` | `http://fitgearshop.local` | **Đang comment** trong `docker-compose.yml` (chờ source Next.js & `Dockerfile`) | Next.js (App Router, TypeScript, Tailwind CSS), Socket.IO Client *(dự kiến)* | Giao diện người dùng cuối & dashboard theo dõi đồng bộ, lấy dữ liệu qua WPGraphQL/WooGraphQL. |

## 2. Cấu trúc Thư mục Thực tế

### A. Tổng thể Workspace (`fitgear/`)

```text
fitgear/                              # Root repo: tieuquetuu/fitgear (SHA-256)
├── backend/                          # Git Submodule -> tieuquetuu/fitgear-cms
├── server/                           # Git Submodule -> tieuquetuu/fitgear-manage
├── frontend/                         # Git Submodule -> tieuquetuu/fitgear-app
├── docker/
│   └── wordpress/
│       └── uploads.ini               # file_uploads=On, memory_limit=4096M, upload_max_filesize=2048M, post_max_size=2048M, max_execution_time=300, max_input_time=300
├── docker-compose.yml                # Điều phối stack trên npm_proxy_network (active: fitgear-db, fitgear-wp; commented: fitgear-manage, fitgear-app)
├── .env                              # Biến môi trường hệ thống (dùng nháy đơn '...' cho SYNC_SECRET_TOKEN, không commit)
├── .env.example                      # Mẫu biến môi trường gốc (xem mục 3.4 về các điểm cần đồng bộ lại với server/.env.example)
├── .gitmodules                       # Khai báo 3 submodules (backend, frontend, server)
├── .gitignore                        # Bỏ qua IDE, .env* (trừ .env.example), *.log
├── PROJECT_CONTEXT.md                # Tài liệu ngữ cảnh dự án (file này)
└── README.md                         # Hướng dẫn cài đặt & vận hành
```

**Chi tiết bind-mount & cấu hình đang bật trong `docker-compose.yml`:**
* `fitgear-db` (`mariadb:10.11`): `TZ=Asia/Ho_Chi_Minh`, volume `fitgear_db_data:/var/lib/mysql`, healthcheck `healthcheck.sh --connect --innodb_initialized`.
* `fitgear-wp` (`wordpress:latest`): `TZ=Asia/Ho_Chi_Minh`, `WORDPRESS_CONFIG_EXTRA` cấu hình `WP_MEMORY_LIMIT='1024M'`, `WP_MAX_MEMORY_LIMIT='2048M'`, và `GRAPHQL_JWT_AUTH_SECRET_KEY` nhận từ `'${SYNC_SECRET_TOKEN}'`; mount gồm:
    * `fitgear_wp_data:/var/www/html`
    * `./docker/wordpress/uploads.ini:/usr/local/etc/php/conf.d/uploads.ini:ro`
    * `./backend/wp-content/themes/custom-theme:/var/www/html/wp-content/themes/custom-theme`
    * `./backend/wp-content/plugins/custom-plugin:/var/www/html/wp-content/plugins/custom-plugin`
    * `./backend/wp-content/uploads:/var/www/html/wp-content/uploads`
* Network alias của `fitgear-wp` trên `npm_proxy_network`: `fitgearshopcms.local`.

### B. Chi tiết `server/` (`tieuquetuu/fitgear-manage`)

Kiến trúc **Modular Pipeline** thực thi ETL (Extract - Transform - Load) từ `fitgearshop.vn` và Google Sheets/Excel kho Tuki sang WordPress, kèm pipeline **đối soát tồn kho & biến thể cục bộ (`tukiReconcile`)** trên runtime **Node.js `>= 26.0.0`** (CommonJS, dependency `xlsx: ^0.18.5`):

```text
server/
├── index.js                              # Entry point CLI điều phối 7 module & chế độ all (chạy 6 module sync; tukiReconcile chạy độc lập)
├── package.json                          # engines.node >= 26.0.0, dependencies: { xlsx: ^0.18.5 }, npm scripts (sync:* & reconcile:tuki*)
├── .nvmrc                                # Khóa phiên bản Node.js 26
├── .env.example                          # Mẫu biến môi trường cho legacy sync + Tuki Sheet/Excel
├── .gitignore                            # Bỏ qua node_modules, .env* (trừ .env.example), package-lock.json, cache, data, logs, checkpoints, fitgearshop-session-cookies.json, .idea
├── README.md                             # Tài liệu CLI (lưu ý: hiện chưa cập nhật module tukiReconcile và tên file mới của tukiItems)
├── cache/                                # Session cookie web cũ (legacy-session-cookies.json)
├── checkpoints/                          # Bảng ánh xạ ID & cache dùng chung giữa các module (ignored by Git)
│   ├── productCategories-checkpoint.json
│   ├── productBrands-checkpoint.json
│   ├── products-checkpoint.json
│   ├── newCategories-checkpoint.json
│   ├── news-checkpoint.json
│   ├── tukiItems-checkpoint.json
│   └── media-checkpoint.json
├── data/                                 # Dữ liệu JSON trung gian, checkpoint & báo cáo theo từng module (ignored by Git)
│   ├── products/                         # legacy-products.json, legacy-products-enriched.json, wp-products.json, products-diff.json, variations-checkpoint.json, push-checkpoint.json
│   ├── productCategories/
│   ├── productBrands/
│   ├── newCategories/                    # legacy-newCategories.json, wp-newCategories.json, newCategories-diff.json, push-checkpoint.json
│   ├── news/                             # legacy-news.json, wp-news.json, news-diff.json, push-checkpoint.json
│   ├── tukiItems/                        # tonghop-raw.json, tuki-items-transformed.json, wp-tukiItems.json, tukiItems-diff.json, push-checkpoint.json
│   └── tukiReconcile/                    # merged-catalog.json, tuki-variation-matches.json, tuki-reconcile-report.json, tuki-reconcile-YYYY-MM-DD_HH-mm-ss.xlsx
├── logs/                                 # Log chi tiết có màu theo từng module & logs/errors.log chung
└── src/
    ├── config/
    │   └── env.js                        # Nạp .env, danh sách 7 module, alias module, đường dẫn SHARED_FILES/PRODUCT_FILES/TUKI_ITEM_FILES/TUKI_RECONCILE_FILES & giới hạn pipeline
    ├── core/
    │   ├── cli.js                        # Parse CLI args (--module, --step, --source, --export, --min-score, --dry-run, --mode, --id, --limit, --concurrency, --force, --reset, --reset-variations, --reset-push, --debug-payload, --skip-meta, --help/-h)
    │   ├── logger.js                     # Ghi log màu có đo thời gian thực thi & lưu file vào logs/<module>/ + logs/errors.log
    │   ├── retry.js                      # Cơ chế thử lại tự động (exponential backoff)
    │   └── transform.js                  # Chuẩn hóa HTML, slug, số, formatDuration & ghi JSON atomic
    ├── services/
    │   ├── legacy-http.js                # Quản lý session cookie & gọi API POST phân trang từ web cũ
    │   ├── wp-graphql.js                 # Xác thực JWT/App Password, gọi WPGraphQL & lookup taxonomy
    │   └── media-sync.js                 # Tải ảnh nội dung/danh mục/ảnh đại diện bài viết từ web cũ -> upload lên WP Media Library (/wp/v2/media)
    └── modules/                          # 7 module độc lập (6 module đồng bộ + 1 module đối soát cục bộ)
        ├── productCategories/            # 1. Danh mục sản phẩm (4 bước: 01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        │   ├── index.js
        │   ├── product-category-client.js
        │   ├── product-category-mapper.js
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-fetch-wp.js
        │       ├── 03-diff.js
        │       └── 04-push-wp.js
        ├── productBrands/                # 2. Thương hiệu sản phẩm (4 bước: 01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        │   ├── index.js
        │   ├── product-brand-client.js
        │   ├── product-brand-mapper.js
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-fetch-wp.js
        │       ├── 03-diff.js
        │       └── 04-push-wp.js
        ├── products/                     # 3. Sản phẩm & biến thể (5 bước: 01-fetch-legacy -> 02-enrich-variations -> 03-fetch-wp -> 04-diff -> 05-push-wp)
        │   ├── index.js
        │   ├── product-client.js         # Hỗ trợ truy vấn light/full, MAX_WP_BATCH_SIZE=100, adaptive pagination & chống overload/timeout
        │   ├── product-mapper.js         # Hỗ trợ LIGHT_META_GROUPS (info, description, sizes, colors) & resolveChangedMetaGroups
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-enrich-variations.js # Cache variations-checkpoint.json + applyFallbackPricesFromVariations
        │       ├── 03-fetch-wp.js        # Hỗ trợ fetchMode (light mặc định, full khi --force) & dedupeNodes
        │       ├── 04-diff.js            # Hỗ trợ fetchMode, tukiCode, kho, thumbnail & chuẩn hóa diff sizes/colors/files
        │       └── 05-push-wp.js
        ├── newCategories/                # 4. Danh mục tin tức (4 bước: 01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        │   ├── index.js
        │   ├── new-category-client.js
        │   ├── new-category-mapper.js
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-fetch-wp.js
        │       ├── 03-diff.js
        │       └── 04-push-wp.js
        ├── news/                         # 5. Bài viết / tin tức (4 bước: 01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        │   ├── index.js
        │   ├── news-client.js
        │   ├── news-mapper.js
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-fetch-wp.js
        │       ├── 03-diff.js
        │       └── 04-push-wp.js
        ├── tukiItems/                    # 6. Dữ liệu kho Tuki (5 bước: 01-fetch-sheet -> 02-transform -> 03-fetch-wp -> 04-diff -> 05-push-wp)
        │   ├── index.js
        │   ├── tuki-client.js            # Đọc file Excel cục bộ (XLSX.readFile) hoặc Google Sheets /export?format=xlsx
        │   ├── tuki-mapper.js            # Chuẩn hóa số VN/US, detectDemoCode (/^(DM|FG)/i), loại dòng tổng
        │   └── steps/
        │       ├── 01-fetch-sheet.js
        │       ├── 02-transform.js       # Tách nhóm hàng, khử trùng theo maHang, đếm demo/Shopee/TikTok
        │       ├── 03-fetch-wp.js        # single-ma-hang | batch-where-ma-hangs (<=200) | full-pagination
        │       ├── 04-diff.js            # So sánh title, status, info (bỏ qua lastSyncedAt), shopee1, tiktok
        │       └── 05-push-wp.js         # resolveCreateQueueDuplicates, DEFERRED_STABILIZE_MIN_MS=15000, bảo toàn link khi cập nhật thường
        └── tukiReconcile/                # 7. Đối soát kho Tuki & biến thể sản phẩm cục bộ (4 bước: 01-load-local -> 02-match-variations -> 03-reconcile-stock -> 04-report-export)
            ├── index.js                  # Điều phối pipeline cục bộ (không ghi dữ liệu lên WordPress, không nằm trong index.js all)
            ├── variant-matcher.js        # Bộ khớp biến thể size/color nâng cao (chuẩn hóa VN, placeholder/status, model qualifiers, màu/size/trở kháng/điện áp/công suất/platform, chấm điểm ứng viên)
            └── steps/
                ├── 01-load-local.js      # Đọc tuki-items-transformed.json + legacy-products-enriched.json + variations-checkpoint.json -> merged-catalog.json
                ├── 02-match-variations.js # Ghép auto_matched / needs_review / unmatched theo minScore, ghi nhận duplicateTargetCodes -> tuki-variation-matches.json
                ├── 03-reconcile-stock.js # Đối soát tồn kho 3 cấp (size / color / product_level) -> 5 trạng thái khớp/lệch
                └── 04-report-export.js   # Xuất JSON (tuki-reconcile-report.json) & tùy chọn Excel .xlsx (4 sheets)
```

#### Danh sách bước (`--step`) & Alias CLI đã xác minh (`src/core/cli.js` & `src/config/env.js`)

| Module | Các bước (`--step=...`) | Alias CLI hỗ trợ | Chạy trong `all`? |
| :--- | :--- | :--- | :--- |
| `productCategories` | `all`, `fetch`, `wp`, `diff`, `push` | `productcategories`, `product-categories`, `categories` | Có (#1) |
| `productBrands` | `all`, `fetch`, `wp`, `diff`, `push` | `productbrands`, `product-brands`, `brands` | Có (#2) |
| `products` | `all`, `legacy`, `fetch`, `variations`, `wp`, `diff`, `push` | `products`, `product` | Có (#3) |
| `newCategories` | `all`, `fetch`, `wp`, `diff`, `push` | `newcategories`, `new-categories`, `newscategories`, `news-categories` | Có (#4) |
| `news` | `all`, `fetch`, `wp`, `diff`, `push` | `news` | Có (#5) |
| `tukiItems` | `all`, `fetch`, `transform`, `wp`, `diff`, `push` | `tukiitems`, `tuki-items`, `tukiitem`, `tuki-item`, `tuki` | Có (#6, tự bỏ qua nếu thiếu cả `TUKI_SHEET_ID` và `TUKI_SHEET_FILE`) |
| `tukiReconcile` | `all`, `load`, `match`, `reconcile`, `report` | `tukireconcile`, `tuki-reconcile`, `reconcile`, `doisoat`, `doi-soat` | **Không** (chạy độc lập) |

#### npm scripts trong `server/package.json`

* Chung: `start`, `help`
* Đồng bộ: `sync:all`, `sync:all:dry`, `sync:products`, `sync:products:dry`, `sync:productCategories`, `sync:productCategories:dry`, `sync:productBrands`, `sync:productBrands:dry`, `sync:newCategories`, `sync:newCategories:dry`, `sync:news`, `sync:news:dry`, `sync:tukiItems`, `sync:tukiItems:dry`
* Đối soát cục bộ: `reconcile:tuki` (`node index.js tukiReconcile`), `reconcile:tuki:xlsx` (`node index.js tukiReconcile --export=xlsx`)

#### Tham số CLI mới / quan trọng trong `src/core/cli.js`

* `--module=<tên>`: chỉ định module (tương đương tham số vị trí đầu tiên).
* `--step=<bước>`: chạy riêng 1 bước theo bảng trên (`fetch` của `products` gồm `legacy + variations + wp`).
* `--source=local`: *(tukiReconcile)* nguồn dữ liệu đối soát (hiện chỉ hỗ trợ `local`).
* `--export=xlsx`: *(tukiReconcile)* xuất thêm báo cáo Excel (nhận cả alias `excel` -> `xlsx`).
* `--min-score=<0..1>`: *(tukiReconcile)* ngưỡng điểm tự động ghép cặp biến thể (mặc định `0.78`).
* `--concurrency=<1..50>`: *(products)* giới hạn số luồng song song tải biến thể (`MAX_CONCURRENCY = 50`).
* `--force`: *(products)* chuyển sang `fetchMode=full`, đối chiếu và ghi đè thêm `content`, `contentKt`, `google`, `images`, `attributes`; các module khác ép cập nhật lại bản ghi.
* `--dry-run`, `--mode=create|update`, `--id=<legacyId|ma_hang>`, `--limit=<số>`, `--reset`, `--reset-variations`, `--reset-push`, `--debug-payload`, `--skip-meta`, `--help`/`-h`.

### C. Chi tiết `backend/` (`tieuquetuu/fitgear-cms`)

> **Lưu ý kiểm chứng:** Chưa có snapshot mới của repo `tieuquetuu/fitgear-cms` trong lượt cập nhật này; nội dung mục này giữ nguyên theo cấu trúc đã xác minh trước đó. Nếu có chỉnh sửa mới ở `ProductIdTypeExtension.php`, `ProductMutationExtension.php`, `ProductWhereExtension.php` hoặc plugin/ACF, cần đối chiếu bổ sung khi đính kèm repo `fitgear-cms`.

Hệ thống quản trị nội dung và API GraphQL cho FitgearShop, vận hành trên WordPress, WooCommerce, Advanced Custom Fields (ACF), Custom Post Type UI (CPT UI) và WPGraphQL / WooGraphQL.

#### Yêu cầu kỹ thuật

* **PHP:** `>= 8.3` (`declare(strict_types=1)`, typed class constants, first-class callables)
* **WordPress:** `>= 6.4`
* **Plugins bắt buộc:**
    * WooCommerce
    * Advanced Custom Fields (ACF)
    * Custom Post Type UI (CPT UI)
    * WPGraphQL
    * WPGraphQL for ACF
    * WPGraphQL WooCommerce (WooGraphQL)
    * Fitgear Custom Plugin (`custom-plugin`)

#### Cấu trúc Theme & Plugin (`wp-content/`)

```text
backend/
├── README.md                                       # Tài liệu kỹ thuật & hướng dẫn API GraphQL của CMS
└── wp-content/
    ├── themes/
    │   └── custom-theme/                           # Theme tối giản cho Headless WordPress
    │       ├── functions.php
    │       ├── screenshot.png
    │       └── style.css
    └── plugins/
        └── custom-plugin/                          # Fitgear Custom Plugin (v1.1.0)
            ├── config/
            │   ├── acf-fields.json                 # Export 6 nhóm trường ACF
            │   └── cpt.json                        # Export Custom Post Type tuki_item
            ├── src/
            │   ├── Plugin.php                      # Điều phối đăng ký toàn bộ 18 extension GraphQL
            │   ├── Support/
            │   │   ├── InputSanitizer.php          # Chuẩn hóa & validate dữ liệu đầu vào GraphQL
            │   │   ├── TermGraphqlHelper.php       # Fallback resolver wp_termmeta, meta_query & tra cứu Legacy ID (Taxonomy)
            │   │   └── PostGraphqlHelper.php       # Fallback resolver wp_postmeta, meta_query & tra cứu/kiểm tra trùng Unique Meta (Post/CPT)
            │   └── GraphQL/
            │       ├── Category/                   # Danh mục bài viết (category -> fitgearLegacyNewCategoryMeta)
            │       │   ├── NewCategoryIdTypeExtension.php
            │       │   ├── NewCategoryMutationExtension.php
            │       │   └── NewCategoryWhereExtension.php
            │       ├── Post/                       # Bài viết / tin tức (post -> image: PostImageInput + fitgearLegacyNewMeta)
            │       │   ├── NewIdTypeExtension.php
            │       │   ├── NewMutationExtension.php
            │       │   └── NewWhereExtension.php
            │       ├── Product/                    # Sản phẩm WooCommerce (product -> fitgearLegacyProductMeta + brands: [Int])
            │       │   ├── ProductIdTypeExtension.php
            │       │   ├── ProductMutationExtension.php
            │       │   └── ProductWhereExtension.php
            │       ├── ProductBrand/               # Thương hiệu (product_brand -> fitgearLegacyProductBrandMeta + ProductBrandImageInput)
            │       │   ├── BrandIdTypeExtension.php
            │       │   ├── BrandMutationExtension.php
            │       │   └── BrandWhereExtension.php
            │       ├── ProductCategory/            # Danh mục sản phẩm (product_cat -> fitgear9yMnTm4NSzvG9rrwjM2ec8xZgh1cafXH8 + ProductCategoryImageInput)
            │       │   ├── CategoryIdTypeExtension.php
            │       │   ├── CategoryMutationExtension.php
            │       │   └── CategoryWhereExtension.php
            │       └── TukiItem/                   # Mã hàng kho Tuki (tuki_item -> fitgearTukiItemMeta)
            │           ├── TukiItemIdTypeExtension.php
            │           ├── TukiItemMutationExtension.php
            │           └── TukiItemWhereExtension.php
            └── index.php
```

#### Kiến trúc Backend CMS & Plugin mở rộng WPGraphQL (`backend/wp-content/plugins/custom-plugin`)

* **Chuẩn kỹ thuật:** PHP `>= 8.3` (`declare(strict_types=1)`, typed class constants), tự động nạp lớp theo chuẩn PSR-4 (`Fitgear\Cms\` -> `src/`).
* **Cấu hình lưu trữ (`config/`):**
    * `acf-fields.json`: Định nghĩa đầy đủ **6 nhóm trường ACF**:
        1. `Fitgear Legacy New Category Meta` (`group_6b1b20c0a0001` -> `fitgearLegacyNewCategoryMeta`, taxonomy `category`)
        2. `Fitgear Legacy New Meta` (`group_6b1c30a0b0001` -> `fitgearLegacyNewMeta`, post type `post`)
        3. `Fitgear Legacy Product Brand Meta` (`group_6b0b8a2609179` -> `fitgearLegacyProductBrandMeta`, taxonomy `product_brand`)
        4. `Fitgear Legacy Product Category Meta` (`group_6b0b930bd208e` -> `fitgear9yMnTm4NSzvG9rrwjM2ec8xZgh1cafXH8`, taxonomy `product_cat`)
        5. `Fitgear Legacy Product Meta` (`group_6b0435c2d7e0a` -> `fitgearLegacyProductMeta`, post type `product`)
        6. `Fitgear Tuki Item Meta` (`group_6b10a1c0d1001` -> `fitgearTukiItemMeta`, post type `tuki_item`)
    * `cpt.json`: Định nghĩa Custom Post Type `tuki_item` (Mã hàng kho Tuki).
* **Lớp tiện ích dùng chung (`src/Support/`):**
    * `InputSanitizer`: Chuẩn hóa các trường Radio nhị phân về `"0"` / `"1"`, kiểm tra định dạng URL/mã màu Hex, làm sạch chuỗi văn bản/textarea/HTML (`wp_kses_post`) và mảng điều kiện lọc.
    * `TermGraphqlHelper`: Fallback resolver đọc trực tiếp `wp_termmeta`, xây dựng `meta_query` chuẩn và tra cứu `term_id` theo ID hệ thống cũ.
    * `PostGraphqlHelper`: Fallback resolver đọc trực tiếp `wp_postmeta`, xây dựng `meta_query` và tra cứu/kiểm tra tính duy nhất cho meta key trên post type (`post`, `product`, `tuki_item`).
* **6 Module GraphQL (`src/GraphQL/`):**
    1. `Category/`: `CategoryIdType.LEGACY_NEW_CATEGORY_ID`, `createCategory`/`updateCategory` kèm `fitgearLegacyNewCategoryMeta` (unique `fg_info_id`), `where.fitgearLegacyNewCategoryMeta`.
    2. `Post/`: `PostIdType.LEGACY_NEW_ID`, `image: PostImageInput` (gán attachment `id`, sideload chống trùng qua `_fitgear_source_url`, `id: 0` hoặc `null` để gỡ Featured Image), `fitgearLegacyNewMeta` và `where.fitgearLegacyNewMeta` (`include`, `exclude`, `published`, `categoryId`, `userId`, `key`, `search`).
    3. `ProductBrand/`: `ProductBrandIdType.LEGACY_BRAND_ID`, `fitgearLegacyProductBrandMeta`, `image: ProductBrandImageInput`, fallback `ProductBrand.image` ở priority `99` trên `graphql_ProductBrand_fields`.
    4. `ProductCategory/`: `ProductCategoryIdType.LEGACY_CATEGORY_ID`, `fitgear9yMnTm4NSzvG9rrwjM2ec8xZgh1cafXH8`, `image: ProductCategoryImageInput`, fallback `ProductCategory.image` ở priority `99` trên `graphql_ProductCategory_fields`, bộ lọc `where` (`type`, `published`, `home`, `isSale`).
    5. `Product/`: `ProductIdType.LEGACY_PRODUCT_ID`, `fitgearLegacyProductMeta` (gồm repeater `sizes`, `colors` + nested `files`), `brands: [Int]` (validate tồn tại trong `product_brand`, `wp_set_object_terms`), bộ lọc `where` (gồm `tukiCode`).
    6. `TukiItem/`: `TukiItemIdType.MA_HANG`, quản lý mã hàng kho Tuki và kênh bán (`info`, `shopee1`, `tiktok`), bộ lọc `where`.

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

## 3. Luồng Dữ liệu, Kết nối Mạng & Điểm Lệch Cấu hình

### 3.1. Phân giải tên miền nội bộ (`hosts` + Docker Network Alias)
* Windows `hosts` trỏ `fitgearshop.local`, `api.fitgearshop.local`, `fitgearshopcms.local` về `127.0.0.1` (qua Nginx Proxy Manager).
* Trong Docker network `npm_proxy_network`, container `fitgear-wp` được gán alias `fitgearshopcms.local` để `fitgear-manage` và `fitgear-app` gọi trực tiếp `http://fitgearshopcms.local/graphql` nội bộ.
* `GRAPHQL_JWT_AUTH_SECRET_KEY` trong `fitgear-wp` được đồng bộ từ `SYNC_SECRET_TOKEN` (bọc nháy đơn `'...'` trong `.env` gốc để bảo toàn ký tự `$`).

### 3.2. Luồng Đồng bộ (`fitgear-manage` -> `fitgear-wp`)
* Chế độ `node index.js all` thực thi theo thứ tự phụ thuộc:
    1. `productCategories`
    2. `productBrands`
    3. `products`
    4. `newCategories`
    5. `news`
    6. `tukiItems` *(tự động bỏ qua nếu chưa cấu hình `TUKI_SHEET_ID` hoặc `TUKI_SHEET_FILE`)*
* Giao tiếp qua `http://fitgearshopcms.local/graphql` và REST Media `http://fitgearshopcms.local/wp-json/wp/v2/media`.
* Riêng `tukiReconcile` chạy **cục bộ** (không gọi WordPress, không nằm trong `all`), đọc dữ liệu JSON từ `data/tukiItems/tuki-items-transformed.json`, `data/products/legacy-products-enriched.json` và `data/products/variations-checkpoint.json`.

### 3.3. Luồng Hiển thị & Real-time (`fitgear-wp` & `fitgear-manage` <-> `fitgear-app`)
* Server-side (SSR/ISR) của `fitgear-app` gọi `WP_INTERNAL_GRAPHQL_URL=http://fitgearshopcms.local/graphql`.
* Client-side gọi `NEXT_PUBLIC_WP_GRAPHQL_URL=${CMS_URL}/graphql` (`http://fitgearshopcms.local/graphql`) và kết nối Socket.IO tới `NEXT_PUBLIC_SOCKET_URL=${API_URL}` (`http://api.fitgearshop.local`).

### 3.4. Điểm lệch cấu hình phát hiện giữa các file (cần lưu ý / dọn dẹp)

| Mục | `fitgear/.env.example` | `server/.env.example` | `server/src/config/env.js` (mặc định) | `server/README.md` / `docker-compose.yml` |
| :--- | :--- | :--- | :--- | :--- |
| Domain local | `fitgear.local`, `fitgearcms.local`, `api.fitgear.local` | *(không khai báo)* | `http://fitgearshopcms.local/graphql` | `fitgearshop.local`, `fitgearshopcms.local`, `api.fitgearshop.local` |
| `LEGACY_PRODUCT_CATEGORIES_ENDPOINT` | `/category/getProductTypeTree` | `/category/getProductTypeTree` | `/category/getProductTypeTree` | `server/README.md` ghi `/category/getProductTypeRoot` |
| `LEGACY_NEW_CATEGORIES_ENDPOINT` | `/combobox/getNewsCategory?type=all` | `/category/getNewsTypeRoot` | `/combobox/getNewsCategory?type=all` | `server/README.md` ghi `/category/getNewsTypeRoot` |
| `TUKI_SHEET_ID` / `TUKI_SHEET_NAME` / `TUKI_SHEET_FILE` | **Thiếu** | Có (`TUKI_SHEET_NAME` trống) | `TUKI_SHEET_NAME` mặc định `'TONGHOP'` | Block comment `fitgear-manage` trong `docker-compose.yml` **chưa truyền** 3 biến này |
| `VARIATION_CONCURRENCY` | `5` | `10` | `5` | `server/README.md` ghi `10` |
| Tên file trung gian `tukiItems` | — | — | `tonghop-raw.json`, `tuki-items-transformed.json` | `server/README.md` còn ghi `sheet-tukiItems.json`, `transformed-tukiItems.json` |

## 4. Trạng thái Hiện tại & Kế hoạch Tiếp theo (Roadmap)

### Đã hoàn thành

* [x] Chuẩn hóa toàn bộ 4 repository sang thuật toán băm **SHA-256** và liên kết 3 submodules (`backend`, `frontend`, `server`) vào root repo `tieuquetuu/fitgear`.
* [x] Hoàn thiện cấu hình hạ tầng gốc (`docker-compose.yml`, `docker/wordpress/uploads.ini`, `.env.example`, `.gitmodules`, `README.md`), bật bind-mount `custom-theme`, `custom-plugin` và `uploads` cho `fitgear-wp` cùng `GRAPHQL_JWT_AUTH_SECRET_KEY`.
* [x] Hoàn thiện toàn bộ **6 module mở rộng WPGraphQL & ACF** trong `backend/wp-content/plugins/custom-plugin` (`Category`, `Post` kèm `PostImageInput`, `Product` kèm input `brands: [Int]`, `ProductBrand` kèm `ProductBrandImageInput`, `ProductCategory` kèm `ProductCategoryImageInput`, `TukiItem`) kèm `config/acf-fields.json` và `config/cpt.json`.
* [x] Thiết kế xong core sync engine trong `server` (`fitgear-manage`) trên **Node.js `>= 26.0.0`** với **6 module đồng bộ** (`productCategories`, `productBrands`, `products`, `newCategories`, `news`, `tukiItems`) + **1 module đối soát cục bộ** (`tukiReconcile`), hỗ trợ log màu, đo thời gian và bộ cờ CLI đầy đủ.
* [x] Kiểm thử và đồng bộ thành công 2 module taxonomy nền tảng: **`productBrands`** (105 thương hiệu) và toàn bộ cây phân cấp **`productCategories`** (`/files/category/`) từ `fitgearshop.vn` sang `fitgear-cms`.
* [x] Hoàn thiện & nâng cấp module **`products`** trong `server/` (`fitgear-manage`) với pipeline 5 bước (`01-fetch-legacy` -> `02-enrich-variations` -> `03-fetch-wp` -> `04-diff` -> `05-push-wp`):
    * Tải biến thể song song (`sizes`, `colors`, `files`) có cache `variations-checkpoint.json` và fallback giá từ biến thể (`applyFallbackPricesFromVariations`).
    * Truy vấn WPGraphQL hai chế độ **light / full** (`fetchMode=light` mặc định, `fetchMode=full` khi `--force`), hỗ trợ `single-legacy-id`, `batch-where-legacy-ids` (`MAX_WP_BATCH_SIZE = 100`), `full-pagination` và tự xử lý overload/timeout (`isOverloadOrTimeoutError`, `fetchConnectionAllPages`).
    * Ánh xạ `categories`, `brands`, parse bảng thông số HTML, `LIGHT_META_GROUPS` (`info`, `description`, `sizes`, `colors`), đối chiếu thêm `tukiCode`, `kho`, `thumbnail`, chuẩn hóa diff `sizes`/`colors`/`files`, bảo vệ mô tả biên tập trên WP Admin khi không có `--force`, chống tạo trùng và resume qua `push-checkpoint.json`.
* [x] Hoàn thiện & kiểm thử thành công module **`newCategories`** (pipeline 4 bước, 20 trường có tiền tố `_`, sắp xếp topo cha – con, lookup `LEGACY_NEW_CATEGORY_ID`, upload ảnh `/files/category/` và xuất `checkpoints/newCategories-checkpoint.json`).
* [x] Hoàn thiện & kiểm thử thành công module **`news`** (pipeline 4 bước từ `/post/getNews`, map chuyên mục từ checkpoint/fallback GraphQL, tách `tags` từ `_google_keywords`, chuẩn hóa ngày `YYYY/MM/DD`, đồng bộ ảnh nội dung & ảnh đại diện qua `PostImageInput`, bảo vệ tiêu đề/nội dung biên tập khi không có `--force`).
* [x] Hoàn thiện & kiểm thử thành công module **`tukiItems`** (pipeline 5 bước):
    * Đọc dữ liệu bằng thư viện `xlsx` từ file cục bộ (`TUKI_SHEET_FILE`) hoặc Google Sheets public qua `/export?format=xlsx` (`TUKI_SHEET_ID`, sheet mặc định `TONGHOP`), lưu ra `data/tukiItems/tonghop-raw.json` và `data/tukiItems/tuki-items-transformed.json`.
    * Phát hiện dòng tiêu đề nhóm hàng, bỏ qua dòng tổng/thiếu mã hàng (cột E), khử trùng theo `maHang`, chuẩn hóa số VN/US, gắn cờ `isDemoCode` cho mã bắt đầu bằng `DM`/`FG`, đếm mã liên kết Shopee/TikTok.
    * Truy vấn WP theo 3 chiến lược (`single-ma-hang`, `batch-where-ma-hangs` <= 200, `full-pagination`); diff `title`, `status`, `info` (bỏ qua `lastSyncedAt`), `shopee1`, `tiktok`.
    * Đẩy dữ liệu có `resolveCreateQueueDuplicates`, cơ chế ổn định hóa deferred (`DEFERRED_STABILIZE_MIN_MS = 15000`), nhận diện `isUncertainCreateTimeoutError`, bảo toàn `link` khi cập nhật thường và lưu tiến độ resume qua `push-checkpoint.json` & `checkpoints/tukiItems-checkpoint.json`.
* [x] Hoàn thiện module đối soát cục bộ **`tukiReconcile`** (pipeline 4 bước, không ghi lên WordPress):
    * `01-load-local.js`: Đọc `tuki-items-transformed.json`, `legacy-products-enriched.json` và `variations-checkpoint.json`; gộp biến thể `sizes`/`colors` mới nhất, xử lý cả mã thương mại lẫn mã demo (`DM*`/`FG*`), xuất `data/tukiReconcile/merged-catalog.json`.
    * `02-match-variations.js` + `variant-matcher.js` (1.365 dòng): Khớp biến thể `size`/`color` dựa trên chuẩn hóa tiếng Việt không dấu, lọc nhãn mặc định/placeholder (`nguyen seal`, `fullbox`, `likenew`, `used`, `demo`, `open box`, `nobox`...), tách `MODEL_QUALIFIER_WORDS` (`encore`, `se`, `limited`, `pro`, `plus`, `max`, `mini`, `ultra`, `anc`, `wireless`, `2-9`, `mk1-mk5`...), phân loại thiết bị/phụ kiện (`PRODUCT_KIND_RULES`), tách gợi ý màu (`COLOR_PHRASE_RULES`) và thông số kỹ thuật (`SIZE_SPEC_PATTERNS`, `classifySizeCategory`: `impedance`, `plug_mm`, `length`, `voltage`, `power`, `capacity`, `platform` PlayStation/Xbox/Switch, `connector`), ưu tiên biến thể có tồn kho/giá hoạt động; phân loại `auto_matched` / `needs_review` / `unmatched` theo `--min-score` (mặc định `0.78`) và ghi nhận `duplicateTargetCodes` hợp lệ khi nhiều mã Tuki dùng chung 1 biến thể đích.
    * `03-reconcile-stock.js`: Đối soát tồn kho trên nhóm `auto_matched` qua 3 cấp (`size` / `color` / `product_level`), phân loại 5 trạng thái (`MATCH_IN_STOCK`, `MATCH_OUT_OF_STOCK`, `MISMATCH_TUKI_HAS_WEB_OOS`, `MISMATCH_TUKI_OOS_WEB_HAS`, `MISMATCH_QTY` kèm `stockDelta`).
    * `04-report-export.js`: Xuất `data/tukiReconcile/tuki-reconcile-report.json` và tùy chọn `--export=xlsx` tạo file `data/tukiReconcile/tuki-reconcile-YYYY-MM-DD_HH-mm-ss.xlsx` gồm 4 sheet (`Tong_Quan`, `Lech_Ton_Kho`, `Da_Ghep_Cap`, `Can_Duyet_Va_Chua_Khop` kèm Top 3 gợi ý).

### Đang triển khai / Cần làm tiếp

* [ ] **Đồng bộ lại tài liệu & `.env.example`:** Cập nhật `fitgear/.env.example` (domain `fitgearshop*`, thêm `TUKI_SHEET_*`, đồng nhất `LEGACY_NEW_CATEGORIES_ENDPOINT` & `VARIATION_CONCURRENCY`), cập nhật `server/README.md` (bổ sung `tukiReconcile`, sửa tên file `tonghop-raw.json` / `tuki-items-transformed.json` và endpoint `productCategories`), bổ sung `TUKI_SHEET_*` vào block `fitgear-manage` trong `docker-compose.yml`.
* [ ] **Kiểm chứng & cập nhật mục `backend/` (`fitgear-cms`):** Đính kèm repo `tieuquetuu/fitgear-cms` ở lượt sau để rà soát các cập nhật mới nhất trong `ProductIdTypeExtension.php`, `ProductMutationExtension.php`, `ProductWhereExtension.php` và các plugin/ACF còn lại.
* [ ] **Chạy đồng bộ & đối soát thực tế dữ liệu toàn hệ thống:** `node index.js all` -> `node index.js tukiReconcile --export=xlsx` để rà soát lệch tồn kho và các mã `needs_review` / `unmatched`.
* [ ] **Tạo `Dockerfile` & bọc Express.js + Socket.IO cho `server` (`fitgear-manage`):** Mở API điều khiển sync/reconcile (`POST /api/sync/:module`), stream log real-time qua Socket.IO và bỏ comment service `fitgear-manage` trong `docker-compose.yml`.
* [ ] **Khởi tạo source Next.js & `Dockerfile` cho `frontend` (`fitgear-app`):** Dựng Next.js App Router, cấu hình `next.config.mjs`, GraphQL client, Socket.IO client và bỏ comment service `fitgear-app` trong `docker-compose.yml`.

## 5. Quy tắc Đồng bộ Ngữ cảnh với AI

* Sau khi `git push` cả repo con lẫn repo gốc, đính kèm lại repository `tieuquetuu/fitgear` (kèm repo con đang làm việc: `tieuquetuu/fitgear-manage`, `tieuquetuu/fitgear-cms`, hoặc `tieuquetuu/fitgear-app`) ở lượt chat tiếp theo để AI đọc bản chụp commit mới nhất cùng file `PROJECT_CONTEXT.md` này.