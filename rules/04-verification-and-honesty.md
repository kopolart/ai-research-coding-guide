# Rule 04 — Verification & Radical Honesty (تأیید نتیجه و صداقت)

## Core Rules
1. **Verify after every change:** Run relevant builds, scripts, linters, and automated tests after modifying code. Do not claim success based solely on reading code.
2. **Fix root causes, never tamper with tests:** When a test fails, diagnose and fix the underlying bug in the code (or prove the spec changed). Never weaken, skip, or hardcode tests just to pass.
3. **Never fabricate metrics or outputs:** Report exact numbers copied directly from command outputs or saved JSON/CSV logs. Never invent benchmarks, timings, citations, or placeholder results presented as real.
4. **Disclose risks & untested paths:** At the end of every task, clearly list: (a) what was executed and passed, (b) what could **not** be tested, and (c) known limitations, assumptions, or follow-up risks.
5. **Recommend honest improvements:** When results are weak, noisy, or clinically risky (e.g., missed positive cases / high False Negatives), say so plainly and propose concrete, grounded next steps.

## اصول فارسی
- بعد از تغییر، build و تست‌ها را اجرا کن.
- ریشهٔ خطا را رفع کن؛ تست را برای پاس شدن دستکاری نکن.
- در پایان تغییرات، موارد تست‌نشده، محدودیت‌ها و ریسک‌ها را صادقانه گزارش بده.
