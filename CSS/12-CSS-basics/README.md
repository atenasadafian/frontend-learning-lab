# ساخت انیمیشن‌های ساده و کاربردی با CSS Keyframes

## فهرست مطالب

- [مقدمه](#مقدمه)
- [Keyframes چیست؟](#keyframes-چیست)
- [ساختار کلی Keyframes](#ساختار-کلی-keyframes)
- [نحوه تعریف مراحل انیمیشن](#نحوه-تعریف-مراحل-انیمیشن)
- [ویژگی‌های Animation](#ویژگیهای-animation)
- [مثال‌های کاربردی](#مثالهای-کاربردی)
  - [1. انیمیشن حرکت از چپ به راست](#1-انیمیشن-حرکت-از-چپ-به-راست)
  - [2. انیمیشن محو شدن](#2-انیمیشن-محو-شدن-fade-in)
  - [3. انیمیشن بزرگ و کوچک شدن](#3-انیمیشن-بزرگ-و-کوچک-شدن)
  - [4. انیمیشن چرخش](#4-انیمیشن-چرخش)
  - [5. انیمیشن پرش](#5-انیمیشن-پرش)
  - [6. انیمیشن لرزش](#6-انیمیشن-لرزش)
  - [7. انیمیشن بارگذاری](#7-انیمیشن-بارگذاری-loading)
  - [8. انیمیشن تایپ شدن متن](#8-انیمیشن-تایپ-شدن-متن)
  - [9. انیمیشن ضربان قلب](#9-انیمیشن-ضربان-قلب)
  - [10. انیمیشن ورود کارت](#10-انیمیشن-ورود-کارت)
- [ترکیب چند انیمیشن](#ترکیب-چند-انیمیشن)
- [تفاوت Animation و Transition](#تفاوت-animation-و-transition)
- [نکات مهم و کاربردی](#نکات-مهم-و-کاربردی)
- [بهینه‌سازی انیمیشن‌ها](#بهینهسازی-انیمیشنها)
- [دسترسی‌پذیری و کاهش حرکت](#دسترسیپذیری-و-کاهش-حرکت)
- [جمع‌بندی](#جمعبندی)

---

## مقدمه

انیمیشن‌ها یکی از ابزارهای مهم در طراحی رابط کاربری (UI) و تجربه کاربری (UX) هستند.

با استفاده از انیمیشن می‌توانیم عناصر مختلف یک صفحه وب را به حرکت درآوریم، ورود و خروج آن‌ها را جذاب‌تر کنیم و بازخورد بصری مناسبی به کاربران ارائه دهیم.

در CSS روش‌های مختلفی برای ایجاد انیمیشن وجود دارد که یکی از قدرتمندترین آن‌ها استفاده از **@keyframes** است.

با Keyframes می‌توانیم بدون نیاز به JavaScript، مراحل مختلف یک انیمیشن را تعریف کنیم و مشخص کنیم که یک عنصر در طول زمان چه تغییراتی داشته باشد.

## Keyframes چیست؟

`@keyframes` یکی از قابلیت‌های CSS است که برای تعریف مراحل مختلف یک انیمیشن استفاده می‌شود.

به کمک آن می‌توانیم مشخص کنیم که یک عنصر در ابتدا، در میانه و در انتهای انیمیشن چه وضعیتی داشته باشد.

برای مثال، فرض کنید می‌خواهیم یک مربع از سمت چپ صفحه به سمت راست حرکت کند.

می‌توانیم سه مرحله برای آن تعریف کنیم:

1. در ابتدای انیمیشن، مربع در سمت چپ قرار داشته باشد.
2. در میانه انیمیشن، مربع در مرکز قرار بگیرد.
3. در پایان انیمیشن، مربع به سمت راست منتقل شود.

تمام این مراحل با استفاده از CSS قابل انجام هستند.

## ساختار کلی Keyframes

ساختار کلی تعریف Keyframes به شکل زیر است:

```css
@keyframes animation-name {
    from {
        /* وضعیت اولیه */
    }

    to {
        /* وضعیت نهایی */
    }
}
```

در این ساختار:

- `@keyframes`: دستور تعریف انیمیشن است.
- `animation-name`: نام دلخواه انیمیشن است.
- `from`: وضعیت اولیه انیمیشن را مشخص می‌کند.
- `to`: وضعیت نهایی انیمیشن را مشخص می‌کند.

برای استفاده از انیمیشن باید آن را به عنصر موردنظر اختصاص دهیم:

```css
.box {
    animation: move 2s;
}

@keyframes move {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(200px);
    }
}
```

در این مثال، عنصر با کلاس `box` طی ۲ ثانیه به اندازه ۲۰۰ پیکسل به سمت راست حرکت می‌کند.

## نحوه تعریف مراحل انیمیشن

علاوه بر `from` و `to` می‌توانیم از درصدها نیز استفاده کنیم.

درصدها مشخص می‌کنند که در هر بخش از زمان انیمیشن، عنصر چه وضعیتی داشته باشد.

```css
@keyframes move {
    0% {
        transform: translateX(0);
    }

    25% {
        transform: translateX(100px);
    }

    50% {
        transform: translateX(200px);
    }

    75% {
        transform: translateX(300px);
    }

    100% {
        transform: translateX(400px);
    }
}
```

در این مثال:

| درصد | وضعیت |
|---|---|
| 0% | شروع حرکت |
| 25% | طی کردن ۲۵ درصد مسیر |
| 50% | رسیدن به نیمه مسیر |
| 75% | طی کردن ۷۵ درصد مسیر |
| 100% | پایان حرکت |

**نکته:** استفاده از درصدها این امکان را می‌دهد که انیمیشن‌های پیچیده‌تر و چندمرحله‌ای ایجاد کنیم.

---

## ویژگی‌های Animation

برای کنترل انیمیشن‌ها، CSS ویژگی‌های مختلفی در اختیار ما قرار می‌دهد.

### 1. animation-name

نام انیمیشنی را مشخص می‌کند که باید روی عنصر اجرا شود.

```css
.box {
    animation-name: move;
}
```

### 2. animation-duration

مدت زمان اجرای یک چرخه انیمیشن را مشخص می‌کند.

```css
.box {
    animation-duration: 2s;
}
```

مقادیر قابل استفاده:

- `1s`: یک ثانیه
- `2s`: دو ثانیه
- `500ms`: نیم ثانیه

### 3. animation-timing-function

سرعت تغییرات انیمیشن را در طول زمان کنترل می‌کند.

```css
.box {
    animation-timing-function: ease;
}
```

مقادیر مهم:

| مقدار | توضیح |
|---|---|
| `linear` | سرعت ثابت در تمام مدت |
| `ease` | شروع و پایان آرام |
| `ease-in` | شروع آرام و پایان سریع |
| `ease-out` | شروع سریع و پایان آرام |
| `ease-in-out` | شروع و پایان آرام |
| `cubic-bezier()` | کنترل دقیق منحنی سرعت |

مثال:

```css
.box {
    animation: move 2s ease-in-out;
}
```

### 4. animation-delay

مدت زمان انتظار قبل از شروع انیمیشن را مشخص می‌کند.

```css
.box {
    animation-delay: 1s;
}
```

در این مثال انیمیشن پس از یک ثانیه شروع می‌شود.

### 5. animation-iteration-count

تعداد دفعات اجرای انیمیشن را مشخص می‌کند.

```css
.box {
    animation-iteration-count: 3;
}
```

مقادیر:

- `1`: یک بار اجرا
- `3`: سه بار اجرا
- `infinite`: اجرای نامحدود

### 6. animation-direction

جهت اجرای انیمیشن را مشخص می‌کند.

```css
.box {
    animation-direction: alternate;
}
```

مقادیر:

| مقدار | توضیح |
|---|---|
| `normal` | اجرای عادی از ابتدا به انتها |
| `reverse` | اجرای معکوس |
| `alternate` | اجرای رفت و برگشتی |
| `alternate-reverse` | شروع از انتها و اجرای رفت و برگشتی |

### 7. animation-fill-mode

مشخص می‌کند که عنصر قبل یا بعد از اجرای انیمیشن چه وضعیتی داشته باشد.

```css
.box {
    animation-fill-mode: forwards;
}
```

مقادیر:

| مقدار | توضیح |
|---|---|
| `none` | عدم حفظ وضعیت انیمیشن |
| `forwards` | حفظ وضعیت مرحله پایانی |
| `backwards` | اعمال وضعیت ابتدایی انیمیشن در زمان تأخیر |
| `both` | ترکیب forwards و backwards |

### 8. animation-play-state

برای متوقف کردن یا ادامه دادن انیمیشن استفاده می‌شود.

```css
.box {
    animation-play-state: paused;
}
```

مقادیر:

- `running`: اجرای انیمیشن
- `paused`: توقف انیمیشن

### 9. animation

می‌توانیم تمام ویژگی‌های اصلی انیمیشن را در یک دستور خلاصه کنیم.

```css
.box {
    animation: move 2s ease-in-out 1s infinite alternate;
}
```

ترتیب مقادیر در این مثال:

1. نام انیمیشن: `move`
2. مدت زمان: `2s`
3. نوع سرعت: `ease-in-out`
4. تأخیر: `1s`
5. تعداد اجرا: `infinite`
6. جهت: `alternate`

---

## مثال‌های کاربردی

در این بخش چند انیمیشن کاربردی و پرکاربرد را بررسی می‌کنیم.

### 1. انیمیشن حرکت از چپ به راست

در این مثال یک مربع به سمت راست حرکت می‌کند.

**HTML:**

```html
<div class="box"></div>
```

**CSS:**

```css
.box {
    width: 100px;
    height: 100px;
    background-color: #3498db;

    animation: moveRight 2s ease-in-out infinite alternate;
}

@keyframes moveRight {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(200px);
    }
}
```

**توضیح:**

- مربع در ابتدا در موقعیت اولیه قرار دارد.
- با اجرای انیمیشن به سمت راست حرکت می‌کند.
- به دلیل استفاده از `alternate` مجدداً به موقعیت اولیه بازمی‌گردد.
- انیمیشن به‌صورت نامحدود تکرار می‌شود.

### 2. انیمیشن محو شدن (Fade In)

این انیمیشن برای نمایش تدریجی عناصر در صفحه کاربرد دارد.

**HTML:**

```html
<div class="fade-box">
    Welcome!
</div>
```

**CSS:**

```css
.fade-box {
    width: 200px;
    padding: 30px;
    background-color: #2ecc71;
    color: white;
    text-align: center;

    animation: fadeIn 2s ease forwards;
}

@keyframes fadeIn {
    from {
        opacity: 0;
    }

    to {
        opacity: 1;
    }
}
```

**توضیح:**

- `opacity: 0` عنصر را نامرئی می‌کند.
- `opacity: 1` عنصر را کاملاً قابل مشاهده می‌کند.
- `forwards` باعث می‌شود عنصر پس از پایان انیمیشن قابل مشاهده باقی بماند.

### 3. انیمیشن بزرگ و کوچک شدن

این انیمیشن برای ایجاد جلوه‌های جذاب روی دکمه‌ها و آیکون‌ها مناسب است.

**HTML:**

```html
<div class="scale-box"></div>
```

**CSS:**

```css
.scale-box {
    width: 100px;
    height: 100px;
    background-color: #9b59b6;

    animation: scaleAnimation 1.5s ease-in-out infinite alternate;
}

@keyframes scaleAnimation {
    from {
        transform: scale(1);
    }

    to {
        transform: scale(1.5);
    }
}
```

**توضیح:**

تابع `scale()` اندازه عنصر را تغییر می‌دهد.

- `scale(1)`: اندازه اصلی
- `scale(1.5)`: بزرگ شدن تا ۱.۵ برابر

### 4. انیمیشن چرخش

برای چرخاندن عناصر می‌توانیم از `rotate()` استفاده کنیم.

**HTML:**

```html
<div class="rotate-box"></div>
```

**CSS:**

```css
.rotate-box {
    width: 100px;
    height: 100px;
    background-color: #e74c3c;

    animation: rotateAnimation 2s linear infinite;
}

@keyframes rotateAnimation {
    from {
        transform: rotate(0deg);
    }

    to {
        transform: rotate(360deg);
    }
}
```

**توضیح:**

- `rotate(0deg)`: زاویه اولیه
- `rotate(360deg)`: یک دور چرخش کامل
- `linear`: سرعت چرخش را ثابت نگه می‌دارد.
- `infinite`: چرخش را نامحدود تکرار می‌کند.

### 5. انیمیشن پرش

برای ایجاد حرکت پرش می‌توانیم از `translateY()` استفاده کنیم.

**HTML:**

```html
<div class="bounce-box"></div>
```

**CSS:**

```css
.bounce-box {
    width: 80px;
    height: 80px;
    background-color: #f39c12;
    border-radius: 50%;

    animation: bounce 1s ease-in-out infinite;
}

@keyframes bounce {
    0% {
        transform: translateY(0);
    }

    50% {
        transform: translateY(-100px);
    }

    100% {
        transform: translateY(0);
    }
}
```

**توضیح:**

- در ابتدا عنصر در موقعیت اصلی قرار دارد.
- در ۵۰ درصد انیمیشن به سمت بالا حرکت می‌کند.
- در پایان به موقعیت اولیه برمی‌گردد.

### 6. انیمیشن لرزش

این انیمیشن برای نمایش خطا، هشدار یا بازخورد بصری استفاده می‌شود.

**HTML:**

```html
<div class="shake-box">
    Error!
</div>
```

**CSS:**

```css
.shake-box {
    width: 150px;
    padding: 20px;
    background-color: #e74c3c;
    color: white;
    text-align: center;

    animation: shake 0.5s ease-in-out;
}

@keyframes shake {
    0%, 100% {
        transform: translateX(0);
    }

    20%, 60% {
        transform: translateX(-10px);
    }

    40%, 80% {
        transform: translateX(10px);
    }
}
```

**توضیح:**

در این انیمیشن عنصر به‌صورت متناوب به چپ و راست حرکت می‌کند و یک حالت لرزش ایجاد می‌شود.

### 7. انیمیشن بارگذاری (Loading)

یکی از کاربردهای رایج Keyframes ساخت لودرهای ساده است.

**HTML:**

```html
<div class="loader"></div>
```

**CSS:**

```css
.loader {
    width: 50px;
    height: 50px;

    border: 5px solid #ddd;
    border-top-color: #3498db;
    border-radius: 50%;

    animation: loading 1s linear infinite;
}

@keyframes loading {
    to {
        transform: rotate(360deg);
    }
}
```

**توضیح:**

- با استفاده از `border-radius: 50%` یک دایره ایجاد می‌کنیم.
- رنگ قسمت بالایی حاشیه را متفاوت قرار می‌دهیم.
- با چرخش مداوم دایره، افکت Loading ایجاد می‌شود.

### 8. انیمیشن تایپ شدن متن

با استفاده از Keyframes می‌توانیم افکت تایپ شدن متن را نیز ایجاد کنیم.

**HTML:**

```html
<div class="typing">
    Hello World!
</div>
```

**CSS:**

```css
.typing {
    width: 0;
    overflow: hidden;
    white-space: nowrap;

    border-right: 3px solid black;

    font-size: 24px;

    animation:
        typing 3s steps(12) forwards,
        blink 0.7s step-end infinite;
}

@keyframes typing {
    from {
        width: 0;
    }

    to {
        width: 12ch;
    }
}

@keyframes blink {
    50% {
        border-color: transparent;
    }
}
```

**توضیح:**

- `overflow: hidden` قسمت‌های خارج از محدوده را مخفی می‌کند.
- `white-space: nowrap` مانع شکستن متن به خط جدید می‌شود.
- `steps(12)` حرکت را به ۱۲ مرحله تقسیم می‌کند.
- `ch` واحدی تقریبی بر اساس عرض کاراکتر صفر در فونت فعلی است.
- انیمیشن دوم باعث چشمک زدن نشانگر تایپ می‌شود.

### 9. انیمیشن ضربان قلب

برای ساخت افکت ضربان قلب می‌توانیم از `scale()` استفاده کنیم.

**HTML:**

```html
<div class="heart">❤️</div>
```

**CSS:**

```css
.heart {
    font-size: 60px;

    animation: heartbeat 1s ease-in-out infinite;
}

@keyframes heartbeat {
    0%, 100% {
        transform: scale(1);
    }

    25% {
        transform: scale(1.2);
    }

    50% {
        transform: scale(1);
    }

    75% {
        transform: scale(1.3);
    }
}
```

**توضیح:**

عنصر در چند مرحله بزرگ و کوچک می‌شود و جلوه‌ای مشابه ضربان قلب ایجاد می‌کند.

### 10. انیمیشن ورود کارت

این انیمیشن برای نمایش کارت‌ها، بخش‌های محتوا و عناصر مختلف صفحه کاربرد زیادی دارد.

**HTML:**

```html
<div class="card">
    <h2>Welcome</h2>
    <p>This is an animated card.</p>
</div>
```

**CSS:**

```css
.card {
    width: 250px;
    padding: 25px;

    background-color: white;
    border-radius: 12px;

    box-shadow: 0 5px 20px rgba(0, 0, 0, 0.1);

    opacity: 0;

    animation: cardEntry 1s ease forwards;
}

@keyframes cardEntry {
    from {
        opacity: 0;
        transform: translateY(50px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}
```

**توضیح:**

در ابتدا کارت نامرئی و کمی پایین‌تر از موقعیت اصلی قرار دارد.

با اجرای انیمیشن، کارت به سمت بالا حرکت می‌کند و هم‌زمان ظاهر می‌شود.

---

## ترکیب چند انیمیشن

یکی از قابلیت‌های جذاب CSS این است که می‌توانیم چند انیمیشن را هم‌زمان روی یک عنصر اجرا کنیم.

برای این کار نام انیمیشن‌ها را با کاما از یکدیگر جدا می‌کنیم.

```css
.box {
    animation:
        move 2s ease-in-out infinite alternate,
        rotate 3s linear infinite;
}

@keyframes move {
    from {
        transform: translateX(0);
    }

    to {
        transform: translateX(200px);
    }
}

@keyframes rotate {
    from {
        rotate: 0deg;
    }

    to {
        rotate: 360deg;
    }
}
```

در این مثال:

- انیمیشن `move` عنصر را جابه‌جا می‌کند.
- انیمیشن `rotate` عنصر را می‌چرخاند.

**نکته مهم:** در این مثال برای جلوگیری از تداخل، از ویژگی مستقل `rotate` استفاده شده است. اگر در هر دو انیمیشن ویژگی `transform` را تعریف کنیم، ممکن است یکی از انیمیشن‌ها تغییرات دیگری را بازنویسی کند.

---

## تفاوت Animation و Transition

هر دو قابلیت برای ایجاد تغییرات تدریجی در CSS استفاده می‌شوند، اما کاربرد آن‌ها متفاوت است.

| ویژگی | Transition | Animation |
|---|---|---|
| تعریف مراحل مختلف | محدود به حالت ابتدا و انتها | امکان تعریف چندین مرحله |
| نیاز به رویداد آغازگر | معمولاً نیازمند تغییر یک وضعیت | می‌تواند خودکار اجرا شود |
| تکرار نامحدود | ندارد | با infinite امکان‌پذیر است |
| کنترل جهت حرکت | محدود | دارای چندین حالت |
| تعریف Keyframes | ندارد | دارد |

### مثال Transition

```css
.button {
    background-color: blue;
    transition: background-color 0.5s ease;
}

.button:hover {
    background-color: red;
}
```

در این مثال، با قرار گرفتن نشانگر ماوس روی دکمه، رنگ آن به‌تدریج تغییر می‌کند.

### مثال Animation

```css
.box {
    animation: colorChange 3s infinite alternate;
}

@keyframes colorChange {
    0% {
        background-color: red;
    }

    50% {
        background-color: blue;
    }

    100% {
        background-color: green;
    }
}
```

در این مثال، تغییر رنگ به‌صورت خودکار و بدون نیاز به Hover انجام می‌شود.

**چه زمانی از هرکدام استفاده کنیم؟**

- برای تغییرات ساده هنگام Hover یا Focus از Transition استفاده کنید.
- برای انیمیشن‌های چندمرحله‌ای، خودکار و تکرارشونده از Keyframes استفاده کنید.

---

## نکات مهم و کاربردی

### 1. انتخاب نام مناسب برای انیمیشن

بهتر است نام انیمیشن‌ها متناسب با عملکرد آن‌ها باشد.

نام‌های مناسب:

```css
@keyframes fadeIn {}
@keyframes slideUp {}
@keyframes bounce {}
@keyframes rotate {}
@keyframes loading {}
```

### 2. استفاده از درصدها برای کنترل دقیق‌تر

اگر انیمیشن شما چندین مرحله دارد، استفاده از درصدها کنترل بیشتری در اختیارتان قرار می‌دهد.

### 3. استفاده از transform

برای جابه‌جایی، چرخش و تغییر اندازه عناصر بهتر است از `transform` استفاده کنید.

توابع مهم:

```css
transform: translateX(100px);
transform: translateY(50px);
transform: scale(1.5);
transform: rotate(45deg);
```

### 4. استفاده از opacity

برای نمایش و مخفی کردن تدریجی عناصر، `opacity` گزینه مناسبی است.

```css
opacity: 0;
opacity: 1;
```

### 5. جلوگیری از انیمیشن‌های بیش از حد

استفاده زیاد از انیمیشن می‌تواند باعث شلوغ شدن رابط کاربری و کاهش تمرکز کاربران شود.

بهتر است انیمیشن‌ها هدفمند و متناسب با نیاز صفحه باشند.

---

## بهینه‌سازی انیمیشن‌ها

برای داشتن انیمیشن‌های روان و عملکرد بهتر صفحه، رعایت چند نکته مهم ضروری است.

### استفاده از transform و opacity

در بسیاری از موارد، انیمیشن دادن به ویژگی‌های زیر عملکرد مناسبی دارد:

- `transform`
- `opacity`

این ویژگی‌ها معمولاً نسبت به تغییر ویژگی‌هایی مانند `width`، `height`، `top` و `left` هزینه رندر کمتری دارند.

### استفاده نکردن بی‌دلیل از will-change

ویژگی `will-change` می‌تواند به مرورگر اعلام کند که یک ویژگی احتمالاً تغییر خواهد کرد.

```css
.box {
    will-change: transform;
}
```

اما نباید آن را بدون نیاز روی تمام عناصر قرار داد؛ زیرا مصرف منابع را افزایش می‌دهد.

بهتر است فقط در مواقعی استفاده شود که واقعاً به بهبود عملکرد کمک می‌کند.

### پرهیز از انیمیشن دادن به ویژگی‌های سنگین

تغییر مداوم ویژگی‌هایی مانند موارد زیر ممکن است باعث اجرای مجدد Layout یا Paint شود:

```css
width
height
top
left
margin
padding
```

در صورت امکان، برای ایجاد حرکت از `transform` استفاده کنید.

---

## دسترسی‌پذیری و کاهش حرکت

برخی کاربران به دلیل شرایط جسمی یا حساسیت به حرکت، ترجیح می‌دهند انیمیشن‌های کمتری مشاهده کنند.

CSS با استفاده از Media Query زیر امکان شناسایی این ترجیح را فراهم می‌کند:

```css
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
        scroll-behavior: auto !important;
    }
}
```

این کد باعث کاهش چشمگیر حرکت‌های غیرضروری در رابط کاربری می‌شود.

توجه داشته باشید که در پروژه‌های حساس، بهتر است برای انیمیشن‌های مهم و ضروری، جایگزین بصری مناسبی نیز در نظر بگیرید.

---

## جمع‌بندی

`@keyframes` یکی از ابزارهای قدرتمند CSS برای ایجاد انیمیشن‌های متنوع و کاربردی است.

با استفاده از آن می‌توانیم بدون نیاز به JavaScript، عناصر مختلف صفحه را متحرک کنیم و تجربه کاربری جذاب‌تری ایجاد کنیم.

مهم‌ترین مواردی که در این آموزش یاد گرفتیم:

- تعریف انیمیشن با `@keyframes`
- استفاده از `from` و `to`
- تعریف مراحل مختلف با درصدها
- کنترل زمان و سرعت انیمیشن
- تعیین تعداد دفعات اجرای انیمیشن
- کنترل جهت و وضعیت نهایی انیمیشن
- ساخت انیمیشن‌های حرکتی، چرخشی و محوشونده
- ایجاد Loading، Bounce، Shake و Typing
- اجرای هم‌زمان چند انیمیشن
- تفاوت Animation و Transition
- بهینه‌سازی عملکرد انیمیشن‌ها
- رعایت دسترسی‌پذیری و کاهش حرکت

**نکته پایانی:** برای ساخت انیمیشن‌های ساده و کاربردی در پروژه‌های Front-End، ترکیب `@keyframes` با ویژگی‌های `transform` و `opacity` یکی از بهترین نقطه‌های شروع است.
