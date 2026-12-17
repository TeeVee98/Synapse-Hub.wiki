[Sổ tay QA](Home) / Cài đặt & Lộ trình

## Chọn kênh cài đặt phù hợp

Mọi lệnh kiểm tra cục bộ (`lint`, `verify`, `doctor`, `distill`) chạy độc lập trên máy cá nhân và CI — **không cần tài khoản AI hay API key**.

| Kênh | Lệnh / Nguồn | Yêu cầu & Phù hợp khi |
| :--- | :--- | :--- |
| **npx (nhanh nhất)** | `npx @teevee98/synapse-hub <lệnh>` | Node.js 18+ và npm. Quét JS/TS chạy ngay bằng Node; đầy đủ tính năng cần thêm Python 3.10+ và Git |
| **npm (cố định trong dự án)** | `npm install -D @teevee98/synapse-hub`<br>`npm install -g @teevee98/synapse-hub` | Muốn ghim phiên bản trong `package.json` (`-D`) hoặc dùng toàn cục (`-g`) |
| **Python CLI (không cần Node)** | `python -m pip install git+https://github.com/TeeVee98/Synapse-Hub.git` | Python 3.10+. Dùng trực tiếp `agent-qa doctor`, `agent-qa lint ./tests`; cài thêm `openpyxl` nếu xuất Excel |
| **VS Code Extension** | [QA Sentinel Toolkit](https://marketplace.visualstudio.com/items?itemName=Teevee98.synapse-hub-vscode) | Muốn chạy lint, xem cổng chất lượng và xuất Excel ngay trong giao diện VS Code |

> **Lưu ý tên gói npm** · Luôn dùng gói có scope **`@teevee98/synapse-hub`**. Gói không có scope `synapse-hub@3.0.1` là bản cũ không còn duy trì.

### Kiểm tra sức khỏe môi trường

Chạy lệnh sau tại thư mục gốc dự án để xác nhận phiên bản Node.js, Python, Git và cấu hình sẵn sàng:

```bash
npx @teevee98/synapse-hub doctor
```

*(Nếu cài qua Python CLI, thay `npx @teevee98/synapse-hub` bằng `agent-qa` cho mọi lệnh trong Sổ tay này.)*

### Chọn lộ trình bắt đầu

| Nếu vai trò của bạn là... | Bắt đầu ngay tại | Lệnh đầu tiên |
| :--- | :--- | :--- |
| **Manual QA / QC** | [Manual QA & Excel](Manual-QA) | `npx @teevee98/synapse-hub export-excel -o cases.xlsx` |
| **Automation QA / SDET** | [Automation & Clean POM](Automation) | `npx @teevee98/synapse-hub lint ./tests` |
| **Tech Lead / DevOps** | [11 Cổng chất lượng](Quality-Gates) → [GitHub Actions & CI](CI) | `npx @teevee98/synapse-hub init --profile standard --ci none --yes` |
| **Dùng AI IDE hằng ngày** | [Kết nối 6 AI IDE & MCP](AI-Setup) → [7 Quy trình Agent](Workflows) | `npx @teevee98/synapse-hub setup --target . --dry-run` |

### Dùng 1 chạm trong VS Code / Cursor (không cần gõ lệnh)

Nếu bạn là Manual QC hoặc thích thao tác trực quan, cài tiện ích **[Synapse Hub - Enterprise AI QA Sentinel](https://marketplace.visualstudio.com/items?itemName=Teevee98.synapse-hub-vscode)** trên VS Code Marketplace, sau đó mở biểu tượng chiếc khiên **Synapse Hub** ở thanh bên trái (`QA Sentinel Toolkit`) hoặc nhấn `Ctrl+Shift+P` (`Cmd+Shift+P` trên macOS) và tìm:

- `Synapse Hub: Run Meta Infer AST Linter` — quét test xanh giả và gạch chân vị trí lỗi ngay trong editor.
- `Synapse Hub: Run 11 Quality Gates DoD Verification` — chạy bộ cổng kiểm định DoD cho toàn dự án.
- `Synapse Hub: Export Test Cases to Excel` — xuất mẫu Excel 12 cột hoặc chuyển bảng Markdown sang `.xlsx`.
- `Synapse Hub: Set Up Project and CI` — khởi tạo `.synapse.json` và cấu hình CI ngay trong giao diện.
- `Synapse Hub: Run Environment Doctor & Diagnostics` — kiểm tra Node.js, Python và PATH chỉ với 1 lần bấm.

### Cập nhật và gỡ bỏ an toàn

- **Cập nhật:** Nâng cấp theo kênh đã cài (ví dụ `npm update @teevee98/synapse-hub`), sau đó chạy `npx @teevee98/synapse-hub setup --target . --dry-run` để kiểm tra khác biệt cấu hình AI.
- **Gỡ cấu hình khỏi dự án:** Luôn xem trước danh sách tệp sẽ xóa (và sao lưu cấu hình riêng nếu có):

```bash
npx @teevee98/synapse-hub setup --target . --uninstall --dry-run
```

Chỉ bỏ `--dry-run` sau khi đối chiếu kỹ danh sách tệp, rồi gỡ riêng CLI bằng `npm uninstall @teevee98/synapse-hub` (hoặc `python -m pip uninstall synapse-hub`).

---

← [Trang chủ](Home) · Đọc tiếp → [Manual QA & Excel](Manual-QA)
