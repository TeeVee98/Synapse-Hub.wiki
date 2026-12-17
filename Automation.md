[Sổ tay QA](https://github.com/TeeVee98/Synapse-Hub/wiki)  /  Automation

## Vì sao đăng nhập thất bại mà test vẫn xanh?

Nếu bài test chỉ bấm nút đăng nhập và đợi 5 giây, cả trang tổng quan lẫn thông báo sai mật khẩu đều có thể khiến nó kết thúc bình thường.

### 1 · Tìm vị trí đáng ngờ

Chạy ở thư mục gốc dự án với Node.js 18+ và npm.

```bash
npx @teevee98/synapse-hub lint ./tests
```

- `EXCESSIVE_HARD_DELAY` chỉ ra khoảng chờ cố định. Chọn tín hiệu mà người dùng nhìn thấy khi thao tác hoàn tất.
- `NO_ASSERTION_IN_TEST` nhắc bạn kiểm tra bài test thực sự xác nhận điều gì. Nếu phép kiểm tra ở lớp trang, hãy đọc cả phương thức được gọi.

### 2 · Kiểm tra đúng kết quả

Với ứng dụng mẫu, chỉ người đăng nhập thành công mới thấy tiêu đề Dashboard. Đặt phương thức sau trong lớp `DashboardPage` của Playwright đã có `this.page` và đã nhập `expect`.

```ts
async expectReady() {
  await expect(
    this.page.getByRole('heading', { name: 'Dashboard', exact: true })
  ).toBeVisible()
}
```

Sau thao tác đăng nhập trong test, gọi `await dashboard.expectReady()`. Thay tiêu đề theo ứng dụng thật. [Xem ví dụ đầy đủ với hai tệp](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.md#demo).

### 3 · Thử cả hai chiều

| Lần chạy trong môi trường thử nghiệm | Điều cần quan sát |
| --- | --- |
| Tài khoản hợp lệ | Test đạt khi tiêu đề xuất hiện |
| Cố tình dùng thông tin sai với cùng phép kiểm tra thành công, trong phiên sạch | Test phải thất bại ở bước kiểm tra tiêu đề |

Nếu cả hai đều đạt, kiểm tra phiên đăng nhập lưu sẵn và xem tiêu đề có xuất hiện cả ở trang công khai không. Sau phép thử, khôi phục dữ liệu hợp lệ. Viết riêng ca đăng nhập sai để xác nhận thông báo lỗi.

**Ba kết quả cần phân biệt** · `lint` quét mã, `verify` áp dụng các quy tắc của dự án, còn Playwright chạy luồng trên trình duyệt.

---

Đọc tiếp → [Trợ lý AI](https://github.com/TeeVee98/Synapse-Hub/wiki/AI-Setup)
