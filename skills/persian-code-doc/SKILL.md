---
name: persian-code-doc
description: Generate a plain-language Persian walkthrough document (docs/راهنمای_کد_به_زبان_ساده.md) so researchers can easily understand, run, analyze, and modify generated code.
---

# Skill: Plain-Language Persian Code Documentation (`persian-code-doc`)

Invoke this skill at the end of any coding project built for a Persian-speaking researcher or student. Save the output to `docs/راهنمای_کد_به_زبان_ساده.md`:

1. **هدف پروژه و منطق علمی به زبان ساده:** Explain *what* the project solves and *why* key scientific choices were made (e.g., removing duplicates, replacing invalid zeros, `Pipeline` anti-leakage, `pos_label`) using clear, everyday Persian.
2. **نقشه فایل‌ها و توابع:** List every folder, script, and key function with a one-to-two-line plain explanation of its input, responsibility, and output.
3. **راهنمای گام‌به‌گام اجرا:** Exact copy-paste commands for running the project and tests in `VS Code` or terminal (including fallback commands such as `python -m unittest` if `pytest` isn't installed).
4. **چطور خروجی‌ها را بخوانیم و تحلیل کنیم؟** Point the user to each saved JSON/CSV/PNG file and explain what a good vs. concerning result looks like.
5. **چطور کد را تغییر دهیم؟** Give 3–4 concrete modification recipes (e.g., changing hyperparameters in `config.yaml`, swapping the dataset, or plugging in another classifier like `RandomForest`).
6. **خطاهای رایج و عیب‌یابی سریع:** List common issues (missing packages, network/OpenML errors, low memory) with crisp fixes.
7. **راستی‌آزمایی نهایی:** Confirm every filename, path, metric, and command in the guide matches the actual codebase exactly.
