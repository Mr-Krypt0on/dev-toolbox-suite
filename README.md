# Dev Toolbox Suite (dev-toolbox-suite)
جعبه‌ابزار چندکارهٔ توسعه‌دهنده با هفت ابزار روزمره در یک صفحهٔ تیره و نئونی.

## معرفی
Dev Toolbox Suite هفت ابزار پرکاربرد توسعه‌دهندگان را در یک صفحه جمع می‌کند: قالب‌بندی و اعتبارسنجی JSON، کدک Base64 و URL سازگار با UTF-8، هش SHA با crypto.subtle، تبدیل مهر زمانی یونیکس، تولید UUID v4 و ساخت متن Lorem ipsum. همهٔ پردازش‌ها کاملاً داخل مرورگر انجام می‌شود و هیچ داده‌ای به سرور ارسال نمی‌شود. هر خروجی دکمهٔ کپی دارد تا گردش کار شما سریع بماند.

## ویژگی‌ها
- قالب‌بندی و فشرده‌سازی JSON با گزارش شمارهٔ خط و ستون در صورت بروز خطا
- کدگذاری و کدگشایی Base64 و URL با پشتیبانی کامل از متن چندزبانهٔ UTF-8
- محاسبهٔ هش SHA-1، SHA-256 و SHA-512 از طریق crypto.subtle با هشدار در نبود HTTPS
- تبدیل دوطرفهٔ مهر زمانی یونیکس به تاریخ محلی و UTC و برعکس، همراه دکمهٔ Now و نمایش زمان نسبی
- تولید هم‌زمان تا ۱۰۰ عدد UUID v4 بر پایهٔ crypto.getRandomValues
- تولید Lorem ipsum به تعداد پاراگراف دلخواه
- دکمهٔ کپی کنار همهٔ خروجی‌ها و پیام خطای شفاف برای ورودی نامعتبر

## اجرای محلی
فایل `index.html` را باز کنید — بدون نیاز به نصب، سرور یا هیچ وابستگی‌ای.

## انتشار روی GitHub Pages
1. یک ریپوی جدید با نام `dev-toolbox-suite` بسازید و فایل‌های این پوشه را آپلود کنید
2. در Settings بخش Pages، گزینه «Deploy from a branch» با Branch = main و پوشه / (root) را انتخاب کنید
3. بعد از یکی دو دقیقه سایت روی این آدرس فعال می‌شود: `https://<username>.github.io/dev-toolbox-suite/`

## ساخت Release
در تب Releases یک Release با تگ `v1.0.0` بسازید و هر سه فایل پوشه `release-assets/` را ضمیمه کنید:
- `dev-toolbox-suite-launcher.exe` : اجراکننده ویندوز
- `dev-toolbox-suite-portable.zip` : نسخه پرتابل
- `dev-toolbox-suite-launcher-source.zip` : سورس اجراکننده

## ساختار پروژه
```
index.html
README.md
LICENSE
start.bat
launcher/launcher.c
release-assets/
```

## لایسنس
این پروژه تحت لایسنس MIT منتشر شده است (فایل LICENSE).
