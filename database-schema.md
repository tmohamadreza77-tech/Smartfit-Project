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
# ۳. جداول (Tables)

## ۳.۱. جدول `users` (مدیران سیستم)
این جدول اطلاعات حساب‌های کاربری با دسترسی مدیریتی را نگه می‌دارد.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه منحصر‌به‌فرد مدیر |
| `full_name` | `VARCHAR(150)` | NOT NULL | نام و نام خانوادگی |
| `email` | `VARCHAR(255)` | UNIQUE, NOT NULL | ایمیل ورود ادمین |
| `password_hash`| `TEXT` | NOT NULL | رمز عبور هش شده |
| `role` | `VARCHAR(30)` | NOT NULL | سطح دسترسی (مثلاً Admin) |
| `is_active` | `BOOLEAN` | DEFAULT TRUE | وضعیت فعال/غیرفعال |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ایجاد حساب |

---

## ۳.۲. جدول `customers` (مشتریان)
اطلاعات کاربران نهایی که از پلتفرم استفاده می‌کنند.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه منحصر‌به‌فرد مشتری |
| `full_name` | `VARCHAR(150)` | NOT NULL | نام و نام خانوادگی مشتری |
| `email` | `VARCHAR(255)` | UNIQUE, NOT NULL | ایمیل مشتری |
| `phone` | `VARCHAR(20)` | | شماره تماس |
| `password_hash`| `TEXT` | NOT NULL | رمز عبور هش شده |
| `is_active` | `BOOLEAN` | DEFAULT TRUE | وضعیت حساب مشتری |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ثبت‌نام |

---

## ۳.۳. جدول `categories` (دسته‌بندی‌ها)
دسته‌بندی محصولات (مانند: مکمل‌ها، تجهیزات ورزشی).

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه دسته‌بندی |
| `name` | `VARCHAR(100)` | NOT NULL, UNIQUE | نام دسته‌بندی |
| `description` | `TEXT` | | توضیحات مربوط به دسته |
| `created_by` | `BIGINT` | FOREIGN KEY (users.id) | مدیر ایجادکننده |
| `is_active` | `BOOLEAN` | DEFAULT TRUE | وضعیت نمایش |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ایجاد |

---

## ۳.۴. جدول `products` (محصولات)
اطلاعات کالاهای موجود در پلتفرم.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه محصول |
| `category_id` | `BIGINT` | FOREIGN KEY (categories.id) | دسته‌بندی محصول |
| `name` | `VARCHAR(200)` | NOT NULL | نام محصول |
| `description` | `TEXT` | | مشخصات محصول |
| `price` | `NUMERIC(12,2)` | NOT NULL, CHECK (>=0) | قیمت واحد |
| `stock_quantity`| `INTEGER` | NOT NULL, DEFAULT 0 | موجودی انبار |
| `image_url` | `TEXT` | | لینک تصویر محصول |
| `is_active` | `BOOLEAN` | DEFAULT TRUE | وضعیت عرضه |
| `created_by` | `BIGINT` | FOREIGN KEY (users.id) | مدیر ثبت‌کننده |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ثبت محصول |

---

## ۳.۵. جدول `orders` (سفارش‌ها)
ثبت اطلاعات کلی هر خرید انجام شده.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه سفارش |
| `customer_id` | `BIGINT` | FOREIGN KEY (customers.id) | مشتری خریدار |
| `status` | `VARCHAR(30)` | NOT NULL | وضعیت (pending, paid, etc) |
| `total_amount` | `NUMERIC(12,2)` | NOT NULL | مبلغ کل سفارش |
| `shipping_address`| `TEXT` | NOT NULL | نشانی ارسال |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ثبت سفارش |

---

## ۳.۶. جدول `order_items` (اقلام سفارش)
جزئیات کالاهای موجود در هر سفارش.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه ردیف |
| `order_id` | `BIGINT` | FOREIGN KEY (orders.id) | سفارش مربوطه |
| `product_id` | `BIGINT` | FOREIGN KEY (products.id) | محصول خریداری شده |
| `quantity` | `INTEGER` | NOT NULL, CHECK (>0) | تعداد کالا |
| `unit_price` | `NUMERIC(12,2)` | NOT NULL | قیمت محصول در زمان خرید |
