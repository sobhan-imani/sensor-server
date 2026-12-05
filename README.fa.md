<div dir="rtl">

# 🌱 سرور سنسور (Flask + GPRS)

[English](README.md) · **فارسی**

یک سرور سبک و سریع با **Flask** برای دریافت داده‌های سنسور کشاورزی/گلخانه از طریق ماژول سیم‌کارت (**SIM800/SIM900**) و نمایش آن‌ها در داشبورد وب.

## ✨ ویژگی‌ها

- **دریافت داده سازگار با ماژول‌های سیم‌کارت:** پشتیبانی هم‌زمان از پارامترهای URL (`GET`) و بدنه‌ی JSON (`POST`).
- **احراز هویت امن با کلید API:** خواندن `API_KEY` از متغیر محیطی و بررسی با تابع زمان‌ثابت `hmac.compare_digest`. در صورت تنظیم‌نشدن `API_KEY`، مسیر `/data` با کد `503` هیچ داده‌ای نمی‌پذیرد.
- **ذخیره‌سازی خودکار در SQLite:** ساخت خودکار جدول `sensor_data` هنگام اجرا (قابل تنظیم با `DB_PATH`).
- **داشبورد گرافیکی:** نمایش دما، رطوبت هوا، رطوبت خاک، وضعیت پمپ و فن همراه با نمودار Chart.js و جدول تاریخچه.
- **آماده برای دیپلوی روی Railway:** شامل `Procfile` و `gunicorn`.

## 🔌 مسیرها (Endpoints)

| متد | مسیر | کلید API | توضیح |
| :--- | :--- | :---: | :--- |
| `GET` / `POST` | `/data` | الزامی | ثبت داده (`temp`، `hum`، `soil`، `pump`، `fan` و اختیاری `ts`) با پارامتر `key` یا هدر `X-API-Key`. |
| `GET` | `/data/latest` | — | آخرین رکورد ثبت‌شده به صورت JSON. |
| `GET` | `/data/all` | — | همه‌ی رکوردها از جدید به قدیم به صورت JSON. |
| `GET` | `/` | — | داشبورد گرافیکی. |
| `GET` | `/health` | — | بررسی سلامت سرویس (`200 ok`). |

## 🚀 اجرا به صورت محلی

</div>

```bash
git clone https://github.com/sobhan-imani/sensor-server.git
cd sensor-server
python -m venv .venv
source .venv/bin/activate  # ویندوز: .venv\Scripts\activate
pip install -r requirements.txt
export API_KEY=changeme    # ویندوز (CMD): set API_KEY=changeme
python app.py
```

<div dir="rtl">

سپس آدرس `http://127.0.0.1:5000` را در مرورگر باز کنید و درج داده را تست کنید:

</div>

```bash
curl "http://127.0.0.1:5000/data?key=changeme&temp=24.5&hum=60&soil=40&pump=0&fan=1"
```

<div dir="rtl">

## ☁️ دیپلوی روی Railway

1. این پروژه را در گیت‌هاب خود فورک یا آپلود کنید.
2. در Railway گزینه‌ی **New Project → Deploy from GitHub** را انتخاب کنید.
3. در تب **Variables** متغیر `API_KEY` را به یک رشته‌ی تصادفی و طولانی تنظیم کنید (مثلاً خروجی `python -c "import secrets; print(secrets.token_urlsafe(32))"`). کلید را هیچ‌وقت داخل کد یا گیت‌هاب قرار ندهید.
4. پس از دیپلوی، URL عمومی شما آماده است.

> نکته: برای پایداری بلندمدت داده‌ها روی سرورهای ابری، بهتر است از Volume دائمی (با تنظیم `DB_PATH`) یا دیتابیس PostgreSQL استفاده شود.

## 📡 ارسال از طریق ماژول SIM800/SIM900 (GPRS HTTP GET)

مقدار `YOUR_APN`، آدرس سرور و `YOUR_KEY` را با اطلاعات خود جایگزین کنید:

</div>

```text
AT+CPIN?
AT+CREG?
AT+SAPBR=3,1,"CONTYPE","GPRS"
AT+SAPBR=3,1,"APN","YOUR_APN"
AT+SAPBR=1,1
AT+SAPBR=2,1

AT+HTTPINIT
AT+HTTPPARA="CID","1"
AT+HTTPPARA="URL","https://YOUR-APP.up.railway.app/data?key=YOUR_KEY&temp=24.5&hum=60&soil=40&pump=0&fan=1"
AT+HTTPACTION=0
AT+HTTPREAD
AT+HTTPTERM

AT+SAPBR=0,1
```

<div dir="rtl">

## 📄 مجوز

این پروژه تحت مجوز [MIT](LICENSE) منتشر شده است.

</div>
