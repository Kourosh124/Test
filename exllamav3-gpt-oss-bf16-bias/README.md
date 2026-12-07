# GPT-OSS BF16 fused expert bias fix for ExLlamaV3

این پوشه یک patch محدود برای مسیر بارگذاری وزن‌های fused و dense در `Linear.load` است. هدف، حفظ biasهای Expert در checkpointهای BF16 مدل GPT-OSS هنگام تبدیل به EXL3 است.

## فایل‌ها

- `0001-gpt-oss-bf16-fused-expert-bias.patch`: patch برای `exllamav3/modules/linear.py`.
- این patch فایل اصلی ExLlamaV3 را در این مخزن تغییر نمی‌دهد؛ آن را روی checkout محلی ExLlamaV3 اعمال کنید.

## دلیل تغییر

در مسیر dense fused که وزن را با `fkey` و `fidx` می‌خواند، وزن هر Expert انتخاب و در صورت نیاز با `frange` جدا می‌شود، اما `LinearFP16` با bias برابر `None` ساخته می‌شد. در مقابل، checkpointهای GPT-OSS BF16 دارای tensorهای جداگانه با نام‌های `{fkey}_bias` هستند.

Patch، bias همان Expert را با `fidx` می‌خواند، فقط در حالتی که `frange_dim == 0` باشد آن را با همان بازهٔ خروجی برش می‌دهد، سپس با `pad_out` پد می‌کند و `weight_scale` را نیز روی آن اعمال می‌کند. وقتی bias در checkpoint وجود نداشته باشد، رفتار قبلی حفظ می‌شود.

برای GPT-OSS، این پوشش مورد انتظار است:

- `experts.gate_up_proj_bias`: انتخاب Expert و برش Gate یا Up با `frange`.
- `experts.down_proj_bias`: انتخاب Expert بدون برش fused.
- Router bias مسیر جداگانه‌ای دارد و این patch آن را تغییر نمی‌دهد.

## اعمال patch در ویندوز

از PowerShell، در ریشهٔ checkout محلی ExLlamaV3:

```powershell
git apply "PATH\TO\0001-gpt-oss-bf16-fused-expert-bias.patch"
git diff --check
git diff -- exllamav3/modules/linear.py
```

مسیر patch را با مسیر واقعی فایل دانلودشده جایگزین کنید. اگر ساختار checkout شما مسیر فایل متفاوتی دارد، ابتدا مسیر `linear.py` را بررسی کنید؛ patch برای مسیر استاندارد `exllamav3/modules/linear.py` نوشته شده است.

## وضعیت اعتبارسنجی

- منطق patch با مسیر فعلی dense fused، API موجود `get_tensor(..., optional=True, no_defer=True, fidx=...)` و `pad_out` در فایل منبع بررسی شده است.
- اجرای `git apply`، تست واحد روی checkout واقعی، بارگذاری کامل مدل و تبدیل EXL3 در این مخزن اجرا نشده‌اند.
- **تبدیل کامل مدل را تا اجرای تست‌های پایین‌دستی آغاز نکنید.**

## تست پیشنهادی پس از اعمال

1. `git diff --check` باید بدون خطا تمام شود.
2. یک تست کوچک بارگذاری روی یک لایه انجام دهید و وجود biasهای Gate، Up و Down را برای دست‌کم دو Expert بررسی کنید.
3. مقدار bias بارگذاری‌شده را با برش متناظر tensorهای checkpoint مقایسه کنید:
   - Gate: `gate_up_proj_bias[expert, 0:intermediate_size]`
   - Up: `gate_up_proj_bias[expert, intermediate_size:2*intermediate_size]`
   - Down: `down_proj_bias[expert, :]`
4. پس از تأیید این مقایسه‌ها، یک تبدیل آزمایشی محدود انجام دهید. تبدیل کامل فقط پس از موفقیت تست‌های قبلی انجام شود.

این patch عمداً فقط مسیر dense fused را تغییر می‌دهد؛ مسیر MXFP4 دست‌نخورده می‌ماند.
