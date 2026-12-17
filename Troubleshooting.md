[Sổ tay QA](https://github.com/TeeVee98/Synapse-Hub/wiki)  /  Gỡ lỗi

## Tìm nguyên nhân theo dấu hiệu

| Dấu hiệu | Kiểm tra trước | Cách xác nhận |
| --- | --- | --- |
| `lint` trả mã `2` kèm `NO_ELIGIBLE_FILES` | Đường dẫn sai, thư mục trống hoặc thiếu tệp được hỗ trợ | Chạy lại với thư mục chứa test và xem số tệp đã quét |
| `lint` báo `EXCESSIVE_HARD_DELAY` | Test chờ một khoảng thời gian cố định | [Chờ kết quả có thể quan sát](https://github.com/TeeVee98/Synapse-Hub/wiki/Automation) rồi chạy lại test |
| `lint` đạt nhưng `verify` báo Clean POM | Test gọi trực tiếp bộ định vị phần tử | Chuyển thao tác vào lớp trang, giữ phép kiểm tra và chạy lại cả hai lệnh |
| `verify` có dòng `SKIPPED` | Cấu hình và điều kiện chạy của từng bước | [So sánh với cấu hình CI](https://github.com/TeeVee98/Synapse-Hub/wiki/CI) |
| Excel mở được nhưng trống | `export-excel` tạo mẫu mặc định | [Điền ca kiểm thử và mã yêu cầu](https://github.com/TeeVee98/Synapse-Hub/wiki/Manual-QA) |
| Trợ lý không nhận hướng dẫn | Thư mục đang mở và phiên chat | [Kiểm tra các tệp đã tạo](https://github.com/TeeVee98/Synapse-Hub/wiki/AI-Setup) rồi mở phiên mới |

### Khi cần báo lỗi

Chạy lệnh chẩn đoán từ cùng thư mục nơi bạn gặp lỗi.

```bash
npx @teevee98/synapse-hub doctor
```

[Tìm lỗi đã được báo](https://github.com/TeeVee98/Synapse-Hub/issues) trước khi tạo issue. Dùng mẫu sau và xóa thông tin đăng nhập, dữ liệu khách hàng, địa chỉ nội bộ khỏi log.

```text
Hệ điều hành và phiên bản Hub, Node.js, Python:
Cấu trúc thư mục tối thiểu:
Lệnh tái hiện:
Kết quả mong đợi:
Kết quả thực tế, mã thoát và dòng lỗi đầu tiên:
```

---

[↑ Về trang chủ](https://github.com/TeeVee98/Synapse-Hub/wiki)
