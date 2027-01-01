# AI Research Coding Guide | راهنمای جامع کدنویسی پژوهشی با هوش مصنوعی

<div align="center">

[![License: MIT](https://img.shields.io/badge/License-MIT-0D9488.svg)](LICENSE)
[![Rules](https://img.shields.io/badge/Coding%20Rules-5%20Sets-1B365D.svg)](rules/)
[![Skills](https://img.shields.io/badge/Reusable%20Skills-7%20Skills-065F46.svg)](skills/)

**Bilingual Reference Hub (English & Persian / فارسی و انگلیسی)**  
*Plan Engineering · 5 Professional Coding Rule Sets · 7 Practical Skills · 7 Free Coding Agents · Offline Setup*

[**🇮🇷 نسخه فارسی (Persian Guide)**](fa/README.md) &nbsp; | &nbsp; [**🇬🇧 English Guide**](en/README.md) &nbsp; | &nbsp; [**📏 Rules (`rules/`)**](rules/) &nbsp; | &nbsp; [**⚡ Skills (`skills/`)**](skills/)

</div>

---

## Overview | معرفی

This bilingual repository accompanies the PhD seminar presentation **Topic 3: AI-Assisted Programming, Code Generation, Completion, and Debugging for Research & Machine Learning** (`روش پژوهش و سمینار`, Islamic Azad University — Isfahan / Khorasgan Branch, Instructor: Dr. Soltan Aghaei, Presenter: Ali Yousefi).

این مخزن مرجع دوزبانه شامل **۵ مجموعه قوانین حرفه‌ای کدنویسی**، **۷ `Skill` بسیار پرکاربرد پژوهشی**، مقایسه ابزارهای رایگان، و قالب‌های آماده برای هر ایجنت کدنویسی است.

---

## Repository Structure | ساختار مخزن

```text
ai-research-coding-guide/
├── README.md
├── LICENSE
├── fa/README.md                         # راهنمای کامل فارسی
├── en/README.md                         # Full English guide
├── rules/                               # 5 professional coding rule sets
│   ├── 01-workflow-and-planning.md
│   ├── 02-code-quality-and-architecture.md
│   ├── 03-security-and-safety.md
│   ├── 04-verification-and-honesty.md
│   └── 05-ml-scientific-rigor.md
├── skills/                              # 7 practical reusable agent skills
│   ├── paper-plot-style/SKILL.md
│   ├── ml-anti-leakage-audit/SKILL.md
│   ├── dataset-quality-audit/SKILL.md
│   ├── reproducible-experiment/SKILL.md
│   ├── persian-code-doc/SKILL.md
│   ├── scientific-code-review/SKILL.md
│   └── offline-ollama-setup/SKILL.md
└── templates/                           # Quick copy-paste starter files
    ├── PLAN.md
    ├── AGENTS.md
    └── skills/paper-plot-style/SKILL.md
```

---

## 5 Professional Rule Sets (`rules/`) | ۵ مجموعه قوانین حرفه‌ای

| # | File | Scope |
| :-: | :--- | :--- |
| 1 | [`01-workflow-and-planning.md`](rules/01-workflow-and-planning.md) | Read first · Plan before big edits · Ask on ambiguity · Minimal scope |
| 2 | [`02-code-quality-and-architecture.md`](rules/02-code-quality-and-architecture.md) | Clean style · Simplest sufficient solution · Reuse · Input validation · **UTF-8 encoding** |
| 3 | [`03-security-and-safety.md`](rules/03-security-and-safety.md) | Zero secrets · Explicit permission for installs/deletes/DB · Raw-data safety |
| 4 | [`04-verification-and-honesty.md`](rules/04-verification-and-honesty.md) | Run builds/tests · Root-cause fixes · Never fabricate · Disclose risks |
| 5 | [`05-ml-scientific-rigor.md`](rules/05-ml-scientific-rigor.md) | Deduplicate before split · Locked Test (`SHA-256`) · `Pipeline` · `pos_label` |

---

## 7 Practical Coding Skills (`skills/`) | ۷ مهارت پرکاربرد کدنویسی

| # | Skill | Purpose |
| :-: | :--- | :--- |
| 1 | [`paper-plot-style`](skills/paper-plot-style/SKILL.md) | Crisp `300 DPI` PNG/PDF figures with print-safe palette & zero overlap |
| 2 | [`ml-anti-leakage-audit`](skills/ml-anti-leakage-audit/SKILL.md) | Detect preprocessing leakage, cross-fold duplicates & `pos_label=0` traps |
| 3 | [`dataset-quality-audit`](skills/dataset-quality-audit/SKILL.md) | Systematic EDA: duplicates, impossible clinical zeros, class balance |
| 4 | [`reproducible-experiment`](skills/reproducible-experiment/SKILL.md) | Hardware logging, `config.yaml`, timing, `SHA-256` test fingerprint |
| 5 | [`persian-code-doc`](skills/persian-code-doc/SKILL.md) | Plain-language Persian guide (`docs/راهنمای_کد_به_زبان_ساده.md`) |
| 6 | [`scientific-code-review`](skills/scientific-code-review/SKILL.md) | Minimal-diff audit, quantified fix impact, tests & honest report |
| 7 | [`offline-ollama-setup`](skills/offline-ollama-setup/SKILL.md) | Zero-VPN offline `Ollama` setup + honest `Google Colab` GPU caveats |

---

## Related Repositories
- **Completed Practical Experiments (Code, 300 DPI Figures, Tests & Logs):** https://github.com/kopolart/ml-research-agent-experiments
- **ML & Deep Learning Agent Kit (`6` Rules, `4` Phased Plans & `10` Skills — English):** https://github.com/kopolart/ml-dl-research-agent-kit
- **Academic Paper Writing Kit (`5` Rules, `12` Skills & Peer-Review Plan — English):** https://github.com/kopolart/academic-paper-writing-skills

> **Warning:** Free tiers and model quotas change frequently (last reviewed December 2026 / دی ۱۴۰۵). Always keep your knowledge and fallback tools up to date.

## License
MIT © 2027 Ali Yousefi (`kopolart`)
