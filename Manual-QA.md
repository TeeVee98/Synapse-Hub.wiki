[Sổ tay QA](Home) / Manual QA & Excel

## Từ yêu cầu đến ca kiểm thử và khung Automation

> **Yêu cầu mẫu R01** · Liên kết đặt lại mật khẩu dùng được một lần và hết hạn sau 15 phút. Từ đúng phút thứ 15, hệ thống phải từ chối liên kết.

### 1 · Tách hai điều kiện trước khi viết ca

Để biết chính xác vì sao hệ thống từ chối, mỗi ca chỉ nên thay đổi **một điều kiện**. Dùng tài khoản thử nghiệm và một liên kết mới cho từng dòng; với ca biên thời gian, dùng đồng hồ mô phỏng của môi trường kiểm thử nếu có.

| Mã | Trạng thái khi gửi mật khẩu mới | Kết quả mong đợi |
| :--- | :--- | :--- |
| `R01-01` | Chưa dùng, 14 phút 59 giây | Đổi thành công, đăng nhập được bằng mật khẩu mới |
| `R01-02` | Chưa dùng, đúng 15 phút | Từ chối, mật khẩu cũ vẫn dùng được |
| `R01-03` | Đã đổi thành công ở phút thứ 2, dùng lại ở phút thứ 3 | Từ chối lần hai, mật khẩu vừa đặt vẫn dùng được |

> **Câu hỏi cần làm rõ (Ambiguity Check)** · Nếu người dùng mở trang ở phút 14 nhưng bấm lưu ở phút 16, hệ thống xét thời điểm mở trang hay thời điểm gửi yêu cầu? Hãy ghi câu hỏi vào tài liệu yêu cầu trước khi kết luận ca này đạt hay lỗi.

### 2 · Xuất mẫu Excel 12 cột chuẩn

Cần Node.js 18+ (hoặc cài thuần Python `agent-qa`), Python 3.10+ và gói `openpyxl`:

```bash
# Tạo mẫu trống 12 cột chuẩn
npx @teevee98/synapse-hub export-excel -o cases.xlsx

# Hoặc chuyển trực tiếp bảng test case Markdown sang Excel có định dạng
npx @teevee98/synapse-hub export-excel cases.md -o cases.xlsx

# Hoặc đổ dữ liệu vào mẫu Excel sẵn có của doanh nghiệp (giữ nguyên style & công thức)
npx @teevee98/synapse-hub export-excel cases.md -t company_template.xlsx -o cases.xlsx
```

Mẫu trống tạo sẵn **12 cột**: `Case ID`, `Title`, `Requirement`, `Preconditions`, `Steps`, `Test Data`, `Expected Result`, `Risk Probability`, `Risk Impact`, `Priority`, `Status`, `Owner`. Giữ mã `R01` trong cột `Requirement` để truy vết, để trống kết quả thực tế cho tới khi chạy thật, và che liên kết đặt lại mật khẩu khi đính kèm bằng chứng.

### 3 · Kết hợp trợ lý AI với `/manual`

Nếu đã [kết nối trợ lý AI](AI-Setup), lưu yêu cầu vào `story.md` và chạy trong cuộc trò chuyện mới:

```text
/manual Đọc story.md. Viết các ca cho R01, tách điều kiện hết hạn và dùng lại. Ghi rõ dữ liệu, bước làm, kết quả mong đợi và câu hỏi còn mở. Để trống kết quả thực tế.
```

### 4 · Chuyển thẳng ca kiểm thử sang khung Automation

Khi đã chốt các ca ưu tiên tự động hóa trong tệp `cases.md`, dựng khung Clean POM (Page Object + file test) thay vì viết tay từ đầu:

```bash
# Xem trước mã sinh ra trên terminal mà chưa ghi tệp
npx @teevee98/synapse-hub scaffold-tc cases.md --print

# Sinh thư mục tests và pages
npx @teevee98/synapse-hub scaffold-tc cases.md --out tests/e2e/
```

Sau khi sinh khung, điền locator thật vào Page Object và quét lại bằng `lint` cùng `verify`.

[Hướng dẫn nhanh cho QC](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/guides/QC_QUICKSTART.md)

---

← [Cài đặt & Lộ trình](Getting-Started) · Đọc tiếp → [Automation & Clean POM](Automation)
