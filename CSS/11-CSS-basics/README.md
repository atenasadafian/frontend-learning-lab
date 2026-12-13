# CSS Transitions (ترنزیشن‌ها)؛ ایجاد تغییرات نرم در CSS

## فهرست مطالب

- [1. مقدمه](#1-مقدمه)
- [2. Transition چیست؟](#2-transition-چیست)
- [3. چرا از Transition استفاده می‌کنیم؟](#3-چرا-از-transition-استفاده-میکنیم)
- [4. ویژگی‌های اصلی Transition](#4-ویژگیهای-اصلی-transition)
  - [4.1. transition-property](#41-transition-property)
  - [4.2. transition-duration](#42-transition-duration)
  - [4.3. transition-timing-function](#43-transition-timing-function)
  - [4.4. transition-delay](#44-transition-delay)
- [5. خاصیت کوتاه‌نویسی transition](#5-خاصیت-کوتاهنویسی-transition)
- [6. انواع Timing Function](#6-انواع-timing-function)
- [7. استفاده از چند Transition](#7-استفاده-از-چند-transition)
- [8. ویژگی‌های قابل استفاده با Transition](#8-ویژگیهای-قابل-استفاده-با-transition)
- [9. مثال‌های کاربردی](#9-مثالهای-کاربردی)
- [10. تفاوت Transition و Animation](#10-تفاوت-transition-و-animation)
- [11. نکات مهم و بهترین روش‌ها](#11-نکات-مهم-و-بهترین-روشها)
- [12. اشتباهات رایج](#12-اشتباهات-رایج)
- [13. جمع‌بندی](#13-جمعبندی)

---

## 1. مقدمه

در طراحی صفحات وب، تغییر ظاهر عناصر یکی از بخش‌های مهم رابط کاربری (UI) است.

به‌صورت پیش‌فرض، بسیاری از تغییرات CSS به شکل ناگهانی اتفاق می‌افتند.

برای مثال، زمانی که نشانگر ماوس را روی یک دکمه قرار می‌دهیم و رنگ پس‌زمینه آن تغییر می‌کند، این تغییر ممکن است بدون هیچ حرکت یا افکتی اتفاق بیفتد.

با استفاده از **CSS Transitions** می‌توانیم این تغییرات را به شکل تدریجی و نرم نمایش دهیم.

## 2. Transition چیست؟

Transition یکی از قابلیت‌های CSS است که امکان ایجاد تغییرات تدریجی بین دو وضعیت مختلف یک عنصر را فراهم می‌کند.

به زبان ساده:

**Transition باعث می‌شود تغییرات CSS به‌جای اتفاق افتادن ناگهانی، در یک بازه زمانی مشخص و با یک الگوی حرکتی مشخص انجام شوند.**

برای مثال، می‌توانیم کاری کنیم که:
- رنگ دکمه هنگام Hover به‌آرامی تغییر کند.
- اندازه یک کارت به‌تدریج افزایش پیدا کند.
- گوشه‌های یک عنصر نرم‌تر تغییر کنند.
- یک عنصر هنگام Hover کمی جابه‌جا شود.
- شفافیت یک تصویر به‌تدریج تغییر کند.

### مثال ساده

بدون Transition:

```css
.button {
    background-color: blue;
}

.button:hover {
    background-color: red;
}
```

در این حالت، تغییر رنگ به‌صورت ناگهانی اتفاق می‌افتد.

با Transition:

```css
.button {
    background-color: blue;
    transition: background-color 0.5s ease;
}

.button:hover {
    background-color: red;
}
```

حالا تغییر رنگ دکمه در مدت نیم ثانیه و به‌صورت نرم انجام می‌شود.

---

## 3. چرا از Transition استفاده می‌کنیم؟

استفاده از Transition مزایای مختلفی دارد:

1. **بهبود تجربه کاربری (UX):** تغییرات رابط کاربری طبیعی‌تر و قابل‌درک‌تر می‌شوند.
2. **زیبایی ظاهری:** عناصر صفحه ظاهر حرفه‌ای‌تری پیدا می‌کنند.
3. **بازخورد بصری:** کاربر متوجه تعامل خود با عناصر می‌شود.
4. **افزایش جذابیت رابط کاربری:** افکت‌های Hover و Focus زیباتر نمایش داده می‌شوند.
5. **سادگی پیاده‌سازی:** بدون نیاز به تعریف انیمیشن‌های پیچیده می‌توان تغییرات نرم ایجاد کرد.

---

## 4. ویژگی‌های اصلی Transition

در CSS چهار ویژگی اصلی برای کنترل Transition وجود دارد:

| ویژگی | کاربرد |
|---|---|
| `transition-property` | مشخص کردن ویژگی CSS موردنظر |
| `transition-duration` | تعیین مدت زمان تغییر |
| `transition-timing-function` | تعیین الگوی سرعت تغییر |
| `transition-delay` | تعیین زمان تأخیر قبل از شروع تغییر |

### 4.1. transition-property

این ویژگی مشخص می‌کند کدام ویژگی CSS باید تحت تأثیر Transition قرار بگیرد.

مقدارهای مهم:

| مقدار | توضیحات |
|---|---|
| `all` | تمام ویژگی‌های قابل Transition |
| `background-color` | رنگ پس‌زمینه |
| `color` | رنگ متن |
| `width` | عرض عنصر |
| `height` | ارتفاع عنصر |
| `opacity` | میزان شفافیت |
| `transform` | تغییر شکل، اندازه یا موقعیت |
| `border-radius` | گردی گوشه‌ها |
| `box-shadow` | سایه عنصر |

مثال:

```css
.box {
    width: 100px;
    background-color: blue;

    transition-property: width;
    transition-duration: 1s;
}

.box:hover {
    width: 200px;
    background-color: red;
}
```

در این مثال فقط تغییر عرض عنصر به‌صورت تدریجی انجام می‌شود و رنگ پس‌زمینه ناگهانی تغییر می‌کند.

اگر بخواهیم هر دو ویژگی نرم تغییر کنند:

```css
.box {
    transition-property: width, background-color;
    transition-duration: 1s;
}
```

**نکته:** استفاده از `all` امکان Transition برای تمام ویژگی‌های قابل پشتیبانی را فراهم می‌کند؛ اما بهتر است در پروژه‌های واقعی ویژگی‌های موردنیاز را مشخص کنیم.

### 4.2. transition-duration

این ویژگی مدت زمان اجرای Transition را مشخص می‌کند.

واحدهای قابل استفاده:

- `s`: ثانیه
- `ms`: میلی‌ثانیه

هر ثانیه برابر با 1000 میلی‌ثانیه است.

مثال:

```css
.box {
    background-color: blue;
    transition-property: background-color;
    transition-duration: 1s;
}

.box:hover {
    background-color: red;
}
```

در این مثال تغییر رنگ یک ثانیه طول می‌کشد.

مثال‌های دیگر:

```css
.box {
    transition-duration: 200ms;
}
```

تغییر در 200 میلی‌ثانیه انجام می‌شود.

```css
.box {
    transition-duration: 2s;
}
```

تغییر در دو ثانیه انجام می‌شود.

**نکته:** اگر مقدار `transition-duration` را مشخص نکنیم، مقدار پیش‌فرض آن `0s` است؛ بنابراین Transition قابل مشاهده‌ای نخواهیم داشت.

### 4.3. transition-timing-function

این ویژگی نحوه تغییر سرعت Transition را مشخص می‌کند.

یعنی تعیین می‌کند تغییر از ابتدا تا انتها با چه الگویی انجام شود.

مقادیر اصلی:

| مقدار | عملکرد |
|---|---|
| `ease` | شروع آهسته، افزایش سرعت و پایان آهسته |
| `linear` | سرعت ثابت در تمام مدت |
| `ease-in` | شروع آهسته و سپس افزایش سرعت |
| `ease-out` | شروع سریع و پایان آهسته |
| `ease-in-out` | شروع آهسته، حرکت سریع‌تر در وسط و پایان آهسته |
| `cubic-bezier()` | تعریف منحنی سرعت به‌صورت سفارشی |
| `steps()` | تغییر مرحله‌ای و پله‌ای |

مثال:

```css
.box {
    transition: width 2s ease;
}
```

در این حالت تغییر عرض با الگوی `ease` انجام می‌شود.

مقایسه چند حالت:

```css
.box-1 {
    transition: width 2s linear;
}

.box-2 {
    transition: width 2s ease;
}

.box-3 {
    transition: width 2s ease-in;
}

.box-4 {
    transition: width 2s ease-out;
}

.box-5 {
    transition: width 2s ease-in-out;
}
```

#### استفاده از cubic-bezier()

با استفاده از `cubic-bezier()` می‌توانیم سرعت حرکت را به‌صورت سفارشی کنترل کنیم.

ساختار:

```css
transition-timing-function: cubic-bezier(x1, y1, x2, y2);
```

مثال:

```css
.box {
    transition: transform 0.6s cubic-bezier(0.25, 0.1, 0.25, 1);
}
```

این تابع امکان طراحی منحنی‌های حرکتی مختلف را فراهم می‌کند.

#### استفاده از steps()

این تابع برای ایجاد تغییرات مرحله‌ای کاربرد دارد.

مثال:

```css
.box {
    transition: width 2s steps(4);
}
```

در این مثال تغییر عرض به چهار مرحله تقسیم می‌شود.

### 4.4. transition-delay

این ویژگی مشخص می‌کند Transition با چه تأخیری شروع شود.

مثال:

```css
.box {
    background-color: blue;

    transition-property: background-color;
    transition-duration: 1s;
    transition-delay: 0.5s;
}

.box:hover {
    background-color: red;
}
```

در این مثال پس از Hover کردن، نیم ثانیه صبر می‌شود و سپس تغییر رنگ در مدت یک ثانیه انجام می‌شود.

مثال دیگر:

```css
.box {
    transition: transform 0.5s ease 1s;
}
```

در این حالت:
- ویژگی موردنظر: `transform`
- مدت زمان: نیم ثانیه
- نوع حرکت: `ease`
- تأخیر: یک ثانیه

---

## 5. خاصیت کوتاه‌نویسی transition

برای نوشتن تمام ویژگی‌های Transition نیازی نیست هر چهار ویژگی را جداگانه تعریف کنیم.

می‌توانیم از خاصیت کوتاه‌نویسی `transition` استفاده کنیم.

ساختار کلی:

```css
transition: property duration timing-function delay;
```

مثال:

```css
.box {
    transition: all 0.5s ease 0.2s;
}
```

معادل کد بالا:

```css
.box {
    transition-property: all;
    transition-duration: 0.5s;
    transition-timing-function: ease;
    transition-delay: 0.2s;
}
```

### مثال‌های دیگر

```css
.box {
    transition: background-color 0.3s;
}
```

```css
.box {
    transition: transform 0.5s ease-in-out;
}
```

```css
.box {
    transition: opacity 1s linear 0.5s;
}
```

**نکته مهم:** در کوتاه‌نویسی، اولین مقدار زمانی به‌عنوان `duration` و دومین مقدار زمانی به‌عنوان `delay` در نظر گرفته می‌شود.

---

## 6. انواع Timing Function

برای درک بهتر Timing Function، می‌توانیم عملکرد آن‌ها را با یکدیگر مقایسه کنیم.

### ease

```css
.box {
    transition: transform 1s ease;
}
```

مناسب برای تغییرات عمومی و طبیعی.

### linear

```css
.box {
    transition: transform 1s linear;
}
```

سرعت حرکت در تمام مدت ثابت است.

### ease-in

```css
.box {
    transition: transform 1s ease-in;
}
```

حرکت به‌آرامی شروع می‌شود و سرعت افزایش پیدا می‌کند.

### ease-out

```css
.box {
    transition: transform 1s ease-out;
}
```

حرکت سریع شروع می‌شود و در انتها آرام می‌شود.

### ease-in-out

```css
.box {
    transition: transform 1s ease-in-out;
}
```

حرکت هم در ابتدا و هم در انتها آرام است.

### مقایسه کاربردی

| تابع | کاربرد پیشنهادی |
|---|---|
| `ease` | تغییر رنگ و افکت‌های عمومی |
| `linear` | حرکت‌هایی با سرعت ثابت |
| `ease-in` | خروج یا شروع تدریجی |
| `ease-out` | ورود عناصر و بازخوردهای سریع |
| `ease-in-out` | تغییر موقعیت و اندازه |
| `cubic-bezier()` | حرکات سفارشی و حرفه‌ای |
| `steps()` | تغییرات مرحله‌ای |

---

## 7. استفاده از چند Transition

گاهی لازم است چند ویژگی مختلف یک عنصر به‌صورت هم‌زمان یا با زمان‌بندی متفاوت تغییر کنند.

برای این کار می‌توانیم چند Transition تعریف کنیم.

مثال:

```css
.card {
    width: 200px;
    background-color: white;
    transform: translateY(0);
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);

    transition:
        transform 0.4s ease,
        box-shadow 0.4s ease,
        background-color 0.3s linear;
}

.card:hover {
    transform: translateY(-10px);
    background-color: #f5f5f5;
    box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
}
```

در این مثال:

- موقعیت کارت با `transform` تغییر می‌کند.
- سایه کارت تغییر می‌کند.
- رنگ پس‌زمینه تغییر می‌کند.
- هر ویژگی زمان‌بندی مخصوص خودش را دارد.

**نکته:** برای جدا کردن Transitionهای مختلف از کاما استفاده می‌کنیم.

---

## 8. ویژگی‌های قابل استفاده با Transition

تمام ویژگی‌های CSS قابلیت Transition ندارند.

معمولاً ویژگی‌هایی که مقدارهای قابل درون‌یابی دارند، می‌توانند به‌صورت تدریجی تغییر کنند.

### ویژگی‌های پرکاربرد

| ویژگی | کاربرد |
|---|---|
| `color` | تغییر رنگ متن |
| `background-color` | تغییر رنگ پس‌زمینه |
| `width` | تغییر عرض |
| `height` | تغییر ارتفاع |
| `padding` | تغییر فاصله داخلی |
| `margin` | تغییر فاصله خارجی |
| `opacity` | تغییر شفافیت |
| `border-radius` | تغییر گردی گوشه‌ها |
| `box-shadow` | تغییر سایه |
| `transform` | تغییر موقعیت، اندازه و چرخش |
| `letter-spacing` | تغییر فاصله حروف |
| `word-spacing` | تغییر فاصله کلمات |
| `font-size` | تغییر اندازه فونت |
| `filter` | تغییر افکت‌های بصری |

### ویژگی‌هایی که معمولاً قابل Transition نیستند

برخی ویژگی‌ها مانند موارد زیر تغییر ناگهانی دارند:

- `display`
- `visibility` در بسیاری از سناریوهای معمول
- `position`
- `float`

**نکته:** پشتیبانی از Transition برای بعضی ویژگی‌ها و مقادیر خاص ممکن است به نوع مقدار و نسخه مرورگر بستگی داشته باشد.

---

## 9. مثال‌های کاربردی

### مثال اول: تغییر رنگ دکمه هنگام Hover

```css
.button {
    background-color: #2563eb;
    color: white;
    padding: 12px 24px;
    border: none;
    border-radius: 8px;
    cursor: pointer;

    transition: background-color 0.3s ease;
}

.button:hover {
    background-color: #1d4ed8;
}
```

### مثال دوم: بزرگ شدن کارت هنگام Hover

```css
.card {
    width: 250px;
    padding: 20px;
    background-color: white;
    border-radius: 12px;

    transition: transform 0.3s ease;
}

.card:hover {
    transform: scale(1.05);
}
```

### مثال سوم: ایجاد افکت حرکت کارت به سمت بالا

```css
.card {
    transition: transform 0.4s ease;
}

.card:hover {
    transform: translateY(-10px);
}
```

### مثال چهارم: تغییر شفافیت تصویر

```css
.image {
    opacity: 1;
    transition: opacity 0.5s ease;
}

.image:hover {
    opacity: 0.5;
}
```

### مثال پنجم: تغییر گردی گوشه‌ها

```css
.box {
    width: 150px;
    height: 150px;
    background-color: tomato;
    border-radius: 0;

    transition: border-radius 0.5s ease;
}

.box:hover {
    border-radius: 50%;
}
```

### مثال ششم: افکت ترکیبی کارت

```css
.card {
    width: 280px;
    padding: 20px;
    background-color: white;
    border-radius: 12px;

    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);

    transition:
        transform 0.3s ease,
        box-shadow 0.3s ease,
        border-radius 0.3s ease;
}

.card:hover {
    transform: translateY(-8px);
    box-shadow: 0 12px 25px rgba(0, 0, 0, 0.15);
    border-radius: 18px;
}
```

### مثال هفتم: تغییر رنگ لینک

```css
.link {
    color: #2563eb;
    text-decoration: none;

    transition: color 0.3s ease;
}

.link:hover {
    color: #dc2626;
}
```

### مثال هشتم: ایجاد افکت Focus برای Input

```css
.input {
    border: 2px solid #d1d5db;
    padding: 12px;
    border-radius: 8px;
    outline: none;

    transition: border-color 0.3s ease, box-shadow 0.3s ease;
}

.input:focus {
    border-color: #2563eb;
    box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.15);
}
```

---

## 10. تفاوت Transition و Animation

هر دو قابلیت برای ایجاد حرکت و تغییرات بصری در CSS استفاده می‌شوند، اما تفاوت‌های مهمی دارند.

| ویژگی | Transition | Animation |
|---|---|---|
| نحوه اجرا | بین دو وضعیت | بر اساس مراحل تعریف‌شده |
| نیاز به تغییر وضعیت | معمولاً دارد | ندارد |
| نیاز به Hover | الزامی نیست | الزامی نیست |
| کنترل مراحل | محدود به تغییر ابتدا و انتها | امکان تعریف چندین مرحله |
| تکرار خودکار | ندارد | دارد |
| استفاده از Keyframes | ندارد | دارد |
| کاربرد | تغییرات تعاملی و نرم | حرکات پیچیده و مستقل |

### چه زمانی از Transition استفاده کنیم؟

زمانی که بخواهیم:
- رنگ یک دکمه هنگام Hover تغییر کند.
- یک کارت هنگام Hover بزرگ شود.
- یک Input هنگام Focus تغییر ظاهر دهد.
- تغییرات بین دو وضعیت به‌صورت نرم انجام شوند.

### چه زمانی از Animation استفاده کنیم؟

زمانی که بخواهیم:
- یک عنصر به‌صورت خودکار حرکت کند.
- چند مرحله حرکتی داشته باشیم.
- یک حرکت چندین بار تکرار شود.
- انیمیشن بدون تعامل کاربر اجرا شود.

---

## 11. نکات مهم و بهترین روش‌ها

### 1. Transition را روی وضعیت اولیه تعریف کنید

روش پیشنهادی:

```css
.button {
    background-color: blue;
    transition: background-color 0.3s ease;
}

.button:hover {
    background-color: red;
}
```

بهتر است Transition در کلاس اصلی عنصر تعریف شود تا تغییر در هر دو جهت (ورود و خروج از Hover) نرم باشد.

### 2. از استفاده بی‌مورد از all خودداری کنید

روش عمومی:

```css
.card {
    transition: all 0.3s ease;
}
```

روش پیشنهادی:

```css
.card {
    transition: transform 0.3s ease, box-shadow 0.3s ease;
}
```

مشخص کردن ویژگی‌ها باعث کنترل بهتر رفتار عنصر می‌شود.

### 3. مدت زمان مناسب انتخاب کنید

زمان‌های پیشنهادی برای بسیاری از رابط‌های کاربری:

| نوع تغییر | زمان پیشنهادی |
|---|---|
| تغییر رنگ دکمه | 150 تا 300 میلی‌ثانیه |
| افکت Hover کارت | 200 تا 400 میلی‌ثانیه |
| تغییر اندازه | 300 تا 500 میلی‌ثانیه |
| تغییر موقعیت | 300 تا 500 میلی‌ثانیه |
| تغییرات بزرگ رابط کاربری | 400 تا 700 میلی‌ثانیه |

این مقادیر استاندارد اجباری نیستند و باید با توجه به طراحی انتخاب شوند.

### 4. برای حرکت از transform استفاده کنید

به‌جای تغییر مداوم ویژگی‌هایی مثل `top` و `left`، در بسیاری از موارد بهتر است از `transform` استفاده کنیم.

مثال:

```css
.box {
    transform: translateX(0);
    transition: transform 0.3s ease;
}

.box:hover {
    transform: translateX(20px);
}
```

این روش در بسیاری از مرورگرها امکان اجرای روان‌تری دارد.

### 5. به دسترس‌پذیری توجه کنید

برخی کاربران ترجیح می‌دهند حرکت‌های بصری کمتری در رابط کاربری ببینند.

برای رعایت این موضوع می‌توانیم از Media Query زیر استفاده کنیم:

```css
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
    }
}
```

این کد زمان Transition را برای کاربرانی که کاهش حرکت را در تنظیمات سیستم خود فعال کرده‌اند، به حداقل می‌رساند.

---

## 12. اشتباهات رایج

### اشتباه اول: تعریف نکردن Duration

```css
.box {
    transition: background-color;
}
```

مشکل: مقدار پیش‌فرض مدت زمان صفر است.

راه‌حل:

```css
.box {
    transition: background-color 0.3s;
}
```

### اشتباه دوم: تعریف Transition فقط داخل Hover

```css
.box:hover {
    transition: transform 0.5s;
    transform: scale(1.1);
}
```

مشکل: هنگام خارج شدن از Hover ممکن است بازگشت عنصر ناگهانی باشد.

راه‌حل:

```css
.box {
    transition: transform 0.5s;
}

.box:hover {
    transform: scale(1.1);
}
```

### اشتباه سوم: استفاده از ویژگی غیرقابل Transition

```css
.box {
    display: block;
    transition: display 0.5s;
}
```

مشکل: `display` در سناریوهای معمول به شکل تدریجی تغییر نمی‌کند.

راه‌حل جایگزین برای بسیاری از افکت‌های نمایشی:

```css
.box {
    opacity: 1;
    transition: opacity 0.3s ease;
}

.box.hidden {
    opacity: 0;
}
```

توجه: تغییر Opacity به‌تنهایی عنصر را از جریان صفحه حذف نمی‌کند و لزوماً جلوی تعامل با آن را نمی‌گیرد.

### اشتباه چهارم: استفاده بیش از حد از Transition

استفاده از Transition برای تمام ویژگی‌های یک عنصر می‌تواند باعث رفتارهای بصری غیرضروری شود.

بهتر است فقط ویژگی‌هایی را انتخاب کنیم که تغییر آن‌ها واقعاً به حرکت نرم نیاز دارد.

### اشتباه پنجم: انتخاب زمان نامناسب

اگر زمان Transition خیلی زیاد باشد، رابط کاربری کند به نظر می‌رسد.

اگر زمان آن خیلی کم باشد، ممکن است افکت قابل تشخیص نباشد.

---

## 13. جمع‌بندی

CSS Transition یکی از ابزارهای مهم برای ایجاد رابط‌های کاربری نرم، زیبا و تعاملی است.

با استفاده از این قابلیت می‌توانیم تغییرات CSS را در یک بازه زمانی مشخص و با الگوی حرکتی دلخواه اجرا کنیم.

چهار ویژگی اصلی Transition عبارت‌اند از:

1. `transition-property`: مشخص کردن ویژگی موردنظر.
2. `transition-duration`: مشخص کردن مدت زمان تغییر.
3. `transition-timing-function`: مشخص کردن الگوی سرعت.
4. `transition-delay`: مشخص کردن زمان تأخیر.

نمونه‌ای از یک Transition کامل:

```css
.element {
    background-color: #2563eb;
    transform: translateY(0);
    opacity: 1;

    transition:
        background-color 0.3s ease,
        transform 0.4s ease-in-out,
        opacity 0.3s linear;
}

.element:hover {
    background-color: #1d4ed8;
    transform: translateY(-8px);
    opacity: 0.9;
}
```

**نکته نهایی:**

Transition برای تغییرات نرم بین وضعیت‌های مختلف یک عنصر مناسب است؛ درحالی‌که Animation برای ساخت حرکت‌های چندمرحله‌ای، مستقل و قابل تکرار کاربرد بیشتری دارد.

یادگیری درست Transition یکی از قدم‌های مهم برای حرفه‌ای شدن در طراحی رابط کاربری با CSS است.

