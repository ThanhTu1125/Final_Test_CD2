# Đồ án cuối kỳ: Kiểm thử tự động Toolshop

[![CI Playwright Tests](https://github.com/ThanhTu1125/Final_Test_CD2/actions/workflows/ci.yml/badge.svg)](https://github.com/ThanhTu1125/Final_Test_CD2/actions)
![Python](https://img.shields.io/badge/python-3.12-blue.svg)
![Playwright](https://img.shields.io/badge/Playwright-1.42+-green.svg)
![Pytest](https://img.shields.io/badge/Pytest-8.0+-orange.svg)

Bộ kiểm thử tự động cho website thương mại điện tử **Toolshop**, sử dụng **Playwright + Pytest (Python)** theo mô hình **Page Object Model (POM)**, kết hợp BDD (`pytest-bdd`) và chạy CI/CD trên GitHub Actions.

---

## 1. Phân công công việc nhóm

| Thành viên | Tài khoản Git | Phần việc phụ trách |
| :--- | :--- | :--- |
| **Nguyễn Thanh Tú** | `ThanhTu1125` / `Tu23IT296` | Chủ repo; khởi tạo cấu trúc dự án, `conftest.py` (fixture auth & `storage_state`), `BasePage` và các Page Object; bộ test UI 6 nhóm chức năng (thanh trượt giá, upload file 0 byte, tab mới GitHub), bộ test REST API (`APIRequestContext`), `page.route()` mocking và test tải tệp xuống. |
| **Lê Hữu Nguyên** | `Le Huu Nguyen` | Triển khai bộ test Data-driven (`feat/data-driven-tests`) với `@pytest.mark.parametrize` đọc dữ liệu từ `data/search_keywords.json` và `data/contact_messages.csv`. |
| **Nguyễn Hoàng Nhật Bảo** | `nbao77535@gmail.com` | Triển khai luồng BDD (`feat/bdd-and-ci-pipeline`) bằng `pytest-bdd`, cấu hình GitHub Actions CI/CD (matrix 3 trình duyệt + Docker Toolshop), tối ưu ổn định fixture cross-browser, chạy đối soát hồi quy trên BUGGY và tổng hợp [docs/BUG_REPORT.md](docs/BUG_REPORT.md). |

Tài liệu tham khảo thêm của nhóm: [docs/TASK_ASSIGNMENT.md](docs/TASK_ASSIGNMENT.md) · [docs/GIT_WORKFLOW_GUIDELINES.md](docs/GIT_WORKFLOW_GUIDELINES.md)

---

## 2. Hướng dẫn cài đặt và chạy test

### Yêu cầu
* Python 3.10+ (nhóm dùng Python 3.12)
* Git

### Cài đặt môi trường
```bash
git clone https://github.com/ThanhTu1125/Final_Test_CD2.git
cd Final_Test_CD2

python -m venv .venv

# Windows PowerShell:
.\.venv\Scripts\Activate.ps1
# macOS / Linux:
source .venv/bin/activate

pip install -r requirements.txt
playwright install chromium
```

### Cấu hình biến môi trường
Tạo file `.env` từ `.env.example`:
```env
# Môi trường chuẩn PROD:
BASE_URL=https://practicesoftwaretesting.com
API_URL=https://api.practicesoftwaretesting.com
ROUTE_PREFIX=

# Môi trường kiểm chứng BUGGY:
# BASE_URL=https://with-bugs.practicesoftwaretesting.com
# API_URL=https://api-with-bugs.practicesoftwaretesting.com
# ROUTE_PREFIX=/#
```

### Các lệnh chạy test
```bash
# Chạy toàn bộ test (headless)
pytest

# Chạy có giao diện trình duyệt
pytest --headed

# Chạy theo marker
pytest -m smoke
pytest -m api
pytest -m ui
pytest -m bdd

# Chạy song song trên máy cá nhân
pytest -n auto
```
Sau khi chạy xong, mở file `report.html` bằng trình duyệt để xem báo cáo kết quả.

---

## 3. Danh sách Test Case

| ID | Chức năng | Mô tả | Các bước thực hiện | Input data | Kết quả mong đợi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **API-001** | API Health | Kiểm tra endpoint trạng thái hệ thống | 1. Gửi `GET /status`<br>2. Kiểm tra HTTP status và JSON key | `GET /status` | HTTP 200 OK, body có `version` / `app_name` / `status`. |
| **API-002** | API Products | Kiểm tra cấu trúc & kiểu dữ liệu JSON | 1. Gửi `GET /products`<br>2. Kiểm tra `data` là list, `name` là `str`, `price` là số | `GET /products` | HTTP 200, đúng kiểu dữ liệu `name` và `price`. |
| **API-003** | API Error | Kiểm tra mã lỗi 4xx khi ID không tồn tại | 1. Gửi `GET /products/non-existent-product-id-999999`<br>2. Kiểm tra status code | ID không tồn tại | HTTP 404 Not Found. |
| **API-004** | API Auth | Kiểm tra từ chối đăng nhập sai | 1. Gửi `POST /users/login` với email không tồn tại<br>2. Kiểm tra status code | Email không tồn tại | HTTP 401 Unauthorized. |
| **API-005** | API Profile | Kiểm tra xác thực qua Bearer Token | 1. Gọi `POST /users/login` lấy `access_token`<br>2. Gọi `GET /users/me` kèm header `Authorization: Bearer` | `registered_user` + token | HTTP 200 OK, email trả về khớp tài khoản đã tạo. |
| **API-006** | API Contact | Gửi thông điệp liên hệ qua API | 1. Gửi `POST /messages` với payload hợp lệ<br>2. Kiểm tra status code | Payload thông tin liên hệ | HTTP 200 hoặc 201 Created. |
| **UI-001** | Tìm kiếm | Tìm sản phẩm theo từ khóa | 1. Mở trang chủ<br>2. Nhập `pliers` vào ô tìm kiếm và bấm Search | `pliers` | Tất cả sản phẩm trả về đều chứa `pliers` trong tên. |
| **UI-002** | Bộ lọc giá | Kéo thanh trượt giá tối đa | 1. Mở trang chủ<br>2. Kéo `.ngx-slider-pointer-max` sang trái | Offset `-70px` | Danh sách sản phẩm cập nhật lại theo khoảng giá mới. |
| **UI-003** | Sắp xếp | Sắp xếp sản phẩm theo giá tăng dần | 1. Mở trang chủ<br>2. Chọn `price,asc` ở dropdown Sort | `price,asc` | Danh sách giá hiển thị theo thứ tự tăng dần. |
| **UI-004** | Chi tiết SP | Xem thông tin chi tiết sản phẩm | 1. Mở trang chủ<br>2. Click vào sản phẩm đầu tiên | Sản phẩm đầu tiên | Hiển thị tên, đơn giá > 0 và nút `Add to cart`. |
| **UI-005** | Chi tiết SP | Tăng số lượng sản phẩm | 1. Mở chi tiết sản phẩm<br>2. Bấm nút `+` 2 lần | Click tăng 2 lần | Ô số lượng hiển thị giá trị `3`. |
| **UI-006** | Giỏ hàng | Thêm sản phẩm vào giỏ hàng | 1. Mở chi tiết sản phẩm<br>2. Bấm `Add to cart` | — | Badge giỏ hàng trên header hiển thị số lượng >= 1. |
| **UI-007** | Giỏ hàng | Kiểm tra bảng giỏ hàng & tổng tiền | 1. Thêm sản phẩm vào giỏ<br>2. Mở trang `/checkout` | — | Bảng giỏ hàng hiển thị sản phẩm và tổng tiền > 0. |
| **UI-008** | Giỏ hàng | Xóa sản phẩm khỏi giỏ hàng | 1. Mở `/checkout` khi đã có sản phẩm<br>2. Bấm nút xóa (thùng rác) | — | Số dòng trong bảng giỏ hàng giảm đi sau khi xóa. |
| **UI-009** | Xác thực | Đăng nhập sai thông tin | 1. Mở `/auth/login`<br>2. Nhập email không tồn tại và bấm Login | Email không tồn tại | Hiển thị thông báo lỗi `Invalid email or password`. |
| **UI-010** | Xác thực | Đăng nhập tài khoản hợp lệ | 1. Mở `/auth/login`<br>2. Đăng nhập bằng `registered_user` | Tài khoản tạo từ fixture | Đăng nhập thành công, hiển thị menu tài khoản trên header. |
| **UI-011** | Liên hệ | Upload tệp rỗng 0 byte | 1. Mở `/contact`, điền form<br>2. Đính kèm `empty_file_0byte.txt` và gửi | `data/empty_file_0byte.txt` | Form chấp nhận file 0 byte và báo `Thanks for your message`. |
| **UI-012** | Footer | Mở link GitHub ở tab mới | 1. Mở trang chủ<br>2. Click link GitHub ở footer trong `expect_page()` | Link GitHub ở footer | Mở tab mới có URL chứa `github.com`. |
| **UI-013** | Tài khoản | Xem trang Profile bằng `storage_state` | 1. Dùng `authenticated_page` mở `/account`<br>2. Mở mục Profile | `storage_state.json` | Hiển thị đúng `first_name` của tài khoản đã đăng ký. |
| **MCK-001** | Route / Mocking | Chặn tải tài nguyên ảnh | 1. Dùng `page.route()` gọi `route.abort()` với `image`<br>2. Mở trang chủ | `resource_type == "image"` | Request ảnh bị chặn, tên và giá sản phẩm vẫn hiển thị. |
| **MCK-002** | Route / Mocking | Giả lập API trả về danh sách rỗng | 1. Intercept `**/products**` trả về `data: []`<br>2. Mở trang chủ | JSON `data: []` | Không render thẻ sản phẩm nào trên giao diện. |
| **MCK-003** | Route / Mocking | Giả lập API lỗi HTTP 500 | 1. Intercept `**/products**` trả về status 500<br>2. Mở trang chủ | HTTP 500 | Trang không bị crash, thanh điều hướng vẫn hiển thị. |
| **DLD-001** | Tải tệp xuống | Tải file PDF hóa đơn | 1. Mock endpoint tải PDF qua `page.route()`<br>2. Bắt `expect_download()` và lưu vào `tmp_path` | File PDF mẫu | Tải thành công file `.pdf`, dung lượng > 0 byte. |
| **DDT-001** | Data-driven | Tìm kiếm nhiều từ khóa từ JSON | 1. Đọc danh sách từ khóa từ JSON<br>2. Tìm kiếm từng từ khóa trên trang chủ | `data/search_keywords.json` | Kết quả trả về khớp với từng từ khóa tương ứng. |
| **DDT-002** | Data-driven | Gửi form liên hệ nhiều bộ dữ liệu từ CSV | 1. Đọc từng dòng từ CSV<br>2. Điền form `/contact` và gửi | `data/contact_messages.csv` | Mỗi bộ dữ liệu đều gửi thành công và hiện alert success. |
| **BDD-001** | BDD E2E | Luồng tìm kiếm → giỏ hàng → thanh toán | 1. Tìm sản phẩm theo `keyword`<br>2. Chọn số lượng `quantity`, thêm giỏ<br>3. Vào `/checkout` và bấm Proceed | `checkout_flow.feature` (`pliers: 1`, `hammer: 2`) | Giỏ hàng có đúng sản phẩm, tổng tiền > 0 và sang bước thanh toán. |

---

## 4. Kết quả CI/CD, Trace Viewer & Báo cáo lỗi BUGGY

* **Báo cáo lỗi trên BUGGY:** Chi tiết 5 lỗi hệ thống + 1 lỗi giao diện được ghi tại [docs/BUG_REPORT.md](docs/BUG_REPORT.md).
* **Kết quả chạy GitHub Actions CI:**
  *(Chụp ảnh tab Actions khi workflow chạy xong trên `main` và lưu vào `docs/screenshots/ci_result.png`)*
* **Trace Viewer:**
  *(Chụp ảnh mở file `trace.zip` bằng Playwright Trace Viewer và lưu vào `docs/screenshots/trace_viewer.png`)*

---

## 5. Phần có AI hỗ trợ

Nhóm có sử dụng công cụ AI (Antigravity / Copilot) trong quá trình thực hiện ở các phần:
* Tham khảo cấu trúc khung Page Object Model, fixture `conftest.py` và cách viết docstring.
* Tra cứu cấu trúc payload đăng ký user trên môi trường PROD vs BUGGY và cách xử lý SSE `/sales-stream` khi chạy CI.
* Rà soát lại toàn bộ cấu trúc repo và checklist yêu cầu trước khi nộp.

Các thành viên đều nắm rõ phần code mình phụ trách và có thể giải thích trực tiếp từng dòng khi vấn đáp.
