[Sổ tay QA](Home) / Cấu hình dự án

## Tùy biến `.synapse.json` theo chính sách của đội ngũ

Synapse Hub đọc cấu hình theo thứ tự ưu tiên: cờ `--config <path>` → `synapse.config.json` → `.synapse.json`. Với dự án ứng dụng (client/spoke), dùng lệnh sau để tạo nhanh `.synapse.json`:

```bash
npx @teevee98/synapse-hub init --profile standard --ci none --yes
```

### 1 · Mẫu `.synapse.json` thực chiến

```json
{
  "$schema": "https://raw.githubusercontent.com/TeeVee98/Synapse-Hub/main/docs/schemas/synapse.config.schema.json",
  "project": {
    "name": "My-QA-Suite",
    "author": "QA Team"
  },
  "testcase_export": {
    "template_path": "templates/company_tc_template.xlsx",
    "sample_sheet": "Test Cases",
    "default_output_dir": "reports"
  },
  "quality_gates": {
    "profile": "standard",
    "mutation_min_score": 80,
    "gates": {
      "gate_1_bom_check": true,
      "gate_2_path_portability": true,
      "gate_3_clean_pom": true,
      "gate_5_cleanup_blacklist": true,
      "gate_6_credential_security": true,
      "gate_7_infer_linter": true
    }
  },
  "infer_linter": {
    "strict": true,
    "exclude_paths": [".git", "node_modules", "reports", "tests/legacy"],
    "custom_assertion_patterns": ["verifyCheckoutDone", "expectApiOk"],
    "ignore_rules": {
      "tests/smoke": ["HARD_DELAY_ANTI_PATTERN"]
    }
  },
  "performance": {
    "sla": {
      "p95_ms": 500,
      "p99_ms": 1000,
      "max_error_rate_pct": 1.0,
      "max_p95_regression_pct": 15.0
    }
  }
}
```

### 2 · Các tùy chỉnh hay dùng nhất sau tuần đầu áp dụng

| Nhu cầu thực tế | Trường cấu hình cần chỉnh | Lưu ý quan trọng |
| :--- | :--- | :--- |
| **Bỏ qua thư mục test cũ (legacy)** | `infer_linter.exclude_paths` | Giữ danh sách hẹp; tránh loại trừ cả thư mục `tests/` chính |
| **Khai báo hàm assert tự viết** | `infer_linter.custom_assertion_patterns` | Giúp `lint` không báo nhầm `NO_ASSERTION_IN_TEST` khi assertion bọc trong helper |
| **Ngoại lệ quy tắc theo thư mục con** | `infer_linter.ignore_rules` hoặc `overrides` | Chỉ phạm vi theo thư mục tương đối (ví dụ `tests/smoke`), không tắt toàn dự án |
| **Bật/tắt từng cổng DoD** | `quality_gates.gates.<gate_name>` | Cổng đặt `false` sẽ hiện `SKIPPED` chứ không tính là `PASS` |
| **Gắn mẫu Excel công ty mặc định** | `testcase_export.template_path` | Chạy `export-excel cases.md -o cases.xlsx` sẽ tự clone mẫu giữ nguyên style |
| **Điều chỉnh ngưỡng tải Gate 10** | `performance.sla` (`p95_ms`, `p99_ms`, `max_error_rate_pct`) | Áp dụng khi phân tích báo cáo JMeter `.jtl` hoặc k6 JSON trong `reports/perf/` |

### 3 · Biến môi trường hữu ích

| Biến môi trường | Tác dụng |
| :--- | :--- |
| `SYNAPSE_ALLOW_SEMANTIC_LOCATORS=1` | Cho phép gọi Playwright semantic locator (như `getByRole`) ngay trong tệp test dưới Gate 3 khi đội chủ động lựa chọn |
| `PYTHONIOENCODING=utf-8` | Tránh lỗi hiển thị tiếng Việt trên terminal Windows |
| `SYNAPSE_LANG=vi` (hoặc `en`) | Cố định ngôn ngữ đầu ra CLI |
| `SYNAPSE_AUTO_SYNC_HOSTS=0` | Tắt tự động đồng bộ nền cho các AI app khi khởi động MCP Server |

[Schema JSON đầy đủ (`synapse.config.schema.json`)](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/schemas/synapse.config.schema.json)

---

← [11 Cổng chất lượng](Quality-Gates) · Đọc tiếp → [Kết nối 6 AI IDE & MCP](AI-Setup)
