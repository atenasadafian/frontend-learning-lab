# چیدمان مدرن و مقیاس‌پذیر با Flexbox در CSS

## فهرست مطالب

1. [مقدمه‌ای بر Flexbox](#1-مقدمه‌ای-بر-flexbox)
2. [مفاهیم اصلی Flexbox](#2-مفاهیم-اصلی-flexbox)
3. [فعال‌سازی Flexbox با display](#3-فعال‌سازی-flexbox-با-display)
4. [محور اصلی و محور متقاطع](#4-محور-اصلی-و-محور-متقاطع)
5. [جهت چیدمان با flex-direction](#5-جهت-چیدمان-با-flex-direction)
6. [شکستن عناصر به چند خط با flex-wrap](#6-شکستن-عناصر-به-چند-خط-با-flex-wrap)
7. [ترکیب جهت و شکست خطوط با flex-flow](#7-ترکیب-جهت-و-شکست-خطوط-با-flex-flow)
8. [تراز کردن عناصر در محور اصلی با justify-content](#8-تراز-کردن-عناصر-در-محور-اصلی-با-justify-content)
9. [تراز کردن عناصر در محور متقاطع با align-items](#9-تراز-کردن-عناصر-در-محور-متقاطع-با-align-items)
10. [تراز کردن چند خط با align-content](#10-تراز-کردن-چند-خط-با-align-content)
11. [تراز کردن یک عنصر به‌صورت مستقل با align-self](#11-تراز-کردن-یک-عنصر-به‌صورت-مستقل-با-align-self)
12. [فاصله‌گذاری با gap](#12-فاصلهگذاری-با-gap)
13. [ویژگی‌های مربوط به اندازه و رشد عناصر](#13-ویژگیهای-مربوط-به-اندازه-و-رشد-عناصر)
14. [flex-grow](#14-flex-grow)
15. [flex-shrink](#15-flex-shrink)
16. [flex-basis](#16-flex-basis)
17. [ویژگی ترکیبی flex](#17-ویژگی-ترکیبی-flex)
18. [تغییر ترتیب عناصر با order](#18-تغییر-ترتیب-عناصر-با-order)
19. [تفاوت Flexbox با Grid](#19-تفاوت-flexbox-با-grid)
20. [طراحی واکنش‌گرا با Flexbox](#20-طراحی-واکنشگرا-با-flexbox)
21. [الگوهای کاربردی Flexbox](#21-الگوهای-کاربردی-flexbox)
22. [اشتباهات رایج در Flexbox](#22-اشتباهات-رایج-در-flexbox)
23. [نکات حرفه‌ای و بهترین روش‌ها](#23-نکات-حرفهای-و-بهترین-روشها)
24. [جمع‌بندی](#24-جمعبندی)

---

## 1. مقدمه‌ای بر Flexbox

**Flexbox** مخفف Flexible Box Layout است و یکی از سیستم‌های مدرن چیدمان در CSS محسوب می‌شود.

Flexbox برای مدیریت چیدمان عناصر در یک بُعد طراحی شده است؛ یعنی می‌تواند عناصر را در یک ردیف یا یک ستون مرتب کند.

با Flexbox می‌توانیم:

- عناصر را به‌صورت افقی یا عمودی مرتب کنیم.
- عناصر را در مرکز والد قرار دهیم.
- فاصله بین عناصر را مدیریت کنیم.
- فضای خالی را بین عناصر توزیع کنیم.
- اندازه عناصر را متناسب با فضای موجود تغییر دهیم.
- عناصر را در چند خط قرار دهیم.
- ترتیب نمایشی عناصر را تغییر دهیم.
- چیدمان‌های واکنش‌گرا ایجاد کنیم.

### چرا Flexbox به وجود آمد؟

قبل از معرفی Flexbox، توسعه‌دهندگان برای ایجاد چیدمان‌های پیچیده از روش‌هایی مانند موارد زیر استفاده می‌کردند:

- `float`
- `inline-block`
- `position`
- `table`

این روش‌ها محدودیت‌های زیادی داشتند؛ مخصوصاً زمانی که نیاز به تراز عمودی، توزیع فضای خالی یا طراحی واکنش‌گرا داشتیم.

Flexbox بسیاری از این مشکلات را با یک مدل چیدمان ساده‌تر و قدرتمندتر حل کرد.

### یک مثال ساده

HTML:

```html
<div class="container">
    <div class="item">Item 1</div>
    <div class="item">Item 2</div>
    <div class="item">Item 3</div>
</div>
```

CSS:

```css
.container {
    display: flex;
    gap: 20px;
}

.item {
    background-color: steelblue;
    color: white;
    padding: 20px;
}
```

در این مثال، سه عنصر به‌صورت افقی کنار یکدیگر قرار می‌گیرند.

بدون Flexbox، عناصر `div` به‌صورت پیش‌فرض زیر یکدیگر قرار می‌گرفتند.

---

## 2. مفاهیم اصلی Flexbox

Flexbox از دو بخش اصلی تشکیل شده است:

1. Flex Container
2. Flex Items

### 2.1. Flex Container

عنصری است که ویژگی زیر روی آن تعریف می‌شود:

```css
display: flex;
```

این عنصر والد یا Container نامیده می‌شود.

### 2.2. Flex Items

عناصر فرزند مستقیم Flex Container هستند.

مثال:

```html
<div class="container">
    <div>One</div>
    <div>Two</div>
    <div>Three</div>
</div>
```

در این ساختار:

- `container` یک Flex Container است.
- سه عنصر `div` داخل آن Flex Item هستند.

```css
.container {
    display: flex;
}
```

نکته مهم:

فقط فرزندان مستقیم یک Flex Container به Flex Item تبدیل می‌شوند.

مثال:

```html
<div class="container">
    <div class="item">
        <span>Text</span>
    </div>
</div>
```

در این ساختار:

- `item` یک Flex Item است.
- `span` مستقیماً Flex Item نیست.
- برای تبدیل فرزندان داخلی به Flex Item باید روی والد مستقیم آن‌ها نیز `display: flex` تعریف شود.

### 2.3. ویژگی‌های Flex Container و Flex Item

ویژگی‌های Flexbox به دو گروه تقسیم می‌شوند.

| Flex Container | Flex Item |
|---|---|
| `flex-direction` | `flex-grow` |
| `flex-wrap` | `flex-shrink` |
| `flex-flow` | `flex-basis` |
| `justify-content` | `flex` |
| `align-items` | `align-self` |
| `align-content` | `order` |
| `gap` | `margin` |

---

## 3. فعال‌سازی Flexbox با display

برای فعال کردن Flexbox از ویژگی `display` استفاده می‌کنیم.

### display: flex

```css
.container {
    display: flex;
}
```

عنصر به یک Flex Container از نوع Block تبدیل می‌شود.

یعنی:

- خودش مانند یک عنصر Block رفتار می‌کند.
- فرزندان مستقیم آن وارد مدل Flexbox می‌شوند.

### display: inline-flex

```css
.container {
    display: inline-flex;
}
```

این مقدار نیز Flexbox را فعال می‌کند، اما خود Container مانند یک عنصر Inline در جریان صفحه قرار می‌گیرد.

### تفاوت flex و inline-flex

```css
.container-1 {
    display: flex;
}

.container-2 {
    display: inline-flex;
}
```

| ویژگی | flex | inline-flex |
|---|---|---|
| رفتار بیرونی | Block | Inline-level |
| اشغال عرض | معمولاً تمام عرض موجود | متناسب با محتوا و محدودیت‌ها |
| قابلیت Flexbox | دارد | دارد |
| رفتار فرزندان | Flex Items | Flex Items |

نکته:

تفاوت `flex` و `inline-flex` در رفتار بیرونی خود Container است، نه در نحوه چیدمان فرزندان.

---

## 4. محور اصلی و محور متقاطع

یکی از مهم‌ترین مفاهیم Flexbox شناخت دو محور اصلی است.

Flexbox بر اساس دو محور کار می‌کند:

1. Main Axis
2. Cross Axis

### 4.1. Main Axis

محوری است که عناصر Flex روی آن مرتب می‌شوند.

این محور توسط ویژگی `flex-direction` مشخص می‌شود.

### 4.2. Cross Axis

محوری است که عمود بر محور اصلی قرار دارد.

برای مثال:

اگر عناصر در یک ردیف قرار بگیرند:

- Main Axis افقی است.
- Cross Axis عمودی است.

اگر عناصر در یک ستون قرار بگیرند:

- Main Axis عمودی است.
- Cross Axis افقی است.

### تصویر ذهنی

در حالت `row`:

```text
Cross Axis
    |
    v

+---------+---------+---------+
| Item 1  | Item 2  | Item 3  |
+---------+---------+---------+

--------------------------------> Main Axis
```

در حالت `column`:

```text
       Main Axis
           |
           v
      +---------+
      | Item 1  |
      +---------+
      | Item 2  | ----> Cross Axis
      +---------+
      | Item 3  |
      +---------+
```

نکته بسیار مهم:

ویژگی‌های `justify-content` و `align-items` بر اساس محورهای Flexbox کار می‌کنند، نه بر اساس افقی یا عمودی بودن ثابت.

---

## 5. جهت چیدمان با flex-direction

ویژگی `flex-direction` جهت قرارگیری عناصر را مشخص می‌کند.

چهار مقدار اصلی دارد:

- `row`
- `row-reverse`
- `column`
- `column-reverse`

### 5.1. row

مقدار پیش‌فرض است.

```css
.container {
    display: flex;
    flex-direction: row;
}
```

عناصر در یک ردیف قرار می‌گیرند.

```text
[ 1 ] [ 2 ] [ 3 ] [ 4 ]
```

در جهت نوشتار معمول LTR، ترتیب از چپ به راست است.

### 5.2. row-reverse

```css
.container {
    display: flex;
    flex-direction: row-reverse;
}
```

جهت محور اصلی معکوس می‌شود.

```text
[ 4 ] [ 3 ] [ 2 ] [ 1 ]
```

در جهت LTR، عناصر از سمت راست چیده می‌شوند.

### 5.3. column

```css
.container {
    display: flex;
    flex-direction: column;
}
```

عناصر به‌صورت عمودی زیر یکدیگر قرار می‌گیرند.

```text
[ 1 ]

[ 2 ]

[ 3 ]

[ 4 ]
```

### 5.4. column-reverse

```css
.container {
    display: flex;
    flex-direction: column-reverse;
}
```

ترتیب محور اصلی معکوس می‌شود.

```text
[ 4 ]

[ 3 ]

[ 2 ]

[ 1 ]
```

### مثال عملی

```html
<div class="container">
    <div>One</div>
    <div>Two</div>
    <div>Three</div>
</div>
```

```css
.container {
    display: flex;
    flex-direction: column;
    gap: 10px;
}

.container > div {
    padding: 20px;
    background-color: lightblue;
}
```

---

## 6. شکستن عناصر به چند خط با flex-wrap

به‌صورت پیش‌فرض Flexbox تلاش می‌کند تمام عناصر را در یک خط نگه دارد.

ویژگی `flex-wrap` مشخص می‌کند در صورت کمبود فضا، عناصر به خط بعدی منتقل شوند یا خیر.

سه مقدار اصلی دارد:

- `nowrap`
- `wrap`
- `wrap-reverse`

### 6.1. nowrap

مقدار پیش‌فرض است.

```css
.container {
    display: flex;
    flex-wrap: nowrap;
}
```

تمام عناصر در یک خط باقی می‌مانند.

اگر فضا کافی نباشد، ممکن است عناصر کوچک شوند یا از فضای مورد انتظار خارج شوند.

### 6.2. wrap

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

اگر فضای کافی وجود نداشته باشد، عناصر به خط بعدی منتقل می‌شوند.

مثال:

```html
<div class="container">
    <div class="item">1</div>
    <div class="item">2</div>
    <div class="item">3</div>
    <div class="item">4</div>
    <div class="item">5</div>
    <div class="item">6</div>
</div>
```

```css
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
}

.item {
    flex: 1 1 200px;
    padding: 30px;
    background: lightblue;
}
```

در این مثال، عناصر تلاش می‌کنند حداقل فضای مناسبی در اختیار داشته باشند و در صورت نیاز به خط بعدی منتقل شوند.

### 6.3. wrap-reverse

```css
.container {
    display: flex;
    flex-wrap: wrap-reverse;
}
```

خطوط Flex در جهت مخالف محور متقاطع قرار می‌گیرند.

نکته:

`wrap-reverse` ترتیب عناصر را مانند `row-reverse` معکوس نمی‌کند؛ بلکه جهت قرارگیری خطوط را در محور متقاطع تغییر می‌دهد.

---

## 7. ترکیب جهت و شکست خطوط با flex-flow

ویژگی `flex-flow` ترکیبی از دو ویژگی زیر است:

- `flex-direction`
- `flex-wrap`

مثال:

```css
.container {
    display: flex;
    flex-flow: row wrap;
}
```

این کد معادل کد زیر است:

```css
.container {
    display: flex;
    flex-direction: row;
    flex-wrap: wrap;
}
```

مثال دیگر:

```css
.container {
    display: flex;
    flex-flow: column nowrap;
}
```

استفاده از `flex-flow` باعث کوتاه‌تر شدن کد CSS می‌شود.

---

## 8. تراز کردن عناصر در محور اصلی با justify-content

ویژگی `justify-content` نحوه توزیع و تراز کردن Flex Items را در محور اصلی مشخص می‌کند.

مقادیر پرکاربرد:

- `flex-start`
- `flex-end`
- `center`
- `space-between`
- `space-around`
- `space-evenly`

### 8.1. flex-start

عناصر را در ابتدای محور اصلی قرار می‌دهد.

```css
.container {
    display: flex;
    justify-content: flex-start;
}
```

### 8.2. flex-end

عناصر را در انتهای محور اصلی قرار می‌دهد.

```css
.container {
    display: flex;
    justify-content: flex-end;
}
```

### 8.3. center

عناصر را در مرکز محور اصلی قرار می‌دهد.

```css
.container {
    display: flex;
    justify-content: center;
}
```

### 8.4. space-between

اولین عنصر در ابتدای محور و آخرین عنصر در انتهای محور قرار می‌گیرد.

فضای باقی‌مانده به‌صورت مساوی بین عناصر توزیع می‌شود.

```css
.container {
    display: flex;
    justify-content: space-between;
}
```

```text
[ 1 ]          [ 2 ]          [ 3 ]
```

### 8.5. space-around

برای هر عنصر در دو طرف فضای توزیع‌شده در نظر می‌گیرد.

```css
.container {
    display: flex;
    justify-content: space-around;
}
```

فضای بین دو عنصر مجاور دو برابر فضای ابتدا یا انتهای مجموعه است.

### 8.6. space-evenly

فضای خالی بین عناصر و دو طرف مجموعه را برابر می‌کند.

```css
.container {
    display: flex;
    justify-content: space-evenly;
}
```

### مقایسه مقادیر

| مقدار | رفتار |
|---|---|
| flex-start | شروع محور |
| flex-end | انتهای محور |
| center | مرکز محور |
| space-between | توزیع فضای خالی بین عناصر |
| space-around | فضای اطراف هر عنصر |
| space-evenly | فاصله‌های کاملاً برابر |

نکته:

`justify-content` زمانی فضای خالی قابل توزیع داشته باشد تأثیر قابل مشاهده‌ای خواهد داشت.

---

## 9. تراز کردن عناصر در محور متقاطع با align-items

ویژگی `align-items` نحوه تراز شدن Flex Items را در محور متقاطع مشخص می‌کند.

مقادیر پرکاربرد:

- `stretch`
- `flex-start`
- `flex-end`
- `center`
- `baseline`

### 9.1. stretch

مقدار پیش‌فرض است.

```css
.container {
    display: flex;
    align-items: stretch;
}
```

عناصر در صورت امکان در اندازه محور متقاطع کشیده می‌شوند.

مثلاً در حالت `row`، ارتفاع عناصر می‌تواند تا ارتفاع خط Flex گسترش پیدا کند.

### 9.2. flex-start

```css
.container {
    display: flex;
    align-items: flex-start;
}
```

عناصر در ابتدای محور متقاطع قرار می‌گیرند.

### 9.3. flex-end

```css
.container {
    display: flex;
    align-items: flex-end;
}
```

عناصر در انتهای محور متقاطع قرار می‌گیرند.

### 9.4. center

```css
.container {
    display: flex;
    align-items: center;
}
```

عناصر در مرکز محور متقاطع قرار می‌گیرند.

### 9.5. baseline

```css
.container {
    display: flex;
    align-items: baseline;
}
```

عناصر بر اساس خط مبنای متن خود تراز می‌شوند.

این ویژگی زمانی مفید است که اندازه فونت عناصر متفاوت باشد.

### مثال عملی

```html
<div class="container">
    <div class="item">Small</div>
    <div class="item">Medium</div>
    <div class="item">Large</div>
</div>
```

```css
.container {
    display: flex;
    align-items: center;
    height: 250px;
    gap: 20px;
}

.item {
    padding: 20px;
    background: steelblue;
    color: white;
}
```

تمام عناصر در مرکز عمودی Container قرار می‌گیرند؛ زیرا جهت پیش‌فرض `row` است.

---

## 10. تراز کردن چند خط با align-content

ویژگی `align-content` نحوه توزیع خطوط Flex را در محور متقاطع مشخص می‌کند.

این ویژگی زمانی اهمیت دارد که:

1. مقدار `flex-wrap` برابر `wrap` یا `wrap-reverse` باشد.
2. بیش از یک خط Flex وجود داشته باشد.
3. فضای خالی در محور متقاطع برای توزیع وجود داشته باشد.

مقادیر مهم:

- `flex-start`
- `flex-end`
- `center`
- `space-between`
- `space-around`
- `space-evenly`
- `stretch`

مثال:

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: center;
    height: 500px;
}
```

خطوط Flex در مرکز محور متقاطع قرار می‌گیرند.

### تفاوت align-items و align-content

| ویژگی | کاربرد |
|---|---|
| align-items | تراز کردن عناصر داخل هر خط |
| align-content | توزیع خطوط مختلف Flex |

نکته مهم:

`align-content` روی یک خط Flex تأثیر قابل مشاهده‌ای ندارد.

---

## 11. تراز کردن یک عنصر به‌صورت مستقل با align-self

گاهی لازم است یک عنصر برخلاف سایر عناصر، در موقعیت متفاوتی قرار بگیرد.

برای این کار از `align-self` استفاده می‌کنیم.

مقادیر مهم:

- `auto`
- `stretch`
- `flex-start`
- `flex-end`
- `center`
- `baseline`

مثال:

```html
<div class="container">
    <div class="item">One</div>
    <div class="item special">Two</div>
    <div class="item">Three</div>
</div>
```

```css
.container {
    display: flex;
    align-items: center;
    height: 300px;
}

.item {
    padding: 20px;
    background: lightblue;
}

.special {
    align-self: flex-start;
}
```

در این مثال:

- تمام عناصر در مرکز محور متقاطع قرار می‌گیرند.
- عنصر دوم به ابتدای محور متقاطع منتقل می‌شود.

نکته:

`align-self` ویژگی مخصوص Flex Item است.

---

## 12. فاصله‌گذاری با gap

ویژگی `gap` برای ایجاد فاصله بین Flex Items استفاده می‌شود.

این ویژگی یکی از بهترین روش‌های فاصله‌گذاری در Flexbox است.

مثال:

```css
.container {
    display: flex;
    gap: 20px;
}
```

بین تمام عناصر ۲۰ پیکسل فاصله ایجاد می‌شود.

### row-gap

فاصله بین خطوط را مشخص می‌کند.

```css
.container {
    display: flex;
    flex-wrap: wrap;
    row-gap: 30px;
}
```

### column-gap

فاصله بین ستون‌ها یا عناصر مجاور در امتداد محور افقی را مشخص می‌کند.

```css
.container {
    display: flex;
    column-gap: 20px;
}
```

### استفاده ترکیبی

```css
.container {
    display: flex;
    flex-wrap: wrap;
    row-gap: 30px;
    column-gap: 20px;
}
```

یا:

```css
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 30px 20px;
}
```

در حالت دوم:

- مقدار اول: فاصله بین خطوط
- مقدار دوم: فاصله بین ستون‌ها

### تفاوت gap با margin

| gap | margin |
|---|---|
| روی Container تعریف می‌شود | روی Item تعریف می‌شود |
| فقط فاصله بین عناصر را ایجاد می‌کند | می‌تواند اطراف هر عنصر فاصله ایجاد کند |
| کنترل گروهی فاصله‌ها | کنترل مستقل فاصله‌ها |
| باعث ایجاد فاصله اضافی در لبه‌های بیرونی مجموعه نمی‌شود | ممکن است در لبه‌ها نیز فاصله ایجاد کند |

برای فاصله‌گذاری معمول بین عناصر Flexbox، استفاده از `gap` معمولاً انتخاب مناسب‌تری است.

---

## 13. ویژگی‌های مربوط به اندازه و رشد عناصر

یکی از مهم‌ترین قابلیت‌های Flexbox، مدیریت هوشمند اندازه عناصر است.

سه ویژگی اصلی در این بخش وجود دارند:

1. `flex-grow`
2. `flex-shrink`
3. `flex-basis`

این سه ویژگی تعیین می‌کنند که عناصر چگونه فضای موجود را دریافت کنند یا در صورت کمبود فضا کوچک شوند.

---

## 14. flex-grow

ویژگی `flex-grow` مشخص می‌کند هر عنصر چه سهمی از فضای خالی Container را دریافت کند.

مقدار پیش‌فرض:

```css
flex-grow: 0;
```

یعنی عنصر به‌صورت پیش‌فرض برای پر کردن فضای خالی رشد نمی‌کند.

### مثال ساده

```html
<div class="container">
    <div class="item item-1">One</div>
    <div class="item item-2">Two</div>
    <div class="item item-3">Three</div>
</div>
```

```css
.container {
    display: flex;
    width: 900px;
}

.item {
    flex-basis: 100px;
}

.item-1 {
    flex-grow: 1;
}

.item-2 {
    flex-grow: 1;
}

.item-3 {
    flex-grow: 1;
}
```

هر سه عنصر سهم برابری از فضای خالی دریافت می‌کنند.

### مثال با مقادیر متفاوت

```css
.item-1 {
    flex-grow: 1;
}

.item-2 {
    flex-grow: 2;
}

.item-3 {
    flex-grow: 3;
}
```

فضای خالی به نسبت ۱ به ۲ به ۳ توزیع می‌شود.

مثلاً اگر ۶۰۰ پیکسل فضای خالی وجود داشته باشد:

- عنصر اول: ۱۰۰ پیکسل رشد
- عنصر دوم: ۲۰۰ پیکسل رشد
- عنصر سوم: ۳۰۰ پیکسل رشد

نکته:

مقدار `flex-grow` به‌معنای درصد عرض نیست؛ بلکه نسبت سهم هر عنصر از فضای خالی قابل توزیع است.

---

## 15. flex-shrink

ویژگی `flex-shrink` مشخص می‌کند در صورت کمبود فضا، هر عنصر چه میزان کوچک شود.

مقدار پیش‌فرض:

```css
flex-shrink: 1;
```

یعنی عناصر به‌صورت پیش‌فرض اجازه کوچک شدن دارند.

### مثال

```css
.container {
    display: flex;
    width: 600px;
}

.item {
    flex-basis: 300px;
}

.item-1 {
    flex-shrink: 1;
}

.item-2 {
    flex-shrink: 1;
}

.item-3 {
    flex-shrink: 1;
}
```

مجموع اندازه اولیه عناصر ۹۰۰ پیکسل است، اما Container فقط ۶۰۰ پیکسل عرض دارد.

بنابراین عناصر برای جا شدن در Container کوچک می‌شوند.

### جلوگیری از کوچک شدن

```css
.item {
    flex-shrink: 0;
}
```

با این دستور عنصر اجازه کوچک شدن نخواهد داشت.

مثال:

```css
.sidebar {
    flex-shrink: 0;
    width: 250px;
}
```

این روش برای Sidebarهایی مفید است که نباید کوچک‌تر از اندازه تعیین‌شده شوند.

نکته مهم:

محاسبه کوچک شدن عناصر فقط بر اساس مقدار `flex-shrink` نیست؛ اندازه پایه عناصر نیز در محاسبه وزن کوچک شدن نقش دارد.

---

## 16. flex-basis

ویژگی `flex-basis` اندازه اولیه یک Flex Item را در محور اصلی مشخص می‌کند.

```css
.item {
    flex-basis: 200px;
}
```

در حالت پیش‌فرض `flex-direction: row`، این مقدار به اندازه اولیه در راستای افقی مربوط می‌شود.

در حالت `flex-direction: column`، این مقدار به اندازه اولیه در راستای عمودی مربوط است.

### مقادیر رایج

```css
.item {
    flex-basis: 200px;
}
```

```css
.item {
    flex-basis: 30%;
}
```

```css
.item {
    flex-basis: auto;
}
```

```css
.item {
    flex-basis: 0;
}
```

### تفاوت flex-basis و width

| flex-basis | width |
|---|---|
| اندازه اولیه در محور اصلی | عرض عنصر |
| با تغییر flex-direction معنای محوری آن تغییر می‌کند | همیشه مربوط به عرض است |
| در الگوریتم اندازه‌گیری Flexbox نقش مستقیم دارد | ممکن است تحت تأثیر الگوریتم Flexbox قرار بگیرد |

نکته:

وقتی `flex-basis` مقداری غیر از `auto` داشته باشد، معمولاً به‌عنوان اندازه پایه در محور اصلی استفاده می‌شود و می‌تواند بر `width` یا `height` اثر بگذارد.

---

## 17. ویژگی ترکیبی flex

ویژگی `flex` ترکیبی از سه ویژگی زیر است:

- `flex-grow`
- `flex-shrink`
- `flex-basis`

ساختار کلی:

```css
.item {
    flex: grow shrink basis;
}
```

مثال:

```css
.item {
    flex: 1 1 200px;
}
```

معادل:

```css
.item {
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 200px;
}
```

### مقادیر پرکاربرد

#### flex: 1

```css
.item {
    flex: 1;
}
```

این مقدار باعث می‌شود عنصر فضای موجود را به‌صورت انعطاف‌پذیر دریافت کند.

در تعریف رایج مرورگرها، این مقدار معادل تقریبی زیر است:

```css
.item {
    flex: 1 1 0%;
}
```

#### flex: auto

```css
.item {
    flex: auto;
}
```

معادل:

```css
.item {
    flex: 1 1 auto;
}
```

عنصر بر اساس اندازه اولیه خود رشد یا کوچک می‌شود.

#### flex: none

```css
.item {
    flex: none;
}
```

معادل:

```css
.item {
    flex: 0 0 auto;
}
```

عنصر نه رشد می‌کند و نه کوچک می‌شود.

#### flex: 0 1 auto

```css
.item {
    flex: 0 1 auto;
}
```

اندازه اولیه عنصر بر اساس محتوا یا اندازه‌های دیگر تعیین می‌شود، رشد نمی‌کند اما می‌تواند کوچک شود.

### مقایسه

| مقدار | Grow | Shrink | Basis |
|---|---:|---:|---|
| `flex: 1` | 1 | 1 | 0% |
| `flex: auto` | 1 | 1 | auto |
| `flex: none` | 0 | 0 | auto |
| `flex: 0 1 auto` | 0 | 1 | auto |

---

## 18. تغییر ترتیب عناصر با order

ویژگی `order` ترتیب نمایشی Flex Items را تغییر می‌دهد.

مقدار پیش‌فرض:

```css
order: 0;
```

مثال:

```html
<div class="container">
    <div class="item item-1">One</div>
    <div class="item item-2">Two</div>
    <div class="item item-3">Three</div>
</div>
```

```css
.item-1 {
    order: 3;
}

.item-2 {
    order: 1;
}

.item-3 {
    order: 2;
}
```

ترتیب نمایشی:

```text
Two → Three → One
```

نکات مهم:

- مقدار کمتر زودتر نمایش داده می‌شود.
- مقدار بیشتر دیرتر نمایش داده می‌شود.
- مقادیر منفی نیز مجاز هستند.
- عناصر با مقدار `order` یکسان بر اساس ترتیب منبع HTML مرتب می‌شوند.

نکته مهم دسترس‌پذیری:

ویژگی `order` ترتیب بصری را تغییر می‌دهد، اما ترتیب اصلی HTML و معمولاً ترتیب پیمایش صفحه‌کلید و صفحه‌خوان را تغییر نمی‌دهد.

بنابراین برای تغییر ترتیب معنایی محتوا، بهتر است ترتیب HTML را اصلاح کنیم و صرفاً به `order` وابسته نباشیم.

---

## 19. تفاوت Flexbox با Grid

هر دو فناوری برای ایجاد چیدمان مدرن در CSS استفاده می‌شوند، اما کاربرد یکسانی ندارند.

### Flexbox

برای چیدمان یک‌بعدی مناسب است.

یعنی تمرکز اصلی آن روی یک ردیف یا یک ستون است.

مثال:

- منوی سایت
- نوار ابزار
- چیدمان کارت‌ها
- هدر
- دکمه‌های کنار هم
- تراز کردن محتوا

### CSS Grid

برای چیدمان دوبعدی مناسب است.

یعنی می‌توانیم ردیف‌ها و ستون‌ها را هم‌زمان مدیریت کنیم.

مثال:

- ساختار کلی صفحه
- داشبورد
- گالری تصاویر
- چیدمان پیچیده کارت‌ها
- صفحات چندستونه

### مقایسه

| ویژگی | Flexbox | Grid |
|---|---|---|
| نوع چیدمان | یک‌بعدی | دوبعدی |
| مدیریت ردیف | دارد | دارد |
| مدیریت ستون | دارد | دارد |
| توزیع فضای خالی | دارد | دارد |
| کنترل دقیق ساختار ردیف و ستون | محدودتر | قدرتمندتر |
| مناسب برای کامپوننت‌ها | بسیار مناسب | بسیار مناسب |
| مناسب برای ساختار کلی صفحه | در موارد ساده | بسیار مناسب |

نکته:

Flexbox و Grid رقیب یکدیگر نیستند؛ بلکه می‌توانند در کنار هم استفاده شوند.

مثلاً:

- Grid برای ساختار اصلی صفحه
- Flexbox برای چیدمان داخلی کارت‌ها

---

## 20. طراحی واکنش‌گرا با Flexbox

یکی از مهم‌ترین مزایای Flexbox امکان ساخت چیدمان‌های Responsive است.

با ترکیب Flexbox و Media Query می‌توانیم چیدمان را برای اندازه‌های مختلف صفحه تغییر دهیم.

### مثال اول: تغییر جهت عناصر در موبایل

HTML:

```html
<div class="container">
    <div class="sidebar">Sidebar</div>
    <div class="content">Main Content</div>
</div>
```

CSS:

```css
.container {
    display: flex;
    flex-direction: row;
    gap: 20px;
}

.sidebar {
    flex: 0 0 250px;
}

.content {
    flex: 1;
}

@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }

    .sidebar {
        flex-basis: auto;
    }
}
```

در دسکتاپ:

```text
+----------+----------------------+
| Sidebar  | Main Content         |
|          |                      |
+----------+----------------------+
```

در موبایل:

```text
+----------------------+
| Sidebar              |
+----------------------+
| Main Content         |
|                      |
+----------------------+
```

### مثال دوم: کارت‌های واکنش‌گرا

HTML:

```html
<div class="cards">
    <article class="card">Card 1</article>
    <article class="card">Card 2</article>
    <article class="card">Card 3</article>
    <article class="card">Card 4</article>
</div>
```

CSS:

```css
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 250px;
    padding: 20px;
    background: #eee;
    border-radius: 10px;
}
```

در این مثال:

- کارت‌ها تلاش می‌کنند حداقل اندازه پایه مناسبی داشته باشند.
- اگر فضای افقی کافی باشد، کنار یکدیگر قرار می‌گیرند.
- اگر فضای کافی وجود نداشته باشد، به خط بعدی منتقل می‌شوند.
- فضای خالی هر خط بین کارت‌ها توزیع می‌شود.

این روش برای ایجاد کارت‌های واکنش‌گرا بدون نیاز به Media Query بسیار کاربردی است.

### مثال سوم: استفاده از Media Query برای کنترل دقیق‌تر

```css
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 100%;
}

@media (min-width: 600px) {
    .card {
        flex-basis: calc(50% - 10px);
    }
}

@media (min-width: 900px) {
    .card {
        flex-basis: calc(33.333% - 14px);
    }
}
```

در این روش:

- موبایل: یک کارت در هر ردیف
- تبلت: دو کارت در هر ردیف
- دسکتاپ: سه کارت در هر ردیف

---

## 21. الگوهای کاربردی Flexbox

در این بخش چند الگوی مهم و پرکاربرد را بررسی می‌کنیم.

### 21.1. قرار دادن یک عنصر در مرکز صفحه

یکی از کاربردهای معروف Flexbox، وسط‌چین کردن افقی و عمودی است.

HTML:

```html
<div class="container">
    <div class="box">Hello World</div>
</div>
```

CSS:

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}

.box {
    padding: 30px;
    background: steelblue;
    color: white;
}
```

توضیح:

- `justify-content: center` عنصر را در مرکز محور اصلی قرار می‌دهد.
- `align-items: center` عنصر را در مرکز محور متقاطع قرار می‌دهد.
- `min-height: 100vh` حداقل ارتفاع Container را برابر ارتفاع صفحه می‌کند.

### 21.2. ساخت Navbar

HTML:

```html
<header class="navbar">
    <div class="logo">MySite</div>

    <nav class="menu">
        <a href="#">Home</a>
        <a href="#">About</a>
        <a href="#">Services</a>
        <a href="#">Contact</a>
    </nav>

    <button class="login">Login</button>
</header>
```

CSS:

```css
.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 15px 30px;
    background: #222;
    color: white;
}

.menu {
    display: flex;
    gap: 20px;
}

.menu a {
    color: white;
    text-decoration: none;
}

.login {
    padding: 10px 20px;
}
```

در این مثال:

- لوگو در ابتدای Navbar قرار می‌گیرد.
- منو در بخش میانی قرار می‌گیرد.
- دکمه ورود در انتهای Navbar قرار می‌گیرد.

### 21.3. ساخت Sidebar و Main Content

HTML:

```html
<div class="layout">
    <aside class="sidebar">
        Sidebar
    </aside>

    <main class="main">
        Main Content
    </main>
</div>
```

CSS:

```css
.layout {
    display: flex;
    min-height: 100vh;
    gap: 20px;
}

.sidebar {
    flex: 0 0 250px;
    background: #ddd;
}

.main {
    flex: 1;
    background: #f5f5f5;
}
```

توضیح:

- Sidebar اندازه ثابت ۲۵۰ پیکسل دارد.
- بخش اصلی تمام فضای باقی‌مانده را می‌گیرد.
- `flex-shrink: 0` در تعریف `flex: 0 0 250px` از کوچک شدن Sidebar جلوگیری می‌کند.

### 21.4. ساخت Footer چسبیده به پایین صفحه

هدف این است که Footer در صفحات کوتاه در پایین صفحه قرار بگیرد و در صفحات بلند بعد از محتوا نمایش داده شود.

HTML:

```html
<div class="page">
    <header>Header</header>

    <main class="content">
        Main Content
    </main>

    <footer>Footer</footer>
</div>
```

CSS:

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
}

.page {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
}

.content {
    flex: 1;
}

footer {
    padding: 20px;
    background: #222;
    color: white;
}
```

توضیح:

- Container به شکل ستونی طراحی شده است.
- `min-height: 100vh` حداقل ارتفاع صفحه را ایجاد می‌کند.
- `flex: 1` باعث می‌شود بخش اصلی فضای باقی‌مانده را بگیرد.
- Footer در پایین صفحه قرار می‌گیرد.

### 21.5. ساخت کارت با محتوای منعطف

HTML:

```html
<div class="card">
    <img src="image.jpg" alt="Product">

    <div class="card-body">
        <h3>Product Title</h3>
        <p>Product description goes here.</p>

        <button>Buy Now</button>
    </div>
</div>
```

CSS:

```css
.card {
    display: flex;
    flex-direction: column;
    width: 280px;
    border: 1px solid #ddd;
    border-radius: 10px;
    overflow: hidden;
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
}

.card-body {
    display: flex;
    flex-direction: column;
    flex: 1;
    padding: 15px;
}

.card-body button {
    margin-top: auto;
}
```

توضیح:

با `margin-top: auto` دکمه به انتهای فضای موجود در بخش کارت منتقل می‌شود.

این تکنیک برای یکسان کردن محل دکمه‌ها در کارت‌هایی با متن‌های متفاوت بسیار کاربردی است.

### 21.6. ایجاد فاصله بین دو بخش با margin-left: auto

در برخی مواقع می‌خواهیم یک عنصر به انتهای محور اصلی منتقل شود.

مثال:

```html
<div class="toolbar">
    <div class="logo">Logo</div>
    <button>Profile</button>
</div>
```

CSS:

```css
.toolbar {
    display: flex;
    align-items: center;
    gap: 10px;
}

.toolbar button {
    margin-left: auto;
}
```

دکمه Profile به انتهای فضای موجود در محور اصلی منتقل می‌شود.

نکته:

در چیدمان‌های چندجهته بهتر است از ویژگی منطقی `margin-inline-start: auto` استفاده کنیم.

### 21.7. ساخت فرم با Flexbox

HTML:

```html
<form class="search-form">
    <input type="text" placeholder="Search...">
    <button type="submit">Search</button>
</form>
```

CSS:

```css
.search-form {
    display: flex;
    gap: 10px;
}

.search-form input {
    flex: 1;
    min-width: 0;
}

.search-form button {
    flex-shrink: 0;
}
```

در این مثال:

- Input فضای باقی‌مانده را دریافت می‌کند.
- Button اندازه خود را حفظ می‌کند.
- `min-width: 0` اجازه می‌دهد Input در شرایط محدودیت فضا کوچک شود.

---

## 22. اشتباهات رایج در Flexbox

### اشتباه اول: استفاده از justify-content برای تراز عمودی

کد اشتباه از نظر هدف موردنظر:

```css
.container {
    display: flex;
    justify-content: center;
}
```

اگر جهت Flex برابر `row` باشد، این ویژگی تراز افقی را انجام می‌دهد، نه عمودی.

راه‌حل:

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

### اشتباه دوم: استفاده از align-content بدون flex-wrap

```css
.container {
    display: flex;
    align-content: center;
}
```

در حالت تک‌خطی، `align-content` معمولاً تأثیر قابل مشاهده‌ای ندارد.

راه‌حل:

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: center;
}
```

### اشتباه سوم: فراموش کردن min-width: 0

یکی از مشکلات رایج در Flexbox زمانی رخ می‌دهد که یک Flex Item دارای محتوای طولانی باشد.

مثال:

```css
.content {
    flex: 1;
}
```

ممکن است محتوای طولانی اجازه کوچک شدن عنصر را ندهد و باعث سرریز شود.

راه‌حل:

```css
.content {
    flex: 1;
    min-width: 0;
}
```

در چیدمان‌های ستونی ممکن است به `min-height: 0` نیز نیاز داشته باشیم.

### اشتباه چهارم: استفاده بیش از حد از order

تغییر ترتیب نمایشی عناصر با `order` می‌تواند باعث ناسازگاری بین ترتیب بصری و ترتیب دسترسی شود.

راه‌حل:

در صورت امکان ترتیب معنایی را از ابتدا در HTML درست تعریف کنید.

### اشتباه پنجم: استفاده از width به‌جای flex-basis بدون توجه به محور اصلی

اگر جهت Flexbox تغییر کند، `width` همچنان عرض را کنترل می‌کند، اما `flex-basis` در امتداد محور اصلی عمل می‌کند.

راه‌حل:

برای اندازه اولیه عناصر در محور اصلی از `flex-basis` استفاده کنید.

### اشتباه ششم: استفاده از flex-grow بدون فضای خالی

```css
.item {
    flex-grow: 1;
}
```

اگر فضای خالی قابل توزیع وجود نداشته باشد، رشد مورد انتظار اتفاق نمی‌افتد.

راه‌حل:

اندازه پایه، اندازه Container و سایر محدودیت‌ها را بررسی کنید.

### اشتباه هفتم: تصور اینکه gap در فضای بیرونی نیز فاصله ایجاد می‌کند

```css
.container {
    display: flex;
    gap: 20px;
}
```

این ویژگی بین عناصر فاصله ایجاد می‌کند، نه در ابتدا و انتهای Container.

برای ایجاد فضای بیرونی از `padding` استفاده کنید.

---

## 23. نکات حرفه‌ای و بهترین روش‌ها

### 23.1. استفاده از box-sizing

بهتر است در پروژه‌های CSS از الگوی زیر استفاده کنیم:

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

این روش محاسبه ابعاد عناصر را قابل پیش‌بینی‌تر می‌کند.

### 23.2. استفاده از gap به‌جای margin برای فاصله‌گذاری گروهی

به‌جای تعریف Margin برای تک‌تک عناصر:

```css
.item {
    margin-right: 20px;
}
```

از روش زیر استفاده کنید:

```css
.container {
    display: flex;
    gap: 20px;
}
```

### 23.3. استفاده از ویژگی‌های منطقی در طراحی چندزبانه

برای پروژه‌هایی که از زبان‌های RTL و LTR پشتیبانی می‌کنند، ویژگی‌های منطقی CSS گزینه مناسبی هستند.

مثال:

```css
.container {
    display: flex;
    gap: 20px;
}

.item {
    margin-inline-start: 10px;
}
```

ویژگی `margin-inline-start` با توجه به جهت نوشتار، سمت مناسب را انتخاب می‌کند.

### 23.4. توجه به محدودیت‌های اندازه

گاهی اوقات Flex Item به دلیل اندازه حداقل خود کوچک نمی‌شود.

برای رفع این مشکل:

```css
.item {
    min-width: 0;
}
```

در چیدمان ستونی:

```css
.item {
    min-height: 0;
}
```

### 23.5. استفاده از flex: 1 برای تقسیم فضای مساوی

```css
.container {
    display: flex;
    gap: 15px;
}

.item {
    flex: 1;
}
```

این روش برای تقسیم فضای باقی‌مانده بین عناصر بسیار کاربردی است.

### 23.6. استفاده از flex: 0 0 auto برای عناصر ثابت

```css
.sidebar {
    flex: 0 0 250px;
}
```

این تعریف باعث می‌شود اندازه پایه Sidebar برابر ۲۵۰ پیکسل باشد و نه رشد کند و نه کوچک شود.

### 23.7. استفاده از flex-wrap برای چیدمان منعطف

```css
.container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}
```

برای ساخت چیدمان‌هایی که تعداد عناصر در هر ردیف با توجه به فضای موجود تغییر می‌کند، بسیار مفید است.

### 23.8. استفاده از shorthand برای خوانایی

به‌جای:

```css
.item {
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 200px;
}
```

می‌توان نوشت:

```css
.item {
    flex: 1 1 200px;
}
```

### 23.9. توجه به جهت نوشتار RTL

در پروژه‌های فارسی، جهت نوشتار معمولاً RTL است.

```css
body {
    direction: rtl;
}
```

در این حالت جهت اولیه چیدمان `row` با جهت نوشتار هماهنگ می‌شود.

برای نمونه:

```html
<div class="container">
    <div>اول</div>
    <div>دوم</div>
    <div>سوم</div>
</div>
```

```css
.container {
    display: flex;
    direction: rtl;
    gap: 15px;
}
```

عناصر در جهت راست به چپ مرتب می‌شوند.

نکته:

`direction` و `flex-direction` دو مفهوم متفاوت هستند:

- `direction` جهت نوشتار و جهت‌های Inline را کنترل می‌کند.
- `flex-direction` جهت محور اصلی Flexbox را مشخص می‌کند.

برای طراحی حرفه‌ای بهتر است از ترکیب این ویژگی‌ها با آگاهی از رفتار آن‌ها استفاده کنید.

### 23.10. استفاده از margin: auto برای توزیع فضای آزاد

```css
.container {
    display: flex;
}

.item {
    margin-inline-start: auto;
}
```

Margin خودکار می‌تواند فضای آزاد محور مربوطه را جذب کند و برای ساخت Navbar و Toolbar کاربرد دارد.

---

## 24. جمع‌بندی

Flexbox یکی از مهم‌ترین ابزارهای چیدمان در CSS مدرن است.

با استفاده از آن می‌توانیم بدون نیاز به تکنیک‌های قدیمی مانند `float`، چیدمان‌های منعطف و واکنش‌گرا ایجاد کنیم.

### مهم‌ترین ویژگی‌های Flexbox

| ویژگی | کاربرد |
|---|---|
| `display: flex` | فعال کردن Flexbox |
| `display: inline-flex` | فعال کردن Flexbox با رفتار بیرونی Inline |
| `flex-direction` | تعیین جهت عناصر |
| `flex-wrap` | انتقال عناصر به خط بعدی |
| `flex-flow` | ترکیب جهت و شکست خطوط |
| `justify-content` | تراز و توزیع عناصر در محور اصلی |
| `align-items` | تراز عناصر در محور متقاطع |
| `align-content` | توزیع خطوط در محور متقاطع |
| `align-self` | تراز مستقل یک عنصر |
| `gap` | فاصله‌گذاری بین عناصر |
| `flex-grow` | میزان رشد عنصر |
| `flex-shrink` | میزان کوچک شدن عنصر |
| `flex-basis` | اندازه اولیه در محور اصلی |
| `flex` | ترکیب سه ویژگی رشد، کوچک شدن و اندازه پایه |
| `order` | تغییر ترتیب نمایشی عناصر |

### مهم‌ترین تفاوت‌ها برای به خاطر سپردن

- `justify-content`: مدیریت عناصر در محور اصلی.
- `align-items`: مدیریت عناصر در محور متقاطع.
- `align-content`: مدیریت خطوط مختلف Flex.
- `align-self`: کنترل تراز یک عنصر مستقل.
- `flex-grow`: رشد کردن عناصر.
- `flex-shrink`: کوچک شدن عناصر.
- `flex-basis`: اندازه اولیه عناصر.
- `flex-wrap`: انتقال عناصر به خطوط جدید.
- `gap`: ایجاد فاصله بین عناصر.

### یک نمونه کامل برای مرور

```html
<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Flexbox Example</title>

    <style>
        *,
        *::before,
        *::after {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            font-family: sans-serif;
            background: #f5f5f5;
        }

        .container {
            display: flex;
            flex-direction: row;
            flex-wrap: wrap;
            justify-content: center;
            align-items: stretch;
            gap: 20px;

            width: min(100% - 40px, 1200px);
            margin: 40px auto;
        }

        .card {
            display: flex;
            flex-direction: column;
            flex: 1 1 250px;
            min-width: 0;

            padding: 20px;
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgb(0 0 0 / 8%);
        }

        .card h2 {
            margin-top: 0;
        }

        .card p {
            line-height: 1.8;
        }

        .card button {
            margin-top: auto;
            padding: 10px;
            border: none;
            border-radius: 5px;
            background: steelblue;
            color: white;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <div class="container">

        <article class="card">
            <h2>کارت اول</h2>
            <p>این یک نمونه از چیدمان کارت با Flexbox است.</p>
            <button>مشاهده</button>
        </article>

        <article class="card">
            <h2>کارت دوم</h2>
            <p>Flexbox به ما کمک می‌کند عناصر را به‌صورت منعطف مدیریت کنیم.</p>
            <button>مشاهده</button>
        </article>

        <article class="card">
            <h2>کارت سوم</h2>
            <p>این چیدمان با تغییر اندازه صفحه به‌صورت خودکار سازگار می‌شود.</p>
            <button>مشاهده</button>
        </article>

    </div>

</body>
</html>
```

---

## تمرین‌های پیشنهادی

برای تسلط بیشتر بر Flexbox، تمرین‌های زیر را انجام دهید:

### سطح مقدماتی

- [ ] سه عنصر را با Flexbox کنار هم قرار دهید.
- [ ] عناصر را با `justify-content` در مرکز قرار دهید.
- [ ] عناصر را با `align-items` در مرکز عمودی قرار دهید.
- [ ] جهت عناصر را با `flex-direction` تغییر دهید.
- [ ] با استفاده از `gap` بین عناصر فاصله ایجاد کنید.

### سطح متوسط

- [ ] یک Navbar با لوگو، منو و دکمه ورود بسازید.
- [ ] یک Sidebar با عرض ثابت و محتوای اصلی منعطف طراحی کنید.
- [ ] چهار کارت واکنش‌گرا با `flex-wrap` ایجاد کنید.
- [ ] یک Footer چسبیده به پایین صفحه بسازید.
- [ ] با `flex-grow` فضای خالی را بین عناصر تقسیم کنید.
- [ ] با `align-self` موقعیت یک عنصر را مستقل تغییر دهید.

### سطح پیشرفته

- [ ] یک داشبورد با Sidebar و محتوای اصلی طراحی کنید.
- [ ] یک گالری کارت واکنش‌گرا بسازید.
- [ ] یک فرم جستجو با Input منعطف و Button ثابت طراحی کنید.
- [ ] یک صفحه کامل با Header، Main و Footer بسازید.
- [ ] یک چیدمان RTL و LTR سازگار طراحی کنید.
- [ ] یک کارت محصول بسازید که دکمه آن همیشه در پایین کارت قرار بگیرد.

**نکته پایانی:** Flexbox را زمانی انتخاب کنید که هدف شما مدیریت چیدمان در یک بُعد (ردیف یا ستون) باشد. برای ساختارهای پیچیده دوبعدی، CSS Grid انتخاب مناسب‌تری است. یادگیری ترکیب این دو ابزار، پایه مهمی برای طراحی رابط‌های کاربری مدرن و مقیاس‌پذیر خواهد بود.
