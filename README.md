<div dir="rtl">

# بویلرپلیت Django REST Framework

یک بویلرپلیت کامل و آماده برای شروع پروژه‌های Django REST Framework. این پروژه پایه‌ای محکم با احراز هویت JWT، مدیریت کاربر سفارشی و پیکربندی انعطاف‌پذیر پایگاه داده ارائه می‌دهد که می‌توانید به عنوان نقطه شروع برای پروژه‌های جدید خود استفاده کنید.

## ویژگی‌ها

- برای پروژه‌های پیاده‌سازی شده با **Django REST Framework** - توسعه API های RESTful
- **احراز هویت JWT** - احراز هویت مبتنی بر توکن امن با استفاده از `djangorestframework-simplejwt`
- **مدل کاربری سفارشی** - مدل کاربری توسعه یافته از طریق اپلیکیشن accounts
- **پشتیبانی CORS** - اشتراک‌گذاری منابع بین مبدا‌ها برای یکپارچه‌سازی فرانت‌اند
- **تنظیمات ماژولار** - پیکربندی‌های جداگانه settings برای توسعه و تولید
- **مدیریت محیط** - پیکربندی امن با استفاده از `python-decouple`
- **انعطاف‌پذیری پایگاه داده** - PostgreSQL با پشتیبان SQLite برای توسعه
- **صفحه‌بندی استاندارد** - کلاس صفحه‌بندی سراسری برای پاسخ‌های یکنواخت API

## ساختار پروژه

```
telegram backend/
├── accounts/          # اپلیکیشن کاربر سفارشی
│   ├── models.py      # مدل CustomUser
│   └── admin.py       # ادمین کاربر سفارشی
├── config/            # پیکربندی پروژه
│   ├── settings/       # تنظیمات ماژولار
│   │   ├── base.py     # تنظیمات پایه
│   │   ├── development.py # تنظیمات محیط توسعه
│   │   └── production.py # تنظیمات محیط پروداکشن
│   └── urls.py        # مسیریابی URL
├── core/              # اپلیکیشن هسته با ابزارهای مشترک
│   └── pagination.py  # کلاس صفحه‌بندی استاندارد
├── manage.py          # اسکریپت مدیریت Django
└── .env          # در این بخش متغیرهای محیطی رو بذارید
```

## پیش‌نیازها

- پایتون: Python 3.10+
- دیتابیس: PostgreSQL (اختیاری، SQLite به عنوان پشتیبان استفاده می‌شود)
- پکیج منیجر: pip

## نصب

1. **کلون کردن مخزن**
   ```bash
   cd <your project folder>
   git clone https://github.com/hadiMh/django-drf-starter-boilerplate .
   ```

2. **ایجاد و فعال‌سازی محیط مجازی**
   ```bash
   python -m venv venv
   source venv/bin/activate  # در ویندوز: venv\Scripts\activate
   ```

3. **نصب وابستگی‌ها**
   ```bash
   pip install -r requirements.txt
   ```

4. **ایجاد فایل `.env`** در ریشه پروژه:
   ```env
   SECRET_KEY=your-secret-key-here
   DATABASE_URL=postgresql://user:password@localhost:5432/dbname
   ```
   
   **نکته:** اگر `DATABASE_URL` تنظیم نشده باشد، برنامه به طور خودکار به SQLite (`db.sqlite3`) بازمی‌گردد.

5. **اجرای مایگریشن‌ها**
   ```bash
   python manage.py migrate
   ```

6. **ایجاد کاربر ابری** (اختیاری)
   ```bash
   python manage.py createsuperuser
   ```

## اجرای سرور توسعه

```bash
python manage.py runserver
```

در این لحظه API در آدرس `http://127.0.0.1:8000/` در دسترس خواهد بود.

## نقاط پایانی API

### احراز هویت

- **دریافت توکن JWT**
  - `POST /api/v1/token/`
  - Body: `{"username": "user", "password": "pass"}`

- **تازه‌سازی توکن JWT**
  - `POST /api/v1/token/refresh/`
  - Body: `{"refresh": "your-refresh-token"}`

### ادمین

- **پنل ادمین Django**
  - `GET /admin/`

## پیکربندی

### متغیرهای محیطی

پروژه از `python-decouple` برای مدیریت متغیرهای محیطی استفاده می‌کند. یک فایل `.env` با متغیرهای زیر ایجاد کنید:

- `SECRET_KEY` - کلید مخفی Django (الزامی)
- `DATABASE_URL` - رشته اتصال PostgreSQL (اختیاری، پیش‌فرض SQLite)

### تنظیمات

پروژه از تنظیمات ماژولار استفاده می‌کند:
- `config/settings/base.py` - تنظیمات پایه مشترک در تمام محیط‌ها
- `config/settings/development.py` - تنظیمات مخصوص توسعه
- `config/settings/production.py` - تنظیمات مخصوص تولید

### پیکربندی JWT

توکن‌های JWT با موارد زیر پیکربندی شده‌اند:
- مدت زمان اعتبار توکن دسترسی: 60 دقیقه
- مدت زمان اعتبار توکن تازه‌سازی: 7 روز
- چرخش توکن: فعال
- لیست سیاه پس از چرخش: فعال

### صفحه‌بندی

تنظیمات صفحه‌بندی پیش‌فرض:
- اندازه صفحه: 25 آیتم
- حداکثر اندازه صفحه: 100 آیتم
- پارامتر کوئری: `page_size`

## پایگاه داده

پروژه از هر دو PostgreSQL و SQLite پشتیبانی می‌کند:

- دیتابیس **PostgreSQL** (تولید/توصیه شده): `DATABASE_URL` را در فایل `.env` تنظیم کنید
- دیتابیس **SQLite** (توسعه/پشتیبان): در صورت تنظیم نشدن `DATABASE_URL` به طور خودکار استفاده می‌شود

## وابستگی‌ها

- Django 5.2.9
- djangorestframework 3.16.1
- djangorestframework-simplejwt 5.5.1
- django-cors-headers 4.9.0
- psycopg2-binary 2.9.11 (آداپتور PostgreSQL)
- python-decouple 3.8
- PyJWT 2.10.1

برای لیست کامل به `requirements.txt` مراجعه کنید.

## تاریخچه توسعه

این پروژه به صورت تدریجی با نقاط عطف زیر ساخته شده است:

1. **راه‌اندازی اولیه** - ساختار پروژه با اپلیکیشن core و gitignore
2. **تنظیمات ماژولار** - پیکربندی مبتنی بر محیط با decouple
3. **مدل کاربری سفارشی** - کاربر توسعه یافته از طریق اپلیکیشن accounts با ادمین سفارشی
4. **REST Framework** - راه‌اندازی Django REST Framework و هدرهای CORS
5. **احراز هویت JWT** - پیاده‌سازی احراز هویت مبتنی بر توکن
6. **صفحه‌بندی** - کلاس صفحه‌بندی استاندارد به عنوان پیش‌فرض سراسری
7. **پیکربندی پایگاه داده** - PostgreSQL با مکانیزم پشتیبان SQLite

اگر پیشنهادی برای توسعه این پروژه یا اضافه کردن امکانات مورد نیاز بیشتری داشتید ایشو باز کنید

امیدوارم برای شروع پروژه های drf این پروژه بهتون کمک کنه وقت کمتری بذارید

</div>
