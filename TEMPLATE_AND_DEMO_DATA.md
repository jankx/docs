# Jankx Theme — Kho Templates & Demo Data

Tính năng kho templates và demo data cho theme Jankx, cho phép người dùng import dữ liệu mẫu và áp dụng template library một cách linh hoạt, tự động tạo child theme để áp dụng thay vì sửa trực tiếp theme cha.

---

## 1. Tổng quan tính năng

| Tính năng | Mô tả |
|-----------|-------|
| **Demo Data** | Import nội dung mẫu (bài viết, trang, menu, tùy chọn theme) từ nguồn local hoặc online. |
| **Template Library** | Chọn và áp dụng template từ thư viện. Theme sẽ tự động tạo child theme để áp dụng. |
| **Online Source** | Kết nối đến `jankx.pages.dev` để tải demo data và template từ kho trực tuyến. |
| **Child Theme Auto** | Khi áp dụng template, hệ thống tự tạo child theme `jankx-child` và sao chép các file template vào đó. |

---

## 2. Cấu trúc thư mục (Theme)

```
includes/app/
├── Providers/
│   ├── DemoDataServiceProvider.php          # Đăng ký demo data services + AJAX
│   ├── TemplateLibraryServiceProvider.php   # Đăng ký template library + AJAX
│   └── TemplateBundleServiceProvider.php    # Cập nhật để inject ChildThemeFactory
├── Services/
│   ├── DemoData/
│   │   ├── DemoDataSourceInterface.php      # Interface nguồn demo data
│   │   ├── LocalDemoDataSource.php          # Đọc từ demo/manifest.json
│   │   ├── OnlineDemoDataSource.php         # Gọi API online (jankx.pages.dev)
│   │   └── DemoDataManager.php              # Quản lý nhiều nguồn (Strategy)
│   ├── TemplateLibrary/
│   │   ├── TemplateSourceInterface.php      # Interface nguồn template
│   │   ├── LocalTemplateSource.php          # Đọc từ config/template-bundles.php
│   │   ├── OnlineTemplateSource.php         # Gọi API online
│   │   └── TemplateLibraryManager.php       # Quản lý nhiều nguồn (Strategy)
│   ├── ChildTheme/
│   │   ├── ChildThemeFactoryInterface.php   # Interface child theme factory
│   │   └── ChildThemeFactory.php            # Tự tạo child theme, copy files
│   ├── Import/
│   │   ├── ImportServiceInterface.php       # Interface orchestrator
│   │   └── ImportService.php                # Điều phối import/apply (Orchestrator)
│   └── TemplateBundle/
│       └── TemplateBundleApplier.php        # Cập nhật: copy vào child theme
```

---

## 3. Design Patterns áp dụng

| Pattern | Vị trí | Mục đích |
|---------|--------|----------|
| **Repository** | `DemoDataSourceInterface`, `TemplateSourceInterface` | Trả trung hoá nguồn dữ liệu (local/online) |
| **Strategy** | `DemoDataManager`, `TemplateLibraryManager` | Quản lý nhiều nguồn, ưu tiên local khi trùng ID |
| **Factory** | `ChildThemeFactory` | Tự động tạo child theme khi apply template |
| **Service Provider** | `DemoDataServiceProvider`, `TemplateLibraryServiceProvider` | Đăng ký DI container, AJAX hooks |
| **Orchestrator** | `ImportService` | Điều phối luồng: download → tạo child theme → apply bundle |

---

## 4. Cài đặt & Cấu hình

### 4.1 Đăng ký Provider

Trong `config/app.php`, thêm 2 provider mới vào mảng `providers`:

```php
App\Providers\DemoDataServiceProvider::class,
App\Providers\TemplateLibraryServiceProvider::class,
```

### 4.2 Cấu hình API Online (jankx.pages.dev)

Truy cập **Jankx Dashboard → Demo Data**, nhập:

- **API Endpoint**: `https://jankx.pages.dev/api/v1`
- **API Token**: Lấy từ jankx.pages.dev (nếu có)

Sau khi lưu, theme sẽ hiển thị demo data và template từ nguồn online cùng với nguồn local.

---

## 5. Cách sử dụng

### 5.1 Import Demo Data

1. Vào **Jankx Dashboard → Demo Data**.
2. Chọn một demo (local hoặc online).
3. Nhấn **Import**. Hệ thống sẽ:
   - Gọi SeederRegistry (local) hoặc API online (online).
   - Lưu `jankx_active_demo` vào options.
4. Để xóa, nhấn **Remove**.

### 5.2 Áp dụng Template Library

1. Vào **Jankx Dashboard → Template Library**.
2. Chọn template và nhấn **Apply Template**.
3. Hệ thống sẽ:
   - Tự tạo child theme `jankx-child` (nếu chưa có).
   - Aktiv child theme.
   - Copy template files, template parts, theme.json vào child theme.
   - Áp dụng theme options và preset colors.
4. Vào **Appearance → Themes** để kích hoạt child theme (nếu chưa tự kích hoạt).

---

## 6. Web UI Dashboard (Giao diện quản trị)

Cả hai trang quản trị nằm trong **Jankx Dashboard** (menu phụ của `jankx-dashboard`):

### 6.1 Trang Demo Data — `Jankx Dashboard → Demo Data`

URL: `/wp-admin/admin.php?page=jankx-demo-data`

**Các thành phần chính:**

| Thành phần | Mô tả |
|------------|-------|
| **Cấu hình API Online** | Ô nhập API Endpoint (mặc định `https://jankx.pages.dev/api/v1`) và nút **Save Endpoint** để lưu vào option `jankx_online_api_endpoint`. |
| **Lưới Demo Cards** | Hiển thị từng demo dưới dạng card với thumbnail, nguồn (Local/Online), tác giả, phiên bản, tags, và nhãn "Active" nếu đang sử dụng. |
| **Nút hành động** | **Import** (nếu chưa active) hoặc **Remove** (nếu đã active) trên mỗi card. |
| **Progress bar** | Hiển thị tiến độ import/xóa demo data theo thời gian thực. |
| **Kết quả** | Thông báo thành công/lỗi sau khi thao tác hoàn tất, kèm tùy chọn reload trang. |

**Class CSS chính:** `.jankx-demo-data-wrap`, `.jankx-demo-source-config`, `.jankx-demo-grid`, `.jankx-demo-card`, `.jankx-demo-thumb`, `.jankx-demo-source-badge`, `.jankx-demo-actions`, `.jankx-demo-progress`, `.jankx-demo-result`.

**File asset:**
- JS: `resources/assets/js/demo-data.js` (xử lý AJAX import/reset/save-endpoint)
- CSS: `resources/assets/css/demo-data.css`

### 6.2 Trang Template Library — `Jankx Dashboard → Template Library`

URL: `/wp-admin/admin.php?page=jankx-template-library`

**Các thành phần chính:**

| Thành phần | Mô tả |
|------------|-------|
| **Thông báo template đang active** | Hiển thị notice màu xanh lá khi có template active, kèm nút **Remove Template**. |
| **Lưới Template Cards** | Hiển thị từng template với thumbnail, nguồn (Local/Online/Contributed), tên, mô tả, tags, và nhãn "Active". |
| **Nút Apply Template** | Khi nhấn, hệ thống xác nhận, sau đó tự tạo child theme `jankx-child`, copy các file template vào child theme, và áp dụng theme options. |
| **Nút Remove Template** | Xóa template đang active. |
| **Progress bar** | Hiển thị tiến độ tạo child theme và áp dụng template. |
| **Kết quả** | Thông báo thành công/lỗi, bao gồm thư mục child theme được tạo và liên kết đến **Appearance → Themes** để kích hoạt. |

**Class CSS chính:** `.jankx-template-library-wrap`, `.jankx-notice`, `.jankx-template-grid`, `.jankx-template-card`, `.jankx-template-thumb`, `.jankx-template-source-badge`, `.jankx-template-actions`, `.jankx-template-progress`, `.jankx-template-result`.

**File asset:**
- JS: `resources/assets/js/template-library.js` (xử lý AJAX apply/reset template)
- CSS: `resources/assets/css/template-library.css`

### 6.3 Luồng thao tác người dùng (Template Library)

```
1. Vào Jankx Dashboard → Template Library
   ↓
2. Xem danh sách template (local + online)
   ↓
3. Chọn template → nhấn "Apply Template"
   ↓
4. Xác nhận: "Apply this template? A child theme will be created."
   ↓
5. Hệ thống tạo jankx-child, copy template files, áp dụng options
   ↓
6. Xem kết quả → vào Appearance → Themes để kích hoạt jankx-child
```

### 6.4 Luồng thao tác người dùng (Demo Data)

```
1. Vào Jankx Dashboard → Demo Data
   ↓
2. (Tùy chọn) Lưu API Endpoint cho nguồn online
   ↓
3. Chọn demo (local hoặc online)
   ↓
4. Nhấn "Import"
   ↓
5. Theo dõi progress bar → xem kết quả
   ↓
6. Trang reload, demo được đánh dấu là "Active"
```

---

## 7. Child Theme

Khi áp dụng template, `ChildThemeFactory` thực hiện:

1. Tạo thư mục `wp-content/themes/jankx-child/`.
2. Viết `style.css` với `Template: jankx`.
3. Viết `functions.php` enqueue parent và child style.
4. Copy `screenshot.png` từ parent (nếu có).
5. Sao chép các file template vào `jankx-child/templates/`.
6. Sao chép các template parts vào `jankx-child/parts/`.
7. Ghi `theme.json` vào child theme.

**Lưu ý**: Child theme được tạo một lần và dùng lại cho mọi template tiếp theo.

---

## 8. AJAX Endpoints (Theme)

| Endpoint | Hành động | Mô tả |
|----------|-----------|-------|
| `wp_ajax_jankx_get_online_demos` | GET | Lấy danh sách demo từ online source |
| `wp_ajax_jankx_import_online_demo` | POST | Import demo từ online |
| `wp_ajax_jankx_reset_online_demo` | POST | Xóa demo data |
| `wp_ajax_jankx_set_api_endpoint` | POST | Lưu API endpoint |
| `wp_ajax_jankx_get_template_library` | GET | Lấy danh sách template |
| `wp_ajax_jankx_apply_template_library` | POST | Áp dụng template |
| `wp_ajax_jankx_get_template_library_status` | GET | Lấy trạng thái import |

---

## 9. Hooks & Filters

### Actions

| Hook | Tham số | Mô tả |
|------|---------|-------|
| `jankx/demo/before_import` | `$demoId, $sourceId` | Trước khi import demo |
| `jankx/demo/after_import` | `$demoId, $sourceId, $result` | Sau khi import demo |
| `jankx/demo/before_reset` | `$demoId, $sourceId` | Trước khi reset demo |
| `jankx/demo/after_reset` | `$demoId, $sourceId, $result` | Sau khi reset demo |
| `jankx/template/before_download` | `$templateId, $sourceId` | Trước khi download template |
| `jankx/template/after_download` | `$templateId, $sourceId, $result` | Sau khi download template |
| `jankx/import/before_template` | `$templateId, $sourceId, $createChildTheme` | Trước khi apply template |
| `jankx/import/after_template` | `$templateId, $sourceId, $createChildTheme, $result` | Sau khi apply template |
| `jankx/child_theme/before_create` | `$parentTheme, $options` | Trước khi tạo child theme |
| `jankx/child_theme/after_create` | `$parentTheme, $childDir, $options` | Sau khi tạo child theme |

### Filters

| Filter | Mô tả |
|--------|-------|
| `jankx/demo/available` | Thêm demo data tùy chỉnh |
| `jankx/template_bundles` | Thêm template bundle tùy chỉnh |
| `jankx/template_bundle/source_path` | Thay đổi đường dẫn nguồn template bundle |

---

## 10. Ví dụ mở rộng

### Thêm nguồn demo data tùy chỉnh

```php
add_action('init', function () {
    $manager = \App\Services\DemoData\DemoDataManager::getInstance(); // hoặc qua container
    $manager->registerSource(new \App\Services\DemoData\MyCustomDemoDataSource());
}, 15);
```

### Thêm template bundle qua filter

```php
add_filter('jankx/template_bundles', function ($bundles) {
    $bundles['my-template'] = [
        'name' => 'My Template',
        'description' => 'Custom template',
        'priority' => 50,
        // ...
    ];
    return $bundles;
});
```

---

## 11. Yêu cầu hệ thống

- WordPress 6.0+
- PHP 8.0+
- Jankx Theme 2.0.0+
- Để sử dụng online source: kết nối internet đến `jankx.pages.dev`

---

## 12. Bảo mật

- Tất cả AJAX request đều sử dụng `check_ajax_referer()` với nonce.
- API online yêu cầu Bearer token (lưu trong option `jankx_online_api_token`).
- Child theme chỉ được tạo khi người dùng chọn áp dụng template (không tự động).
