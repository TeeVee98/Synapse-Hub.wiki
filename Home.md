## 🧠 Synapse Hub · Sổ tay QA

Synapse Hub giúp bạn viết ca kiểm thử từ yêu cầu, phát hiện bài test có thể báo đạt dù chưa kiểm tra kết quả và áp dụng cùng một bộ quy tắc trong CI.

**[Thử trên trình duyệt](https://teevee98.github.io/Synapse-Hub/vi/#interactive-playground)** · [Ví dụ Playwright](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.md#demo) · [English guide](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.en.md)

### Bạn đang muốn làm gì?

| Công việc | Hướng dẫn | Kết quả |
| :--- | :--- | :--- |
| Viết ca kiểm thử từ yêu cầu | **[Manual QA](https://github.com/TeeVee98/Synapse-Hub/wiki/Manual-QA)** | Bảng ca kiểm thử và mẫu Excel |
| Tìm test có thể báo đạt sai | **[Automation](https://github.com/TeeVee98/Synapse-Hub/wiki/Automation)** | Ví dụ Playwright và cách kiểm tra lại |
| Kết nối Codex hoặc IDE | **[Trợ lý AI](https://github.com/TeeVee98/Synapse-Hub/wiki/AI-Setup)** | Cấu hình cục bộ và câu lệnh mẫu |
| Kiểm tra mỗi pull request | **[GitHub Actions](https://github.com/TeeVee98/Synapse-Hub/wiki/CI)** | Quy trình kiểm tra cho nhóm |
| Hiểu kết quả bất thường | **[Gỡ lỗi](https://github.com/TeeVee98/Synapse-Hub/wiki/Troubleshooting)** | Cách xử lý theo thông báo |

### Kiểm tra bộ test đầu tiên

Từ thư mục gốc dự án có Node.js 18+, thay `./tests` bằng đường dẫn đến bộ test của bạn.

```bash
npx @teevee98/synapse-hub lint ./tests
```

Kiểm tra số tệp đã quét trước khi đọc kết quả. Sau đó chạy bộ test của dự án để xác nhận hành vi thực tế.


> **Ví dụ** · Một bài test đăng nhập chỉ đợi 5 giây rồi kết thúc. Nếu máy chủ từ chối đăng nhập, bài test vẫn có thể báo đạt. [Xem cách sửa và thử lại →](https://github.com/TeeVee98/Synapse-Hub/wiki/Automation)
