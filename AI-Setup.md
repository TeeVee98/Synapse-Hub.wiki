[Sổ tay QA](https://github.com/TeeVee98/Synapse-Hub/wiki)  /  Trợ lý AI

## Kết nối trợ lý AI với một dự án

Mở terminal tại thư mục gốc dự án Git. Chuẩn bị Node.js 18+, npm, Python 3.10+ và Git. Để quét JS/TS bằng `lint`, bạn có thể bỏ qua bước kết nối AI.

### Xem trước thay đổi

```bash
git status --short
npx @teevee98/synapse-hub setup --target . --dry-run
```

Đọc danh sách đường dẫn. Nếu thấy dự án khác hoặc tệp quy tắc đang sửa dở, kiểm tra lại thư mục và lưu bản thay đổi hiện tại trước khi tiếp tục.

### Cài trong dự án, giữ nguyên Git hook

```bash
npx @teevee98/synapse-hub setup --target . --local-only --no-git-hook
git status --short
```

Kiểm tra `PROJECT_AI_GUIDE.md`, `synapse.config.json` và [tệp hướng dẫn theo từng trợ lý](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.md#ai). Mở lại đúng thư mục trong Codex hoặc IDE và bắt đầu cuộc trò chuyện mới.

### Thử trong khung chat

```text
/review Đọc bộ test đăng nhập. Tìm tình huống đăng nhập thất bại nhưng test vẫn đạt. Chỉ ra tệp, dòng và cách kiểm chứng. Chưa sửa mã.
```

Đối chiếu vị trí được nêu với mã thật. Nếu trợ lý chỉ trả lời chung chung, yêu cầu nó nêu tệp hướng dẫn đã đọc và phương thức chứa phép kiểm tra.

[Quy trình cho từng công việc](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.md#flows) · [Kết nối công cụ qua MCP](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/guides/MCP_SETUP.md)

---

Đọc tiếp → [GitHub Actions](https://github.com/TeeVee98/Synapse-Hub/wiki/CI)
