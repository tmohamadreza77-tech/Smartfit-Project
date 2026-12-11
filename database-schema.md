# سند طراحی پایگاه داده (Database Design Document)
# پروژه: پلتفرم جامع تناسب اندام و ورزش هوشمند (SmartFit)

# ۱. مقدمه

## ۱.۱. هدف سند
هدف از این سند، ارائه ساختار دقیق جداول، انواع داده‌ها (Data Types) و روابط میان آن‌ها در پایگاه داده پروژه SmartFit است تا دید روشنی از نحوه ذخیره‌سازی اطلاعات در اختیار تیم توسعه قرار گیرد.

## ۱.۲. دامنه
این مستند شامل تمام موجودیت‌های اصلی سیستم از جمله مدیریت، مشتریان، محصولات، دسته‌بندی‌ها و فرآیند سفارش‌دهی است.

---

# ۲. نمای کلی

## ۲.۱. انتخاب DBMS
**سیستم مدیریت پایگاه داده انتخاب شده:** PostgreSQL
**دلایل انتخاب:**
- قابلیت اطمینان بالا در تراکنش‌های مالی (سفارش‌ها).
- پشتیبانی عالی از روابط پیچیده (Relational Integrity).
- عملکرد بالا در مدیریت حجم بالای داده‌های کاربران و محصولات.


---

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
## ۴. روابط (Relationships)

### ۴.۱. روابط یک به چند (One-to-Many)
| جدول والد (۱) | جدول فرزند (N) | کلید خارجی | توضیح |
|:---|:---|:---|:---|
| `users` | `categories` | `categories.created_by` | هر مدیر چندین دسته ایجاد می‌کند |
| `users` | `products` | `products.created_by` | هر مدیر چندین محصول ثبت می‌کند |
| `categories` | `products` | `products.category_id` | هر دسته شامل چندین محصول است |
| `customers` | `orders` | `orders.customer_id` | هر مشتری چندین سفارش دارد |
| `orders` | `order_items` | `order_items.order_id` | هر سفارش شامل چندین قلم است |
| `products` | `order_items` | `order_items.product_id` | هر محصول می‌تواند در چندین سفارش باشد |

### ۴.۲. روابط چند به چند (Many-to-Many)
رابطه بین **`orders`** و **`products`** به صورت منطقی چند به چند است، اما برای حفظ کارایی و ثبت جزئیات (مانند قیمت لحظه‌ای)، در جدول واسط **`order_items`** پیاده‌سازی شده است.

## ۵. ایندکس‌ها (Indexes)

### ۵.۱. کلیدهای اصلی (Primary Keys)
تمام جداول دارای کلید اصلی از نوع `BIGINT` و `AUTO_INCREMENT` هستند.

### ۵.۲. کلیدهای خارجی (Foreign Keys)
تمامی فیلدهای رابطه‌ای در جداول فرزند ایندکس شده‌اند تا سرعت `JOIN` افزایش یابد.

### ۵.۳. ایندکس‌های اضافی (Additional Indexes)
| جدول | فیلد | نوع ایندکس | دلیل |
|:---|:---|:---|:---|
| `users` | `email` | `UNIQUE` | سرعت در ورود و یکتایی |
| `customers` | `email` | `UNIQUE` | سرعت در ورود مشتری |
| `customers` | `phone` | `B-Tree` | جست‌وجوی سریع با شماره تماس |
| `products` | `name` | `B-Tree` | جست‌وجوی نام محصول |
| `products` | `is_active` | `B-Tree` | فیلتر سریع محصولات |
| `orders` | `status` | `B-Tree` | مدیریت وضعیت سفارش‌ها |
| `order_items` | `(order_id, product_id)`| `Composite` | جلوگیری از تکرار محصول در یک سفارش |
```sql
-- نمونه دستورات ایجاد ایندکس‌ها
CREATE UNIQUE INDEX idx_users_email ON users(email);
CREATE UNIQUE INDEX idx_customers_email ON customers(email);
CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE UNIQUE INDEX idx_order_items_unique ON order_items(order_id, product_id);

## ۶. نرمال‌سازی (Normalization)

پایگاه داده SmartFit برای جلوگیری از افزونگی داده‌ها (Redundancy) و حفظ یکپارچگی، تا سطح **فرم نرمال سوم (3NF)** طراحی شده است.

### ۶.۱. فرم نرمال اول (1NF) — حذف گروه‌های تکراری
*شرط: هر سلول باید مقدار اتمیک (تجزیه‌ناپذیر) داشته باشد و هیچ گروه تکراری وجود نداشته باشد.*

* **اقدامات انجام شده:**
    * در جدول `order_items` هر محصول در یک سطر مجزا ثبت می‌شود؛ از ذخیره کردن لیست محصولات در یک فیلد واحد در جدول `orders` خودداری شده است.
    * تمامی فیلدها (مانند نام، ایمیل و شماره تماس) به صورت تک‌مقدار (Single-valued) تعریف شده‌اند.

### ۶.۲. فرم نرمال دوم (2NF) — حذف وابستگی‌های جزئی
*شرط: جدول باید در 1NF باشد و تمام فیلدهای غیرکلیدی باید به تمام اجزای کلید اصلی وابسته باشند.*

* **اقدامات انجام شده:**
    * اطلاعات مشتری (مانند نام و ایمیل) از جدول `orders` جدا شده و در جدول اختصاصی `customers` قرار گرفته است. در جدول سفارشات، تنها `customer_id` (کلید خارجی) ذخیره می‌شود.
    * مشخصات دسته‌بندی از جدول محصولات جدا شده و تنها از طریق `category_id` به محصولات متصل می‌شود.

### ۶.۳. فرم نرمال سوم (3NF) — حذف وابستگی‌های انتقالی
*شرط: جدول باید در 2NF باشد و هیچ فیلد غیرکلیدی نباید به فیلد غیرکلیدی دیگر وابسته باشد.*

* **اقدامات انجام شده:**
    * در جدول `products` تنها `category_id` ذخیره می‌شود. ذخیره کردن "نام دسته" در جدول محصول باعث وابستگی انتقالی می‌شد (چون نام دسته به خودِ دسته وابسته است، نه مستقیماً به محصول).
    * در جدول `orders` تنها کلید خارجی مشتری ذخیره شده است؛ اطلاعات مربوط به پروفایل مشتری (مثل شماره تلفن) در این جدول تکرار نمی‌شود تا از وابستگی انتقالی جلوگیری شود.

> **نتیجه:** این طراحی باعث می‌شود با یک بار تغییر در اطلاعات اصلی (مثلاً تغییر نام یک دسته)، تمامی محصولات مرتبط به‌روزرسانی شوند و از تناقض داده‌ها جلوگیری شود.
