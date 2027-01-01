# Rule 02 — Code Quality & Clean Architecture (کیفیت کد و معماری)

## Core Rules
1. **Match existing style & architecture:** Follow the repository's naming conventions, module boundaries, formatting, and typing patterns.
2. **Simplest sufficient solution:** Prefer clear, readable, maintainable code over clever abstractions or premature over-engineering.
3. **Reuse before creating:** Search for existing helpers, utilities, and pipelines before writing duplicate logic.
4. **Modular separation of concerns:** Separate configuration (`config.yaml`), data loading, preprocessing, modeling, evaluation, plotting, and tests into distinct focused modules.
5. **Validate inputs & handle errors explicitly:** Fail fast with clear, actionable error messages on invalid shapes, types, paths, or missing columns. Never swallow exceptions silently.
6. **Meaningful comments & docstrings:** Document public functions (inputs, outputs, invariants) and explain *why* non-obvious decisions exist — not *what* obvious syntax does.
7. **Always use UTF-8 encoding:** Save all source code, Markdown, YAML, JSON, and CSV files as **UTF-8** (without BOM for code), and explicitly pass `encoding="utf-8"` when reading/writing text files in Python (`open(..., encoding="utf-8")`, `Path.read_text(encoding="utf-8")`, `pandas.read_csv(..., encoding="utf-8")`) so Persian/Unicode characters never become garbled across Windows, Linux, or macOS.

## اصول فارسی
- از معماری، نام‌گذاری و سبک فعلی پروژه پیروی کن.
- ساده‌ترین راه‌حل کافی را انتخاب کن.
- قبل از نوشتن کد جدید، کد قابل استفادهٔ مجدد را پیدا کن.
- خطاها را مدیریت کن و ورودی‌ها را اعتبارسنجی کن.
- تمام فایل‌های کد، متن و داده (به‌ویژه شامل فارسی) را با **UTF-8** ذخیره کن و در خواندن/نوشتن فایل‌ها در پایتون صراحتاً `encoding="utf-8"` بگذار تا کاراکترها به‌هم نریزند.
