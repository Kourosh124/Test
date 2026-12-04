# راهنمای حقوقی، حسابداری و مالیاتی Selbstständig / Einzelunternehmen در آلمان

**نسخه سند:** 1.1  
**تاریخ بازبینی:** 4 دسامبر 2026  
**دامنه:** Einzelunternehmen، Gewerbe و Freiberufler؛ محاسبه سود، مالیات و خروجی‌های رسمی.

> این سند مشخصات نیازمندی نرم‌افزار است، نه مشاوره مالیاتی فردی. تشخیص Gewerbe/Freiberufler، الزام Bilanz، Kleinunternehmer، فعالیت فرامرزی و وضعیت‌های خاص باید با واقعیت پرونده و قانون جاری تطبیق داده شود.

## 1. محدوده نرم‌افزار و مرزبندی

برنامه حسابداری **فاکتور صادر نمی‌کند** و جایگزین بخش فروش یا خرید نیست.
- فاکتورهای فروش در بخش فروش یا سامانه خارجی صادر می‌شوند و نسخه آنها برای ثبت درآمد به حسابداری می‌آید.
- فاکتورهای خرید و رسیدها از بخش خرید، تأمین‌کننده یا بارگذاری دستی وارد می‌شوند.
- برنامه PDF/XML را دریافت، استخراج، کنترل و طبقه‌بندی می‌کند؛ ثبت حسابداری و محاسبات مالیاتی را انجام می‌دهد و اصل فایل را در مخزن نگهداری می‌کند.
- صدور، شماره‌گذاری و ارسال فاکتور در این برنامه وجود ندارد.
- کنترل فاکتور فروش ورودی برای ثبت درآمد و VAT است؛ کنترل فاکتور خرید برای هزینه/دارایی و Vorsteuerabzug است.
- سیستم باید مستقل از فعال بودن بخش فروش یا خرید کار کند و ورود دستی/گروهی و انتقال فایل را پشتیبانی کند.

## 2. تشخیص نوع فعالیت و وضعیت حقوقی

ماهیت واقعی فعالیت تعیین‌کننده است:
- Gewerbebetrieb طبق §15 EStG.
- Freiberufliche/selbständige Arbeit طبق §18 EStG.
- کشاورزی و جنگلداری طبق §13 EStG در صورت وجود.
- مقررات حرفه‌ای، صنفی، مجوز، Handwerksrolle و Berufsgenossenschaft حسب فعالیت.

Einzelunternehmen شخصیت حقوقی مستقل از مالک ندارد. سود به Einkommensteuer مالک منتقل می‌شود. Gewerbesteuer اصولاً برای Gewerbebetrieb مطرح است؛ Freiberufler اصولاً از آن معاف است. عنوان Freelancer به‌تنهایی تعیین‌کننده نیست.

## 3. شروع فعالیت و پرونده پایه

- نام مالک، نشانی، تاریخ شروع، شرح فعالیت و محل کسب‌وکار.
- Gewerbeanmeldung برای Gewerbe در صورت لزوم.
- Fragebogen zur steuerlichen Erfassung از طریق ELSTER.
- Steuernummer، USt-IdNr و Wirtschafts-Identifikationsnummer در صورت تخصیص.
- Finanzamt، IHK/HWK، BG، Handwerksrolle و مجوزها در صورت شمول.
- روش Gewinnermittlung: EÜR یا Bilanz.
- وضعیت VAT: Regelbesteuerung یا Kleinunternehmer؛ Soll/Ist-Versteuerung در صورت مجاز بودن.
- حساب بانکی، صندوق، PSP، روش دریافت وجه و ارز.
- بررسی بیمه درمانی، بازنشستگی اجباری احتمالی و بیمه‌های تجاری.

## 4. روش محاسبه سود: EÜR یا Bilanz

### 4.1 EÜR طبق §4 Abs. 3 EStG
اگر شخص واجد شرایط باشد:
- Gewinn از Betriebseinnahmen منهای Betriebsausgaben و تعدیلات قانونی به دست می‌آید.
- اصل Zufluss/Abfluss طبق §11 EStG با استثناهای قانونی اعمال می‌شود؛ تاریخ فاکتور، خدمت و پرداخت جدا ذخیره شوند.
- دریافت/پرداخت جزئی، پیش‌پرداخت، دارایی‌ها و کالاهای خاص قواعد جدا دارند.
- Privatentnahme و Privateinlage از درآمد/هزینه عادی جدا باشند.
- برای هر Betrieb یک Anlage EÜR جداگانه ارسال شود.
- Anlage AVEÜR برای دارایی‌ها و Anlage SZ برای محاسبه Schuldzinsen غیرقابل‌کسر در صورت شمول لحاظ شود.
- ارسال Anlage EÜR اصولاً الکترونیکی و با داده‌ساختار رسمی است؛ PDF/CSV جایگزین آن نیست مگر استثنای قانونی.

### 4.2 Bilanzierung
در صورت الزام یا انتخاب معتبر:
- Bilanz و GuV و ثبت تعهدی.
- Forderungen، Verbindlichkeiten، موجودی، دارایی، AfA و Rückstellungen.
- تطبیق Handelsbilanz و Steuerbilanz.
- E-Bilanz طبق §5b EStG در موارد شمول.
- تغییر روش Gewinnermittlung فقط با بررسی شرایط، تاریخ اثر و آثار مالیاتی انجام شود.

## 5. SKR03 و SKR04

- انتخاب Kontenrahmen و حساب اختصاصی.
- حساب‌های درآمد، هزینه، دارایی، بدهی، بانک، صندوق، VAT و مالک جدا باشند.
- نگاشت به Anlage EÜR یا Bilanz/GuV و Taxonomie E-Bilanz.
- شماره حساب، Umsatzsteuerschlüssel، Steuerschlüssel و BU-Schlüssel مفاهیم متفاوت‌اند.
- SKR03/SKR04 چارچوب‌های متداول حسابداری‌اند، نه شماره حساب اجباری یکسان صادرشده از سوی Finanzamt.
- نسخه Kontenrahmen و نگاشت باید سالانه قابل به‌روزرسانی باشد.

## 6. درآمد و اسناد فروش ورودی

انواع درآمد:
- کالا، محصول، مواد و خدمات.
- قرارداد پروژه، مشاوره و خدمات دوره‌ای.
- پیش‌پرداخت، Abschlagsrechnung و Schlussrechnung صادرشده در سیستم فروش/خارج از این برنامه.
- دریافت نقدی، بانک، کارت، PayPal، Stripe و Marketplace.
- فروش داخلی، اتحادیه اروپا و صادرات.
- درآمد ارزی، خسارت، کمک‌هزینه و کمیسیون.
- Sachentnahme و استفاده خصوصی از کالا/دارایی در موارد مشمول.

برای سند فروش ورودی: مشتری، شماره و تاریخ فاکتور، تاریخ تحویل/خدمت، شرح، net/VAT/gross، ارز، نرخ تبدیل، سررسید، پرداخت و پروژه استخراج/کنترل شود. برنامه فاکتور را تولید یا ارسال نمی‌کند.

## 7. خرید و Betriebsausgaben

گروه‌ها:
- کالا، مواد، قطعات، بسته‌بندی، حمل و گمرک.
- اجاره، انرژی، آب، تعمیر و نگهداری.
- تلفن، اینترنت، SaaS و Cloud.
- تبلیغات، وب‌سایت، بازاریابی و کمیسیون.
- Steuerberater، حسابدار، وکیل، Notar و مشاور.
- بانک، کارت و PSP.
- بیمه تجاری و مسئولیت حرفه‌ای.
- آموزش، کتاب، ابزار و تجهیزات.
- IHK/HWK، BG، مجوز و عضویت.
- سفر، هتل، حمل‌ونقل، پذیرایی و هدیه.
- بهره، خسارت، دعاوی، استخدام و حقوق کارکنان.

برای هر هزینه هدف تجاری، مدرک، طرف معامله، تاریخ، VAT، سهم خصوصی/تجاری و روش پرداخت ثبت شود. ثبت حسابداری به‌تنهایی به معنای قابل‌کسر بودن مالیاتی نیست.

## 8. Umsatzsteuer / VAT

طبقه‌بندی هر ردیف:
- steuerbar/nicht steuerbar و steuerpflichtig/steuerfrei.
- نرخ استاندارد، کاهش‌یافته یا مقررات خاص.
- Vorsteuer قابل‌کسر، غیرقابل‌کسر یا تخصیص نسبی.
- Kleinunternehmerregelung طبق §19 UStG با حدود و شرایط سال مربوط.
- Sollversteuerung یا Istversteuerung با احراز شرایط/مجوز.
- innergemeinschaftliche Lieferung/Erwerb، USt-ID و ZM.
- محل ارائه خدمت، B2B/B2C فرامرزی و Reverse-Charge طبق §13b.
- صادرات، واردات و Einfuhrumsatzsteuer.
- پیش‌پرداخت، اصلاح، برگشت و Forderungsausfall.
- UStVA ماهانه/فصلی و Jahreserklärung، OSS و Intrastat فقط در صورت شمول.

**تغییر مهم 2026:** نرخ کاهش‌یافته 7% برای خدمات رستوران و پذیرایی نسبت به غذا از 1 ژانویه 2026 اعمال می‌شود؛ نوشیدنی‌ها مشمول این کاهش عمومی نیستند. طبقه‌بندی اقلام فاکتور ورودی باید تفکیکی باشد.

## 9. E-Rechnung و مدیریت فاکتورهای ورودی

- برنامه باید از 1 ژانویه 2025 دریافت E-Rechnung ساختاریافته را پشتیبانی کند.
- قالب‌های متداول: XRechnung و ZUGFeRD سازگار با EN 16931.
- PDF ساده به‌تنهایی E-Rechnung ساختاریافته نیست، ولی ممکن است در دوره انتقالی و با شرایط قانونی به‌عنوان sonstige Rechnung دریافت شود.
- XML اصلی در قالب دریافت‌شده حفظ و پردازش شود.
- دوره‌های انتقالی §27 Abs. 38 UStG مربوط به صدور توسط صادرکننده‌اند: تا پایان 2026 امکان استفاده از کاغذ/قالب غیرساختاریافته طبق شرایط عمومی وجود دارد؛ برای صادرکنندگان با Umsatz سال قبل حداکثر 800,000 یورو تا پایان 2027 تمدید شده و برخی EDIها نیز با شرایط تا پایان 2027 مجازند.
- نرم‌افزار ما عمدتاً دریافت‌کننده و پردازش‌کننده است؛ نباید به‌اشتباه الزام صدور را به ماژول حسابداری نسبت دهد.
- فاکتور ناقص، تکراری، نامعتبر یا فاقد اطلاعات لازم باید برای بررسی انسانی علامت‌گذاری شود.

منابع:
- BMF FAQ: https://www.bundesfinanzministerium.de/Content/DE/FAQ/e-rechnung.html
- §27 UStG: https://www.gesetze-im-internet.de/ustg_1980/__27.html
- BMF تکمیلی 15.10.2026: https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/Umsatzsteuer-Anwendungserlass/2026-10-15-obligatorische-elektronische-rechnung.pdf

## 10. مخزن اسناد و GoBD

- حفظ فایل اصلی، XML اصلی، داده OCR و نسخه‌های اصلاح‌شده.
- ثبت hash، زمان دریافت، منبع، کاربر، تغییرات و پیوند به ثبت حسابداری.
- ثبت نهایی غیرقابل حذف بی‌ردپا؛ اصلاح از طریق Storno/Gegenbuchung.
- قابلیت ردیابی از گزارش مالیاتی به حساب، ثبت، تراکنش و سند پشتیبان.
- نگهداری و امکان دسترسی/ارائه داده در صورت مطالبه اداره مالیات.
- مدت نگهداری بر اساس نوع سند و قانون مربوط تعیین شود؛ یک دوره ثابت برای همه مدارک اعمال نشود.
- GoBD گواهی محصول یا استاندارد تجاری نرم‌افزار نیست؛ مجموعه اصول مرتبط با نظم، ثبت و نگهداری سوابق مالیاتی است.
- آخرین اصلاح مهم GoBD در 14 ژوئیه 2025 منتشر شده است.

منابع:
- AO: https://www.gesetze-im-internet.de/ao_1977/
- BMF GoBD 14.07.2025: https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Weitere_Steuerthemen/Abgabenordnung/2025-07-14-GoBD-2-aenderung.html

## 11. دارایی، ابزار و استهلاک

- ماشین‌آلات، رایانه، ابزار، مبلمان، خودرو و دارایی نامشهود.
- تاریخ خرید و آماده بهره‌برداری، بهای تمام‌شده، Vorsteuer، عمر مفید، AfA و ارزش دفتری.
- تفکیک تعمیر جاری از دارایی.
- GWG و Sammelposten با سقف سال تحصیل.
- فروش، اسقاط، سرقت و انتقال به دارایی خصوصی.
- Anlage AVEÜR/Anlagenverzeichnis در صورت لزوم.
- استفاده مختلط باید با درصد و مدرک تخصیص ثبت شود.

## 12. خودرو و سفر

- خودروی خصوصی/تجاری، درصد استفاده و روش قانونی ارزیابی.
- Fahrtenbuch یا روش مجاز دیگر؛ تاریخ، کیلومتر، مقصد و هدف.
- سوخت/شارژ، تعمیر، بیمه، Kfz-Steuer، پارکینگ، عوارض، اجاره و AfA.
- تفکیک مسیر خانه تا محل فعالیت از سفر تجاری.
- استفاده خصوصی از خودروی تجاری و آثار ESt/USt.
- سفر: مقصد، هدف، پروژه، تاریخ/ساعت، بلیت، هتل، غذا، بازپرداخت و رسید.
- Verpflegungspauschalen از نرخ رسمی همان سال خوانده شوند.

## 13. Homeoffice و دفتر کار

- Tagespauschale و häusliches Arbeitszimmer دو قاعده متفاوت‌اند.
- تعداد روز، محل کار، متراژ، استفاده تقریباً انحصاری، هزینه واقعی و شرط Mittelpunkt بررسی شود.
- از مطالبه دوگانه جلوگیری شود.
- قواعد جاری §4 Abs. 5 Nr. 6b/6c و §9 EStG اعمال شوند.

## 14. بیمه و هزینه‌های شخصی مالک

- بیمه تجاری ممکن است Betriebsausgabe باشد.
- بیمه درمان، Pflege، بازنشستگی و بیمه شخصی مالک معمولاً باید در پرونده شخصی Vorsorgeaufwand بررسی شود، نه به‌عنوان هزینه عملیاتی کسب‌وکار.
- سهم پرداختی، یارانه/بازپرداخت و سهم دیگران جدا شود.
- مالک Einzelunternehmen برای خودش حقوق کارمندی ثبت نمی‌کند؛ برداشت پول Privatentnahme است.

## 15. پیمانکار فرعی و کارکنان

### 15.1 Subunternehmer
- قرارداد، شرح خدمت، تحویل، فاکتور ورودی، پرداخت و وضعیت مالیاتی.
- بررسی USt-ID و §13b.
- ساخت‌وساز: Bauabzugsteuer طبق §§48 ff EStG و Freistellungsbescheinigung.
- Scheinselbständigkeit بر اساس واقعیت رابطه کاری، نه صرف عنوان قرارداد.
- پیمانکار خارجی: محل خدمت، مالیات تکلیفی، VAT و DBA.

### 15.2 کارکنان
- قرارداد، ساعات، حقوق، مزایا، مرخصی، بیماری و تاریخ خروج.
- Lohnsteuer، SV، ELStAM، DEÜV، Beitragsnachweis و Lohnsteuerbescheinigung.
- Minijob، Midijob، Werkstudent و Azubi.
- Mindestlohn، Arbeitszeit، Urlaub، Entgeltfortzahlung و BG.
- حقوق مالک به خودش هزینه حقوق نیست؛ Privatentnahme.

## 16. وام، سرمایه و برداشت خصوصی

- اصل وام دریافتی درآمد نیست؛ بازپرداخت اصل هزینه نیست.
- بهره و کارمزد بر اساس هدف وام و قواعد کسر مالیاتی بررسی شوند.
- Privateinlage و Privatentnahme جدا ثبت شوند.
- برداشت مالک هزینه عملیاتی نیست.
- Sachentnahme یا استفاده خصوصی از دارایی/کالا ممکن است آثار ESt و USt داشته باشد.
- هزینه شخصی، جریمه و پرداخت خانوادگی بدون مبنای قانونی به هزینه تجاری منتقل نشود.

## 17. Gewerbesteuer

- فقط اگر فعالیت Gewerbebetrieb و شرایط شمول برقرار باشد.
- Gewerbeertrag از سود با Hinzurechnungen و Kürzungen قانونی محاسبه شود.
- Freibetrag قانونی اشخاص حقیقی/شرکت‌های اشخاص و Messbetrag و Hebesatz شهرداری لحاظ شوند.
- اعتبار احتمالی طبق §35 EStG در Einkommensteuer مالک اعمال شود.
- Freiberufler اصولاً Gewerbesteuer ندارد؛ تشخیص نادرست نوع فعالیت نتیجه را تغییر می‌دهد.

## 18. خروجی‌ها و فرم‌های رسمی

با توجه به وضعیت:
- Anlage EÜR برای روش EÜR؛ برای هر Betrieb جداگانه.
- Anlage AVEÜR برای دارایی‌ها و Anlage SZ در صورت شمول.
- Anlage G برای Gewerbebetrieb یا Anlage S برای selbständige Arbeit/Freiberufler.
- Einkommensteuererklärung مالک و Anlageهای شخصی.
- Gewerbesteuererklärung در صورت شمول.
- UStVA و USt-Jahreserklärung.
- ZM، OSS و Intrastat در صورت شمول.
- Bilanz، GuV و E-Bilanz طبق §5b EStG در صورت الزام/انتخاب Bilanzierung.
- Lohnsteuer-Anmeldung و گزارش‌های حقوق در صورت داشتن کارکنان.
- فرم، شماره خط، Kennzahl، schema و XML از ELSTER/ERiC همان سال دریافت شوند.
- PDF/CSV خروجی کمکی است و جایگزین انتقال رسمی داده‌ساختار نیست.

**Anlage EÜR 2026:** نسخه رسمی 2026 در سپتامبر 2026 منتشر شده و شامل فیلدهای جدید/به‌روز برای اطلاعات Betrieb، درآمدها، هزینه‌ها و پیوست‌های مرتبط است. برای هر سال، schema و Kennzahlen همان سال بارگذاری شود؛ شماره خط یا Kennzahl در برنامه hard-code نشود.

منابع:
- ELSTER راهنمای EÜR 2026: https://www.elster.de/elsterweb/helpGlobal?themaGlobal=help_euer_ufa_77_2026
- BMF Anlage EÜR 2026: https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2026-09-01-anlage-EUER-2026.pdf

## 19. انتقال سود به Einkommensteuer

- سود نهایی EÜR/Bilanz به Anlage G یا S منتقل شود.
- Gewerbesteuer و اعتبار §35 EStG جدا محاسبه شوند.
- بیمه شخصی، فرزندان، اجاره شخصی، درآمد سرمایه و سایر درآمدها در ماژول Einkommensteuer بمانند.
- Privatentnahme به‌عنوان هزینه یا درآمد دوباره وارد نشود.
- زیان‌ها و فعالیت‌های متعدد طبق قواعد قانونی تهاتر/انتقال داده شوند.

## 20. قوانین اصلی

EStG، EStDV، AO، HGB در موارد الزام Bilanz، UStG/UStDV، GewStG، SGB IV/SvEV/DEÜV، MiLoG، ArbZG، BUrlG، EFZG و DBAهای مرتبط.

## 21. مدل داده پیشنهادی

SoleTrader، TaxRegistration، BusinessActivity، BusinessPremise، FiscalYear، AccountingMethod، Account، AccountMapping، TaxCode، VATCode، CustomerReference، Supplier، Subcontractor، IncomingDocument، DocumentVersion، ExtractedInvoiceData، InvoiceReference، Payment، BankTransaction، CashTransaction، JournalEntry/Line، Project، CostCenter، Asset، DepreciationSchedule، InventoryItem، Vehicle، Trip، HomeOfficeRecord، InsurancePolicy، Employee، PayrollRun، PrivateContribution، PrivateWithdrawal، TaxReturn، TaxPeriod، TaxAssessmentNotice، AuditEvent، RuleVersion، SchemaVersion، ExportJob و TransmissionReceipt.

## 22. آزمون‌های محاسباتی و کنترل

- Gewerbe در برابر Freiberufler و اثر GewSt.
- EÜR در برابر Bilanz و Zufluss/Abfluss.
- Kleinunternehmer در برابر Regelbesteuerung با حدود سال جاری.
- VAT داخلی، §13b، EU، صادرات و واردات.
- ورود PDF/XML و E-Rechnung، فایل تکراری و سند ناقص.
- خودرو، Homeoffice، ابزار، لباس، سفر و بیمه.
- دارایی، AfA، GWG، Sammelposten و فروش.
- پیمانکار، Bauabzugsteuer و Scheinselbständigkeit.
- Payroll، Minijob و کارکنان.
- Privatentnahme، Privateinlage، وام و بهره.
- انتقال سود به Anlage G/S و اظهارنامه شخصی.
- اعتبارسنجی فرم/Schema رسمی ELSTER/ERiC و E-Bilanz.
- پیوند گزارش تا سند اصلی، ثبت حسابداری و رسید ارسال.

## 23. منابع رسمی

- EStG: https://www.gesetze-im-internet.de/estg/
- EStDV: https://www.gesetze-im-internet.de/estdv/
- AO: https://www.gesetze-im-internet.de/ao_1977/
- HGB: https://www.gesetze-im-internet.de/hgb/
- UStG: https://www.gesetze-im-internet.de/ustg_1980/
- UStDV: https://www.gesetze-im-internet.de/ustdv_1980/
- GewStG: https://www.gesetze-im-internet.de/gewstg/
- ELSTER: https://www.elster.de/
- BMF: https://www.bundesfinanzministerium.de/
- DATEV: https://www.datev.de/
- IHK: https://www.ihk.de/
- ZDH/HWK: https://www.zdh.de/
- Deutsche Rentenversicherung: https://www.deutsche-rentenversicherung.de/
- Minijob-Zentrale: https://www.minijob-zentrale.de/

## 24. مدیریت نسخه

حدود Kleinunternehmer، نرخ VAT، GWG، AfA، Verpflegungspauschalen، سقف‌ها، نرخ Gewerbesteuer، فرم‌ها و schemaها باید RuleVersion/SchemaVersion داشته باشند. هر تغییر باید منبع رسمی، تاریخ اعتبار، اثر محاسباتی و آزمون رگرسیون داشته باشد.
