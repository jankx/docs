# Quick Start — Kho Templates & Demo Data (Jankx + Jankx Pages Dev)

Hướng dẫn nhanh thiết lập kết nối giữa theme Jankx và hub `jankx.pages.dev` để import demo data và áp dụng template từ nguồn online.

---

## Bước 1: Triển khai jankx.pages.dev (Hub API)

```bash
cd /Users/puleeno/Projects/jankx.pages.dev

# 1. Cài đặt dependencies
npm install

# 2. Tạo secret cho xác thực
wrangler pages secret put PASETO_SECRET

# 3. Áp dụng migration D1 (bao gồm bảng demo_data, template_library)
wrangler d1 migrations apply jankx-db --remote

# 4. Chạy dev server
npm run pages:dev
```

Sau khi deploy, API sẽ sẵn sàng tại: `https://jankx.pages.dev/api/v1`

---

## Bước 2: Cấu hình Theme Jankx

1. Aktiv theme Jankx trên WordPress.
2. Vào **Jankx Dashboard → Demo Data**.
3. Nhập:
   - **API Endpoint**: `https://jankx.pages.dev/api/v1`
   - **API Token**: (nếu có, lấy từ jankx.pages.dev)
4. Nhấn **Save Endpoint**.

Theme sẽ tự động hiển thị demo data và template từ nguồn online kèm theo nguồn local.

---

## Bước 3: Import Demo Data

1. Vào **Jankx Dashboard → Demo Data**.
2. Chọn một demo (ví dụ: "Gaming Portal", "Blog Magazine", "Pet Shop").
3. Nhấn **Import**. Theo dõi progress bar và thông báo kết quả dưới trang.
4. Kết quả: nội dung mẫu được import, tùy chọn theme được cập nhật. Demo được đánh dấu "Active".
5. Để xóa, nhấn **Remove**.

---

## Bước 4: Áp dụng Template Library

1. Vào **Jankx Dashboard → Template Library**.
2. Chọn một template (ví dụ: "Corporate", "Magazine", "Creative", "Landing").
3. Nhấn **Apply Template**. Xác nhận thông báo về việc tạo child theme.
4. Theo dõi progress bar (tạo child theme → copy files → áp dụng options).
5. Hệ thống sẽ:
   - Tự tạo child theme `jankx-child`.
   - Aktiv child theme.
   - Copy templates, template parts, theme.json vào child theme.
   - Áp dụng theme options và preset colors.
6. Xem kết quả (thông báo thành công, đường dẫn child theme). Vào **Appearance → Themes**, kích hoạt `jankx-child` nếu chưa tự động.

---

## Bước 5: Đóng góp từ jankx.pages.dev (Admin/User)

### User đóng góp
1. Đăng nhập tại `https://jankx.pages.dev/login`.
2. Truy cập `/contribute` (đóng góp extension) hoặc sử dụng admin page cho demo data/template.
3. Nhập thông tin và gửi → status `pending`.

### Admin duyệt
1. Truy cập `https://jankx.pages.dev/admin/demo-data` hoặc `/admin/templates`.
2. Lọc theo `pending`.
3. Nhấn **Approve** hoặc **Reject**.
4. Sau khi duyệt, dữ liệu sẽ hiển thị trên trang public và theme có thể import.

---

## Cấu trúc file đã tạo

### Theme Jankx (`/Users/puleeno/Projects/nibitour.vn/wp-content/themes/jankx`)

| File | Mô tả |
|------|-------|
| `includes/app/Services/DemoData/DemoDataSourceInterface.php` | Interface nguồn demo data |
| `includes/app/Services/DemoData/LocalDemoDataSource.php` | Đọc từ `demo/manifest.json` |
| `includes/app/Services/DemoData/OnlineDemoDataSource.php` | Gọi API online |
| `includes/app/Services/DemoData/DemoDataManager.php` | Quản lý multi-source |
| `includes/app/Services/TemplateLibrary/TemplateSourceInterface.php` | Interface nguồn template |
| `includes/app/Services/TemplateLibrary/LocalTemplateSource.php` | Đọc từ `config/template-bundles.php` |
| `includes/app/Services/TemplateLibrary/OnlineTemplateSource.php` | Gọi API online |
| `includes/app/Services/TemplateLibrary/TemplateLibraryManager.php` | Quản lý multi-source |
| `includes/app/Services/ChildTheme/ChildThemeFactoryInterface.php` | Interface child theme factory |
| `includes/app/Services/ChildTheme/ChildThemeFactory.php` | Tự tạo child theme |
| `includes/app/Services/Import/ImportServiceInterface.php` | Interface orchestrator |
| `includes/app/Services/Import/ImportService.php` | Điều phối import/apply |
| `includes/app/Providers/DemoDataServiceProvider.php` | Đăng ký demo data + AJAX |
| `includes/app/Providers/TemplateLibraryServiceProvider.php` | Đăng ký template library + AJAX |
| `includes/app/Services/TemplateBundle/TemplateBundleApplier.php` | Cập nhật: copy vào child theme |
| `resources/assets/js/demo-data.js` | AJAX import/reset/save-endpoint (Demo Data page) |
| `resources/assets/css/demo-data.css` | Styling trang Demo Data |
| `resources/assets/js/template-library.js` | AJAX apply/reset template (Template Library page) |
| `resources/assets/css/template-library.css` | Styling trang Template Library |
| `config/app.php` | Đăng ký 2 provider mới |
| `docs/TEMPLATE_AND_DEMO_DATA.md` | Tài liệu chi tiết theme |

### Jankx Hub (`/Users/puleeno/Projects/jankx.pages.dev`)

| File | Mô tả |
|------|-------|
| `migrations/0007_demo_data_and_templates.sql` | Schema D1 cho demo_data, template_library |
| `functions/api/v1/demo-data/index.ts` | GET list, POST contribute |
| `functions/api/v1/demo-data/[slug]/index.ts` | GET chi tiết |
| `functions/api/v1/demo-data/[slug]/import.ts` | POST import |
| `functions/api/v1/demo-data/[slug]/reset.ts` | POST reset |
| `functions/api/v1/templates/index.ts` | GET list, POST contribute |
| `functions/api/v1/templates/[slug]/index.ts` | GET chi tiết |
| `functions/api/v1/templates/[slug]/download.ts` | GET download template |
| `src/components/DemoDataPage.tsx` | Trang public demo data |
| `src/components/TemplateLibraryPage.tsx` | Trang public template |
| `src/components/AdminDemoDataPage.tsx` | Trang admin demo data |
| `src/components/AdminTemplateLibraryPage.tsx` | Trang admin template |
| `src/App.tsx` | Thêm routes + navbar links |
| `docs/TEMPLATE_AND_DEMO_DATA.md` | Tài liệu chi tiết hub |

---

## Kiểm tra hoạt động

```bash
# Theme: kiểm tra cú pháp PHP
cd /Users/puleeno/Projects/nibitour.vn/wp-content/themes/jankx
php -l includes/app/Services/DemoData/OnlineDemoDataSource.php
php -l includes/app/Services/TemplateLibrary/OnlineTemplateSource.php
php -l includes/app/Services/Import/ImportService.php

# Hub: kiểm tra TypeScript
cd /Users/puleeno/Projects/jankx.pages.dev
npx tsc --noEmit
```

Tất cả file đã pass kiểm tra cú pháp.
