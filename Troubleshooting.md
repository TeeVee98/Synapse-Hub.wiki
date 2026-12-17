[Sổ tay QA](Home) / Gỡ lỗi & FAQ

## Tra cứu nguyên nhân theo dấu hiệu

### Lỗi thường gặp khi chạy CLI & Cổng kiểm định

| Dấu hiệu | Nguyên nhân phổ biến | Cách khắc phục & xác nhận |
| :--- | :--- | :--- |
| `lint` trả mã `2` kèm `NO_ELIGIBLE_FILES` | Sai đường dẫn, thư mục trống hoặc chưa có tệp test được hỗ trợ | Chạy lại với thư mục chứa test và kiểm tra dòng `Scanned N file(s)` |
| `lint` báo `EXCESSIVE_HARD_DELAY` | Test chờ một khoảng thời gian cố định (`waitForTimeout`, `sleep`) | [Chờ tín hiệu người dùng quan sát được](Automation) rồi chạy lại test |
| `lint` đạt nhưng `verify` báo lỗi Clean POM | Tệp test gọi trực tiếp locator (`page.locator`, XPath, CSS) | Chuyển thao tác vào Page Object, giữ assertion và chạy lại cả hai lệnh |
| `verify` hiện nhiều dòng `SKIPPED` | Profile hiện tại chưa bật cổng đó hoặc thiếu báo cáo đầu vào | [Đối chiếu bảng 3 profile](Quality-Gates) và [cấu hình CI](CI) |
| Excel mở được nhưng không có dòng test | Chạy `export-excel` không truyền tệp `.md` sẽ tạo mẫu 12 cột trống | Truyền tệp Markdown (`export-excel cases.md -o cases.xlsx`) hoặc [điền theo mẫu](Manual-QA) |
| Trợ lý AI không áp dụng quy tắc | Mở sai thư mục gốc hoặc đang dùng phiên chat cũ | [Kiểm tra các tệp đã triển khai](AI-Setup) rồi mở phiên chat mới |

### Lỗi thường gặp trên Windows, PATH & Cài đặt

| Dấu hiệu | Nguyên nhân phổ biến | Cách khắc phục |
| :--- | :--- | :--- |
| Gõ `python3` mở Microsoft Store hoặc báo `not found` | Windows App Execution Alias trỏ vào stub `WindowsApps` | Cài Python 3.10+ từ python.org (bật **Add python.exe to PATH**) hoặc tắt `python3.exe` trong *Manage app execution aliases* |
| `export-excel` báo thiếu `openpyxl` | Môi trường Python chưa cài thư viện xuất Excel | Chạy `python -m pip install openpyxl` rồi chạy lại `export-excel` |
| Vỡ tiếng Việt trên terminal Windows hoặc lỗi Gate 1 BOM | File lưu kèm UTF-8 BOM hoặc console dùng codepage cũ | Lưu file ở chế độ **UTF-8** (không BOM) và đặt `PYTHONIOENCODING=utf-8` |
| Cài nhầm gói cũ v3.0.1 trên npm | Dùng tên gói không có scope (`synapse-hub`) | Luôn dùng gói có scope **`@teevee98/synapse-hub`** |

### Thu thập bằng chứng gọn trước khi báo lỗi

1. Chạy lệnh chẩn đoán tại đúng thư mục phát sinh lỗi:

```bash
npx @teevee98/synapse-hub doctor
```

2. Nếu log CI dài hàng trăm dòng, rút gọn nguyên nhân lỗi trước bằng `distill` và **xóa mật khẩu, token, dữ liệu khách hàng, URL nội bộ**:

```bash
npx @teevee98/synapse-hub distill --file path/to/ci.log
```

3. [Tìm lỗi đã được báo](https://github.com/TeeVee98/Synapse-Hub/issues) trước khi mở issue mới, kèm mẫu tối thiểu sau:

```text
Hệ điều hành và phiên bản Hub, Node.js, Python:
Cấu trúc thư mục tối thiểu:
Lệnh tái hiện:
Kết quả mong đợi:
Kết quả thực tế, mã thoát và dòng lỗi đầu tiên:
```

---

← [GitHub Actions & CI](CI) · [↑ Về trang chủ](Home)
