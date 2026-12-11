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

## ۵. ایندکس‌ها

### ۵.۱. کلیدهای اصلی (Primary Keys)

در هر جدول، کلید اصلی برای شناسایی یکتای هر رکورد تعریف می‌شود. این کلیدها از درج رکوردهای تکراری جلوگیری می‌کنند و امکان دسترسی مستقیم به رکوردها را فراهم می‌سازند.

### ۵.۲. کلیدهای خارجی (Foreign Keys)

کلیدهای خارجی ارتباط میان جدول‌های پایگاه داده را برقرار می‌کنند و از یکپارچگی ارجاعی داده‌ها پشتیبانی می‌کنند. برای نمونه، شناسه مشتری در جدول سفارش‌ها به مشتری مربوطه در جدول مشتریان ارجاع می‌دهد.

### ۵.۳. ایندکس‌های اضافی (Additional Indexes)

برای بهبود سرعت جست‌وجو و فیلتر اطلاعات، ایندکس‌های اضافی روی فیلدهای پرکاربرد تعریف می‌شوند.

| جدول | فیلد | نوع ایندکس | دلیل |
|---|---|---|---|
| `users` | `email` | UNIQUE | سرعت ورود و یکتایی ایمیل |
| `customers` | `email` | UNIQUE | سرعت جست‌وجوی مشتری و یکتایی ایمیل |
| `customers` | `phone` | B-Tree | جست‌وجوی سریع با شماره تماس |
| `products` | `name` | B-Tree | جست‌وجوی سریع نام محصول |
| `products` | `is_active` | B-Tree | فیلتر سریع محصولات فعال |
| `orders` | `status` | B-Tree | جست‌وجو و فیلتر بر اساس وضعیت سفارش |
| `order_items` | `(order_id, product_id)` | Composite | جلوگیری از تکرار یک محصول در یک سفارش |

## ۶. نرمال‌سازی

پایگاه داده SmartFit برای کاهش افزونگی داده‌ها و حفظ یکپارچگی اطلاعات، تا سطح فرم نرمال سوم (3NF) طراحی شده است.

### ۶.۱. فرم نرمال اول (1NF) — حذف گروه‌های تکراری

هر سلول باید فقط یک مقدار داشته باشد و گروهی از مقادیر تکراری در یک فیلد ذخیره نشود.

- هر محصول سفارش در یک سطر جداگانه از جدول `order_items` ثبت می‌شود.
- فهرست محصولات در یک فیلد از جدول `orders` ذخیره نمی‌شود.
- اطلاعاتی مانند نام، ایمیل و شماره تماس در فیلدهای جداگانه نگهداری می‌شوند.

### ۶.۲. فرم نرمال دوم (2NF) — حذف وابستگی جزئی

جدول باید در 1NF باشد و هر فیلد غیرکلیدی به کلید اصلی وابسته باشد، نه فقط به بخشی از آن.

- اطلاعات مشتری در جدول `customers` نگهداری می‌شود و جدول `orders` فقط شناسه مشتری (`customer_id`) را دارد.
- اطلاعات دسته‌بندی در جدول `categories` نگهداری می‌شود و جدول `products` فقط شناسه دسته‌بندی (`category_id`) را دارد.

### ۶.۳. فرم نرمال سوم (3NF) — حذف وابستگی انتقالی

جدول باید در 2NF باشد و هیچ فیلد غیرکلیدی به فیلد غیرکلیدی دیگری وابسته نباشد.

- نام دسته‌بندی در جدول `products` تکرار نمی‌شود و از طریق `category_id` از جدول `categories` دریافت می‌شود.
- اطلاعات مشتری در جدول `orders` تکرار نمی‌شود و از طریق `customer_id` به جدول `customers` مرتبط است.

**نتیجه:** این طراحی تکرار غیرضروری داده‌ها را کاهش می‌دهد و به حفظ یکپارچگی اطلاعات کمک می‌کند.
