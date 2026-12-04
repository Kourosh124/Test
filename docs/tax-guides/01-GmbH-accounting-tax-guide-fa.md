# راهنمای حقوقی، حسابداری و مالیاتی GmbH در آلمان

**نسخه سند:** 1.1  
**تاریخ بازبینی:** 4 دسامبر 2026  
**سال‌های مرجع:** قواعد پایه جاری تا تاریخ بازبینی؛ داده‌های سالانه باید برای سال مالیاتی/مالی مربوط نسخه‌دار شوند.  
**دامنه:** مشخصات حقوقی، حسابداری، مالیاتی و خروجی‌های رسمی برای GmbH در نرم‌افزار مستقل حسابداری.

> این سند مشخصات نیازمندی است، نه نظر حقوقی یا مالیاتی برای یک پرونده واقعی. نرم‌افزار سفارشی بودن به معنی معافیت از تکالیف حسابداری، نگهداری اسناد یا ارسال الکترونیکی نیست. صحت طبقه‌بندی موارد خاص باید با Steuerberater یا متخصص مربوط کنترل شود.

## 1. محدوده قطعی نرم‌افزار حسابداری

این برنامه **سیستم صدور فاکتور، فروش، سفارش یا خرید نیست** و نباید ماژول صدور فاکتور در آن ساخته شود.

- فاکتورهای فروش در سیستم فروش و فاکتورهای خرید/رسیدها در سیستم خرید یا نزد طرف معامله ایجاد می‌شوند.
- برنامه حسابداری اسناد صادرشده/دریافت‌شده را از طریق بارگذاری دستی، ورود گروهی یا انتقال فایل از سامانه‌های دیگر دریافت می‌کند.
- برنامه اطلاعات سند را استخراج و کنترل می‌کند، طبقه‌بندی حسابداری و مالیاتی انجام می‌دهد، ثبت حسابداری ایجاد می‌کند و فایل اصلی را در مخزن اسناد نگهداری می‌کند.
- برنامه می‌تواند فاکتور فروش صادرشده در سیستم دیگر را از نظر اطلاعات لازم برای ثبت درآمد و VAT کنترل کند؛ اما آن را صادر، شماره‌گذاری یا برای مشتری ارسال نمی‌کند.
- کنترل فاکتور خرید برای مستندسازی هزینه و احراز شرایط Vorsteuerabzug است؛ ثبت حسابداری به‌تنهایی حق کسر Vorsteuer ایجاد نمی‌کند.
- هر PDF، XML یا فایل دیگر باید به منبع، تاریخ دریافت، پرونده شرکت، تراکنش و در صورت وجود ثبت حسابداری مرتبط باشد.

**خارج از محدوده:** CRM، پیشنهاد قیمت، سفارش فروش/خرید، تحویل کالا، صدور فاکتور، ارسال فاکتور و مدیریت فروشگاه.

## 2. ماهیت GmbH و جداسازی شخصیت‌ها

GmbH شخص حقوقی مستقل است. دفاتر و اظهارنامه‌های شرکت از اظهارنامه شخصی سهام‌دار، Geschäftsführer و کارکنان جدا هستند.

- درآمد، هزینه، دارایی، بدهی، مالیات و وجوه نقد شرکت در حسابداری GmbH ثبت می‌شود.
- حقوق مدیر یا کارمند در Payroll شرکت ثبت می‌شود؛ درآمد شخصی مربوط در Einkommensteuer فرد منعکس می‌شود.
- سود تقسیمی در شرکت به‌عنوان تخصیص سود/بدهی به سهام‌دار و در پرونده شخصی، حسب شرایط، درآمد سرمایه‌ای است.
- پرداخت هزینه شخصی سهام‌دار توسط شرکت باید بررسی شود؛ ممکن است طلب از سهام‌دار، وام، توزیع سود یا vGA باشد و نباید خودکار هزینه عملیاتی تلقی شود.
- معاملات با اشخاص وابسته باید قرارداد، تصویب لازم، شرایط متعارف بازار و مدارک پشتیبان داشته باشند.

## 3. پرونده پایه حقوقی و مالیاتی شرکت

برای هر Legal Entity نگهداری شود:
- نام حقوقی، Sitz، نشانی ثبتی/تجاری، Betriebsstätten و تاریخ تأسیس/ثبت.
- Handelsregister، Registergericht، HRB، Gesellschaftsvertrag/Satzung و Unternehmensgegenstand.
- Stammkapital، مبالغ تعهدشده/پرداخت‌شده، سهام‌داران، درصد مالکیت و تاریخ تغییرات.
- Geschäftsführer، حدود اختیار، شیوه نمایندگی، تاریخ انتصاب/عزل و قرارداد مدیریت.
- مصوبات مجمع، فهرست سهام‌داران و اسناد سرمایه.
- Steuernummer، USt-IdNr، Wirtschafts-Identifikationsnummer در صورت تخصیص، Finanzamt و مشخصات ثبت/ارسال ELSTER.
- Geschäftsjahr، ارز پایه، Accounting Method و دوره‌های مالی.
- حساب‌های بانکی، صندوق‌ها، PSP و حساب‌های واسط.

## 4. تکالیف حسابداری و چارچوب قانونی

- GmbH اصولاً تاجر و مشمول دفاتر تجاری و حسابداری دوطرفه طبق HGB است؛ EÜR روش معمول مجاز برای GmbH نیست.
- ثبت Journal و Hauptbuch، حساب‌های دریافتنی/پرداختنی، بانک، صندوق، دارایی ثابت و موجودی لازم است.
- صورت‌های مالی سالانه شامل Bilanz و GuV و حسب مورد Anhang و سایر اجزای مقرر تهیه می‌شود.
- اندازه شرکت طبق طبقه‌بندی HGB و معافیت‌های متناسب بر دامنه گزارشگری، حسابرسی و افشا/سپرده‌گذاری اثر دارد؛ این موارد باید بر اساس داده‌های همان سال و معیارهای قانونی محاسبه شوند.
- مالیات تجاری و مالیاتی (Handelsbilanz/Steuerbilanz) ممکن است نیازمند تعدیلات و تطبیق جداگانه باشند.
- دوره مالی باید امکان بستن، اصلاح مستند و بازگشایی مجاز با ثبت سابقه را داشته باشد.

## 5. هسته حسابداری و Kontenrahmen

### 5.1 دفترها و کنترل‌ها
- Journal، Hauptbuch، Debitoren، Kreditoren، Anlagenbuchhaltung، Bankbuch و Kassenbuch.
- OPOS، SuSa، تراز آزمایشی، گزارش گردش حساب و تطبیق بانک.
- تفکیک تاریخ سند، تاریخ دریافت، تاریخ تحویل/خدمت، تاریخ ثبت، سررسید و پرداخت.
- ثبت اصلاحی Storno/Gegenbuchung؛ حذف بی‌ردپای ثبت نهایی ممنوع.
- بستن دوره، Festschreibung و کنترل دسترسی متناسب.

### 5.2 SKR03 و SKR04
- امکان انتخاب SKR03 یا SKR04 و تعریف حساب اختصاصی با تاریخ اعتبار و نسخه.
- هر حساب باید شماره، عنوان، گروه، ماهیت بدهکار/بستانکار، نوع Bilanz/GuV و وضعیت فعال داشته باشد.
- نگاشت جداگانه به HGB Bilanz/GuV، E-Bilanz Taxonomie، گزارش‌های VAT و KSt/GewSt لازم است.
- شماره حساب، Umsatzsteuerschlüssel، Steuerschlüssel و DATEV BU-Schlüssel مفاهیم جدا هستند.
- SKR03/SKR04 چارچوب‌های متداول DATEV هستند، نه شماره‌گذاری اجباری یکسانی که Finanzamt برای تمام شرکت‌ها تعیین کرده باشد.
- داده‌ها و نگاشت‌ها باید از منبع مجاز تهیه و سالانه بازبینی شوند.

## 6. ورودی اسناد و مخزن مدارک

### 6.1 انواع ورودی
- PDF متنی، PDF اسکن‌شده، تصویر رسید، XML ساختاریافته، XRechnung، ZUGFeRD، CSV بانکی و سایر مدارک مالی.
- ورود دستی، ورود گروهی و دریافت از پوشه/رابط انتقال سیستم فروش و خرید.
- برای هر فایل: شناسه یکتا، منبع، نام اصلی، زمان دریافت، نوع MIME، hash، نسخه، وضعیت OCR، کاربر واردکننده و پیوند به تراکنش.

### 6.2 پردازش
- استخراج نام طرف معامله، شماره و تاریخ سند، تاریخ تحویل/خدمت، شرح، net، VAT، gross، ارز، سررسید و اطلاعات پرداخت.
- OCR فقط پیشنهاد داده است؛ کاربر باید داده‌های کم‌اطمینان یا حساس مالیاتی را بررسی/تأیید کند.
- تشخیص تکراری بودن فایل/شماره فاکتور و هشدار برای مبالغ، VAT یا تاریخ ناسازگار.
- نگهداری فایل اصلی و XML اصلی بدون جایگزینی با PDF تبدیل‌شده یا داده OCR.
- هر اصلاح داده استخراج‌شده باید کاربر، زمان، مقدار قبلی/جدید و علت را ثبت کند.

### 6.3 کنترل اسناد خرید و فروش
- سند فروش از سیستم فروش وارد می‌شود؛ حسابداری درآمد، زمان تحقق، VAT، دریافت وجه و مانده مشتری را کنترل و ثبت می‌کند.
- سند خرید از سیستم خرید/طرف معامله وارد می‌شود؛ حسابداری ماهیت هزینه/دارایی، دریافت کالا/خدمت، اعتبار فاکتور و Vorsteuerabzug را بررسی می‌کند.
- برنامه حسابداری فاکتور صادر نمی‌کند، فاکتور را برای مشتری ارسال نمی‌کند و چرخه سفارش/تحویل را مدیریت نمی‌کند.
- در صورت نقص، سند به وضعیت «نیازمند اصلاح/بررسی» می‌رود و ثبت قطعی یا کسر Vorsteuer تا رفع نقص طبق سیاست کنترل متوقف می‌شود.

## 7. Umsatzsteuer

هر ردیف باید Tax Classification مستقل و قابل توضیح داشته باشد:
- steuerbar/nicht steuerbar، steuerpflichtig/steuerfrei و نرخ قابل اعمال.
- Vorsteuer قابل‌کسر، غیرقابل‌کسر یا تخصیص نسبی.
- §13b UStG / Reverse Charge، innergemeinschaftliche Lieferung/Erwerb، صادرات، واردات و Einfuhrumsatzsteuer.
- پیش‌پرداخت‌ها، اصلاحات، Gutschrift، Storno و Forderungsausfall.
- Sollversteuerung یا Istversteuerung بر اساس مجوز/شرایط معتبر.
- تاریخ خدمت/تحویل، زمان ایجاد مالیات و دوره گزارش نباید فقط از تاریخ پرداخت بانکی استنتاج شوند.
- گزارش‌های UStVA، Jahreserklärung، ZM، OSS و Intrastat فقط در صورت شمول.

**تغییر مهم 2026:** از 1 ژانویه 2026 نرخ کاهش‌یافته 7% برای خدمات رستوران و پذیرایی نسبت به غذا اعمال می‌شود؛ نوشیدنی‌ها از این کاهش عمومی بهره‌مند نیستند. طبقه‌بندی باید بر اساس نوع خدمت/کالا و قانون جاری انجام شود، نه با اعمال 7% به کل فاکتور رستوران.  
منبع رسمی تغییرات 2026: https://www.bundesfinanzministerium.de/Content/DE/Standardartikel/Themen/Steuern/das-aendert-sich-2026.html

## 8. E-Rechnung و فاکتورهای ورودی

- از 1 ژانویه 2025 توانایی دریافت E-Rechnung ساختاریافته برای کسب‌وکارهای مشمول اهمیت الزامی دارد.
- قالب‌های متداول معتبر شامل XRechnung و ZUGFeRD سازگار با EN 16931 هستند.
- PDF ساده به‌تنهایی E-Rechnung ساختاریافته نیست؛ با این حال در دوره‌های انتقالی و شرایط مقرر، دریافت‌کننده ممکن است همچنان فاکتور کاغذی یا PDF مجاز دریافت کند.
- فایل XML اصلی باید در قالب دریافت‌شده حفظ شود و داده‌های ساختاریافته پردازش شوند.
- طبق §27 Abs. 38 UStG در وضعیت فعلی: دوره عمومی انتقالی برای صدور صورتحساب غیرساختاریافته تا 31 دسامبر 2026 است؛ برای صادرکننده با Umsatz سال قبل حداکثر 800,000 یورو تا پایان 2027 تمدید می‌شود؛ برخی EDIها نیز با شرایط قانونی تا پایان 2027 قابل استفاده‌اند. این قواعد درباره صدور توسط فروشنده‌اند؛ نرم‌افزار حسابداری ما عمدتاً دریافت و پردازش را انجام می‌دهد.
- BMF در 15 اکتبر 2026 توضیحات تکمیلی درباره پیش‌فاکتور/پرداخت علی‌الحساب، اصلاح و موارد خاص منتشر کرده است؛ قواعد باید در موتور اعتبارسنجی با تاریخ و نوع معامله اعمال شوند.
- اعتبارسنجی XML باید نسخه استاندارد و قواعد جاری EN 16931/KoSIT و در صورت لزوم BMF را لحاظ کند.

منابع:
- BMF FAQ: https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html
- §27 UStG: https://www.gesetze-im-internet.de/ustg_1980/__27.html
- BMF-Schreiben 15.10.2026: https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/Umsatzsteuer-Anwendungserlass/2026-10-15-obligatorische-elektronische-rechnung.pdf

## 9. دارایی، استهلاک و موجودی

- دارایی ثابت: بهای تمام‌شده، تاریخ آماده بهره‌برداری، عمر مفید، روش AfA، ارزش دفتری و سند خرید.
- تفکیک تعمیر جاری از ایجاد/افزایش دارایی.
- GWG و Sammelposten بر اساس حد و انتخاب قانونی سال تحصیل؛ عدد ثابت در کد ممنوع.
- فروش، اسقاط، سرقت، انتقال و استفاده خصوصی.
- موجودی مواد، کالا، محصول، WIP، شمارش پایان سال، Cut-off و کاهش ارزش.
- Anlagenspiegel/Anlagenverzeichnis و تطبیق با Bilanz.

## 10. حقوق و دستمزد

- اطلاعات پایه کارکنان، قرارداد، ساعات، ELStAM، وضعیت بیمه و مزایا.
- Brutto، Lohnsteuer، Solidaritätszuschlag، Kirchensteuer در صورت شمول، سهم کارمند/کارفرما در SV.
- Minijob، Midijob، Werkstudent، Azubi و Geschäftsführer؛ عنوان شغلی به‌تنهایی وضعیت بیمه‌ای را تعیین نمی‌کند.
- Lohnsteuer-Anmeldung، Lohnsteuerbescheinigung، DEÜV، Beitragsnachweis، Lohnkonto و گزارش BG/Minijob-Zentrale.
- قواعد Mindestlohn، Arbeitszeit، Urlaub، Entgeltfortzahlung و bAV در صورت شمول.
- نرخ‌ها، سقف‌ها و حداقل‌ها باید سالانه از منابع رسمی دریافت شوند.

## 11. مالیات‌های شرکت

### 11.1 Körperschaftsteuer و Solidaritätszuschlag
- از نتیجه حسابداری به درآمد مشمول مالیات با تعدیلات قانونی برسید.
- هزینه‌های غیرقابل‌کسر، درآمدهای معاف، زیان‌ها، Rückstellungen و معاملات وابسته بررسی شوند.
- KSt و SolZ با نرخ و قانون همان دوره محاسبه شوند.
- Körperschaftsteuererklärung و پیوست‌های سال مربوط تهیه شود.

### 11.2 Gewerbesteuer
- Gewerbeertrag با Hinzurechnungen و Kürzungen قانونی محاسبه شود.
- Steuermessbetrag و Hebesatz شهرداری در محاسبه دخیل‌اند.
- Freibetrag مربوط به اشخاص حقیقی/شرکت‌های اشخاص را به GmbH تعمیم ندهید؛ GmbH اصولاً از Freibetrag شخصی برخوردار نیست.
- GewSt-Erklärung، Vorauszahlungen و Bescheid تطبیق شوند.

### 11.3 سرمایه و پرداخت به سهام‌دار
- Stammkapital، Kapitalrücklage، افزایش/کاهش سرمایه، Einlage و Gewinnverwendung.
- Gesellschafterdarlehen: اصل، بهره، بازپرداخت و قرارداد جدا.
- Ausschüttung، Kapitalertragsteuer و گواهی‌های لازم.
- بررسی vGA/vE، معاملات وابسته و Verrechnungspreise حسب مورد.

## 12. صورت‌های مالی و خروجی‌های رسمی

- **GuV:** طبق §275 HGB؛ انتخاب GKV یا UKV و اجرای سازگار.
- **Bilanz:** طبق §266 HGB و متناسب با طبقه اندازه و تسهیلات مجاز.
- **E-Bilanz:** طبق §5b EStG و Taxonomie رسمی برای سال مالی مربوط؛ حساب‌های داخلی به سرفصل‌های Taxonomie نگاشت شوند.
- **Taxonomie 6.10:** طبق BMF مورخ 8 ژوئن 2026، اصولاً برای سال‌های مالی که پس از 31 دسامبر 2026 آغاز می‌شوند (سال مالی 2027 یا 2027/2028) لازم‌الاجراست؛ استفاده برای سال مالی 2026 نیز مورد ایراد قرار نمی‌گیرد. انتقال آزمایشی از نوامبر 2026 و انتقال واقعی از مه 2027 پیش‌بینی شده است. نسخه را بر اساس سال مالی انتخاب کنید.
- KSt-Erklärung، SolZ، GewSt-Erklärung، UStVA و USt-Jahreserklärung.
- ZM، OSS، Intrastat در صورت شمول.
- Lohnsteuer-Anmeldung و Lohnsteuerbescheinigung.
- Offenlegung/Hinterlegung در Unternehmensregister طبق HGB و طبقه شرکت.
- BWA، SuSa، OPOS و Cashflow گزارش‌های مدیریتی‌اند و جایگزین فرم رسمی نیستند.
- PDF/CSV گزارش کمکی است؛ جایی که ارسال الکترونیکی/داده‌ساختار رسمی لازم است، جایگزین آن نیست.

منبع Taxonomie 6.10: https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2026-06-08-ebilanz-taxonomien-6-10.pdf

## 13. GoBD، نگهداری و دسترسی مالیاتی

GoBD گواهی نرم‌افزار یا استاندارد تجاری محصول نیست؛ اصول مربوط به ثبت، نگهداری و دسترسی به سوابقی است که مؤدی باید رعایت کند.
- کامل بودن، صحت، ترتیب، ثبت به‌موقع، قابلیت ردیابی و Unveränderbarkeit.
- اصلاح باید با Storno/Gegenbuchung و سابقه تغییر انجام شود؛ سابقه اصلی نباید بی‌ردپا پاک شود.
- Verfahrensdokumentation، نقش‌ها، کنترل‌ها، آرشیو و امکان بازیابی.
- حفظ سند اصلی، XML اصلی، داده‌های استخراج‌شده و ارتباط با ثبت‌ها.
- ارائه داده و دسترسی در قالب‌های قابل ارزیابی در صورت مطالبه اداره مالیات.
- مدت نگهداری باید بر اساس نوع سند و قانون مربوط تعیین شود؛ از یک مدت ثابت برای همه فایل‌ها استفاده نشود.
- آخرین اصلاح مهم GoBD در 14 ژوئیه 2025 منتشر شده است.

منابع:
- AO §§140–147: https://www.gesetze-im-internet.de/ao_1977/
- BMF GoBD Änderung 14.07.2025: https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Weitere_Steuerthemen/Abgabenordnung/2025-07-14-GoBD-2-aenderung.html

## 14. فرم‌ها و مراجع رسمی

- KSt-Erklärung و پیوست‌ها: ELSTER.
- Gewerbesteuererklärung: ELSTER.
- Umsatzsteuer-Voranmeldung و Jahreserklärung: ELSTER.
- E-Bilanz: Taxonomie/ERiC.
- Lohnsteuer-Anmeldung و Lohnsteuerbescheinigung: ELSTER/سامانه‌های رسمی.
- DATEV export برای همکاری با Steuerberater؛ خروجی DATEV به‌خودی‌خود اظهارنامه رسمی نیست.
- Unternehmensregister برای Offenlegung/Hinterlegung.

## 15. مدل داده حداقلی

Company، Shareholder، Director، Employee، TaxRegistration، FiscalYear، AccountingPeriod، Account، AccountMapping، TaxCode، VATCode، JournalEntry/Line، IncomingDocument، DocumentVersion، ExtractedInvoiceData، InvoiceReference، Payment، BankTransaction، Customer، Supplier، RelatedParty، Asset، DepreciationSchedule، InventoryItem، PayrollRun/Payslip، TaxReturn، TaxAssessmentNotice، TaxPayment، AuditEvent، RuleVersion، SchemaVersion، RetentionRule، ExportJob و TransmissionReceipt.

**InvoiceReference** فقط ارجاع به سندی است که در سیستم فروش/خرید یا نزد طرف معامله ایجاد شده؛ موجودیت صدور فاکتور و عملیات ارسال آن در این برنامه وجود ندارد.

## 16. آزمون‌های الزامی

- ثبت فاکتور فروش ورودی از سیستم فروش بدون صدور مجدد.
- PDF، PDF اسکن‌شده، XRechnung، ZUGFeRD، XML ناقص و فایل تکراری.
- کنترل فاکتور خرید و شرایط Vorsteuerabzug.
- نرخ‌های VAT، رستوران/غذا در برابر نوشیدنی، §13b، EU، صادرات و واردات.
- پیش‌پرداخت، اصلاح، Storno، پرداخت جزئی و اختلاف تاریخ خدمت/پرداخت.
- E-Bilanz Taxonomie مناسب سال مالی و اعتبارسنجی XML.
- KSt، SolZ، GewSt و تفاوت Hebesatz شهرداری.
- AfA، GWG، موجودی، vGA، وام سهام‌دار و سود تقسیمی.
- Payroll، ELStAM، DEÜV و نرخ‌های سالانه.
- تطبیق دفترکل، VAT، اظهارنامه و رسید ارسال.
- نگهداری، بازیابی، Audit Trail، کنترل دسترسی و خروجی ممیزی.

## 17. قوانین و منابع رسمی

- GmbHG: https://www.gesetze-im-internet.de/gmbhg/
- HGB: https://www.gesetze-im-internet.de/hgb/
- AO: https://www.gesetze-im-internet.de/ao_1977/
- EStG: https://www.gesetze-im-internet.de/estg/
- KStG: https://www.gesetze-im-internet.de/kstg_1977/
- SolZG: https://www.gesetze-im-internet.de/solzg_1995/
- GewStG: https://www.gesetze-im-internet.de/gewstg/
- UStG: https://www.gesetze-im-internet.de/ustg_1980/
- UStDV: https://www.gesetze-im-internet.de/ustdv_1980/
- ELSTER: https://www.elster.de/
- E-Bilanz Taxonomie: https://www.esteuer.de/
- BMF: https://www.bundesfinanzministerium.de/
- Unternehmensregister: https://www.unternehmensregister.de/
- DATEV: https://www.datev.de/

## 18. مدیریت نسخه و بازبینی

قواعد، نرخ‌ها، حدها، فرم‌ها، شناسه فیلدها، Taxonomie، SKR و schemaها باید با RuleVersion و SchemaVersion نگهداری شوند. حداقل سالانه و هنگام انتشار قانون/بخشنامه جدید بازبینی شود. هر تغییر باید تاریخ اعتبار، منبع رسمی، اثر بر محاسبات، آزمون رگرسیون و مسئول تأیید داشته باشد.
