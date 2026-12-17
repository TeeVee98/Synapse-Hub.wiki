[Sổ tay QA](Home) / GitHub Actions & CI

## Dùng cùng một bộ quy tắc ở máy cá nhân và trên pull request

### 1 · Chạy cục bộ trước khi đưa lên CI

Với dự án chưa có `.synapse.json`, tạo cấu hình một lần từ thư mục gốc rồi kiểm chứng ngay tại máy:

```bash
npx @teevee98/synapse-hub init --profile standard --ci none --yes
npx @teevee98/synapse-hub verify . --config .synapse.json
```

Đọc kỹ từng dòng trạng thái. `SKIPPED` nghĩa là cổng đó chưa chạy — xem bảng [11 Cổng chất lượng](Quality-Gates) để biết phạm vi từng profile trước khi dùng báo cáo làm điều kiện duyệt PR.

### 2 · Tích hợp cơ bản trên GitHub Actions

Commit `.synapse.json` vào Git và tạo `.github/workflows/synapse.yml`. Ví dụ dưới đây ghim phiên bản [v5.9.4](https://github.com/TeeVee98/Synapse-Hub/releases/tag/v5.9.4) để đảm bảo ổn định — **hãy thay bằng tag mới nhất tại [Releases](https://github.com/TeeVee98/Synapse-Hub/releases)** khi nâng cấp:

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
      - uses: TeeVee98/Synapse-Hub@v5.9.4
        with:
          mode: target
          config: .synapse.json
          pr-comment: 'false'
          upload-sarif: 'false'
```

### 3 · Bật bình luận PR và SARIF Code Scanning (tùy chọn)

Khi muốn tự động bình luận tóm tắt lên Pull Request và đẩy cảnh báo lên tab **Security → Code Scanning**, cấp thêm quyền `pull-requests: write` và `security-events: write`:

```yaml
permissions:
  contents: read
  pull-requests: write
  security-events: write
```

Và bật các tham số tương ứng trong bước Action:

```yaml
      - uses: TeeVee98/Synapse-Hub@v5.9.4
        with:
          mode: target
          config: .synapse.json
          format: sarif
          pr-comment: 'true'
          upload-sarif: 'true'
```

### 4 · Tích hợp GitLab CI & Jenkins

Nếu nhóm dùng **GitLab CI** (`.gitlab-ci.yml`):

```yaml
synapse-qa-gate:
  stage: test
  image: node:20-bookworm
  before_script:
    - apt-get update && apt-get install -y python3 python3-pip
  script:
    - npx --yes @teevee98/synapse-hub verify . --config .synapse.json
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

Nếu nhóm dùng **Jenkins Declarative Pipeline** (`Jenkinsfile`, yêu cầu agent có Node.js 18+ và Python 3.10+):

```groovy
stage('Synapse QA Gate') {
    steps {
        sh 'npx --yes @teevee98/synapse-hub verify . --config .synapse.json'
    }
}
```

### 5 · Chọn chiến lược chạy: PR hằng ngày vs Trước phát hành

| Bối cảnh | Profile & tham số gợi ý | Mục tiêu |
| :--- | :--- | :--- |
| **Mỗi Pull Request** | `standard` + `changed-only: 'true'` | Nhanh, chặn ngay test xanh giả, vi phạm Clean POM, bí mật và file rác |
| **Trước release / Nightly** | `enterprise` + `test-cmd: 'npx playwright test'` (hoặc `pytest`) | Bật đủ 11 cổng, chạy live mutation Gate 8 và kiểm tra SLA tải Gate 10 |

### 6 · Đọc và đối chiếu kết quả trên Pull Request

Mở **Checks → Synapse QA** và đối chiếu tên các cổng đã chạy với kết quả cục bộ. Nếu có sai lệch, kiểm tra cùng lúc 3 yếu tố: phiên bản tag Synapse Hub, thư mục làm việc và nội dung `.synapse.json` tại cùng commit. Luôn giữ bước chạy bộ test thật của dự án trong CI để xác nhận hành vi ứng dụng.

[Hướng dẫn CI/CD chi tiết](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/guides/CI_CD_INTEGRATION.md) · [Tham số Action (`action.yml`)](https://github.com/TeeVee98/Synapse-Hub/blob/main/action.yml)

---

← [7 Quy trình Agent](Workflows) · Đọc tiếp → [Gỡ lỗi & FAQ](Troubleshooting)
