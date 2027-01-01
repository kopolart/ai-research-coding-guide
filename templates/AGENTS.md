# AGENTS.md — Persistent Rules for Research Coding Agents

## روش کار / Workflow
- قبل از تغییر، کدهای مرتبط و الگوهای موجود را بخوان. (Read related code and patterns first.)
- برای کار بزرگ اول پلن بده و منتظر تأیید بمان. (Present a plan and wait for approval on large tasks.)
- اگر ابهام داری حدس نزن، بپرس. (Never guess on ambiguity — ask.)
- فقط چیزی را تغییر بده که خواسته شده. (Change only what was requested.)

## کیفیت کد / Code Quality
- از معماری، نام‌گذاری و سبک فعلی پروژه پیروی کن. (Follow project architecture, naming, and style.)
- ساده‌ترین راه‌حل کافی را انتخاب کن. (Choose the simplest sufficient solution.)
- قبل از نوشتن کد جدید، کد قابل استفادهٔ مجدد را پیدا کن. (Reuse existing code before writing new code.)
- خطاها را مدیریت کن و ورودی‌ها را اعتبارسنجی کن. (Handle errors and validate inputs.)
- تمام فایل‌های کد و متن (به‌ویژه فارسی) را با **UTF-8** ذخیره کن و هنگام خواندن/نوشتن فایل صراحتاً `encoding="utf-8"` بده. (Save all files as UTF-8 and pass `encoding="utf-8"` in file I/O.)

## امنیت / Security
- رمز و کلید API را داخل کد ننویس. (Never hardcode secrets or API keys.)
- بدون اجازه پکیج اضافه نکن، چیزی را حذف نکن و دیتابیس را تغییر نده. (Never add packages, delete files, or alter databases without permission.)

## تأیید نتیجه / Verification
- بعد از تغییر، build و تست‌ها را اجرا کن. (Run build and tests after changes.)
- ریشهٔ خطا را رفع کن؛ تست را برای پاس شدن دستکاری نکن. (Fix root causes — never tamper with tests to make them pass.)
- در پایان تغییرات، موارد تست‌نشده و ریسک‌ها را گزارش بده. (Report untested areas and risks honestly.)

## استانداردهای پژوهشی و مستندسازی / Research Standards
- هیچ عدد یا خروجی تستی را جعل نکن؛ نتایج ضعیف و خطاها را صادقانه گزارش کن.
- برای پیش‌پردازش ML همیشه از `Pipeline` استفاده کن تا نشت داده رخ ندهد.
- در پایان پروژه، یک مستند فارسی ساده برای فهم، اجرا و ویرایش کد توسط کاربر بساز.
