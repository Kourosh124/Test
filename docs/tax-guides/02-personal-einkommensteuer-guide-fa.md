# راهنمای حقوقی و مالیاتی Einkommensteuer اشخاص حقیقی در آلمان

**نسخه سند:** 1.1  
**تاریخ بازبینی:** 4 دسامبر 2026  
**سال مرجع نمونه:** 2026  
**دامنه:** پرونده مالیات بر درآمد شخص حقیقی و خروجی‌های رسمی ELSTER.

> این سند مشخصات نیازمندی نرم‌افزار است، نه مشاوره مالیاتی فردی. تشخیص اقامت مالیاتی، درآمد خارجی، ساختارهای سرمایه‌گذاری و موارد خاص باید با قواعد جاری و در صورت لزوم Steuerberater بررسی شود.

## 1. محدوده و ارتباط با برنامه حسابداری

این ماژول برای پرونده مالیاتی شخص حقیقی است؛ خود دفتر حسابداری GmbH یا Einzelunternehmen نیست.
- سود Einzelunternehmen از ماژول کسب‌وکار پس از نهایی شدن Gewinn منتقل می‌شود.
- حقوق Geschäftsführer/کارمند از گواهی حقوق و دستمزد وارد می‌شود.
- سود تقسیمی و Kapitalertrag از GmbH به پرونده شخصی منتقل می‌شود.
- دفاتر شرکت و کسب‌وکار نباید در پرونده شخصی دوباره ثبت یا هزینه‌های آنها دوباره مطالبه شوند.
- برنامه حسابداری موردنظر فاکتور صادر نمی‌کند؛ در این ماژول نیز صدور فاکتور وجود ندارد.

## 2. پرونده پایه مالیاتی و اقامت

- نام، تاریخ تولد، Steuer-ID، Steuernummer، نشانی و Finanzamt.
- وضعیت اقامت مالیاتی و تاریخ ورود/خروج؛ بررسی unbeschränkte یا beschränkte Steuerpflicht.
- وضعیت تأهل، تاریخ ازدواج/جدایی، همسر و امکان Einzelveranlagung یا Zusammenveranlagung.
- فرزندان، تاریخ تولد، تحصیل/آموزش، حضانت و پرداخت‌های نگهداری.
- حساب بانکی بازپرداخت، Vorauszahlungen و گواهی‌های مالیاتی.
- کشور و منبع درآمد خارجی، ارز و مالیات پرداختی.
- سال مالیاتی و فهرست اسناد دریافتی.

## 3. فرآیند اظهارنامه

1. تعیین اقامت مالیاتی و تکلیف تسلیم.
2. جمع‌آوری گواهی‌های حقوق، بیمه، بانک، بازنشستگی، اجاره، کسب‌وکار و هزینه‌ها.
3. دسته‌بندی درآمد طبق Einkunftsarten.
4. تعیین Werbungskosten، Betriebsausgaben منتقل‌شده، Sonderausgaben و außergewöhnliche Belastungen.
5. محاسبه Summe der Einkünfte، Einkommen و zvE.
6. محاسبه Einkommensteuer، SolZ و Kirchensteuer در صورت شمول.
7. کسر مالیات‌های قبلاً پرداخت‌شده و Vorauszahlungen.
8. تهیه Hauptvordruck و Anlageهای لازم و ارسال از طریق ELSTER/ERiC.
9. دریافت و تطبیق Steuerbescheid، ثبت اعتراض/پرداخت/بازپرداخت.

## 4. هفت نوع درآمد

### 4.1 حقوق و دستمزد — §19 EStG / Anlage N
- Lohnsteuerbescheinigung هر کارفرما، مزایا، پاداش و حقوق معوق.
- Firmenwagen، Jobticket، Sachbezug و بازپرداخت هزینه.
- Kurzarbeitergeld، Krankengeld، Elterngeld، Arbeitslosengeld و سایر جایگزین‌های درآمد برای Progressionsvorbehalt بررسی شوند.
- چند کارفرما و تغییر شغل جدا ثبت شوند.
- Werbungskosten از درآمد حقوق کسر می‌شود؛ Pauschbetrag سالانه طبق قانون همان سال اعمال شود.

### 4.2 Gewerbe و خوداشتغالی — §§15 و 18 EStG
- سود نهایی EÜR/Bilanz از ماژول Einzelunternehmen به Anlage G یا S منتقل شود.
- Gewerbesteuer و اعتبار احتمالی §35 EStG جداگانه محاسبه شود.
- حقوق مالک به خودش در Einzelunternehmen حقوق کارمندی نیست و Privatentnahme هزینه تجاری نیست.
- درآمد/زیان مشارکت‌ها و فعالیت‌های متعدد طبق قواعد مربوط تجمیع شود.

### 4.3 کشاورزی و جنگلداری — §13 EStG
در صورت وجود، درآمد، هزینه، روش Gewinnermittlung، دارایی و Anlageهای مربوط نگهداری شود.

### 4.4 اجاره و واگذاری — §21 EStG / Anlage V
برای هر ملک:
- نشانی، مالکیت، تاریخ و بهای خرید و تفکیک زمین/ساختمان.
- اجاره، Nebenkosten، ودیعه و دوره خالی بودن.
- بهره وام، تعمیر، مدیریت، بیمه، هزینه جانبی و AfA.
- استفاده شخصی، اجاره به خویشاوند یا اجاره کمتر از عرف.
- فروش ملک و §23 EStG، دوره نگهداری و استثنای استفاده شخصی.
- هزینه ملک چندمنظوره متناسب تخصیص یابد.

### 4.5 سرمایه — §20 EStG / Anlage KAP و KAP-INV
- سود بانکی، سود سهام، توزیع صندوق/ETF، فروش اوراق و گواهی مالیاتی بانک.
- Kapitalertragsteuer، SolZ و Kirchensteuer کسرشده.
- Freistellungsauftrag، Sparer-Pauschbetrag، Verlustverrechnung و Verlustbescheinigung.
- درآمد سرمایه خارجی و مالیات کسرشده.
- رمزارز، staking، lending و mining به‌طور خودکار همگی §20 فرض نشوند؛ ماهیت فعالیت و قواعد §§20، 22 و 23 و مقررات ویژه بررسی شود.

### 4.6 بازنشستگی — §22 EStG
Rentenbezugsmitteilung، نوع مستمری، سال شروع، سهم مشمول مالیات و Anlage R/R-AV/bAV مناسب ثبت شود.

### 4.7 سایر درآمدها — §§22 و 23 EStG
درآمدهای دوره‌ای، معاملات خصوصی دارایی‌ها و سایر موارد با بررسی معافیت، Freigrenze، دوره نگهداری و Anlage SO یا فرم مناسب طبقه‌بندی شوند.

## 5. Werbungskosten

- Entfernungspauschale برای مسیر خانه تا erste Tätigkeitsstätte؛ روزها و مسافت یک‌طرفه.
- سفر کاری، مقصد، هدف، حمل‌ونقل، هتل، غذا و بازپرداخت کارفرما.
- Homeoffice-Tagespauschale و häusliches Arbeitszimmer با قواعد جدا.
- ابزار کار، رایانه، تلفن، اینترنت و سهم استفاده شغلی.
- آموزش، دوره، آزمون، کتاب و ادبیات تخصصی.
- Bewerbung، جابه‌جایی شغلی، اتحادیه و مشاوره حقوقی مرتبط با شغل.
- Doppelte Haushaltsführung در صورت احراز شرایط.
- لباس عادی معمولاً قابل کسر نیست؛ لباس محافظ/ویژه شغلی در صورت احراز شرایط قابل بررسی است.

**تغییر مهم 2026:** Entfernungspauschale از 1 ژانویه 2026 به 0.38 یورو از نخستین کیلومتر مسافت یک‌طرفه افزایش یافته است. محاسبه باید با روزهای واقعی حضور و محدودیت‌ها/استثناهای قانونی انجام شود؛ این نرخ را برای سال‌های دیگر ثابت نکنید.

## 6. Homeoffice و Arbeitszimmer

- Tagespauschale و häusliches Arbeitszimmer دو روش حقوقی متفاوت‌اند.
- روزهای واجد شرایط، محل کار، متراژ، استفاده تقریباً انحصاری، هزینه واقعی، محل کار دیگر و شرط Mittelpunkt بررسی شود.
- از مطالبه دوگانه هزینه برای یک روز/هزینه جلوگیری شود.
- قواعد جاری §4 Abs. 5 Nr. 6b/6c و §9 EStG اعمال شوند.

## 7. Sonderausgaben و Vorsorgeaufwendungen

- بیمه درمان، Pflege، بازنشستگی قانونی، Rürup، بیکاری و سایر بیمه‌های واجد شرایط.
- سهم کارفرما، یارانه و بازپرداخت جدا شود.
- سقف‌ها و ترتیب کسر طبق §10 EStG و سال مربوط.
- Kirchensteuer، Spenden واجد شرایط، هزینه نگهداری کودک و پرداخت‌های واجد شرایط آموزشی.
- پرداخت به همسر سابق فقط با شرایط و انتخاب قانونی مربوط.
- Anlage Vorsorgeaufwand و Anlage Sonderausgaben.

## 8. فرزندان و خانواده

- مشخصات فرزند، سن، تحصیل، محل اقامت، حضانت و سهم والدین.
- Kindergeld و Kinderfreibetrag با Günstigerprüfung.
- Kinderbetreuungskosten و مدارک پرداخت.
- تقسیم Freibeträge در والدین جداشده.
- Anlage Kind و پیوست‌های لازم.
- اطلاعات حساس خانوادگی فقط به میزان لازم نگهداری شود.

**مقادیر 2026:** Grundfreibetrag برای Einkommensteuer برابر 12,348 یورو است؛ Kindergeld برابر 259 یورو در ماه برای هر فرزند و Kinderfreibetrag مجموعاً 9,756 یورو است. این مقادیر فقط برای سال مربوط‌اند و باید نسخه‌دار باشند.

## 9. حمایت از والدین و اشخاص تحت تکفل — §33a EStG

برای هر دریافت‌کننده رابطه خانوادگی، اقامت، نیاز مالی، درآمد/دارایی، کمک دیگر فرزندان، مبلغ و تاریخ پرداخت و مدرک بانکی ثبت شود. سقف قانونی و تعدیلات درآمد/دارایی و کشور محل اقامت بررسی شود. پرداخت نقدی یا داوطلبانه بدون شرایط قانونی و مدرک، خودکار قابل کسر نیست.

## 10. außergewöhnliche Belastungen — §33 EStG

هزینه درمان، مراقبت، معلولیت، مراسم خاکسپاری و خسارت‌های استثنایی:
- فاکتور، گواهی/نسخه لازم، اثبات پرداخت و بازپرداخت بیمه.
- مبلغ قابل کسر پس از کسر بازپرداخت و محاسبه zumutbare Belastung تعیین شود.
- شرایط هر نوع هزینه جداگانه ارزیابی شود.

## 11. خدمات خانگی و تعمیرکار — §35a EStG

- haushaltsnahe Beschäftigung، haushaltsnahe Dienstleistungen و Handwerkerleistungen تفکیک شوند.
- فاکتور، محل انجام خدمت، سهم دستمزد و پرداخت بانکی ثبت شود.
- درصد اعتبار و سقف قانونی از نسخه سال مربوط دریافت شود.
- هزینه‌ای که قبلاً در کسب‌وکار یا اجاره منظور شده دوباره مطالبه نشود.

## 12. درآمد خارجی و DBA

- کشور، نوع درآمد، تاریخ، ارز، نرخ تبدیل، مالیات خارجی و گواهی.
- اقامت مالیاتی و منبع درآمد تعیین شود.
- DBA مربوط بررسی و روش Freistellung یا Anrechnung و Progressionsvorbehalt تعیین شود.
- مالیات قابل استرداد از مالیات قطعی پرداخت‌شده تفکیک شود.
- Anlage AUS و ضمیمه‌های مرتبط.
- ساختار شرکت خارجی، کنترل شرکت خارجی و معاملات وابسته نیازمند بررسی تخصصی است.

## 13. محاسبه Einkommensteuer

ترتیب کلی:
1. تعیین درآمد هر یک از Einkunftsarten.
2. کسر Betriebsausgaben/Werbungskosten در محل درست.
3. Summe der Einkünfte و اعمال قواعد زیان.
4. کسر Entlastungsbeträge، Sonderausgaben و außergewöhnliche Belastungen طبق ترتیب قانونی.
5. تعیین Einkommen و سپس zu versteuerndes Einkommen (zvE).
6. اعمال تعرفه §32a EStG برای سال مربوط.
7. بررسی Splittingverfahren برای زوجین واجد شرایط.
8. Progressionsvorbehalt طبق §32b.
9. اعمال مالیات کسرشده، مالیات خارجی قابل اعتبار و Vorauszahlungen.
10. محاسبه Nachzahlung/Erstattung و SolZ/Kirchensteuer در صورت شمول.

**تعرفه 2026:** §32a EStG برای سال مالیاتی 2026 Grundfreibetrag 12,348 یورو و پله‌های تعرفه مخصوص 2026 را مقرر کرده است. فرمول‌ها باید به‌صورت RuleVersion سالانه ذخیره شوند و برای سال‌های بعد از روی متن رسمی جدید بارگذاری شوند.

منبع قانون: https://www.gesetze-im-internet.de/estg/

## 14. فرم‌ها و Anlageهای رسمی

با توجه به وضعیت فرد:
- Hauptvordruck Einkommensteuer.
- Anlage N، Vorsorgeaufwand، Sonderausgaben، Außergewöhnliche Belastungen، Kind.
- Anlage KAP/KAP-INV، V، R/R-AV/bAV.
- Anlage G یا S.
- Anlage EÜR برای فعالیت واجد شرایط EÜR؛ AVEÜR و SZ در صورت لزوم.
- Anlage AUS، SO و سایر ضمیمه‌ها فقط در صورت وجود موضوع مربوط.
- نام، شماره خط، Kennzahl، فیلد و XML باید از فرم رسمی ELSTER/ERiC همان سال گرفته شود؛ فهرست فرم‌ها برای همه اشخاص یکسان نیست.
- Anlage EÜR 2026 نسخه رسمی جداگانه دارد و ارسال آن اصولاً الکترونیکی است؛ برای هر Betrieb یک Anlage EÜR جداگانه لازم است.

منابع:
- ELSTER فرم‌ها: https://www.elster.de/eportal/formulare-leistungen/alleformulare
- ELSTER راهنمای EÜR 2026: https://www.elster.de/elsterweb/helpGlobal?themaGlobal=help_euer_ufa_77_2026
- BMF Anlage EÜR 2026: https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2026-09-01-anlage-EUER-2026.pdf

## 15. Steuerbescheid، اعتراض و پرداخت

- ثبت اظهارنامه ارسال‌شده، زمان ارسال، نسخه داده و Transmissionsbestätigung.
- ثبت Steuerbescheid، تاریخ ابلاغ و مبلغ.
- مقایسه اظهارنامه با Bescheid و مستندسازی اختلاف.
- بررسی Vorläufigkeitsvermerk و Vorbehalt der Nachprüfung.
- Einspruch طبق §§347 ff AO؛ مهلت معمولاً یک ماه از ابلاغ مؤثر است، اما محاسبه دقیق تابع قواعد ابلاغ و تعطیلات است.
- Aussetzung der Vollziehung یا Stundung فقط در صورت وجود شرایط قانونی.
- ثبت Vorauszahlungen، Nachzahlung و Erstattung.

## 16. قوانین اصلی

EStG، EStDV، AO، UStG در بخش فعالیت اقتصادی، مقررات DBA، و مقررات بیمه اجتماعی در حد اسناد و کسورات مربوط. برای §33، §33a، §35a، §32a و §32b EStG منطق جدا و نسخه‌دار تعریف شود.

## 17. مدل داده پیشنهادی

Taxpayer، Spouse، Child، Dependent، TaxResidence، Employer، EmploymentIncome، PensionIncome، RentalProperty، RentalIncome، CapitalIncome، ForeignIncome، TaxCertificate، InsuranceContribution، Donation، ParentSupport، MedicalExpense، ChildcareExpense، HomeOfficeDay، Workplace، CommuteRecord، BusinessTrip، WorkEquipment، TaxYear، TaxReturn، TaxReturnLine، TaxAssessmentNotice، Einspruch، Document، Payment، Refund، RuleVersion، FormSchemaVersion، AuditEvent و TransmissionReceipt.

## 18. آزمون‌های محاسباتی و کنترل

- اقامت مالیاتی و ورود/خروج.
- مجرد/متأهل و انتخاب نوع اظهار مشترک/جدا.
- چند کارفرما، مزایای جایگزین درآمد و Progressionsvorbehalt.
- Entfernungspauschale 2026 در برابر سال‌های دیگر.
- Homeoffice و Arbeitszimmer بدون دوباره‌شماری.
- بیمه، Spenden، فرزند و Kinderbetreuung.
- Elternunterhalt، درمان و zumutbare Belastung.
- اجاره، AfA، بهره، تعمیر، خالی‌بودن و فروش ملک.
- سرمایه، زیان و مالیات کسرشده.
- درآمد خارجی و DBA.
- سود منتقل‌شده از Anlage G/S/EÜR.
- تعرفه سالانه، Bescheid و مهلت Einspruch.
- اعتبارسنجی فرم و schema رسمی ELSTER/ERiC.

## 19. منابع رسمی

- EStG: https://www.gesetze-im-internet.de/estg/
- EStDV: https://www.gesetze-im-internet.de/estdv/
- AO: https://www.gesetze-im-internet.de/ao_1977/
- UStG: https://www.gesetze-im-internet.de/ustg_1980/
- ELSTER: https://www.elster.de/
- BMF: https://www.bundesfinanzministerium.de/
- BZSt: https://www.bzst.de/
- Deutsche Rentenversicherung: https://www.deutsche-rentenversicherung.de/

## 20. مدیریت نسخه

Grundfreibetrag، Tarifformel، Pauschbeträge، سقف‌ها، فیلدها، Anlageها و schemaها باید با سال مالیاتی نسخه‌دار باشند. هر تغییر شامل منبع رسمی، تاریخ اعتبار، فرمول، آزمون مرجع و سابقه تأیید باشد.
