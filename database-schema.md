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

در این بخش، ساختار دقیق هر جدول شامل نام فیلد، نوع داده و محدودیت‌ها (Constraints) ارائه شده است.

## ۳.۱. جدول `users` (مدیران سیستم)
این جدول برای مدیریت حساب‌های کاربری ادمین‌ها و مسئولین سامانه استفاده می‌شود.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه منحصر‌به‌فرد مدیر |
| `full_name` | `VARCHAR(150)` | NOT NULL | نام و نام خانوادگی کامل |
| `email` | `VARCHAR(255)` | UNIQUE, NOT NULL | ایمیل برای ورود به سیستم |
| `password_hash` | `TEXT` | NOT NULL | هش شده‌ی رمز عبور |
| `role` | `VARCHAR(30)` | NOT NULL | نقش مدیر (مثلاً: SuperAdmin, Editor) |
| `is_active` | `BOOLEAN` | DEFAULT TRUE | وضعیت فعال یا غیرفعال بودن حساب |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ایجاد حساب |

---

## ۳.۲. جدول `customers` (مشتریان)
اطلاعات کاربران نهایی که از پلتفرم خرید می‌کنند در این جدول ذخیره می‌شود.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه منحصر‌به‌فرد مشتری |
| `full_name` | `VARCHAR(150)` | NOT NULL | نام و نام خانوادگی مشتری |
| `email` | `VARCHAR(255)` | UNIQUE, NOT NULL | ایمیل برای ورود و اطلاع‌رسانی |
| `phone` | `VARCHAR(20)` | | شماره تماس مشتری |
| `password_hash` | `TEXT` | NOT NULL | هش شده‌ی رمز عبور |
| `is_active` | `BOOLEAN` | DEFAULT TRUE | وضعیت حساب مشتری |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ثبت‌نام |

---

## ۳.۳. جدول `categories` (دسته‌بندی‌ها)
برای گروه‌بندی محصولات (مثلاً: مکمل‌ها، تجهیزات، لباس ورزشی).

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه دسته‌بندی |
| `name` | `VARCHAR(100)` | NOT NULL, UNIQUE | نام دسته‌بندی |
| `description` | `TEXT` | | توضیحات مربوط به دسته |
| `created_by` | `BIGINT` | FOREIGN KEY (users.id) | مدیری که این دسته را ساخته |
| `is_active` | `BOOLEAN` | DEFAULT TRUE | وضعیت نمایش دسته |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ایجاد |

---

## ۳.۴. جدول `products` (محصولات)
اطلاعات اصلی محصولات پلتفرم.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه محصول |
| `category_id` | `BIGINT` | FOREIGN KEY (categories.id) | دسته‌بندی محصول |
| `name` | `VARCHAR(200)` | NOT NULL | نام محصول |
| `description` | `TEXT` | | مشخصات فنی و توضیحات |
| `price` | `NUMERIC(12,2)` | NOT NULL, CHECK (>=0) | قیمت واحد محصول |
| `stock_quantity`| `INTEGER` | NOT NULL, DEFAULT 0 | تعداد موجودی در انبار |
| `image_url` | `TEXT` | | آدرس تصویر محصول |
| `is_active` | `BOOLEAN` | DEFAULT TRUE | وضعیت عرضه در فروشگاه |
| `created_by` | `BIGINT` | FOREIGN KEY (users.id) | مدیر ثبت‌کننده محصول |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ثبت محصول |

---

## ۳.۵. جدول `orders` (سفارش‌ها)
ثبت اطلاعات کلی هر تراکنش یا خرید.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه سفارش |
| `customer_id` | `BIGINT` | FOREIGN KEY (customers.id) | مشتری ثبت‌کننده |
| `status` | `VARCHAR(30)` | NOT NULL | وضعیت (pending, paid, etc) |
| `total_amount` | `NUMERIC(12,2)` | NOT NULL | مبلغ کل سفارش |
| `shipping_address`| `TEXT` | NOT NULL | نشانی دقیق ارسال |
| `created_at` | `TIMESTAMPTZ` | DEFAULT CURRENT_TIMESTAMP | زمان ثبت سفارش |

---

## ۳.۶. جدول `order_items` (اقلام سفارش)
این جدول رابط بین سفارش و محصول است و جزئیات هر کالا در یک سفارش را نگه می‌دارد.

| فیلد | نوع داده | قید (Constraint) | توضیحات |
|:---|:---|:---|:---|
| `id` | `BIGINT` | PRIMARY KEY, AUTO_INCREMENT | شناسه ردیف در سفارش |
| `order_id` | `BIGINT` | FOREIGN KEY (orders.id) | شماره سفارش مربوطه |
| `product_id` | `BIGINT` | FOREIGN KEY (products.id) | محصول خریداری شده |
| `quantity` | `INTEGER` | NOT NULL, CHECK (>0) | تعداد کالا |
| `unit_price` | `NUMERIC(12,2)` | NOT NULL | قیمت کالا در لحظه خرید |

---

### نمودار گرافیکی روابط (ERD Diagram)
*در GitHub با استفاده از Mermaid به صورت گرافیکی نمایش داده می‌شود:*
```mermaid
erDiagram
users ||--o{ categories : "creates"
users ||--o{ products : "registers"
categories ||--o{ products : "contains"
customers ||--o{ orders : "places"
orders ||--o{ order_items : "includes"
products ||--o{ order_items : "is_ordered_in"

users {
bigint id PK
string full_name
string email
string password_hash
string role
}

customers {
bigint id PK
string full_name
string email
string phone
}

categories {
bigint id PK
string name
bigint created_by FK
}

products {
bigint id PK
bigint category_id FK
string name
numeric price
int stock_quantity
bigint created_by FK
}

orders {
bigint id PK
bigint customer_id FK
string status
numeric total_amount
}

order_items {
bigint id PK
bigint order_id FK
bigint product_id FK
int quantity
numeric unit_price
}
```mermaid
erDiagram
    users ||--o{ categories : "creates"
    customers ||--o{ orders : "places"
    ... (بقیه کدها)
