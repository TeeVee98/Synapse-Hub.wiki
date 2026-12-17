[Sổ tay QA](Home) / 7 Quy trình Agent

## Chọn đúng quy trình từ yêu cầu đến phát hành

Sau khi [kết nối trợ lý AI](AI-Setup), thay vì viết prompt dài dòng mỗi lần, bạn gọi đúng tên quy trình (hoặc dùng lệnh slash nếu IDE hỗ trợ) để trợ lý đi theo chuẩn kiểm chứng có bằng chứng.

```mermaid
flowchart LR
  R[Yêu cầu / Story] --> M["/manual"]
  R --> P["/super-plan"]
  P --> S["/solo"]
  P -. "Tác vụ tách biệt" .-> T["/teamwork"]
  S --> D["/debug (khi lỗi)"]
  S --> V["/review"]
  T --> V
  V --> SH["/ship"]
```

### Bảng chọn nhanh 7 quy trình

| Quy trình | Khi nào nên dùng | Prompt mẫu thực tế | Cách bạn kiểm chứng kết quả |
| :--- | :--- | :--- | :--- |
| **`/manual`** | Phân tích yêu cầu/BRD, tách ca biên, xuất Excel 12 cột và bảng truy vết | `/manual Đọc yêu cầu đặt lại mật khẩu trong story.md. Tạo ca kiểm thử cho liên kết hết hạn và dùng lại. Ghi rõ điểm chưa rõ.` | Đối chiếu mã yêu cầu, xuất Excel bằng `export-excel` và kiểm tra câu hỏi mở |
| **`/super-plan`** | Lập kế hoạch kỹ thuật cho thay đổi nhiều tệp trước khi sửa code | `/super-plan Lập kế hoạch thêm bộ lọc ngày. Xét ngày trống và khoảng ngày đảo ngược.` | Kiểm tra tiêu chí nghiệm thu, phạm vi tệp ảnh hưởng và lệnh kiểm chứng |
| **`/solo`** | Thực thi lần lượt từng mốc theo chu trình **Red → Green → Refactor** | `/solo Thực hiện lần lượt các mốc trong kế hoạch bộ lọc. Ghi lại test lỗi trước khi sửa.` | Đòi bằng chứng test thất bại trước (Red), đạt sau (Green) và chạy `lint`/`verify` |
| **`/debug`** | Khoanh vùng nguyên nhân gốc từ log lỗi hoặc test chập chờn (flaky) | `/debug Tái hiện lỗi timeout trong auth.spec.ts từ ci.log. Không tăng thời gian chờ.` | Rút gọn log bằng `distill`, xác nhận nguyên nhân gốc và chạy lại test thật |
| **`/review`** | Rà soát mã test/PR theo góc nhìn đối kháng để bắt test xanh giả | `/review Tìm test vẫn xanh khi đăng nhập thất bại. Chỉ ra tệp, dòng và cách kiểm chứng.` | Đối chiếu dòng mã thực tế và chạy thử một lần cố tình làm thất bại |
| **`/teamwork`** | Chia các mốc **hoàn toàn không đụng cùng tệp** để chạy song song | `/teamwork Tách kiểm thử API và giao diện thành hai phần độc lập. Dừng nếu cùng sửa một tệp.` | Chỉ bật khi host hỗ trợ song song; kiểm tra phạm vi tệp tách biệt trước khi gộp |
| **`/ship`** | Tổng kiểm tra điều kiện phát hành trước khi merge hoặc release | `/ship Kiểm tra điều kiện phát hành. Báo cổng lỗi, cổng bỏ qua và bằng chứng còn thiếu. Không tự phát hành.` | Đối chiếu báo cáo `verify` với chính sách nhóm; người phụ trách chốt cuối cùng |

### Nguyên tắc vàng khi làm việc với trợ lý AI

1. **Một việc rõ ràng mỗi phiên:** Gắn tên tệp thật (`story.md`, `auth.spec.ts`, `ci.log`) thay vì mô tả mơ hồ.
2. **Tách bước phân tích và bước sửa mã:** Thêm câu *"Chưa sửa mã"* khi dùng `/review` hoặc `/debug` nếu muốn kiểm tra chẩn đoán trước.
3. **Không tin kết luận thiếu lệnh chạy:** Mọi xác nhận "đã xong" phải đi kèm đầu ra thực tế từ `lint`, `verify` và bộ test thật của dự án.

[Khám phá 51 kỹ năng trên Interactive Playground](https://teevee98.github.io/Synapse-Hub/vi/#interactive-playground)

---

← [Kết nối 6 AI IDE & MCP](AI-Setup) · Đọc tiếp → [GitHub Actions & CI](CI)
