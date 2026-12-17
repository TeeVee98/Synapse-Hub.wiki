## 🧠 Synapse Hub · Sổ tay QA

Synapse Hub giúp bạn viết ca kiểm thử từ yêu cầu, phát hiện bài test có thể báo đạt dù chưa kiểm tra kết quả và áp dụng cùng một bộ quy tắc trong CI.

**[Thử trên trình duyệt](https://teevee98.github.io/Synapse-Hub/vi/#interactive-playground)** · [Ví dụ Playwright](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.md#demo) · [English guide](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.en.md)

### Kiểm tra bộ test đầu tiên

Từ thư mục gốc dự án có Node.js 18+, thay `./tests` bằng đường dẫn đến bộ test của bạn.

~~~bash
npx @teevee98/synapse-hub lint ./tests
~~~

Kiểm tra số tệp đã quét trước khi đọc kết quả. Sau đó chạy bộ test của dự án để xác nhận hành vi thực tế.

---
Synapse Hub · [Thế Vị (@TeeVee98)](https://github.com/TeeVee98) · [MIT](https://github.com/TeeVee98/Synapse-Hub/blob/main/LICENSE)