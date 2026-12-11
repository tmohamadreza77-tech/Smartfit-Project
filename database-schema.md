# سند طراحی پایگاه داده (Database Design Document)
# پروژه: پلتفرم جامع تناسب اندام و ورزش هوشمند (SmartFit)

# ۱. مقدمه

## ۱.۱. هدف سند
هدف از این سند، توصیف ساختار پایگاه داده SmartFit و مشخص‌کردن جدول‌ها، فیلدها، نوع داده‌ها و ارتباط میان داده‌های سامانه است. این سند مرجع طراحی و پیاده‌سازی لایه داده برای تیم توسعه است.

## ۱.۲. دامنه
این سند ساختار داده‌های بخش مدیریت و فروش سامانه را پوشش می‌دهد: مدیران، مشتریان، دسته‌بندی‌ها، محصولات، سفارش‌ها و اقلام سفارش.

---

# ۲. نمای کلی

## ۲.۱. DBMS انتخاب‌شده و دلیل انتخاب
DBMS انتخاب‌شده، **PostgreSQL** است.

دلایل انتخاب:
- پشتیبانی از مدل رابطه‌ای و ارتباط میان جدول‌ها
- پشتیبانی از کلید اصلی، کلید خارجی و محدودیت‌های داده
- پشتیبانی از تراکنش‌ها و حفظ یکپارچگی اطلاعات
- مناسب‌بودن برای پرس‌وجوهای ساختاریافته و گزارش‌گیری
- قابلیت توسعه برای نیازهای آینده سامانه

## ۲.۲. نمای کلی و ERD

### الف) مدل اصلی (ERD متنی)
```text
+-------------------+          +----------------------+
|       users       |          |      customers       |
+-------------------+          +----------------------+
| PK id             |          | PK id                |
|    full_name      |          |    full_name         |
|    email (UQ)     |          |    email (UQ)        |
|    password_hash  |          |    phone             |
|    role           |          |    password_hash     |
|    is_active      |          |    is_active         |
|    created_at     |          |    created_at        |
|    updated_at     |          |    updated_at        |
+-------------------+          +----------------------+
| 1                              | 1
|                                |
| N                              | N
v                                v
+-------------------+          +----------------------+
|    categories     |          |        orders        |
+-------------------+          +----------------------+
| PK id             |          | PK id                |
|    name           |          | FK customer_id ------+--> customers.id
|    description    |          |    status            |
| FK created_by ----+--> users.id | total_amount      |
|    is_active      |          |    shipping_address  |
|    created_at     |          |    created_at        |
|    updated_at     |          |    updated_at        |
+-------------------+          +----------------------+
| 1                              | 1
|                                |
| N                              | N
v                                v
+-------------------+          +----------------------+
|     products      |          |     order_items      |
+-------------------+          +----------------------+
| PK id             |          | PK id                |
| FK category_id ---+--> categories.id | FK order_id --+--> orders.id
|    name           |          | FK product_id -------+--> products.id
|    description    |          |    quantity          |
|    price          |          |    unit_price        |
|    stock_quantity |          |    created_at        |
|    image_url      |          +----------------------+
|    is_active      |
| FK created_by ----+--> users.id
|    created_at     |
|    updated_at     |
+-------------------+
