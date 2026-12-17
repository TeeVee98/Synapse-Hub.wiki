[Sổ tay QA](https://github.com/TeeVee98/Synapse-Hub/wiki)  /  Manual QA

## Từ yêu cầu đến ca kiểm thử

> **Yêu cầu mẫu R01** · Liên kết đặt lại mật khẩu dùng được một lần và hết hạn sau 15 phút. Từ đúng phút thứ 15, hệ thống phải từ chối liên kết.

### Tách hai điều kiện

Để biết vì sao hệ thống từ chối, mỗi ca chỉ thay đổi một điều kiện. Dùng tài khoản thử nghiệm và một liên kết mới cho mỗi dòng. Với ca biên, dùng đồng hồ mô phỏng của môi trường kiểm thử nếu có.

| Mã | Trạng thái khi gửi mật khẩu mới | Kết quả mong đợi |
| --- | --- | --- |
| R01-01 | Chưa dùng, 14 phút 59 giây | Đổi thành công, đăng nhập được bằng mật khẩu mới |
| R01-02 | Chưa dùng, đúng 15 phút | Từ chối, mật khẩu cũ vẫn dùng được |
| R01-03 | Đã đổi thành công ở phút thứ 2, dùng lại ở phút thứ 3 | Từ chối lần hai, mật khẩu vừa đặt vẫn dùng được |

**Cần làm rõ** · Nếu người dùng mở trang ở phút 14 và bấm lưu ở phút 16, hệ thống xét thời điểm nào? Ghi câu hỏi vào tài liệu yêu cầu trước khi kết luận ca này đạt hay lỗi.

### Tạo mẫu Excel

Cần Node.js 18+, Python 3.10+ và `openpyxl`. Chọn tên tệp chưa dùng.

```bash
npx @teevee98/synapse-hub export-excel -o cases.xlsx
```

Lệnh tạo **mẫu 12 cột trống**. Nhập từng ca, giữ mã R01 để truy vết và chỉ điền kết quả thực tế sau khi chạy. Khi đính kèm bằng chứng, che liên kết đặt lại mật khẩu.

Nếu đã [kết nối trợ lý AI](https://github.com/TeeVee98/Synapse-Hub/wiki/AI-Setup), lưu yêu cầu vào `story.md` rồi thử trong cuộc trò chuyện mới.

```text
/manual Đọc story.md. Viết các ca cho R01, tách điều kiện hết hạn và dùng lại. Ghi rõ dữ liệu, bước làm, kết quả mong đợi và câu hỏi còn mở. Để trống kết quả thực tế.
```

[Hướng dẫn cho QC](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/guides/QC_QUICKSTART.md)

---

Đọc tiếp → [Automation](https://github.com/TeeVee98/Synapse-Hub/wiki/Automation)
