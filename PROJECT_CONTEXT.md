# PROJECT CONTEXT: FITGEAR E-COMMERCE & SYNC SYSTEM

Tài liệu này đóng vai trò là "bộ nhớ trung tâm" lưu trữ kiến trúc, cấu trúc thư mục thực tế, cấu hình mạng/domain và trạng thái phát triển của dự án **Fitgear** (`tieuquetuu/fitgear`).

## 1. Tổng quan Hệ thống & Hạ tầng Docker

Hệ thống vận hành theo mô hình **Headless E-Commerce** kết hợp **Sync Engine**, toàn bộ container giao tiếp nội bộ và qua Nginx Proxy Manager trên mạng dùng chung **`npm_proxy_network`**.

| Thành phần | Repo / Thư mục | Container Name | Domain Local | Công nghệ cốt lõi | Vai trò chính | 
| ----- | ----- | ----- | ----- | ----- | ----- | 
| **Backend (CMS)** | `fitgear-cms` (`backend/`) | `fitgear-wp` & `fitgear-db` | `http://fitgearshopcms.local` (alias nội bộ: `fitgearshopcms.local`) | WordPress (`latest`), MariaDB 10.11, WooCommerce, WPGraphQL, WooGraphQL, ACF, CPT UI, Fitgear Custom Plugin | Lưu trữ sản phẩm, biến thể, thương hiệu, danh mục, tin tức, tồn kho Tuki và cung cấp GraphQL API. | 
| **Server (Sync/API)** | `fitgear-manage` (`server/`) | `fitgear-manage` | `http://api.fitgearshop.local` | Node.js `>= 26.0.0`, Express.js, Socket.IO, GraphQL Client | Đồng bộ dữ liệu từ web cũ (`fitgearshop.vn`) và kho Tuki sang WordPress theo pipeline; phát tiến độ real-time. | 
| **Frontend (Web)** | `fitgear-app` (`frontend/`) | `fitgear-app` | `http://fitgearshop.local` | Next.js (App Router, TypeScript, Tailwind CSS), Socket.IO Client | Giao diện người dùng cuối & dashboard theo dõi đồng bộ, lấy dữ liệu qua WPGraphQL/WooGraphQL. | 

## 2. Cấu trúc Thư mục Thực tế

### A. Tổng thể Workspace (`fitgear/`)

```text
fitgear/                              # Root repo: tieuquetuu/fitgear (SHA-256)
├── backend/                          # Git Submodule -> tieuquetuu/fitgear-cms
├── server/                           # Git Submodule -> tieuquetuu/fitgear-manage
├── frontend/                         # Git Submodule -> tieuquetuu/fitgear-app
├── docker/
│   └── wordpress/
│       └── uploads.ini               # Cấu hình PHP (memory_limit=4096M, upload_max_filesize=2048M)
├── docker-compose.yml                # Điều phối toàn bộ stack chung mạng npm_proxy_network (truyền GRAPHQL_JWT_AUTH_SECRET_KEY)
├── .env                              # Biến môi trường hệ thống (dùng nháy đơn '...' cho SYNC_SECRET_TOKEN, không commit)
├── .env.example                      # Mẫu biến môi trường
├── .gitmodules                       # Khai báo 3 submodules (backend, frontend, server)
├── .gitignore
├── PROJECT_CONTEXT.md                # Tài liệu ngữ cảnh dự án (file này)
└── README.md                         # Hướng dẫn cài đặt & vận hành
```

### B. Chi tiết `server/` (`tieuquetuu/fitgear-manage`)

Kiến trúc **Modular Pipeline** thực thi ETL (Extract - Transform - Load) từ `fitgearshop.vn` và Google Sheets/Excel kho Tuki sang WordPress trên runtime **Node.js `>= 26.0.0`**:

```text
server/
├── index.js                              # Entry point CLI điều phối các modules & chế độ all
├── package.json                          # Khai báo engines.node >= 26.0.0 & npm scripts
├── .nvmrc                                # Khóa phiên bản Node.js 26
├── .env.example
├── .gitignore
├── README.md
├── cache/                                # Session cookie web cũ (legacy-session-cookies.json)
├── checkpoints/                          # Bảng ánh xạ ID & cache dùng chung giữa các module (ignored by Git)
│   ├── productCategories-checkpoint.json
│   ├── productBrands-checkpoint.json
│   ├── products-checkpoint.json
│   ├── newCategories-checkpoint.json
│   ├── news-checkpoint.json
│   ├── tukiItems-checkpoint.json
│   └── media-checkpoint.json
├── data/                                 # Dữ liệu JSON trung gian & checkpoint chi tiết theo từng module (ignored by Git)
│   ├── products/                         # legacy-products.json, legacy-products-enriched.json, wp-products.json, products-diff.json, variations-checkpoint.json, push-checkpoint.json
│   ├── productCategories/
│   ├── productBrands/
│   ├── newCategories/                    # legacy-newCategories.json, wp-newCategories.json, newCategories-diff.json, push-checkpoint.json
│   ├── news/                             # legacy-news.json, wp-news.json, news-diff.json, push-checkpoint.json
│   └── tukiItems/                        # sheet-tukiItems.json, transformed-tukiItems.json, wp-tukiItems.json, tukiItems-diff.json, push-checkpoint.json
├── logs/                                 # Log chi tiết có màu theo từng module & logs/errors.log chung
└── src/
    ├── config/
    │   └── env.js                        # Nạp .env, alias module & đường dẫn cache/checkpoints/data/logs
    ├── core/
    │   ├── cli.js                        # Parse tham số CLI (--step, --dry-run, --mode, --id, --limit, --concurrency, --force, --reset, --reset-variations, --reset-push, --debug-payload, --skip-meta)
    │   ├── logger.js                     # Ghi log màu có đo thời gian thực thi & lưu file vào logs/<module>/ + logs/errors.log
    │   ├── retry.js                      # Cơ chế thử lại tự động (exponential backoff)
    │   └── transform.js                  # Chuẩn hóa HTML, slug, số, formatDuration & ghi JSON atomic
    ├── services/
    │   ├── legacy-http.js                # Quản lý session cookie & gọi API POST phân trang từ web cũ
    │   ├── wp-graphql.js                 # Xác thực JWT/App Password, gọi WPGraphQL & lookup taxonomy
    │   └── media-sync.js                 # Tải ảnh nội dung/danh mục/ảnh đại diện bài viết từ web cũ -> upload lên WP Media Library (/wp/v2/media)
    └── modules/                          # 6 module đồng bộ độc lập theo từng bước (steps)
        ├── productCategories/            # 1. Danh mục sản phẩm (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        │   ├── index.js
        │   ├── product-category-client.js
        │   ├── product-category-mapper.js
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-fetch-wp.js
        │       ├── 03-diff.js
        │       └── 04-push-wp.js
        ├── productBrands/                # 2. Thương hiệu sản phẩm (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        │   ├── index.js
        │   ├── product-brand-client.js
        │   ├── product-brand-mapper.js
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-fetch-wp.js
        │       ├── 03-diff.js
        │       └── 04-push-wp.js
        ├── products/                     # 3. Sản phẩm & biến thể (01-fetch-legacy -> 02-enrich-variations -> 03-fetch-wp -> 04-diff -> 05-push-wp)
        │   ├── index.js
        │   ├── product-client.js
        │   ├── product-mapper.js
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-enrich-variations.js
        │       ├── 03-fetch-wp.js
        │       ├── 04-diff.js
        │       └── 05-push-wp.js
        ├── newCategories/                # 4. Danh mục tin tức (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        │   ├── index.js
        │   ├── new-category-client.js
        │   ├── new-category-mapper.js
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-fetch-wp.js
        │       ├── 03-diff.js
        │       └── 04-push-wp.js
        ├── news/                         # 5. Bài viết / tin tức (01-fetch-legacy -> 02-fetch-wp -> 03-diff -> 04-push-wp)
        │   ├── index.js
        │   ├── news-client.js
        │   ├── news-mapper.js
        │   └── steps/
        │       ├── 01-fetch-legacy.js
        │       ├── 02-fetch-wp.js
        │       ├── 03-diff.js
        │       └── 04-push-wp.js
        └── tukiItems/                    # 6. Dữ liệu kho Tuki (01-fetch-sheet -> 02-transform -> 03-fetch-wp -> 04-diff -> 05-push-wp)
            ├── index.js
            ├── tuki-client.js
            ├── tuki-mapper.js
            └── steps/
                ├── 01-fetch-sheet.js
                ├── 02-transform.js
                ├── 03-fetch-wp.js
                ├── 04-diff.js
                └── 05-push-wp.js
```

### C. Chi tiết `backend/` (`tieuquetuu/fitgear-cms`)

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
            │       ├── ProductCategory/            # Danh mục sản phẩm (product_cat -> fitgearLegacyProductCategoryMeta + ProductCategoryImageInput)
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
  * `acf-fields.json`: Định nghĩa đầy đủ **6 nhóm trường ACF** gồm:
    1. `Fitgear Legacy New Category Meta` (`group_6b1b20c0a0001` -> `fitgearLegacyNewCategoryMeta`, taxonomy `category`)
    2. `Fitgear Legacy New Meta` (`group_6b1c30a0b0001` -> `fitgearLegacyNewMeta`, post type `post`)
    3. `Fitgear Legacy Product Brand Meta` (`group_6b0b8a2609179` -> `fitgearLegacyProductBrandMeta`, taxonomy `product_brand`)
    4. `Fitgear Legacy Product Category Meta` (`group_6b0b930bd208e` -> `fitgearLegacyProductCategoryMeta`, taxonomy `product_cat`)
    5. `Fitgear Legacy Product Meta` (`group_6b0435c2d7e0a` -> `fitgearLegacyProductMeta`, post type `product`)
    6. `Fitgear Tuki Item Meta` (`group_6b10a1c0d1001` -> `fitgearTukiItemMeta`, post type `tuki_item`)
  * `cpt.json`: Định nghĩa Custom Post Type `tuki_item` (Mã hàng kho Tuki).
* **Lớp tiện ích dùng chung (`src/Support/`):**
  * `InputSanitizer`: Chuẩn hóa các trường Radio nhị phân về `"0"` / `"1"`, kiểm tra định dạng URL/mã màu Hex, làm sạch chuỗi văn bản/textarea/HTML (`wp_kses_post`) và mảng điều kiện lọc.
  * `TermGraphqlHelper`: Cung cấp fallback resolver đọc trực tiếp từ `wp_termmeta`, xây dựng `meta_query` chuẩn và tra cứu `term_id` theo ID hệ thống cũ.
  * `PostGraphqlHelper`: Cung cấp fallback resolver đọc trực tiếp từ `wp_postmeta`, xây dựng `meta_query` và tra cứu/kiểm tra tính duy nhất cho các meta key trên post type (`post`, `product`, `tuki_item`).
* **6 Module GraphQL đã hoàn thiện (`src/GraphQL/`):**
  1. `Category/` (`NewCategoryIdTypeExtension`, `NewCategoryMutationExtension`, `NewCategoryWhereExtension`): Hỗ trợ `CategoryIdType.LEGACY_NEW_CATEGORY_ID` (`legacy_new_category_id`), mutation `createCategory`/`updateCategory` với `fitgearLegacyNewCategoryMeta` (kiểm tra duy nhất `fg_info_id`, đồng bộ `term_meta` + ACF, fallback hydration) và lọc `where.fitgearLegacyNewCategoryMeta` trên `RootQuery -> Category` và `Post -> Category`.
  2. `Post/` (`NewIdTypeExtension`, `NewMutationExtension`, `NewWhereExtension`):
     * Hỗ trợ `PostIdType.LEGACY_NEW_ID` (`legacy_new_id`).
     * Mở rộng `CreatePostInput` & `UpdatePostInput` với **`image: PostImageInput`** (`id`, `src`, `sourceUrl`, `altText`, `title`): hỗ trợ gán trực tiếp attachment `id` có sẵn, tự động sideload từ `src`/`sourceUrl` về Media Library (chống tải trùng qua `_fitgear_source_url`), cập nhật `_wp_attachment_image_alt` & `post_title`, hoặc truyền `id: 0` / `image: null` để gỡ Featured Image (`delete_post_thumbnail`).
     * Hỗ trợ `fitgearLegacyNewMeta` (3 nhóm `info`, `description` gồm `title`, `categoryId`, `image`, `thumbnailSrc`, `description`, `content`, và `google`; kiểm tra duy nhất `fg_info_id`) và lọc `where.fitgearLegacyNewMeta` (`include`, `exclude`, `published`, `categoryId`, `userId`, `key`, cùng `search` tìm mờ đồng thời trên `fg_desc_title`, `fg_desc_description`, `fg_desc_content`).
  3. `ProductBrand/` (`BrandMutationExtension`, `BrandWhereExtension`, `BrandIdTypeExtension`): Hỗ trợ mutation `createProductBrand`/`updateProductBrand` với `fitgearLegacyProductBrandMeta` và `image: ProductBrandImageInput` (sideload ảnh từ `src`/`sourceUrl` về Media Library chống trùng lặp qua `_fitgear_source_url` và lưu `thumbnail_id`), fallback field `ProductBrand.image` (`MediaItem`, đăng ký ở priority `99` trên `graphql_ProductBrand_fields` để tránh xung đột `DUPLICATE_FIELD` với WooGraphQL), bộ lọc `where` và `ProductBrandIdType.LEGACY_BRAND_ID`.
  4. `ProductCategory/` (`CategoryMutationExtension`, `CategoryWhereExtension`, `CategoryIdTypeExtension`): Hỗ trợ mutation `createProductCategory`/`updateProductCategory` với `fitgearLegacyProductCategoryMeta` và `image: ProductCategoryImageInput` (sideload ảnh về Media Library và lưu `thumbnail_id`), fallback field `ProductCategory.image` (`MediaItem`, đăng ký ở priority `99` trên `graphql_ProductCategory_fields` để tránh xung đột `DUPLICATE_FIELD` với WooGraphQL), bộ lọc `where` (bao gồm `type`, `published`, `home`, `isSale`) và `ProductCategoryIdType.LEGACY_CATEGORY_ID`.
  5. `Product/` (`ProductMutationExtension`, `ProductWhereExtension`, `ProductIdTypeExtension`):
     * Mở rộng `CreateProductInput` & `UpdateProductInput` với `fitgearLegacyProductMeta` (bao gồm repeater `sizes` và `colors` + nested `files`) và **`brands: [Int]`** (danh sách WordPress Term ID của taxonomy `product_brand`).
     * Validate từng phần tử trong `brands` là số nguyên dương (`> 0`) và tồn tại trong `product_brand` qua `term_exists($brandId, 'product_brand')`; gán qua `wp_set_object_terms($postId, $brandIds, 'product_brand', false)` và xóa cache term sau khi lưu (`brands: []` gỡ toàn bộ thương hiệu, `null`/omitted giữ nguyên).
     * Hỗ trợ bộ lọc `where` (bao gồm `tukiCode`) và `ProductIdType.LEGACY_PRODUCT_ID`.
  6. `TukiItem/` (`TukiItemMutationExtension`, `TukiItemWhereExtension`, `TukiItemIdTypeExtension`): Hỗ trợ quản lý mã hàng kho Tuki, liên kết sản phẩm CMS và sàn TMĐT (`shopee1`, `tiktok`), lọc `where` và tra cứu `TukiItemIdType.MA_HANG`.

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
   * `GRAPHQL_JWT_AUTH_SECRET_KEY` trong `fitgear-wp` được đồng bộ từ `SYNC_SECRET_TOKEN` (bọc nháy đơn `'...'` trong `.env` gốc để bảo toàn ký tự đặc biệt).
2. **Luồng Đồng bộ (`fitgear-manage` -> `fitgear-wp`):**
   * Thực thi theo thứ tự phụ thuộc: `productCategories` -> `productBrands` -> `products` -> `newCategories` -> `news` -> `tukiItems`.
   * Giao tiếp qua `http://fitgearshopcms.local/graphql` và REST Media `http://fitgearshopcms.local/wp-json/wp/v2/media`.
3. **Luồng Hiển thị & Real-time (`fitgear-wp` & `fitgear-manage` <-> `fitgear-app`):**
   * Server-side (SSR/ISR) của `fitgear-app` gọi `WP_INTERNAL_GRAPHQL_URL=http://fitgearshopcms.local/graphql`.
   * Client-side gọi `NEXT_PUBLIC_WP_GRAPHQL_URL=http://fitgearshopcms.local/graphql` và kết nối Socket.IO tới `NEXT_PUBLIC_SOCKET_URL=http://api.fitgearshop.local`.

## 4. Trạng thái Hiện tại & Kế hoạch Tiếp theo (Roadmap)

### Đã hoàn thành

* [x] Thiết kế xong core sync engine trong `server` (`fitgear-manage`) trên **Node.js `>= 26.0.0`** với đầy đủ **6 modules** (`productCategories`, `productBrands`, `products`, `newCategories`, `news`, `tukiItems`) theo quy trình `Fetch -> Diff -> Push`, hỗ trợ log màu, đo thời gian từng bản ghi và cờ `--force`.
* [x] Chuẩn hóa toàn bộ 4 repository sang thuật toán băm **SHA-256** và liên kết 3 submodules (`backend`, `frontend`, `server`) vào root repo `tieuquetuu/fitgear`.
* [x] Hoàn thiện cấu hình hạ tầng gốc (`docker-compose.yml`, `docker/wordpress/uploads.ini`, `.env.example`, `.gitmodules`, `README.md`) với 3 domain local (`fitgearshop.local`, `api.fitgearshop.local`, `fitgearshopcms.local`) và `GRAPHQL_JWT_AUTH_SECRET_KEY`.
* [x] Cấu hình bind-mount riêng cho `custom-theme` và `custom-plugin` trong `backend/` và `docker-compose.yml` để tách biệt mã nguồn tùy chỉnh khỏi plugin bên thứ ba.
* [x] Hoàn thiện toàn bộ **6 module mở rộng WPGraphQL & ACF** trong `backend/wp-content/plugins/custom-plugin` (`Category`, `Post` kèm `PostImageInput`, `Product` kèm input `brands: [Int]`, `ProductBrand` kèm `ProductBrandImageInput`, `ProductCategory` kèm `ProductCategoryImageInput`, `TukiItem`) kèm `config/acf-fields.json` và `config/cpt.json`; đã kiểm thử thành công toàn bộ test case trên CMS.
* [x] Kiểm thử và đồng bộ thành công 2 module taxonomy nền tảng: **`productBrands`** (105 thương hiệu) và toàn bộ cây phân cấp **`productCategories`** (`/files/category/`) từ `fitgearshop.vn` sang `fitgear-cms`.
* [x] Hoàn thiện & kiểm thử thành công module đồng bộ **`products`** trong `server/` (`fitgear-manage`) với pipeline 5 bước (`01-fetch-legacy` -> `02-enrich-variations` -> `03-fetch-wp` -> `04-diff` -> `05-push-wp`):
  * Tải song song biến thể `sizes`, `colors`, `files` có cache checkpoint (`variations-checkpoint.json`).
  * Chiến lược truy vấn WP tối ưu (`single-legacy-id`, `batch-where-legacy-ids`, `full-pagination`), ánh xạ tự động `categories: [Int]` & `brands: [Int]`, parse bảng thông số HTML thành `attributes`, lọc giá khuyến mãi không hợp lệ và fallback ảnh nhiều tầng.
  * Đối chiếu thông minh (`04-diff.js`) phát hiện thay đổi giá/kho/taxonomy/meta trong khi bảo vệ mô tả biên tập trên WP Admin (chỉ ghi đè khi dùng `--force`), chống tạo trùng trước khi `createProduct` và hỗ trợ resume qua `push-checkpoint.json`.
* [x] Hoàn thiện & kiểm thử thành công module đồng bộ **`newCategories`** (Danh mục tin tức) trong `server/` (`fitgear-manage`) với pipeline 4 bước (`01-fetch-legacy` -> `02-fetch-wp` -> `03-diff` -> `04-push-wp`):
  * Lấy dữ liệu từ `/category/getNewsTypeRoot` qua `POST`, ánh xạ đầy đủ 20 trường có tiền tố `_` (`_name`, `_key`, `_old_key`, `_old_key_root`, `_type`, `_parent`, `_ordering`, `_published`, `_is_sale`, `_home`, `_image`, `_banner`, `_link`, `_icon`, `_icon2`, `_ads`, `_google_*`).
  * Sắp xếp topo cha – con, tra cứu `parentDatabaseId` qua `idType: LEGACY_NEW_CATEGORY_ID`, upload ảnh từ `/files/category/` lên WP Media Library trong khi giữ nguyên giá trị gốc trong `fitgearLegacyNewCategoryMeta`, hỗ trợ đầy đủ `--force`, `--id`, `--limit`, `--debug-payload` và xuất `checkpoints/newCategories-checkpoint.json`.
* [x] Hoàn thiện & kiểm thử thành công module đồng bộ **`news`** (Tin tức / bài viết) trong `server/` (`fitgear-manage`) với pipeline 4 bước (`01-fetch-legacy` -> `02-fetch-wp` -> `03-diff` -> `04-push-wp`):
  * Lấy dữ liệu từ `/post/getNews`, ánh xạ chuyên mục từ `checkpoints/newCategories-checkpoint.json` (kèm fallback lookup WPGraphQL), tách từ khóa `_google_keywords` thành `tags`, chuẩn hóa ngày đăng `YYYY/MM/DD` và trạng thái `PUBLISH`/`PRIVATE`.
  * Đồng bộ ảnh nội dung (`/files/common/...`) và ảnh đại diện bài viết (`_thumbnail_src` / `/files/news/<_image>`) qua `media-sync.js` + `input.image` (`PostImageInput`), tuân thủ quy tắc chỉ gán ảnh đại diện khi tạo mới, khi bài trên WP chưa có `featuredImage`, hoặc khi chạy kèm `--force`; bảo vệ tiêu đề & nội dung biên tập trên WP Admin khi cập nhật thường.
* [x] Hoàn thiện & kiểm thử thành công module đồng bộ **`tukiItems`** (Dữ liệu kho & kênh bán Tuki) trong `server/` (`fitgear-manage`) với pipeline 5 bước (`01-fetch-sheet` -> `02-transform` -> `03-fetch-wp` -> `04-diff` -> `05-push-wp`):
  * Nạp dữ liệu từ Google Sheets (`TUKI_SHEET_ID`, sheet `TONGHOP` qua `TUKI_SHEET_NAME`) hoặc file bảng tính cục bộ (`TUKI_SHEET_FILE`), lưu dữ liệu thô ra `data/tukiItems/sheet-tukiItems.json`.
  * Chuyển đổi cột dữ liệu thành 3 nhóm metadata (`info`, `shopee1`, `tiktok`) qua `tuki-mapper.js`, tự động gắn cờ hàng trưng bày `isDemoCode` cho các mã sản phẩm bắt đầu bằng `DM` hoặc `FG`.
  * Đối chiếu từng trường trên WPGraphQL (`03-fetch-wp.js`, `04-diff.js`), bảo toàn giá trị `link` trên WordPress khi cập nhật thường (chỉ ghi đè khi chạy kèm `--force`) và lưu tiến độ resume qua `data/tukiItems/push-checkpoint.json` & `checkpoints/tukiItems-checkpoint.json`.

### Đang triển khai / Cần làm tiếp

* [ ] **Kiểm thử & chạy đồng bộ thực tế toàn bộ dữ liệu từ web cũ (`fitgearshop.vn`) và kho Tuki sang WordPress CMS** (`node index.js all`).
* [ ] **Tạo `Dockerfile` & bọc Express.js + Socket.IO cho `server` (`fitgear-manage`):** Mở API điều khiển sync (`POST /api/sync/:module`) và stream log tiến độ real-time qua Socket.IO.
* [ ] **Khởi tạo source Next.js & `Dockerfile` cho `frontend` (`fitgear-app`):** Dựng Next.js App Router, cấu hình `next.config.mjs`, GraphQL client và Socket.IO client.

## 5. Quy tắc Đồng bộ Ngữ cảnh với AI

* Sau khi `git push` cả repo con lẫn repo gốc, đính kèm lại repository `tieuquetuu/fitgear` (và repo con liên quan) ở lượt chat tiếp theo để AI đọc bản chụp commit mới nhất cùng file `PROJECT_CONTEXT.md` này.