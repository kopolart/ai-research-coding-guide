# Rule 02 — Code Quality & Clean Architecture (کیفیت کد و معماری)

## Core Rules
1. **Match existing style & architecture:** Follow the repository's naming conventions, module boundaries, formatting, and typing patterns.
2. **Simplest sufficient solution:** Prefer clear, readable, maintainable code over clever abstractions or premature over-engineering.
3. **Reuse before creating:** Search for existing helpers, utilities, and pipelines before writing duplicate logic.
4. **Modular separation of concerns:** Separate configuration (`config.yaml`), data loading, preprocessing, modeling, evaluation, plotting, and tests into distinct focused modules.
5. **Validate inputs & handle errors explicitly:** Fail fast with clear, actionable error messages on invalid shapes, types, paths, or missing columns. Never swallow exceptions silently.
6. **Meaningful comments & docstrings:** Document public functions (inputs, outputs, invariants) and explain *why* non-obvious decisions exist — not *what* obvious syntax does.

## اصول فارسی
- از معماری، نام‌گذاری و سبک فعلی پروژه پیروی کن.
- ساده‌ترین راه‌حل کافی را انتخاب کن.
- قبل از نوشتن کد جدید، کد قابل استفادهٔ مجدد را پیدا کن.
- خطاها را مدیریت کن و ورودی‌ها را اعتبارسنجی کن.
