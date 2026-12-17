[Sổ tay QA](Home) / Automation & Clean POM

## Vì sao đăng nhập thất bại mà test vẫn xanh?

Nếu bài test chỉ bấm nút đăng nhập rồi gọi `waitForTimeout(5000)`, cả trang tổng quan lẫn thông báo sai mật khẩu đều có thể khiến bài test kết thúc bình thường và báo đạt giả.

### 1 · Tìm vị trí đáng ngờ bằng `lint`

Chạy ở thư mục gốc dự án với Node.js 18+ và npm:

```bash
npx @teevee98/synapse-hub lint ./tests
```

Đầu ra thực tế khi phát hiện test ngủ cứng và thiếu assertion (mã thoát `1`):

```text
[Synapse Native-JS Linter] Scanned 1 file(s) | Clean: 0/1 | Critical: 1 | Warnings: 1 | Health: 0.0%
  [CRITICAL] EXCESSIVE_HARD_DELAY (tests/login.spec.ts:3) - Static sleep of 5000ms found ('await page.waitForTimeout(5000);'). Replace with dynamic Smart Wait.
  [WARNING] NO_ASSERTION_IN_TEST (tests/login.spec.ts:2) - Test contains no verification or assertion statements.
```

- `EXCESSIVE_HARD_DELAY`: cảnh báo khoảng chờ cố định. Thay bằng tín hiệu người dùng thật sự nhìn thấy khi thao tác hoàn tất.
- `NO_ASSERTION_IN_TEST`: nhắc kiểm tra bài test đang xác nhận điều gì. Nếu phép kiểm tra nằm trong Page Object, hãy đọc kỹ phương thức được gọi.

### 2 · Tách Clean POM và kiểm tra đúng kết quả

Đặt locator và assertion vào `pages/DashboardPage.ts`, giữ tệp test chỉ mô tả bước nghiệp vụ:

```ts
// pages/DashboardPage.ts
import { expect, type Page } from '@playwright/test';

export class DashboardPage {
  constructor(private readonly page: Page) {}

  async expectReady() {
    await expect(
      this.page.getByRole('heading', { name: 'Dashboard', exact: true })
    ).toBeVisible();
  }
}
```

Sau thao tác đăng nhập trong tệp test, gọi `await dashboard.expectReady()`. Sau đó kiểm chứng bằng **cả hai lệnh** `lint` và `verify`:

```bash
npx @teevee98/synapse-hub lint .
npx @teevee98/synapse-hub init --profile standard --ci none --yes
npx @teevee98/synapse-hub verify . --config .synapse.json
```

> **Phân biệt ba lớp kiểm tra** · `lint` bắt lỗi tĩnh trong test (`sleep` cứng, 0 assert, nuốt ngoại lệ); `verify` (Gate 3) chặn locator thô viết trực tiếp trong tệp test dù `lint` đã đạt; còn Playwright/Pytest thực thi luồng thật trên trình duyệt hoặc API. [Xem ví dụ hai tệp hoàn chỉnh](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.md#demo).

### 3 · Thử cả hai chiều để chắc chắn không "xanh giả"

| Lần chạy trong môi trường thử nghiệm | Điều cần quan sát |
| :--- | :--- |
| Tài khoản hợp lệ | Test đạt khi tiêu đề `Dashboard` xuất hiện |
| Cố tình dùng thông tin sai với cùng phép kiểm tra thành công, trong phiên sạch | Test **phải thất bại** ngay tại bước `expectReady()` |

Nếu cả hai đều đạt, kiểm tra xem phiên đăng nhập có đang được lưu sẵn (`storageState`/cookie) hoặc tiêu đề có xuất hiện cả ở trang công khai hay không. Khôi phục dữ liệu hợp lệ sau khi thử và viết riêng ca đăng nhập sai để xác nhận thông báo lỗi.

### 4 · Dựng nhanh dự án mới & Hỗ trợ đa framework

Bạn có thể tạo khung dự án chuẩn Clean POM cho **5 framework** chỉ với một lệnh:

```bash
npx @teevee98/synapse-hub new my-tests --template playwright --profile starter
```

| Framework | Giá trị `--template` | Bộ ví dụ mẫu trong kho mã nguồn |
| :--- | :--- | :--- |
| **Playwright (TS)** | `playwright` | [examples/playwright-crm-suite](https://github.com/TeeVee98/Synapse-Hub/tree/main/examples/playwright-crm-suite) |
| **Pytest (API / UI)** | `pytest` | [examples/pytest-api-suite](https://github.com/TeeVee98/Synapse-Hub/tree/main/examples/pytest-api-suite) |
| **Cypress** | `cypress` | [examples/cypress-ecommerce-suite](https://github.com/TeeVee98/Synapse-Hub/tree/main/examples/cypress-ecommerce-suite) |
| **Katalon (Groovy)** | `katalon` | [examples/katalon-suite](https://github.com/TeeVee98/Synapse-Hub/tree/main/examples/katalon-suite) |
| **Selenium** | `selenium` | [examples/selenium-suite](https://github.com/TeeVee98/Synapse-Hub/tree/main/examples/selenium-suite) |

---

← [Manual QA & Excel](Manual-QA) · Đọc tiếp → [11 Cổng chất lượng](Quality-Gates)
