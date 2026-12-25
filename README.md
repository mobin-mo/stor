# stor
# 🛒 Small Shop Cash Register (Python)

A simple command-line cash register system built with Python. This project allows users to add items, calculate subtotals, apply discounts, calculate tax, and generate a final invoice.

## ✨ Features

- ➕ Add items with custom names, prices, and quantities.
- 💰 Automatically calculate the subtotal.
- 📊 Display the current total and item count.
- 🎁 Apply automatic discounts based on purchase amount:
  - 5% discount for purchases of 500,000 Toman or more.
  - 10% discount for purchases of 2,000,000 Toman or more.
- 🧾 Generate a final invoice.
- 🧮 Calculate 10% tax after applying the discount.
- ✅ Validate prices and quantities.
- 🚪 Exit with or without generating an invoice.

## 🛠️ Technologies Used

- Python 3.10+
- Variables and data types
- While loops
- Match-case statements
- Conditional statements
- Input validation
- Basic arithmetic operations

## 📋 Requirements

- Python 3.10 or higher.

## 🚀 Installation & Usage

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
   ```

2. Navigate to the project directory:

   ```bash
   cd YOUR-REPOSITORY
   ```

3. Run the program:

   ```bash
   python store_v1.py
   ```

## 📖 How It Works

The program provides four main options:

| Option | Description                  |
| ------ | ---------------------------- |
| 1      | Add a new item               |
| 2      | Show the current total       |
| 3      | Print the invoice and finish |
| 0      | Exit without an invoice      |

## 💸 Discount Rules

| Purchase Amount           | Discount |
| ------------------------- | -------- |
| Below 500,000 Toman       | 0%       |
| 500,000 – 1,999,999 Toman | 5%       |
| 2,000,000 Toman or more   | 10%      |

## 🧾 Tax Calculation

A fixed 10% tax is calculated after applying the discount.

```text
Discount = Subtotal × Discount Rate / 100

After Discount = Subtotal - Discount

Tax = After Discount × 10 / 100

Final Total = After Discount + Tax
```

## 🎯 Project Goal

This project was created as a beginner-level Python programming exercise to practice:

- Variables and data types
- Loops and user input
- Conditional logic
- Input validation
- Mathematical operations
- String formatting
- Match-case statements

## 🔮 Future Improvements

- Save invoices to a file.
- Add support for multiple invoices.
- Store product information.
- Add a graphical user interface (GUI).
- Support decimal prices.

## 👨‍💻 Author

**mobin**

---

# 🇮🇷 نسخه فارسی | ترجمه فارسی

# 🛒 سیستم صندوق فروشگاهی کوچک (پایتون)

یک سیستم ساده صندوق فروشگاهی مبتنی بر خط فرمان که با زبان برنامه‌نویسی پایتون ساخته شده است. این پروژه به کاربران امکان اضافه کردن کالا، محاسبه مبلغ اولیه، اعمال تخفیف، محاسبه مالیات و صدور فاکتور نهایی را می‌دهد.

## ✨ امکانات

- ➕ افزودن کالا با نام، قیمت و تعداد دلخواه.
- 💰 محاسبه خودکار مبلغ اولیه خرید.
- 📊 نمایش تعداد کالاها و مبلغ فعلی خرید.
- 🎁 اعمال تخفیف خودکار بر اساس مبلغ خرید:
  - تخفیف ۵ درصدی برای خریدهای ۵۰۰ هزار تومان یا بیشتر.
  - تخفیف ۱۰ درصدی برای خریدهای ۲ میلیون تومان یا بیشتر.
- 🧾 صدور فاکتور نهایی.
- 🧮 محاسبه ۱۰ درصد مالیات پس از اعمال تخفیف.
- ✅ بررسی معتبر بودن قیمت و تعداد کالاها.
- 🚪 خروج از برنامه با فاکتور یا بدون فاکتور.

## 🛠️ تکنولوژی‌های استفاده‌شده

- Python 3.10+
- متغیرها و انواع داده
- حلقه‌های While
- دستورات Match-case
- دستورات شرطی
- اعتبارسنجی ورودی‌ها
- عملیات ریاضی پایه

## 📋 پیش‌نیازها

- نصب Python نسخه 3.10 یا بالاتر.

## 🚀 نصب و اجرا

۱. ابتدا مخزن پروژه را دریافت کنید:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

۲. وارد پوشه پروژه شوید:

```bash
cd YOUR-REPOSITORY
```

۳. برنامه را اجرا کنید:

```bash
python store_v1.py
```

## 📖 نحوه عملکرد برنامه

برنامه چهار گزینه اصلی در اختیار کاربر قرار می‌دهد:

| گزینه | توضیحات                   |
| ----- | ------------------------- |
| 1     | افزودن کالای جدید         |
| 2     | نمایش مبلغ فعلی خرید      |
| 3     | چاپ فاکتور و پایان برنامه |
| 0     | خروج بدون صدور فاکتور     |

## 💸 قوانین تخفیف

| مبلغ خرید                      | میزان تخفیف |
| ------------------------------ | ----------- |
| کمتر از ۵۰۰ هزار تومان         | ۰٪          |
| از ۵۰۰ هزار تا ۱,۹۹۹,۹۹۹ تومان | ۵٪          |
| ۲ میلیون تومان یا بیشتر        | ۱۰٪         |

## 🧾 نحوه محاسبه مالیات

مالیات ثابت ۱۰ درصدی پس از اعمال تخفیف محاسبه می‌شود.

```text
مبلغ تخفیف = مبلغ اولیه × درصد تخفیف / ۱۰۰

مبلغ پس از تخفیف = مبلغ اولیه - مبلغ تخفیف

مالیات = مبلغ پس از تخفیف × ۱۰ / ۱۰۰

مبلغ نهایی = مبلغ پس از تخفیف + مالیات
```

## 🎯 هدف پروژه

این پروژه به‌عنوان یک تمرین مقدماتی برنامه‌نویسی پایتون ساخته شده است تا مفاهیم زیر تمرین شوند:

- متغیرها و انواع داده
- حلقه‌ها و دریافت ورودی از کاربر
- دستورات شرطی
- اعتبارسنجی ورودی‌ها
- عملیات ریاضی
- قالب‌بندی رشته‌ها
- دستورات Match-case

## 🔮 امکانات پیشنهادی برای نسخه‌های آینده

- ذخیره فاکتورها در فایل.
- پشتیبانی از چندین فاکتور.
- ذخیره اطلاعات محصولات.
- افزودن رابط کاربری گرافیکی (GUI).
- پشتیبانی از قیمت‌های اعشاری.

## 👨‍💻 سازنده

مبین شمائی

---

⭐ اگر این پروژه برای شما مفید بود، با دادن یک ستاره (Star) از آن حمایت کنید!

