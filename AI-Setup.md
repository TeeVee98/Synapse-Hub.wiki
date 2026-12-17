[Sổ tay QA](Home) / Kết nối 6 AI IDE & MCP

## Kết nối trợ lý AI với dự án Git

Mở terminal tại thư mục gốc dự án Git. Chuẩn bị Node.js 18+, npm, Python 3.10+ và Git. Nếu bạn chỉ cần quét mã test bằng `lint` hoặc `verify`, có thể bỏ qua toàn bộ trang này.

### 1 · Xem trước và cài cục bộ (giữ nguyên Git hook)

```bash
git status --short
npx @teevee98/synapse-hub setup --target . --dry-run
```

Đọc kỹ danh sách tệp sẽ tạo. Khi chắc chắn đúng thư mục dự án và không ghi đè tệp quy tắc đang sửa dở, chạy cài cục bộ:

```bash
npx @teevee98/synapse-hub setup --target . --local-only --no-git-hook
git status --short
```

Muốn thu hẹp phạm vi cho đúng một trợ lý và bộ kỹ năng gọn (hồ sơ kỹ năng này tách biệt với `--profile` cổng kiểm định của `init`):

```bash
npx @teevee98/synapse-hub setup --target . --ide codex --profile core --local-only --no-git-hook
```

### 2 · Bảng kiểm tra nhanh cho 6 trợ lý AI

Cả 6 môi trường được tích hợp theo cơ chế triển khai tệp quy tắc và kỹ năng ngay trong kho mã nguồn (`Configuration Only`). Sau khi chạy `setup`, mở lại đúng thư mục dự án và bắt đầu một phiên chat mới:

| Trợ lý AI | Tệp triển khai trong dự án | Cách kiểm tra nhanh trong phiên mới |
| :--- | :--- | :--- |
| **OpenAI Codex** | `AGENTS.md`, `.agents/skills/`, `.codex/config.toml` | Tìm `clean-pom-crafter` trong danh sách kỹ năng; kiểm tra MCP riêng |
| **Claude Code** | `CLAUDE.md`, `.claude/commands/` | Kiểm tra `CLAUDE.md` và tìm lệnh `review` trong `.claude/commands/` |
| **Cursor** | `.cursor/rules/synapse-qa.mdc` | Mở mục project rules; hỏi trợ lý nên đặt locator ở đâu |
| **Windsurf** | `.windsurfrules`, `.windsurf/workflows/` | Kiểm tra `.windsurfrules` và tìm quy trình `debug` |
| **GitHub Copilot** | `.github/copilot-instructions.md` | Kiểm tra nguồn chỉ dẫn đang nạp trong phiên chat |
| **Antigravity** | `PROJECT_AI_GUIDE.md` | Nạp làm ngữ cảnh dự án (`setup --global` hỗ trợ đăng ký plugin tại `~/.gemini/config/plugins`) |

### 3 · Thử kiểm chứng trong khung chat

```text
/review Đọc bộ test đăng nhập. Tìm tình huống đăng nhập thất bại nhưng test vẫn đạt. Chỉ ra tệp, dòng và cách kiểm chứng. Chưa sửa mã.
```

Đối chiếu vị trí được nêu với mã nguồn thật. Nếu trợ lý trả lời chung chung, yêu cầu nó nêu rõ tệp quy tắc đã đọc và tên phương thức chứa assertion.

### 4 · Kết nối công cụ trực tiếp qua MCP Server

Để trợ lý gọi thẳng 5 công cụ cốt lõi (`synapse_lint`, `synapse_verify`, `synapse_mutate`, `synapse_distill_logs`, `synapse_security_scan`) qua giao thức MCP (stdio hoặc Streamable HTTP):

```bash
# Xem trước các AI app trên máy sẽ được đồng bộ Rules + Skills + MCP
npx @teevee98/synapse-hub sync-hosts --dry-run

# Thực thi đồng bộ không phá hủy cấu hình cá nhân
npx @teevee98/synapse-hub sync-hosts
```

Nếu dùng bản Python CLI, bạn có thể khởi động trực tiếp máy chủ stdio bằng `agent-qa mcp-serve`. Xem cấu hình chi tiết cho Cursor, Claude Desktop, Codex và Docker tại [Hướng dẫn MCP](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/guides/MCP_SETUP.md).

### 5 · Gỡ cấu hình an toàn

Luôn xem trước danh sách tệp sẽ xóa và sao lưu cấu hình riêng trước khi gỡ:

```bash
npx @teevee98/synapse-hub setup --target . --uninstall --dry-run
```

---

← [11 Cổng chất lượng](Quality-Gates) · Đọc tiếp → [7 Quy trình Agent](Workflows)
