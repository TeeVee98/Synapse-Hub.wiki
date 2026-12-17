## 🧠 Synapse Hub · Sổ tay QA thực chiến

Synapse Hub biến yêu cầu nghiệp vụ thành bộ kiểm thử có bằng chứng thực thi: chuẩn hóa **51 kỹ năng QA**, **7 quy trình AI** và **11 cổng kiểm định** chạy ngay trên terminal và CI. Mọi lệnh kiểm tra cục bộ chạy độc lập, không cần API key hay tài khoản AI.

**[Thử trên trình duyệt](https://teevee98.github.io/Synapse-Hub/vi/#interactive-playground)** · [Cài đặt](Getting-Started) · [Ví dụ Playwright](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.md#demo) · [English Overview](Home-EN)

![Minh họa quy trình phát hiện lỗi và sửa test](https://raw.githubusercontent.com/TeeVee98/Synapse-Hub/main/docs/diagrams/synapse-demo.vi.webp)

*Quy trình thực tế từ pull request đến VS Code — [Mở ảnh kích thước đầy đủ](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/diagrams/synapse-demo.vi.webp).*

```mermaid
flowchart LR
  A[Yêu cầu / Mã test] --> B[Trợ lý AI & 51 Kỹ năng]
  B --> C[CLI: lint & verify 11 Cổng]
  A --> C
  C --> D[Bằng chứng & Người kiểm thử rà soát]
```

### Bạn đang muốn làm gì?

| Công việc | Hướng dẫn | Kết quả đạt được |
| :--- | :--- | :--- |
| Cài đặt & kiểm tra môi trường | **[Cài đặt & Lộ trình](Getting-Started)** | Chọn `npx`, `pip` hoặc VS Code và chạy `doctor` |
| Viết ca kiểm thử từ yêu cầu | **[Manual QA & Excel](Manual-QA)** | Tách điều kiện biên, xuất Excel 12 cột và nối sang `scaffold-tc` |
| Bắt test "xanh giả" & giữ Clean POM | **[Automation & Clean POM](Automation)** | Quét `lint`, tách Page Object và thử test hai chiều |
| Hiểu `PASS`, `SKIPPED` và 3 profile | **[11 Cổng chất lượng](Quality-Gates)** | Chọn `starter` / `standard` / `enterprise` và sửa từng cổng |
| Tùy biến `.synapse.json` & SLA cho đội | **[Cấu hình dự án](Configuration)** | Loại trừ legacy, thêm helper assert, mẫu Excel và ngưỡng SLA |
| Gắn kỹ năng vào 6 AI IDE & MCP | **[Kết nối 6 AI IDE & MCP](AI-Setup)** | Cấu hình cục bộ an toàn với `--dry-run` và kết nối MCP |
| Chọn đúng lệnh `/manual` → `/ship` | **[7 Quy trình Agent](Workflows)** | Bảng chọn quy trình, prompt mẫu và cách kiểm chứng |
| Kiểm tra tự động trên pull request | **[GitHub Actions & CI](CI)** | Workflow chạy `verify`, PR comment và SARIF Code Scanning |
| Xử lý lỗi Windows, PATH hoặc kết quả lạ | **[Gỡ lỗi & FAQ](Troubleshooting)** | Tra cứu theo dấu hiệu, rút gọn log bằng `distill` |

### Kiểm tra bộ test đầu tiên trong 30 giây

Từ thư mục gốc dự án có Node.js 18+, thay `./tests` bằng thư mục test của bạn:

```bash
npx @teevee98/synapse-hub lint ./tests
```

Đầu ra thực tế khi phát hiện một bài test chỉ đợi 5 giây và không có assertion:

```text
[Synapse Native-JS Linter] Scanned 1 file(s) | Clean: 0/1 | Critical: 1 | Warnings: 1 | Health: 0.0%
  [CRITICAL] EXCESSIVE_HARD_DELAY (tests/login.spec.ts:3) - Static sleep of 5000ms found ('await page.waitForTimeout(5000);'). Replace with dynamic Smart Wait.
  [WARNING] NO_ASSERTION_IN_TEST (tests/login.spec.ts:2) - Test contains no verification or assertion statements.
```

> **Lưu ý quan trọng** · Luôn xem số tệp đã quét (`Scanned N file(s)`) trước khi tin kết quả. Nếu thư mục sai hoặc rỗng, `lint` trả mã thoát `2` kèm `NO_ELIGIBLE_FILES` thay vì báo đạt giả. Sau khi quét tĩnh, luôn chạy bộ test thật của dự án để xác nhận hành vi.

---

Đọc tiếp → [Cài đặt & Lộ trình](Getting-Started) · [Manual QA & Excel](Manual-QA)
