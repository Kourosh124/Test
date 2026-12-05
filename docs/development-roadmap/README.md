# نقشه راه ساخت نرم‌افزار حسابداری و مالیاتی آلمان

**وضعیت:** راهنمای اجرایی پروژه  
**نسخه راهنما:** 1.0  
**مبنای تخصصی:** چهار سند موجود در `docs/tax-guides` در مخزن  
**محدوده نسخه اول:** Einkommensteuer اشخاص حقیقی و Selbstständig / Einzelunternehmen

## هدف
این پوشه مرجع واحد اجرای پروژه است. هر مرحله باید جداگانه، با محدوده و معیار پذیرش مشخص اجرا شود. هیچ مرحله‌ای مجاز نیست مسئولیت مرحله دیگر را مخفیانه پیاده‌سازی کند یا قواعد مالیاتی را مستقلاً تفسیر کند.

## ترتیب اجرای مراحل نسخه اول

| ترتیب | فایل | خروجی اصلی |
|---:|---|---|
| 0 | [PROJECT_RULES.md](PROJECT_RULES.md) | قواعد حاکم و ممنوعیت‌های پروژه |
| 1 | [01-foundation-architecture.md](01-foundation-architecture.md) | معماری پایه و قراردادهای فنی |
| 2 | [02-users-clients-isolation.md](02-users-clients-isolation.md) | کاربران، مشتریان و جداسازی داده |
| 3 | [03-documents-archive-ocr.md](03-documents-archive-ocr.md) | ورود، بایگانی، OCR و پیوند اسناد |
| 4 | [04-personal-einkommensteuer.md](04-personal-einkommensteuer.md) | پرونده مستقل Einkommensteuer |
| 5 | [05-sole-proprietor-domain.md](05-sole-proprietor-domain.md) | پرونده و قواعد دامنه Einzelunternehmen |
| 6 | [06-euer.md](06-euer.md) | موتور و گردش کار EÜR |
| 7 | [07-bilanz-and-transition.md](07-bilanz-and-transition.md) | Bilanz، حسابداری دوطرفه و انتقال |
| 8 | [08-tax-rules-and-vat.md](08-tax-rules-and-vat.md) | موتور قواعد مالیاتی و VAT |
| 9 | [09-bank-import-reconciliation.md](09-bank-import-reconciliation.md) | واردکردن فایل بانکی و تطبیق |
| 10 | [10-data-exchange-datev.md](10-data-exchange-datev.md) | Import/Export و تبادل DATEV |
| 11 | [11-official-outputs-reports.md](11-official-outputs-reports.md) | گزارش‌ها و خروجی‌های رسمی آماده بازبینی |
| 12 | [12-security-gobd-and-quality.md](12-security-gobd-and-quality.md) | امنیت، ممیزی، GoBD و آزمون یکپارچه |
| 13 | [13-ui-and-user-panel.md](13-ui-and-user-panel.md) | UI، پنل، زبان‌ها و دسترس‌پذیری |
| 14 | [14-installation-release.md](14-installation-release.md) | نصب محلی، پشتیبان‌گیری و انتشار |

## مجموعه مستقل نسخه بعد: GmbH
این مجموعه برای نسخه بعد است و اجرای آن پیش‌شرط یا بخشی از نسخه اول نیست:
- [gmbh/README.md](gmbh/README.md)
- [gmbh/01-gmbh-domain-and-accounting.md](gmbh/01-gmbh-domain-and-accounting.md)

## روش اجرای هر مرحله
1. ابتدا `PROJECT_RULES.md` و سند مرحله را کامل بخوانید.
2. پیش‌نیازها و خروجی مرحله قبل را کنترل کنید.
3. فقط محدوده همان مرحله را پیاده‌سازی کنید.
4. تغییرات خارج از محدوده را به‌عنوان پیشنهاد جدا ثبت کنید؛ آن‌ها را در این مرحله وارد نکنید.
5. آزمون‌های مرحله را اجرا و شواهد نتیجه را نگهداری کنید.
6. معیارهای پذیرش را موردبه‌مورد علامت بزنید.
7. مرحله فقط پس از تکمیل خروجی‌ها و تأیید معیار پایان بسته می‌شود.

## قاعده وابستگی و عدم تداخل
- مراحل 1 تا 3 زیرساخت و اسناد مشترک را می‌سازند؛ در آن‌ها محاسبه مالیات یا UI نهایی ساخته نمی‌شود.
- مراحل 4 و 5 دو دامنه مستقل‌اند و داده یا نتیجه مالیاتی را به هم منتقل نمی‌کنند.
- مراحل 6 و 7 دو روش محاسبه سود مستقل‌اند. روش هر فعالیت با قواعد سند متخصص تعیین می‌شود؛ کاربر یا برنامه نمی‌تواند با یک سوییچ دلخواه، روش را عوض کند.
- مرحله 8 موتور قابل استفاده مجدد می‌سازد، اما پروفایل، قواعد و نتایج هر دامنه/فعالیت جدا می‌ماند.
- مراحل 9 و 10 فقط تبادل فایل هستند؛ هیچ اتصال خودکار یا ارسال خارجی ایجاد نمی‌کنند.
- مرحله 11 خروجی‌ها را آماده و قابل بازبینی می‌کند؛ ارسال به Finanzamt در محدوده محصول نیست.
- مرحله 13 عمداً پس از منطق دامنه و آزمون‌ها قرار گرفته است.
- مجموعه GmbH مستقل است و تا تصویب نسخه بعد نباید وارد build نسخه اول شود.

## مراجع تخصصی
- `docs/tax-guides/02-personal-einkommensteuer-guide-fa.md`
- `docs/tax-guides/03-self-employed-sole-proprietor-guide-fa.md`
- `docs/tax-guides/04-common-accounting-engines-and-tools-fa.md`
- `docs/tax-guides/01-GmbH-accounting-tax-guide-fa.md` فقط برای مجموعه نسخه بعد GmbH

در صورت اختلاف این نقشه با اسناد متخصص، سند متخصص ملاک است. تغییر اسناد متخصص باید با نسخه‌بندی و بازبینی اثر آن بر این نقشه انجام شود.
