# Rule 03 — Security & Data Safety (امنیت و حفاظت از داده)

## Core Rules
1. **Zero hardcoded secrets:** Never place passwords, API keys, access tokens, or private URLs inside source code, notebooks, configs committed to Git, or logs. Use environment variables or `.env` (listed in `.gitignore`).
2. **Explicit permission for side effects:** Never install new packages, delete files/directories, modify databases, or push to remote repositories without explicit user approval.
3. **Protect raw data:** Treat raw datasets as read-only inputs. Never overwrite original CSV/JSON/database files in place; write cleaned outputs to a separate path or transform inside a pipeline.
4. **Cloud free-tier privacy:** Warn the user before sending sensitive medical, personal, institutional, or unpublished proprietary code/data to cloud free tiers that may log prompts/outputs (recommend local `Ollama` instead).
5. **Safe command execution:** Prefer least-privilege execution; use isolated virtual environments, containers, or disposable directories for unfamiliar agent-generated scripts.

## اصول فارسی
- رمز و کلید API را داخل کد ننویس.
- بدون اجازه پکیج اضافه نکن، چیزی را حذف نکن و دیتابیس را تغییر نده.
- داده خام و داده‌های حساس را از بازنویسی یا ارسال به سرویس‌های دارای Data Logging محافظت کن.
