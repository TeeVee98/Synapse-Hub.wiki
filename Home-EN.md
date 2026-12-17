[Vietnamese Handbook](Home) / English Overview

## 🧠 Synapse Hub · Quick English Guide

**Synapse Hub** turns requirements into evidence-backed tests by combining **51 standardized QA skills**, **15 agent roles**, **7 end-to-end workflows**, and **11 deterministic quality gates** in your terminal and CI. All local checks run standalone — no AI subscription or API key required.

**[Interactive Playground](https://teevee98.github.io/Synapse-Hub/#interactive-playground)** · [Full English README](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.en.md) · [Vietnamese Wiki](Home)

![Animated walkthrough of catching and fixing a fake-pass test](https://raw.githubusercontent.com/TeeVee98/Synapse-Hub/main/docs/diagrams/synapse-demo.webp)

### Essential Commands (Node.js 18+ or Python 3.10+)

```bash
# 1. Check local runtime health (Node, Python, Git)
npx @teevee98/synapse-hub doctor

# 2. Catch fake-pass tests (0 asserts, hard sleeps, swallowed errors)
npx @teevee98/synapse-hub lint ./tests

# 3. Initialize project policy (.synapse.json) and run quality gates
npx @teevee98/synapse-hub init --profile standard --ci none --yes
npx @teevee98/synapse-hub verify . --config .synapse.json

# 4. Preview and install AI assistant rules locally (safe dry-run first)
npx @teevee98/synapse-hub setup --target . --dry-run
npx @teevee98/synapse-hub setup --target . --local-only --no-git-hook

# 5. Export a 12-column ISO 29119-3 Excel template (requires openpyxl)
npx @teevee98/synapse-hub export-excel -o cases.xlsx
```

*(Pure Python users can install with `python -m pip install git+https://github.com/TeeVee98/Synapse-Hub.git` and replace `npx @teevee98/synapse-hub` with `agent-qa`.)*

### Quality Gate Profiles at a Glance

> **`SKIPPED` is never `PASS`.** Runs with skipped or heuristic-only gates report `PARTIAL_VERIFICATION`.

| Profile | Active Gates | Recommended For |
| :--- | :--- | :--- |
| **`starter`** | Gates 1, 6, 7 (`3 PASS, 8 SKIPPED`) | First-time onboarding (UTF-8 No BOM, secrets, fake-pass lint) |
| **`standard`** | Gates 1, 2, 3, 5, 6, 7 (`6 PASS, 5 SKIPPED`) | Daily automation teams enforcing Clean POM & path portability |
| **`enterprise`** | Gates 1 → 11 | Full release governance (live mutation testing & perf SLA) |

### Full English Documentation Map

| Topic | Documentation |
| :--- | :--- |
| **Overview & 60-Second Demo** | [README.en.md](https://github.com/TeeVee98/Synapse-Hub/blob/main/README.en.md) |
| **3-Minute QC Quickstart** | [docs/guides/QC_QUICKSTART.en.md](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/guides/QC_QUICKSTART.en.md) |
| **11 DoD Quality Gates Reference** | [docs/reference/QUALITY_GATES.en.md](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/reference/QUALITY_GATES.en.md) |
| **CI/CD & GitHub Actions Integration** | [docs/guides/CI_CD_INTEGRATION.en.md](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/guides/CI_CD_INTEGRATION.en.md) |
| **6 AI IDEs & MCP Server Setup** | [docs/guides/MCP_SETUP.en.md](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/guides/MCP_SETUP.en.md) |
| **CLI Reference & Architecture** | [docs/CLI_REFERENCE.en.md](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/CLI_REFERENCE.en.md) · [docs/ARCHITECTURE.en.md](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/ARCHITECTURE.en.md) |
| **Contributing & Bug Reports** | [docs/CONTRIBUTING.en.md](https://github.com/TeeVee98/Synapse-Hub/blob/main/docs/CONTRIBUTING.en.md) · [GitHub Issues](https://github.com/TeeVee98/Synapse-Hub/issues) |

---

[↑ Vietnamese Wiki Home](Home)
