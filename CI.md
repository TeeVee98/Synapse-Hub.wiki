[Sổ tay QA](https://github.com/TeeVee98/Synapse-Hub/wiki)  /  GitHub Actions

## Dùng cùng quy tắc ở máy cá nhân và trên pull request

### Chạy cục bộ trước

Với dự án chưa có `.synapse.json`, tạo cấu hình một lần từ thư mục gốc. Nếu đã có tệp này, chuyển thẳng đến bước kiểm tra.

```bash
npx @teevee98/synapse-hub init --profile standard --ci none --yes
```

```bash
npx @teevee98/synapse-hub verify . --config .synapse.json
```

Đọc từng dòng kết quả. `SKIPPED` nghĩa là bước đó chưa chạy. Kiểm tra phạm vi và điều kiện của bước trước khi dùng báo cáo để duyệt thay đổi.

### Thêm vào GitHub Actions

Đưa `.synapse.json` vào Git. Ví dụ dưới đây dùng phiên bản cố định [v5.9.3](https://github.com/TeeVee98/Synapse-Hub/releases/tag/v5.9.3). Lưu thành `.github/workflows/synapse.yml` nếu dự án chưa có quy trình tương đương.

```yaml
name: Synapse QA
on: [pull_request]
permissions:
  contents: read
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: TeeVee98/Synapse-Hub@v5.9.3
        with:
          mode: target
          config: .synapse.json
          pr-comment: 'false'
          upload-sarif: 'false'
```

### Đọc kết quả trên pull request

Mở **Checks → Synapse QA** và đối chiếu tên các bước đã chạy với kết quả cục bộ. Nếu khác nhau, so sánh phiên bản Hub, thư mục làm việc và nội dung cấu hình tại cùng commit. Giữ bước chạy bộ test của dự án trong CI để kiểm chứng hành vi thực tế.

[Tài liệu CI/CD](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/guides/CI_CD_INTEGRATION.md) · [Tham số của Action](https://github.com/TeeVee98/Synapse-Hub/blob/v5.9.3/action.yml)

---

Đọc tiếp → [Gỡ lỗi](https://github.com/TeeVee98/Synapse-Hub/wiki/Troubleshooting)
