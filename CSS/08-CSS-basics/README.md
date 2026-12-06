# استفاده از Media Queries در CSS برای طراحی صفحات سازگار با موبایل، تبلت و دسکتاپ

امروزه کاربران از دستگاه‌های مختلفی مانند موبایل، تبلت، لپ‌تاپ و کامپیوترهای رومیزی برای مشاهده وب‌سایت‌ها استفاده می‌کنند.

هرکدام از این دستگاه‌ها دارای ویژگی‌های متفاوتی هستند:

- اندازه صفحه‌نمایش متفاوت
- رزولوشن متفاوت
- نسبت تصویر متفاوت
- نحوه تعامل متفاوت با صفحه
- فضای قابل استفاده متفاوت

بنابراین طراحی یک صفحه وب که فقط برای یک اندازه صفحه‌نمایش مناسب باشد، نمی‌تواند تجربه کاربری مناسبی برای تمام کاربران فراهم کند.

برای حل این مشکل از مفهومی به نام **Responsive Web Design** و یکی از مهم‌ترین ابزارهای آن یعنی **CSS Media Queries** استفاده می‌کنیم.

## طراحی واکنش‌گرا چیست؟

Responsive Web Design یا طراحی واکنش‌گرا به روشی از طراحی وب گفته می‌شود که در آن ظاهر و چیدمان صفحات با توجه به اندازه صفحه‌نمایش و ویژگی‌های دستگاه کاربر تغییر می‌کند.

هدف این روش این است که وب‌سایت در تمام دستگاه‌ها به‌درستی نمایش داده شود.

برای مثال:

| دستگاه | عرض تقریبی صفحه | نحوه نمایش |
|---|---:|---|
| موبایل | کمتر از 576px | یک ستون |
| تبلت | 576px تا 991px | دو ستون |
| لپ‌تاپ | 992px تا 1199px | چند ستون |
| دسکتاپ بزرگ | 1200px به بالا | چیدمان گسترده |

**مثال:**

فرض کنید یک وب‌سایت دارای سه کارت محصول است.

در دسکتاپ:

- سه کارت در کنار یکدیگر نمایش داده می‌شوند.

در تبلت:

- دو کارت در یک ردیف قرار می‌گیرند.
- کارت سوم به ردیف بعد منتقل می‌شود.

در موبایل:

- هر کارت تمام عرض صفحه را اشغال می‌کند.
- کارت‌ها به‌صورت عمودی نمایش داده می‌شوند.

این تغییرات را می‌توان با استفاده از Media Queries در CSS پیاده‌سازی کرد.

## Media Queries چیست؟

Media Queries یکی از قابلیت‌های CSS است که به ما اجازه می‌دهد بر اساس ویژگی‌های دستگاه یا محیط نمایش، استایل‌های متفاوتی برای عناصر HTML تعریف کنیم.

به کمک Media Queries می‌توانیم مشخص کنیم:

- در صفحه‌نمایش‌های کوچک چه استایلی اعمال شود.
- در تبلت چه تغییراتی ایجاد شود.
- در دسکتاپ چه چیدمانی نمایش داده شود.
- در حالت افقی یا عمودی چه تغییراتی اعمال شود.
- در دستگاه‌های دارای قابلیت Hover چه استایلی استفاده شود.

به زبان ساده:

Media Query به CSS می‌گوید:

«اگر شرایط مشخص‌شده برقرار بود، این استایل‌ها را اجرا کن.»

## ساختار و نحوه نوشتن Media Query

ساختار اصلی Media Query به شکل زیر است:

```css
@media (condition) {
    selector {
        property: value;
    }
}
```

در این ساختار:

- `@media`: دستور شروع Media Query است.
- `condition`: شرطی است که باید بررسی شود.
- `selector`: عنصر HTML موردنظر است.
- `property`: ویژگی CSS است.
- `value`: مقدار ویژگی CSS است.

### مثال اول: تغییر رنگ در موبایل

```css
body {
    background-color: white;
}

@media (max-width: 600px) {
    body {
        background-color: lightblue;
    }
}
```

در این مثال:

- در حالت عادی رنگ پس‌زمینه سفید است.
- اگر عرض صفحه حداکثر 600 پیکسل باشد، رنگ پس‌زمینه آبی روشن می‌شود.

### مثال دوم: تغییر اندازه فونت

```css
h1 {
    font-size: 40px;
}

@media (max-width: 768px) {
    h1 {
        font-size: 28px;
    }
}
```

در این مثال، اندازه عنوان در صفحه‌های کوچک‌تر یا مساوی 768 پیکسل به 28 پیکسل تغییر می‌کند.

### مثال سوم: استفاده از min-width

```css
.container {
    width: 100%;
}

@media (min-width: 992px) {
    .container {
        width: 90%;
        margin: auto;
    }
}
```

در این مثال، وقتی عرض صفحه حداقل 992 پیکسل باشد، عرض کانتینر به 90 درصد تغییر می‌کند.

### تفاوت min-width و max-width

| ویژگی | مفهوم |
|---|---|
| min-width | حداقل عرض مشخص‌شده |
| max-width | حداکثر عرض مشخص‌شده |

مثال:

```css
@media (min-width: 768px) {
    /* عرض صفحه 768 پیکسل یا بیشتر است */
}
```

```css
@media (max-width: 767px) {
    /* عرض صفحه 767 پیکسل یا کمتر است */
}
```

## انواع Media Features

Media Queries فقط برای بررسی عرض صفحه نیستند و قابلیت بررسی ویژگی‌های مختلفی را دارند.

### width

بررسی عرض محدوده نمایش.

```css
@media (width: 768px) {
    body {
        background-color: yellow;
    }
}
```

این شرط زمانی برقرار است که عرض محدوده نمایش دقیقاً 768 پیکسل باشد.

### min-width

بررسی حداقل عرض.

```css
@media (min-width: 768px) {
    .container {
        width: 80%;
    }
}
```

### max-width

بررسی حداکثر عرض.

```css
@media (max-width: 768px) {
    .container {
        width: 100%;
    }
}
```

### height

بررسی ارتفاع محدوده نمایش.

```css
@media (max-height: 600px) {
    header {
        padding: 10px;
    }
}
```

### orientation

بررسی جهت قرارگیری دستگاه.

دو مقدار اصلی دارد:

- `portrait`: حالت عمودی
- `landscape`: حالت افقی

مثال:

```css
@media (orientation: portrait) {
    .container {
        flex-direction: column;
    }
}

@media (orientation: landscape) {
    .container {
        flex-direction: row;
    }
}
```

### hover

بررسی اینکه آیا دستگاه از قابلیت Hover پشتیبانی می‌کند یا خیر.

```css
@media (hover: hover) {
    button:hover {
        background-color: blue;
        color: white;
    }
}
```

این قابلیت برای دستگاه‌هایی مانند کامپیوتر که معمولاً از ماوس استفاده می‌کنند، مفید است.

### prefers-color-scheme

بررسی تم رنگی موردعلاقه کاربر.

دو مقدار رایج:

- `light`
- `dark`

مثال:

```css
@media (prefers-color-scheme: dark) {
    body {
        background-color: #121212;
        color: white;
    }
}
```

### prefers-reduced-motion

بررسی ترجیح کاربر برای کاهش انیمیشن‌ها.

```css
@media (prefers-reduced-motion: reduce) {
    * {
        animation-duration: 0.01ms !important;
        transition-duration: 0.01ms !important;
    }
}
```

این ویژگی به دسترس‌پذیری وب‌سایت کمک می‌کند.

## Breakpoints یا نقاط شکست

Breakpoint به اندازه‌ای از صفحه‌نمایش گفته می‌شود که در آن لازم است چیدمان یا استایل صفحه تغییر کند.

برای مثال ممکن است در عرض 700 پیکسل، منوی افقی دیگر فضای کافی نداشته باشد و نیاز باشد به منوی عمودی تبدیل شود.

نقاط شکست ثابت و اجباری نیستند و بهتر است بر اساس محتوای وب‌سایت انتخاب شوند.

### مقادیر پیشنهادی برای Breakpoints

| نوع دستگاه | محدوده پیشنهادی |
|---|---|
| موبایل کوچک | کمتر از 576px |
| موبایل بزرگ | 576px تا 767px |
| تبلت | 768px تا 991px |
| لپ‌تاپ | 992px تا 1199px |
| دسکتاپ بزرگ | 1200px به بالا |

### تعریف Breakpoints در CSS

```css
/* Mobile */
@media (max-width: 575px) {
    /* Styles */
}

/* Tablet */
@media (min-width: 576px) and (max-width: 991px) {
    /* Styles */
}

/* Desktop */
@media (min-width: 992px) {
    /* Styles */
}
```

**نکته مهم:**

لازم نیست برای هر دستگاه یک Breakpoint جداگانه تعریف کنیم. بهتر است فقط زمانی Breakpoint جدید ایجاد کنیم که طراحی در عرض مشخصی به مشکل برخورد کند.

## طراحی برای موبایل

صفحه‌نمایش موبایل فضای محدودی دارد؛ بنابراین باید طراحی ساده، خوانا و قابل استفاده باشد.

### ویژگی‌های طراحی موبایل

1. استفاده از چیدمان تک‌ستونه.
2. کاهش فاصله‌های غیرضروری.
3. استفاده از فونت خوانا.
4. تبدیل منوهای افقی به منوهای عمودی یا منوی جمع‌شونده.
5. نمایش تصاویر متناسب با عرض صفحه.
6. استفاده از دکمه‌های مناسب برای لمس.
7. جلوگیری از اسکرول افقی ناخواسته.

### مثال طراحی موبایل

```css
.container {
    display: flex;
    flex-direction: row;
    gap: 20px;
}

.card {
    width: 33.33%;
    padding: 20px;
}

@media (max-width: 600px) {
    .container {
        flex-direction: column;
    }

    .card {
        width: 100%;
    }
}
```

در این مثال:

- در صفحه‌های بزرگ کارت‌ها کنار هم قرار می‌گیرند.
- در موبایل کارت‌ها به‌صورت عمودی نمایش داده می‌شوند.

## طراحی برای تبلت

تبلت‌ها معمولاً فضای بیشتری نسبت به موبایل دارند، اما فضای آن‌ها از دسکتاپ کمتر است.

بنابراین می‌توان از چیدمان‌های دو ستونه یا ترکیبی استفاده کرد.

### ویژگی‌های طراحی تبلت

- استفاده از Grid دو ستونه.
- نمایش منوی ساده‌تر نسبت به دسکتاپ.
- تنظیم اندازه فونت‌ها.
- کاهش فاصله‌های اضافی.
- تنظیم ابعاد تصاویر و کارت‌ها.

### مثال طراحی تبلت

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

@media (max-width: 991px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}
```

در این مثال:

- در دسکتاپ سه ستون نمایش داده می‌شود.
- در تبلت دو ستون نمایش داده می‌شود.

## طراحی برای دسکتاپ

در صفحه‌نمایش‌های بزرگ فضای بیشتری برای نمایش اطلاعات در اختیار داریم.

### ویژگی‌های طراحی دسکتاپ

- استفاده از چند ستون.
- نمایش منوی افقی.
- استفاده از Sidebar.
- نمایش کارت‌های متعدد در یک ردیف.
- افزایش فضای سفید بین عناصر.
- استفاده از عرض مناسب برای محتوای اصلی.

### مثال

```css
.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 24px;
}

@media (max-width: 991px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 575px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

نتیجه:

- دسکتاپ: چهار ستون
- تبلت: دو ستون
- موبایل: یک ستون

## Mobile First و Desktop First

دو روش رایج برای نوشتن Media Queries وجود دارد.

### Mobile First

در روش Mobile First ابتدا طراحی را برای موبایل انجام می‌دهیم و سپس با بزرگ‌تر شدن صفحه، استایل‌های بیشتری اضافه می‌کنیم.

در این روش معمولاً از `min-width` استفاده می‌شود.

مثال:

```css
/* Mobile First */

.container {
    display: grid;
    grid-template-columns: 1fr;
    gap: 15px;
}

/* Tablet */
@media (min-width: 768px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Desktop */
@media (min-width: 992px) {
    .container {
        grid-template-columns: repeat(4, 1fr);
    }
}
```

مزایای Mobile First:

- اولویت دادن به کاربران موبایل.
- ساده‌تر شدن استایل پایه.
- جلوگیری از تعریف استایل‌های غیرضروری.
- توسعه تدریجی طراحی برای صفحه‌های بزرگ‌تر.

### Desktop First

در روش Desktop First ابتدا طراحی برای دسکتاپ انجام می‌شود و سپس استایل‌ها برای صفحه‌های کوچک‌تر تغییر می‌کنند.

در این روش معمولاً از `max-width` استفاده می‌شود.

مثال:

```css
/* Desktop First */

.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
}

/* Tablet */
@media (max-width: 991px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* Mobile */
@media (max-width: 575px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

### مقایسه Mobile First و Desktop First

| ویژگی | Mobile First | Desktop First |
|---|---|---|
| شروع طراحی | موبایل | دسکتاپ |
| ویژگی رایج | min-width | max-width |
| توسعه | از کوچک به بزرگ | از بزرگ به کوچک |
| کاربرد | پروژه‌های جدید | پروژه‌های دسکتاپ‌محور |

**پیشنهاد:** برای بسیاری از پروژه‌های جدید، روش Mobile First انتخاب مناسبی است.

## 11. مثال عملی طراحی واکنش‌گرا

در این بخش یک صفحه ساده شامل Header، Navigation، Main Content، Sidebar و Footer ایجاد می‌کنیم.

### ساختار HTML

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">

    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>Responsive Website</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header class="header">
        <h1>وب‌سایت من</h1>
    </header>

    <nav class="navbar">
        <a href="#">خانه</a>
        <a href="#">درباره ما</a>
        <a href="#">خدمات</a>
        <a href="#">تماس با ما</a>
    </nav>

    <div class="container">

        <main class="main-content">
            <h2>محتوای اصلی</h2>
            <p>
                این بخش شامل محتوای اصلی وب‌سایت است.
            </p>
        </main>

        <aside class="sidebar">
            <h3>نوار کناری</h3>
            <p>اطلاعات جانبی در این بخش قرار می‌گیرد.</p>
        </aside>

    </div>

    <footer class="footer">
        <p>تمامی حقوق محفوظ است.</p>
    </footer>

</body>
</html>
```

### کد CSS

```css
/* General Styles */

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Tahoma, sans-serif;
    line-height: 1.8;
}

.header {
    background-color: #2563eb;
    color: white;
    text-align: center;
    padding: 25px;
}

.navbar {
    display: flex;
    justify-content: center;
    gap: 25px;
    background-color: #1e293b;
    padding: 15px;
}

.navbar a {
    color: white;
    text-decoration: none;
}

.container {
    display: flex;
    gap: 20px;
    padding: 20px;
}

.main-content {
    flex: 3;
    background-color: #f1f5f9;
    padding: 20px;
}

.sidebar {
    flex: 1;
    background-color: #e2e8f0;
    padding: 20px;
}

.footer {
    background-color: #1e293b;
    color: white;
    text-align: center;
    padding: 20px;
}

/* Tablet */

@media (max-width: 768px) {

    .container {
        flex-direction: column;
    }

    .navbar {
        gap: 15px;
    }

}

/* Mobile */

@media (max-width: 576px) {

    .navbar {
        flex-direction: column;
        align-items: center;
        gap: 10px;
    }

    .header {
        padding: 15px;
    }

    .container {
        padding: 10px;
    }

    .main-content,
    .sidebar {
        padding: 15px;
    }

}
```

### بررسی نتیجه

در دسکتاپ:

- منو به‌صورت افقی نمایش داده می‌شود.
- محتوای اصلی و Sidebar کنار هم هستند.
- فاصله‌ها بیشتر هستند.

در تبلت:

- محتوای اصلی و Sidebar زیر یکدیگر قرار می‌گیرند.
- منو همچنان افقی است.

در موبایل:

- منو به حالت عمودی تبدیل می‌شود.
- محتوای اصلی و Sidebar به‌صورت ستونی نمایش داده می‌شوند.
- فاصله‌ها کاهش پیدا می‌کنند.

## 12. استفاده از چند Media Query

می‌توانیم در یک فایل CSS چندین Media Query تعریف کنیم.

مثال:

```css
.title {
    font-size: 40px;
    color: black;
}

@media (max-width: 1200px) {
    .title {
        font-size: 35px;
    }
}

@media (max-width: 992px) {
    .title {
        font-size: 30px;
    }
}

@media (max-width: 768px) {
    .title {
        font-size: 25px;
    }
}

@media (max-width: 576px) {
    .title {
        font-size: 20px;
    }
}
```

در این مثال با کوچک‌تر شدن عرض صفحه، اندازه عنوان نیز کاهش پیدا می‌کند.

**نکته:** هنگام فعال بودن چند شرط، ترتیب قوانین CSS، ویژگی‌های اختصاصی‌بودن Selector و ترتیب قرارگیری قوانین در تعیین استایل نهایی اهمیت دارند.

## 13. Media Query برای حالت افقی و عمودی

گاهی لازم است طراحی صفحه با توجه به جهت قرارگیری دستگاه تغییر کند.

### حالت عمودی

```css
@media (orientation: portrait) {
    .container {
        flex-direction: column;
    }
}
```

### حالت افقی

```css
@media (orientation: landscape) {
    .container {
        flex-direction: row;
    }
}
```

کاربردها:

- تنظیم نمایش تصاویر.
- تغییر چیدمان کارت‌ها.
- تنظیم ارتفاع Header.
- بهینه‌سازی فضای نمایش در موبایل و تبلت.

## 14. Media Query برای قابلیت Hover

در دستگاه‌های دارای ماوس می‌توانیم افکت Hover را فعال کنیم.

```css
button {
    background-color: #2563eb;
    color: white;
    padding: 12px 25px;
    border: none;
    border-radius: 8px;
}

@media (hover: hover) {
    button:hover {
        background-color: #1d4ed8;
        cursor: pointer;
    }
}
```

این کار کمک می‌کند افکت‌های وابسته به Hover فقط در دستگاه‌هایی استفاده شوند که واقعاً از آن پشتیبانی می‌کنند.

**نکته:** برای دستگاه‌های لمسی، عملکرد اصلی دکمه نباید به Hover وابسته باشد.

## 15. Media Query برای تنظیم فونت و تصاویر

### تنظیم فونت

```css
h1 {
    font-size: 40px;
}

p {
    font-size: 18px;
}

@media (max-width: 768px) {
    h1 {
        font-size: 28px;
    }

    p {
        font-size: 16px;
    }
}
```

### تنظیم تصاویر

```css
img {
    max-width: 100%;
    height: auto;
    display: block;
}
```

با این کد تصویر از عرض والد خود بزرگ‌تر نمی‌شود و نسبت ابعاد آن حفظ می‌شود.

### تغییر اندازه تصویر در موبایل

```css
.banner {
    width: 100%;
    height: 400px;
    object-fit: cover;
}

@media (max-width: 576px) {
    .banner {
        height: 220px;
    }
}
```

### استفاده از تصاویر متفاوت برای دستگاه‌ها

در برخی پروژه‌ها می‌توان برای نمایشگرهای مختلف تصاویر متفاوتی تعریف کرد.

```html
<picture>
    <source
        media="(max-width: 576px)"
        srcset="mobile.jpg">

    <source
        media="(max-width: 992px)"
        srcset="tablet.jpg">

    <img src="desktop.jpg" alt="تصویر بنر">
</picture>
```

در این مثال مرورگر با توجه به شرایط Media، منبع تصویر مناسب را انتخاب می‌کند.

## 16. ترکیب Media Queries با Flexbox و Grid

Media Queries به‌تنهایی مسئول طراحی واکنش‌گرا نیستند.

ترکیب آن‌ها با Flexbox و CSS Grid باعث می‌شود بتوانیم چیدمان‌های منعطف‌تری ایجاد کنیم.

### ترکیب Media Query با Flexbox

```css
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 30%;
}

@media (max-width: 768px) {
    .card {
        flex-basis: 45%;
    }
}

@media (max-width: 576px) {
    .card {
        flex-basis: 100%;
    }
}
```

### ترکیب Media Query با CSS Grid

```css
.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
}

@media (max-width: 992px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 576px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

### استفاده از Grid بدون Media Query

گاهی می‌توان با قابلیت‌های خود CSS Grid به طراحی واکنش‌گرا رسید.

```css
.container {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}
```

در این روش تعداد ستون‌ها با توجه به فضای موجود به‌صورت خودکار تنظیم می‌شود.

## 17. نکات مهم و بهترین روش‌ها

برای طراحی صفحات واکنش‌گرا رعایت نکات زیر اهمیت زیادی دارد.

### 17.1. استفاده از Viewport Meta Tag

در بخش Head فایل HTML حتماً کد زیر را قرار دهید:

```html
<meta name="viewport"
      content="width=device-width, initial-scale=1.0">
```

این تگ به مرورگرهای موبایل کمک می‌کند عرض Layout را متناسب با عرض دستگاه تنظیم کنند.

بدون این تگ ممکن است Media Queryها در موبایل مطابق انتظار عمل نکنند.

### 17.2. استفاده از واحدهای نسبی

به‌جای استفاده بیش‌ازحد از واحدهای ثابت مانند px از واحدهای زیر نیز استفاده کنید:

| واحد | کاربرد |
|---|---|
| % | اندازه نسبت به عنصر والد |
| rem | اندازه نسبت به فونت ریشه |
| em | اندازه نسبت به فونت عنصر والد |
| vw | درصدی از عرض Viewport |
| vh | درصدی از ارتفاع Viewport |

مثال:

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin: auto;
}

h1 {
    font-size: 2rem;
}
```

### 17.3. جلوگیری از اسکرول افقی

یکی از مشکلات رایج طراحی موبایل، ایجاد اسکرول افقی ناخواسته است.

برای جلوگیری از این مشکل:

```css
* {
    box-sizing: border-box;
}

img {
    max-width: 100%;
}

.container {
    width: 100%;
    max-width: 1200px;
    margin: auto;
    padding: 15px;
}
```

توجه داشته باشید که `overflow-x: hidden` نباید راه‌حل پیش‌فرض برای پنهان کردن مشکلات عرض عناصر باشد؛ بهتر است علت اصلی بیرون‌زدگی پیدا و اصلاح شود.

### 17.4. استفاده از max-width

برای جلوگیری از کشیده شدن بیش‌ازحد محتوا در صفحه‌های بزرگ:

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```

### 17.5. توجه به اندازه دکمه‌ها

در موبایل کاربران با انگشت روی دکمه‌ها کلیک می‌کنند.

بنابراین دکمه‌ها باید فضای لمسی مناسبی داشته باشند.

```css
button {
    min-height: 44px;
    padding: 10px 20px;
}
```

### 17.6. استفاده از طراحی Mobile First

در بسیاری از پروژه‌های جدید بهتر است ابتدا نسخه موبایل را طراحی کنیم و سپس طراحی را برای نمایشگرهای بزرگ توسعه دهیم.

### 17.7. توجه به دسترس‌پذیری

در طراحی واکنش‌گرا فقط اندازه صفحه مهم نیست.

موارد زیر نیز اهمیت دارند:

- خوانایی متن.
- کنتراست مناسب رنگ‌ها.
- امکان استفاده با صفحه‌کلید.
- اندازه مناسب عناصر قابل کلیک.
- پشتیبانی از کاهش حرکت انیمیشن‌ها.

## 18. اشتباهات رایج

### اشتباه اول: فراموش کردن Viewport

اشتباه:

```html
<head>
    <title>My Website</title>
</head>
```

روش صحیح:

```html
<head>
    <meta name="viewport"
          content="width=device-width, initial-scale=1.0">

    <title>My Website</title>
</head>
```

### اشتباه دوم: استفاده بیش‌ازحد از اندازه‌های ثابت

اشتباه:

```css
.container {
    width: 1200px;
}
```

روش بهتر:

```css
.container {
    width: 90%;
    max-width: 1200px;
    margin: auto;
}
```

### اشتباه سوم: تعریف نکردن Media Query مناسب

اگر عرض صفحه برای چیدمان سه‌ستونه کافی نباشد، عناصر ممکن است روی یکدیگر قرار بگیرند یا از صفحه خارج شوند.

راه‌حل: در نقطه‌ای که چیدمان به فضای بیشتری نیاز دارد، تعداد ستون‌ها را کاهش دهید.

### اشتباه چهارم: استفاده نادرست از Breakpoints

نباید تصور کنیم همه موبایل‌ها، تبلت‌ها و لپ‌تاپ‌ها عرض یکسانی دارند.

بهتر است Breakpointها با توجه به نیاز واقعی محتوا انتخاب شوند.

### اشتباه پنجم: تست نکردن در اندازه‌های مختلف

طراحی فقط در یک اندازه صفحه ممکن است مشکلات زیادی داشته باشد.

صفحه باید در عرض‌های مختلف بررسی شود.

## 19. تست طراحی واکنش‌گرا

برای بررسی عملکرد Media Queries می‌توان از ابزارهای مختلفی استفاده کرد.

### 19.1. Chrome DevTools

مرورگر Google Chrome ابزار مناسبی برای تست طراحی واکنش‌گرا دارد.

مراحل:

1. صفحه وب را در Chrome باز کنید.
2. کلید F12 را فشار دهید.
3. ابزار Device Toolbar را فعال کنید.
4. اندازه صفحه را تغییر دهید.
5. نمایش وب‌سایت را در دستگاه‌های مختلف بررسی کنید.

میانبر فعال‌سازی Device Toolbar:

```text
Ctrl + Shift + M
```

### 19.2. بررسی اندازه‌های مختلف

پیشنهاد می‌شود صفحه را در اندازه‌های زیر آزمایش کنید:

| عرض صفحه | نوع نمایش |
|---:|---|
| 320px | موبایل کوچک |
| 375px | موبایل |
| 430px | موبایل بزرگ |
| 768px | تبلت |
| 1024px | تبلت بزرگ |
| 1280px | لپ‌تاپ |
| 1440px | دسکتاپ |

این اندازه‌ها صرفاً نمونه‌هایی برای آزمایش هستند و محدود به دستگاه خاصی نیستند.

### 19.3. مواردی که باید بررسی شوند

- آیا منو در موبایل درست نمایش داده می‌شود؟
- آیا متن‌ها از صفحه خارج نمی‌شوند؟
- آیا تصاویر متناسب با عرض صفحه هستند؟
- آیا کارت‌ها به‌درستی تغییر چیدمان می‌دهند؟
- آیا دکمه‌ها به‌راحتی قابل لمس هستند؟
- آیا اسکرول افقی ناخواسته وجود دارد؟
- آیا Sidebar در موبایل به محل مناسبی منتقل می‌شود؟
- آیا صفحه در حالت افقی و عمودی مناسب است؟

## 20. جمع‌بندی

Media Queries یکی از مهم‌ترین ابزارهای CSS برای پیاده‌سازی طراحی واکنش‌گرا است.

با استفاده از این قابلیت می‌توانیم استایل صفحات را بر اساس ویژگی‌های مختلف نمایشگر تغییر دهیم.

مهم‌ترین مواردی که در این آموزش یاد گرفتیم:

1. مفهوم Responsive Web Design.
2. ساختار و نحوه نوشتن Media Queries.
3. تفاوت min-width و max-width.
4. مفهوم Breakpoints.
5. طراحی صفحات برای موبایل، تبلت و دسکتاپ.
6. تفاوت روش Mobile First و Desktop First.
7. بررسی جهت نمایش دستگاه با orientation.
8. بررسی قابلیت Hover.
9. ترکیب Media Queries با Flexbox و Grid.
10. نکات مهم برای بهبود تجربه کاربری.

### الگوی پیشنهادی برای شروع یک پروژه Responsive

```css
/* Base Styles - Mobile First */

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Tahoma, sans-serif;
}

.container {
    width: 100%;
    padding: 15px;
    margin: auto;
}

.grid {
    display: grid;
    grid-template-columns: 1fr;
    gap: 15px;
}

/* Tablet */

@media (min-width: 768px) {

    .container {
        width: 90%;
    }

    .grid {
        grid-template-columns: repeat(2, 1fr);
    }

}

/* Desktop */

@media (min-width: 992px) {

    .container {
        max-width: 1200px;
    }

    .grid {
        grid-template-columns: repeat(4, 1fr);
        gap: 20px;
    }

}

/* Large Desktop */

@media (min-width: 1200px) {

    .container {
        max-width: 1320px;
    }

}
```

**نتیجه نهایی:** با ترکیب اصول طراحی واکنش‌گرا، Media Queries، Flexbox، CSS Grid و واحدهای نسبی می‌توان وب‌سایت‌هایی ساخت که در موبایل، تبلت و دسکتاپ تجربه کاربری مناسبی ارائه دهند.

---

**منابع پیشنهادی برای مطالعه بیشتر:**

- MDN - CSS Media Queries: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries
- MDN - Responsive Design: https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design
- MDN - CSS Grid Layout: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout
- MDN - CSS Flexible Box Layout: https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_flexible_box_layout
- W3Schools - CSS Media Queries: https://www.w3schools.com/css/css_rwd_mediaqueries.asp
