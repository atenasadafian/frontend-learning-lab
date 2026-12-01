# طراحی صفحات پیچیده‌تر با CSS Grid

## فهرست مطالب

- [1. مقدمه](#1-مقدمه)
- [2. CSS Grid چیست؟](#2-css-grid-چیست)
- [3. تفاوت Grid و Flexbox](#3-تفاوت-grid-و-flexbox)
- [4. مفاهیم اصلی CSS Grid](#4-مفاهیم-اصلی-css-grid)
- [5. تعریف ستون‌ها و ردیف‌ها](#5-تعریف-ستونها-و-ردیفها)
- [6. واحدهای اندازه‌گیری در Grid](#6-واحدهای-اندازهگیری-در-grid)
- [7. تعیین موقعیت عناصر](#7-تعیین-موقعیت-عناصر)
- [8. نام‌گذاری خطوط Grid](#8-نامگذاری-خطوط-grid)
- [9. استفاده از Grid Template Areas](#9-استفاده-از-grid-template-areas)
- [10. ایجاد Layoutهای پیچیده](#10-ایجاد-layoutهای-پیچیده)
- [11. طراحی صفحات واکنش‌گرا با Grid](#11-طراحی-صفحات-واکنشگرا-با-grid)
- [12. توابع کاربردی CSS Grid](#12-توابع-کاربردی-css-grid)
- [13. Grid در مقابل Flexbox در پروژه‌های واقعی](#13-grid-در-مقابل-flexbox-در-پروژههای-واقعی)
- [14. نکات حرفه‌ای و بهینه‌سازی](#14-نکات-حرفهای-و-بهینهسازی)
- [15. پروژه عملی: طراحی داشبورد](#15-پروژه-عملی-طراحی-داشبورد)
- [16. اشتباهات رایج](#16-اشتباهات-رایج)
- [17. تمرین‌های پیشنهادی](#17-تمرینهای-پیشنهادی)
- [18. جمع‌بندی](#18-جمعبندی)

---

# 1. مقدمه

در طراحی صفحات وب، یکی از مهم‌ترین مهارت‌ها توانایی ایجاد ساختارهای پیچیده و منظم برای قرار دادن عناصر مختلف در کنار یکدیگر است.

در ابتدا ممکن است برای چیدمان عناصر از روش‌هایی مانند موارد زیر استفاده کنیم:

- Flexbox
- Position
- Float
- Display

اما زمانی که بخواهیم یک صفحه پیچیده با چندین ردیف و ستون طراحی کنیم، استفاده از این روش‌ها به‌تنهایی ممکن است دشوار شود.

برای حل این مشکل، CSS Grid معرفی شده است.

CSS Grid به ما اجازه می‌دهد ساختارهای دوبعدی ایجاد کنیم؛ یعنی بتوانیم عناصر را هم‌زمان در محور افقی و عمودی مدیریت کنیم.

برای مثال:

- طراحی داشبوردهای مدیریتی
- طراحی صفحات فروشگاهی
- طراحی صفحات خبری
- طراحی گالری تصاویر
- طراحی پنل‌های مدیریتی
- طراحی صفحات وب چندبخشی

همگی از کاربردهای مهم CSS Grid هستند.

# 2. CSS Grid چیست؟

CSS Grid یک سیستم چیدمان در CSS است که به کمک آن می‌توانیم عناصر HTML را در قالب ردیف‌ها و ستون‌ها سازمان‌دهی کنیم.

برای فعال‌سازی Grid کافی است ویژگی زیر را به عنصر والد بدهیم:

```css
.container {
    display: grid;
}
```

در این حالت عنصر موردنظر به یک Grid Container تبدیل می‌شود و فرزندان مستقیم آن به Grid Item تبدیل می‌شوند.

ساختار HTML:

```html
<div class="container">
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
    <div class="item">Item 4</div>
</div>
```

CSS:

```css
.container {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 20px;
}

.item {
    background-color: #3498db;
    color: white;
    padding: 30px;
    text-align: center;
}
```

در این مثال:

- `display: grid` سیستم Grid را فعال می‌کند.
- `grid-template-columns` تعداد و اندازه ستون‌ها را مشخص می‌کند.
- `gap` فاصله بین عناصر را مشخص می‌کند.

خروجی شامل دو ستون و دو ردیف خواهد بود.

# 3. تفاوت Grid و Flexbox

هر دو ابزار برای طراحی Layout در CSS استفاده می‌شوند، اما کاربرد متفاوتی دارند.

## Flexbox

Flexbox یک سیستم چیدمان یک‌بعدی است.

یعنی عناصر را معمولاً در یک محور اصلی مدیریت می‌کند:

- افقی (Row)
- عمودی (Column)

مثال:

```css
.container {
    display: flex;
    flex-direction: row;
    gap: 20px;
}
```

## Grid

Grid یک سیستم چیدمان دوبعدی است.

یعنی می‌توانیم ردیف‌ها و ستون‌ها را به‌صورت هم‌زمان مدیریت کنیم.

مثال:

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(2, 150px);
    gap: 20px;
}
```

## مقایسه

| ویژگی | Flexbox | Grid |
|---|---|---|
| نوع چیدمان | یک‌بعدی | دوبعدی |
| مدیریت ردیف | بله | بله |
| مدیریت ستون | محدود به محور | بله |
| کنترل موقعیت عناصر | مناسب | بسیار پیشرفته |
| طراحی داشبورد | مناسب | بسیار مناسب |
| طراحی گالری تصاویر | مناسب | بسیار مناسب |
| چیدمان اجزای داخلی کارت | بسیار مناسب | مناسب |

**نکته مهم:** این دو ابزار رقیب یکدیگر نیستند. در پروژه‌های واقعی معمولاً از Grid برای ساختار اصلی صفحه و از Flexbox برای چیدمان اجزای داخلی استفاده می‌کنیم.

# 4. مفاهیم اصلی CSS Grid

برای تسلط بر Grid باید چند مفهوم اصلی را بشناسیم.

## 4.1. Grid Container

عنصری است که ویژگی `display: grid` روی آن تعریف شده است.

```css
.container {
    display: grid;
}
```

## 4.2. Grid Item

عناصر فرزند مستقیم Grid Container هستند.

```html
<div class="container">
    <div>Box 1</div>
    <div>Box 2</div>
</div>
```

در این مثال دو عنصر داخلی Grid Item هستند.

## 4.3. Grid Lines

خطوطی هستند که ردیف‌ها و ستون‌های Grid را از یکدیگر جدا می‌کنند.

برای مثال در یک Grid با سه ستون، چهار خط عمودی وجود دارد.

## 4.4. Grid Tracks

به فاصله بین دو خط مجاور Grid گفته می‌شود.

یک Track می‌تواند یک ردیف یا یک ستون باشد.

## 4.5. Grid Cell

کوچک‌ترین واحد مستطیلی در ساختار Grid است که از تقاطع یک ردیف و یک ستون به وجود می‌آید.

## 4.6. Grid Area

ناحیه‌ای است که می‌تواند یک یا چند سلول Grid را شامل شود.

از Grid Area برای اختصاص فضای بزرگ‌تر به یک عنصر استفاده می‌کنیم.

# 5. تعریف ستون‌ها و ردیف‌ها

یکی از مهم‌ترین ویژگی‌های CSS Grid، امکان تعیین تعداد و اندازه ستون‌ها و ردیف‌ها است.

## 5.1. ویژگی grid-template-columns

این ویژگی تعداد و اندازه ستون‌ها را مشخص می‌کند.

```css
.container {
    display: grid;
    grid-template-columns: 200px 200px 200px;
}
```

در این مثال سه ستون با عرض 200 پیکسل ایجاد می‌شود.

## 5.2. استفاده از مقادیر متفاوت

```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr 300px;
}
```

در این حالت:

- ستون اول: 200 پیکسل
- ستون دوم: فضای باقی‌مانده
- ستون سوم: 300 پیکسل

## 5.3. ویژگی grid-template-rows

برای مشخص کردن ارتفاع ردیف‌ها استفاده می‌شود.

```css
.container {
    display: grid;

    grid-template-columns: repeat(3, 1fr);

    grid-template-rows: 100px 200px;
}
```

در این مثال:

- ردیف اول ارتفاع 100 پیکسل دارد.
- ردیف دوم ارتفاع 200 پیکسل دارد.

## 5.4. استفاده از repeat

برای جلوگیری از تکرار مقادیر می‌توانیم از تابع `repeat()` استفاده کنیم.

روش معمول:

```css
.container {
    grid-template-columns: 1fr 1fr 1fr 1fr;
}
```

روش کوتاه‌تر:

```css
.container {
    grid-template-columns: repeat(4, 1fr);
}
```

هر دو روش چهار ستون هم‌اندازه ایجاد می‌کنند.

## 5.5. استفاده از auto

می‌توانیم اندازه ستون‌ها را براساس فضای موردنیاز مشخص کنیم.

```css
.container {
    display: grid;

    grid-template-columns: 200px auto 200px;
}
```

ستون وسط فضای باقی‌مانده را دریافت می‌کند.

# 6. واحدهای اندازه‌گیری در Grid

CSS Grid از واحدهای مختلفی برای تعیین اندازه ردیف‌ها و ستون‌ها پشتیبانی می‌کند.

## 6.1. واحد fr

واحد `fr` مخفف Fraction است و برای تقسیم فضای آزاد Grid استفاده می‌شود.

مثال:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 1fr;
}
```

فضای آزاد به دو قسمت مساوی تقسیم می‌شود.

مثال پیشرفته‌تر:

```css
.container {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}
```

در این حالت فضای آزاد به چهار قسمت تقسیم می‌شود:

- ستون اول: یک قسمت
- ستون دوم: دو قسمت
- ستون سوم: یک قسمت

## 6.2. واحدهای ثابت

```css
.container {
    grid-template-columns: 150px 250px 350px;
}
```

این روش زمانی مناسب است که اندازه عناصر باید ثابت باشد.

## 6.3. واحد درصد

```css
.container {
    grid-template-columns: 30% 70%;
}
```

عرض ستون‌ها براساس عرض Grid Container محاسبه می‌شود.

## 6.4. تابع minmax()

این تابع حداقل و حداکثر اندازه یک ستون یا ردیف را تعیین می‌کند.

```css
.container {
    display: grid;

    grid-template-columns: minmax(200px, 1fr) 2fr;
}
```

در این مثال ستون اول حداقل 200 پیکسل عرض دارد و در صورت وجود فضای کافی می‌تواند بزرگ‌تر شود.

## 6.5. تابع repeat و auto-fit

یکی از روش‌های کاربردی برای طراحی Layoutهای واکنش‌گرا:

```css
.container {
    display: grid;

    grid-template-columns:
        repeat(auto-fit, minmax(250px, 1fr));

    gap: 20px;
}
```

ویژگی‌های این روش:

- ستون‌ها به‌صورت خودکار ایجاد می‌شوند.
- هر ستون حداقل 250 پیکسل عرض دارد.
- ستون‌ها فضای موجود را تقسیم می‌کنند.
- تعداد ستون‌ها متناسب با عرض صفحه تغییر می‌کند.

## 6.6. تفاوت auto-fit و auto-fill

این دو مقدار برای ایجاد ستون‌های خودکار استفاده می‌شوند.

```css
grid-template-columns:
    repeat(auto-fill, minmax(200px, 1fr));
```

در `auto-fill` فضای مربوط به ستون‌های خالی بالقوه حفظ می‌شود.

```css
grid-template-columns:
    repeat(auto-fit, minmax(200px, 1fr));
```

در `auto-fit` ستون‌های خالی جمع می‌شوند و فضای آن‌ها بین ستون‌های موجود توزیع می‌شود.

به‌طور معمول:

- `auto-fill`: زمانی که می‌خواهیم ساختار ستون‌های بالقوه حفظ شود.
- `auto-fit`: زمانی که می‌خواهیم آیتم‌های موجود فضای بیشتری دریافت کنند.

# 7. تعیین موقعیت عناصر

یکی از قابلیت‌های قدرتمند CSS Grid، امکان تعیین محل قرارگیری هر عنصر است.

## 7.1. ویژگی grid-column

با استفاده از این ویژگی می‌توانیم مشخص کنیم یک عنصر چند ستون را اشغال کند.

```css
.item {
    grid-column: 1 / 3;
}
```

در این مثال عنصر از خط ستون اول تا خط ستون سوم گسترش پیدا می‌کند؛ یعنی دو ستون را اشغال می‌کند.

## 7.2. ویژگی grid-row

برای تعیین محدوده ردیف‌ها استفاده می‌شود.

```css
.item {
    grid-row: 1 / 3;
}
```

عنصر دو ردیف را اشغال می‌کند.

## 7.3. استفاده از span

کلمه کلیدی `span` تعداد خطوط یا Trackهایی را که عنصر باید گسترش پیدا کند مشخص می‌کند.

```css
.item {
    grid-column: span 2;
}
```

عنصر دو ستون را اشغال می‌کند.

مثال:

```css
.item-large {
    grid-column: span 2;
    grid-row: span 2;
}
```

این عنصر دو ستون و دو ردیف را اشغال خواهد کرد.

## 7.4. تعیین موقعیت دقیق

```css
.item {
    grid-column: 2 / 4;
    grid-row: 1 / 3;
}
```

در این حالت عنصر:

- از ستون دوم شروع می‌شود.
- تا ستون چهارم ادامه پیدا می‌کند.
- از ردیف اول شروع می‌شود.
- تا ردیف سوم ادامه پیدا می‌کند.

# 8. نام‌گذاری خطوط Grid

برای مدیریت بهتر Layoutهای پیچیده می‌توانیم به خطوط Grid نام بدهیم.

مثال:

```css
.container {
    display: grid;

    grid-template-columns:
        [sidebar-start] 250px
        [sidebar-end content-start] 1fr
        [content-end];
}
```

اکنون می‌توانیم از نام خطوط برای تعیین موقعیت استفاده کنیم.

```css
.sidebar {
    grid-column: sidebar-start / sidebar-end;
}

.content {
    grid-column: content-start / content-end;
}
```

مزیت این روش:

- خوانایی بهتر کد
- مدیریت ساده‌تر ساختارهای پیچیده
- کاهش وابستگی به شماره خطوط
- نگهداری راحت‌تر Layout

# 9. استفاده از Grid Template Areas

یکی از بهترین قابلیت‌های CSS Grid برای طراحی صفحات پیچیده، ویژگی `grid-template-areas` است.

با استفاده از این ویژگی می‌توانیم ساختار صفحه را به شکل یک نقشه متنی تعریف کنیم.

برای مثال می‌خواهیم صفحه‌ای با بخش‌های زیر ایجاد کنیم:

- Header
- Sidebar
- Main Content
- Aside
- Footer

HTML:

```html
<div class="layout">

    <header class="header">
        Header
    </header>

    <aside class="sidebar">
        Sidebar
    </aside>

    <main class="main">
        Main Content
    </main>

    <aside class="aside">
        Aside
    </aside>

    <footer class="footer">
        Footer
    </footer>

</div>
```

CSS:

```css
.layout {
    display: grid;

    grid-template-columns: 200px 1fr 200px;

    grid-template-rows: 80px 1fr 70px;

    grid-template-areas:
        "header header header"
        "sidebar main aside"
        "footer footer footer";

    gap: 15px;

    min-height: 100vh;
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.aside {
    grid-area: aside;
}

.footer {
    grid-area: footer;
}
```

در این مثال:

- Header تمام عرض صفحه را می‌گیرد.
- Sidebar در سمت اول قرار می‌گیرد.
- Main فضای اصلی را اشغال می‌کند.
- Aside در کنار محتوای اصلی قرار می‌گیرد.
- Footer تمام عرض صفحه را می‌گیرد.

نکته: نام هر Area باید در ساختار Grid به‌صورت مستطیلی تعریف شود.

برای ایجاد خانه خالی از نقطه استفاده می‌کنیم:

```css
.container {
    grid-template-areas:
        "header header header"
        "sidebar main ."
        "footer footer footer";
}
```

# 10. ایجاد Layoutهای پیچیده

اکنون می‌توانیم از قابلیت‌های مختلف Grid برای ساخت Layoutهای واقعی استفاده کنیم.

## 10.1. طراحی ساختار اصلی وب‌سایت

```css
.page {
    display: grid;

    grid-template-columns: 250px 1fr;

    grid-template-rows: 80px 1fr 60px;

    grid-template-areas:
        "header header"
        "sidebar content"
        "footer footer";

    min-height: 100vh;

    gap: 10px;
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.content {
    grid-area: content;
}

.footer {
    grid-area: footer;
}
```

## 10.2. طراحی گالری تصاویر

```html
<div class="gallery">

    <div class="image image-1">Image 1</div>
    <div class="image image-2">Image 2</div>
    <div class="image image-3">Image 3</div>
    <div class="image image-4">Image 4</div>
    <div class="image image-5">Image 5</div>

</div>
```

```css
.gallery {
    display: grid;

    grid-template-columns: repeat(4, 1fr);

    grid-auto-rows: 150px;

    gap: 15px;
}

.image {
    background: #3498db;

    display: grid;
    place-items: center;

    color: white;
}

.image-1 {
    grid-column: span 2;
    grid-row: span 2;
}

.image-2 {
    grid-column: span 2;
}

.image-5 {
    grid-column: span 2;
}
```

در این مثال تصاویر اندازه‌های متفاوتی دارند و یک گالری نامتقارن ایجاد می‌شود.

## 10.3. طراحی کارت‌های محصول

```html
<div class="products">

    <div class="product">Product 1</div>
    <div class="product">Product 2</div>
    <div class="product">Product 3</div>
    <div class="product">Product 4</div>
    <div class="product">Product 5</div>
    <div class="product">Product 6</div>

</div>
```

```css
.products {
    display: grid;

    grid-template-columns:
        repeat(3, minmax(0, 1fr));

    gap: 25px;
}

.product {
    background: white;

    border: 1px solid #ddd;

    border-radius: 12px;

    padding: 25px;

    min-height: 200px;
}
```

در این مثال یک ساختار سه‌ستونه برای محصولات ایجاد می‌شود.

# 11. طراحی صفحات واکنش‌گرا با Grid

یکی از مهم‌ترین کاربردهای Grid طراحی صفحات Responsive است.

صفحه واکنش‌گرا باید در اندازه‌های مختلف نمایشگر به‌درستی نمایش داده شود.

اندازه‌های مختلف شامل:

- موبایل
- تبلت
- لپ‌تاپ
- مانیتورهای بزرگ

## 11.1. استفاده از Media Query

مثال:

```css
.container {
    display: grid;

    grid-template-columns: repeat(3, 1fr);

    gap: 20px;
}

/* Tablet */

@media (max-width: 992px) {

    .container {
        grid-template-columns: repeat(2, 1fr);
    }

}

/* Mobile */

@media (max-width: 576px) {

    .container {
        grid-template-columns: 1fr;
    }

}
```

در این مثال:

- در نمایشگرهای بزرگ سه ستون داریم.
- در تبلت دو ستون داریم.
- در موبایل یک ستون داریم.

## 11.2. طراحی Responsive بدون Media Query

یکی از قابلیت‌های جذاب Grid، امکان طراحی واکنش‌گرا بدون Media Query است.

```css
.container {
    display: grid;

    grid-template-columns:
        repeat(auto-fit, minmax(250px, 1fr));

    gap: 20px;
}
```

در این روش مرورگر براساس فضای موجود تعداد ستون‌ها را تنظیم می‌کند.

## 11.3. طراحی Layout متفاوت در موبایل

```css
.page {
    display: grid;

    grid-template-columns: 250px 1fr;

    grid-template-areas:
        "sidebar main";
}

@media (max-width: 768px) {

    .page {
        grid-template-columns: 1fr;

        grid-template-areas:
            "main"
            "sidebar";
    }

}
```

در نمایشگرهای کوچک ترتیب قرارگیری بخش‌ها تغییر می‌کند.

نکته: تغییر ترتیب بصری عناصر با Grid لزوماً ترتیب آن‌ها در DOM را تغییر نمی‌دهد. ترتیب منطقی HTML باید همچنان برای دسترس‌پذیری و کاربران صفحه‌خوان مناسب باشد.

# 12. توابع کاربردی CSS Grid

در این قسمت با توابع و ویژگی‌هایی آشنا می‌شویم که در طراحی Layoutهای پیشرفته بسیار کاربردی هستند.

## 12.1. minmax()

```css
.container {
    display: grid;

    grid-template-columns:
        repeat(3, minmax(200px, 1fr));
}
```

هر ستون حداقل 200 پیکسل عرض خواهد داشت و می‌تواند تا فضای موجود گسترش پیدا کند.

## 12.2. auto-fit

```css
.container {
    display: grid;

    grid-template-columns:
        repeat(auto-fit, minmax(220px, 1fr));
}
```

تعداد ستون‌ها براساس فضای موجود تعیین می‌شود.

## 12.3. auto-fill

```css
.container {
    display: grid;

    grid-template-columns:
        repeat(auto-fill, minmax(220px, 1fr));
}
```

فضای مربوط به Trackهای قابل ایجاد حفظ می‌شود؛ حتی اگر بعضی از آن‌ها آیتم نداشته باشند.

## 12.4. min-content

کوچک‌ترین اندازه‌ای را در نظر می‌گیرد که محتوا بدون شکستن غیرضروری کلمات یا سرریز قابل نمایش باشد.

```css
.container {
    display: grid;

    grid-template-columns:
        min-content 1fr;
}
```

## 12.5. max-content

فضای لازم برای نمایش محتوا در یک خط را در نظر می‌گیرد.

```css
.container {
    display: grid;

    grid-template-columns:
        max-content 1fr;
}
```

## 12.6. grid-auto-flow

این ویژگی مشخص می‌کند آیتم‌هایی که موقعیت آن‌ها به‌صورت صریح تعیین نشده است چگونه در Grid قرار بگیرند.

```css
.container {
    display: grid;

    grid-template-columns: repeat(3, 1fr);

    grid-auto-flow: row;
}
```

مقادیر مهم:

| مقدار | کاربرد |
|---|---|
| row | پر شدن Grid به‌صورت ردیفی |
| column | پر شدن Grid به‌صورت ستونی |
| dense | تلاش برای پر کردن خانه‌های خالی |

مثال:

```css
.container {
    display: grid;

    grid-template-columns: repeat(3, 1fr);

    grid-auto-flow: dense;
}
```

توجه: استفاده از `dense` ممکن است ترتیب بصری آیتم‌ها را نسبت به ترتیب HTML تغییر دهد.

## 12.7. grid-auto-rows و grid-auto-columns

برای تعیین اندازه Trackهایی که به‌صورت خودکار ایجاد می‌شوند استفاده می‌شوند.

```css
.container {
    display: grid;

    grid-template-columns: repeat(3, 1fr);

    grid-auto-rows: minmax(150px, auto);
}
```

این ویژگی برای زمانی مناسب است که تعداد آیتم‌ها از ردیف‌های تعریف‌شده بیشتر شود.

# 13. Grid در مقابل Flexbox در پروژه‌های واقعی

در پروژه‌های واقعی بهتر است از هر دو سیستم استفاده کنیم.

برای مثال:

- Grid برای ساختار اصلی صفحه
- Flexbox برای قرار دادن دکمه‌ها کنار یکدیگر
- Grid برای گالری تصاویر
- Flexbox برای چیدمان محتوای کارت
- Grid برای ساخت داشبورد
- Flexbox برای نوار ابزار

مثال ترکیبی:

```html
<div class="dashboard">

    <aside class="sidebar">
        Sidebar
    </aside>

    <main class="main">

        <header class="header">
            <h1>Dashboard</h1>

            <div class="actions">
                <button>Profile</button>
                <button>Logout</button>
            </div>
        </header>

        <section class="cards">

            <div class="card">Card 1</div>
            <div class="card">Card 2</div>
            <div class="card">Card 3</div>

        </section>

    </main>

</div>
```

CSS:

```css
.dashboard {
    display: grid;

    grid-template-columns: 250px 1fr;

    min-height: 100vh;
}

.sidebar {
    background: #2c3e50;

    color: white;

    padding: 20px;
}

.main {
    padding: 25px;
}

.header {
    display: flex;

    justify-content: space-between;

    align-items: center;

    margin-bottom: 30px;
}

.actions {
    display: flex;

    gap: 10px;
}

.cards {
    display: grid;

    grid-template-columns:
        repeat(auto-fit, minmax(200px, 1fr));

    gap: 20px;
}

.card {
    background: white;

    padding: 30px;

    border-radius: 10px;

    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}
```

در این مثال:

- ساختار اصلی با Grid ایجاد شده است.
- Header با Flexbox طراحی شده است.
- دکمه‌ها با Flexbox کنار یکدیگر قرار گرفته‌اند.
- کارت‌ها با Grid چیده شده‌اند.

# 14. نکات حرفه‌ای و بهینه‌سازی

برای استفاده حرفه‌ای از CSS Grid رعایت نکات زیر اهمیت زیادی دارد.

## 14.1. استفاده از minmax به‌جای اندازه‌های ثابت

روش نامناسب برای طراحی واکنش‌گرا:

```css
.container {
    grid-template-columns: 300px 300px 300px;
}
```

روش انعطاف‌پذیرتر:

```css
.container {
    display: grid;

    grid-template-columns:
        repeat(auto-fit, minmax(200px, 1fr));
}
```

## 14.2. استفاده از min-width: 0

گاهی محتوای طولانی باعث می‌شود یک ستون از محدوده خود خارج شود.

برای جلوگیری از این مشکل:

```css
.item {
    min-width: 0;
}
```

این ویژگی اجازه می‌دهد آیتم در صورت نیاز کوچک‌تر از اندازه ذاتی محتوای خود شود.

برای متن‌های طولانی نیز می‌توان از این ویژگی استفاده کرد:

```css
.item {
    overflow-wrap: anywhere;
}
```

## 14.3. استفاده از gap به‌جای margin

روش قدیمی:

```css
.item {
    margin: 10px;
}
```

روش مناسب‌تر در Grid:

```css
.container {
    display: grid;

    gap: 20px;
}
```

ویژگی `gap` فاصله بین ردیف‌ها و ستون‌ها را مدیریت می‌کند.

## 14.4. استفاده از place-items

این ویژگی برای تراز کردن آیتم‌ها در محورهای افقی و عمودی استفاده می‌شود.

```css
.container {
    display: grid;

    place-items: center;
}
```

این کد معادل موارد زیر است:

```css
.container {
    display: grid;

    align-items: center;

    justify-items: center;
}
```

## 14.5. استفاده از place-content

برای تراز کردن کل ساختار Grid در فضای Container استفاده می‌شود.

```css
.container {
    display: grid;

    place-content: center;
}
```

توجه داشته باشید که `place-items` و `place-content` کاربرد متفاوتی دارند.

- `place-items`: تراز کردن آیتم‌ها درون سلول‌های Grid
- `place-content`: تراز کردن کل مجموعه Trackها در Container

## 14.6. جلوگیری از سرریز محتوا

در طراحی کارت‌ها یا ستون‌های باریک بهتر است از ترکیب زیر استفاده کنیم:

```css
.card {
    min-width: 0;

    overflow-wrap: anywhere;
}
```

## 14.7. استفاده از ابزار توسعه مرورگر

مرورگرهایی مانند Chrome و Firefox ابزارهای مخصوصی برای بررسی Grid دارند.

با استفاده از DevTools می‌توانیم:

- خطوط Grid را مشاهده کنیم.
- اندازه ردیف‌ها را بررسی کنیم.
- اندازه ستون‌ها را ببینیم.
- موقعیت آیتم‌ها را بررسی کنیم.
- مشکلات Layout را پیدا کنیم.

# 15. پروژه عملی: طراحی داشبورد

در این قسمت یک نمونه داشبورد با استفاده از CSS Grid طراحی می‌کنیم.

هدف ایجاد ساختاری شامل بخش‌های زیر است:

- Sidebar
- Header
- Statistics Cards
- Chart Section
- Recent Activities
- Footer

## ساختار HTML

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">

<head>

    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>CSS Grid Dashboard</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <div class="dashboard">

        <aside class="sidebar">
            <h2>پنل مدیریت</h2>
            <nav>
                <a href="#">داشبورد</a>
                <a href="#">کاربران</a>
                <a href="#">محصولات</a>
                <a href="#">تنظیمات</a>
            </nav>
        </aside>

        <header class="header">
            <h1>داشبورد</h1>
            <button>پروفایل</button>
        </header>

        <main class="main">

            <section class="stats">

                <div class="card">
                    <h3>کاربران</h3>
                    <p>1200</p>
                </div>

                <div class="card">
                    <h3>فروش</h3>
                    <p>850</p>
                </div>

                <div class="card">
                    <h3>سفارش‌ها</h3>
                    <p>430</p>
                </div>

                <div class="card">
                    <h3>درآمد</h3>
                    <p>25,000,000</p>
                </div>

            </section>

            <section class="content">

                <div class="chart">
                    <h2>نمودار فروش</h2>
                    <p>محل قرارگیری نمودار</p>
                </div>

                <div class="activities">
                    <h2>فعالیت‌های اخیر</h2>
                    <p>فعالیت اول</p>
                    <p>فعالیت دوم</p>
                    <p>فعالیت سوم</p>
                </div>

            </section>

        </main>

        <footer class="footer">
            تمامی حقوق محفوظ است.
        </footer>

    </div>

</body>

</html>
```

## فایل CSS

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;

    font-family: Tahoma, sans-serif;

    background: #f4f6f9;
}

.dashboard {
    display: grid;

    grid-template-columns: 240px minmax(0, 1fr);

    grid-template-rows: 80px minmax(0, 1fr) 60px;

    grid-template-areas:
        "sidebar header"
        "sidebar main"
        "sidebar footer";

    min-height: 100vh;

    gap: 15px;

    padding: 15px;
}

.sidebar {
    grid-area: sidebar;

    background: #2c3e50;

    color: white;

    padding: 20px;

    border-radius: 12px;
}

.sidebar nav {
    display: flex;

    flex-direction: column;

    gap: 15px;
}

.sidebar a {
    color: white;

    text-decoration: none;

    padding: 10px;
}

.header {
    grid-area: header;

    background: white;

    border-radius: 12px;

    padding: 15px 25px;

    display: flex;

    align-items: center;

    justify-content: space-between;
}

.main {
    grid-area: main;

    min-width: 0;

    display: grid;

    grid-template-rows: auto 1fr;

    gap: 20px;
}

.stats {
    display: grid;

    grid-template-columns:
        repeat(auto-fit, minmax(180px, 1fr));

    gap: 20px;
}

.card {
    background: white;

    padding: 25px;

    border-radius: 12px;

    text-align: center;
}

.card p {
    font-size: 24px;

    font-weight: bold;
}

.content {
    display: grid;

    grid-template-columns: minmax(0, 2fr) minmax(220px, 1fr);

    gap: 20px;
}

.chart,
.activities {
    background: white;

    padding: 25px;

    border-radius: 12px;

    min-width: 0;
}

.footer {
    grid-area: footer;

    background: white;

    border-radius: 12px;

    display: grid;

    place-items: center;
}

/* Tablet */

@media (max-width: 900px) {

    .dashboard {
        grid-template-columns: 180px minmax(0, 1fr);
    }

    .content {
        grid-template-columns: 1fr;
    }

}

/* Mobile */

@media (max-width: 600px) {

    .dashboard {
        grid-template-columns: 1fr;

        grid-template-rows: auto auto 1fr auto;

        grid-template-areas:
            "header"
            "sidebar"
            "main"
            "footer";
    }

    .sidebar nav {
        flex-direction: row;

        flex-wrap: wrap;
    }

    .header {
        flex-wrap: wrap;
    }

}
```

## بررسی ساختار پروژه

در این پروژه از چندین قابلیت مهم CSS Grid استفاده شده است:

| ویژگی | کاربرد |
|---|---|
| display: grid | فعال‌سازی Grid |
| grid-template-columns | تعیین ستون‌ها |
| grid-template-rows | تعیین ردیف‌ها |
| grid-template-areas | تعریف ساختار صفحه |
| grid-area | اختصاص بخش به ناحیه |
| minmax() | کنترل اندازه حداقل و حداکثر |
| repeat() | ایجاد ستون‌های تکراری |
| auto-fit | تنظیم خودکار ستون‌ها |
| gap | تعیین فاصله عناصر |
| place-items | تراز کردن عناصر |

# 16. اشتباهات رایج

## اشتباه اول: فراموش کردن display: grid

```css
.container {
    grid-template-columns: repeat(3, 1fr);
}
```

در این مثال Grid فعال نشده است.

روش صحیح:

```css
.container {
    display: grid;

    grid-template-columns: repeat(3, 1fr);
}
```

## اشتباه دوم: استفاده نادرست از fr

```css
.container {
    grid-template-columns: 1fr 1fr 1fr;
}
```

واحد `fr` فضای آزاد را تقسیم می‌کند و الزاماً به معنای تقسیم کل عرض Container بدون توجه به سایر محدودیت‌ها نیست.

## اشتباه سوم: تعریف Grid بدون توجه به اندازه محتوا

گاهی محتوای طولانی باعث ایجاد سرریز می‌شود.

راه‌حل:

```css
.container {
    grid-template-columns:
        repeat(3, minmax(0, 1fr));
}

.item {
    min-width: 0;
}
```

## اشتباه چهارم: استفاده بیش‌ازحد از Grid

برای چیدمان ساده چند دکمه یا عناصر داخل یک ردیف، معمولاً Flexbox انتخاب ساده‌تری است.

## اشتباه پنجم: نادیده گرفتن ترتیب HTML

تغییر ترتیب بصری عناصر با Grid به معنی تغییر ترتیب واقعی آن‌ها در HTML نیست.

همیشه ترتیب منطقی و معنایی عناصر را در HTML رعایت کنید.

## اشتباه ششم: تعریف اندازه‌های ثابت برای همه نمایشگرها

استفاده از اندازه‌های ثابت می‌تواند باعث ایجاد اسکرول افقی شود.

بهتر است از ترکیب موارد زیر استفاده کنید:

```css
minmax()
auto-fit
auto-fill
1fr
Media Query
```

# 17. تمرین‌های پیشنهادی

برای تسلط بر CSS Grid بهتر است پروژه‌های زیر را پیاده‌سازی کنید.

## تمرین اول: طراحی گالری تصاویر

ویژگی‌های موردنیاز:

- چهار ستون در نمایشگر بزرگ
- دو ستون در تبلت
- یک ستون در موبایل
- یک تصویر بزرگ با دو ستون و دو ردیف
- فاصله مناسب بین تصاویر

## تمرین دوم: طراحی صفحه فروشگاهی

ویژگی‌های موردنیاز:

- Sidebar برای فیلتر محصولات
- بخش اصلی محصولات
- کارت‌های محصول
- چیدمان Responsive
- استفاده از auto-fit و minmax

## تمرین سوم: طراحی داشبورد مدیریتی

بخش‌های موردنیاز:

- Header
- Sidebar
- Statistics
- Charts
- Recent Activities
- Footer

## تمرین چهارم: طراحی صفحه خبری

ویژگی‌های موردنیاز:

- بخش خبر اصلی
- چند خبر فرعی
- Sidebar
- بخش اخبار پربازدید
- Footer

## تمرین پنجم: طراحی Layout نامتقارن

ویژگی‌های موردنیاز:

- چند کارت با اندازه‌های متفاوت
- استفاده از grid-column
- استفاده از grid-row
- استفاده از span
- استفاده از Grid Areas

# 18. جمع‌بندی

CSS Grid یکی از قدرتمندترین ابزارهای CSS برای طراحی Layoutهای پیچیده و حرفه‌ای است.

با یادگیری این سیستم می‌توانیم ساختار صفحات وب را بدون نیاز به Positionهای پیچیده یا راه‌حل‌های غیرضروری طراحی کنیم.

مهم‌ترین قابلیت‌هایی که باید به آن‌ها مسلط شوید:

1. `display: grid`
2. `grid-template-columns`
3. `grid-template-rows`
4. `grid-template-areas`
5. `grid-column`
6. `grid-row`
7. `grid-area`
8. `repeat()`
9. `minmax()`
10. `auto-fit`
11. `auto-fill`
12. `grid-auto-flow`
13. `gap`
14. `place-items`
15. `place-content`

**پیشنهاد برای یادگیری حرفه‌ای:**

بهتر است ابتدا یک Layout ساده بسازید، سپس با استفاده از Grid آن را به ساختارهای چندستونه تبدیل کنید و در نهایت نسخه Responsive آن را پیاده‌سازی کنید.

نکته کلیدی این است که در پروژه‌های واقعی، CSS Grid و Flexbox را در کنار یکدیگر استفاده کنید؛ Grid برای ساختار کلی و Flexbox برای چیدمان‌های یک‌بعدی و اجزای داخلی.

---

## منابع پیشنهادی برای یادگیری بیشتر

- [MDN - CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
- [CSS Tricks - A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Grid Garden - تمرین تعاملی CSS Grid](https://cssgridgarden.com/)
- [web.dev - Learn CSS Grid](https://web.dev/learn/css/grid/)

---

**پایان آموزش CSS Grid**
