[Sổ tay QA](Home) / 11 Cổng chất lượng

## Hiểu 11 Cổng DoD và chọn Profile phù hợp

`lint` quét nhanh chất lượng mã nguồn test; `verify` kiểm định toàn diện chính sách chất lượng dự án qua tối đa **11 cổng Definition of Done (DoD)**.

```bash
npx @teevee98/synapse-hub init --profile standard --ci none --yes
npx @teevee98/synapse-hub verify . --config .synapse.json
```

### 1 · Đọc đúng các trạng thái kết quả

> **`SKIPPED` không phải `PASS`.** Khi báo cáo có cổng bị bỏ qua hoặc chỉ ước lượng tĩnh, hệ thống ghi rõ `PARTIAL_VERIFICATION` và chỉ tính các cổng đạt trực tiếp vào `summary.passed`.

- `PASS`: Cổng đã chạy và đạt 100% tiêu chí.
- `SKIPPED`: Cổng không nằm trong profile hiện tại hoặc chưa có báo cáo đầu vào (ví dụ chưa có artifact tải ở Gate 10).
- `HEURISTIC_PASS`: Xuất hiện ở **Gate 8** khi chạy tĩnh (chưa gắn `--test-cmd`) — chỉ mang tính ước lượng độ nhạy assertion, muốn xác nhận thực nghiệm cần chạy live mutation trên bộ test thật.

### 2 · So sánh 3 Profile cấu hình (`.synapse.json`)

| Profile | Cổng thực thi | Kết quả mẫu (2 tệp Clean POM) | Khi nào nên chọn |
| :--- | :--- | :--- | :--- |
| **`starter`** | Cổng 1, 6, 7 | `3 PASS, 8 SKIPPED` | Dự án mới làm quen, muốn chặn test xanh giả và lộ bí mật trước (chưa siết Clean POM) |
| **`standard`** | Cổng 1, 2, 3, 5, 6, 7 | `6 PASS, 5 SKIPPED` | **Khuyên dùng cho đội Automation** — siết thêm Clean POM, đường dẫn di động và file rác |
| **`enterprise`** | Cổng 1 → 11 | Đầy đủ chính sách | Trước release hoặc chuẩn doanh nghiệp (cần mã có biểu thức đột biến cho Gate 8 và báo cáo tải `reports/perf/` cho Gate 10) |

### 3 · Tra cứu nhanh 11 Cổng & Cách sửa trong 1 dòng

| Cổng | Tên cổng | Phát hiện điều gì | Cách sửa nhanh khi báo lỗi |
| :---: | :--- | :--- | :--- |
| **1** | **UTF-8 No BOM** | Tệp mã/cấu hình chứa byte BOM (`0xEF 0xBB 0xBF`) | Lưu lại tệp ở định dạng **UTF-8** không BOM |
| **2** | **Path Portability** | Hardcode đường dẫn máy cá nhân (`C:\...`, `/Users/...`) | Đổi sang đường dẫn tương đối tính từ thư mục gốc dự án |
| **3** | **Clean POM** | Locator thô trong tệp test hoặc kế thừa Page Class > 1 tầng | Đưa locator/tương tác vào Page Object kế thừa trực tiếp `BasePage` |
| **4** | **Anti-Drift Docs** | Tài liệu AI tham chiếu PageClass ảo hoặc link tương đối gãy | Cập nhật lại đường dẫn và tên lớp khớp codebase thật |
| **5** | **Blacklist & Crumbs** | Tệp rác (`*.tmp`, `*.bak`, `*.heapsnapshot`) hoặc `@crumbs` sót lại | Xóa tệp tạm khỏi repo và dọn dấu vết debug trước khi commit |
| **6** | **Credential Sentinel** | Mật khẩu plaintext, API token, private key, chuỗi bí mật entropy cao | Chuyển sang biến môi trường / `.env` đã khai báo trong `.gitignore` |
| **7** | **Static & Fake-Pass** | Test 0 assert, `sleep`/`waitForTimeout` cứng (≥ 3000ms), `catch` nuốt lỗi | Thêm assertion thật, dùng web-first wait và xử lý ngoại lệ rõ ràng |
| **8** | **Mutation Score** | Assertion hời hợt (tautology) không diệt được ≥ 80% đột biến | Siết chặt assertion và xác nhận live bằng `--test-cmd` |
| **9** | **Skill Collision** | File `SKILL.md` sai schema, trùng mô tả (cosine ≥ 0.75) hoặc lệch lockfile | Viết rõ phạm vi kích hoạt cho từng kỹ năng và đồng bộ lockfile |
| **10** | **Perf & SLA** | Độ trễ P95 > 500ms, P99 > 1000ms, lỗi > 1% hoặc thiếu báo cáo tải | Tối ưu API/query, tạo lại báo cáo k6/JMeter hoặc chỉnh ngưỡng SLA |
| **11** | **Token Reduction** | Kiểm định nội bộ 15 tầng giảm token của Synapse Hub | Tự động `SKIPPED` ở dự án khách hàng (`target` mode) |

[Tài liệu kỹ thuật đầy đủ 11 Cổng DoD](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/reference/QUALITY_GATES.md)

---

← [Automation & Clean POM](Automation) · Đọc tiếp → [Kết nối 6 AI IDE & MCP](AI-Setup)
