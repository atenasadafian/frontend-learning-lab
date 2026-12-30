# ساختارهای کنترلی در JavaScript (Control Structures)

ساختارهای کنترلی یا **Control Structures** در JavaScript مشخص می‌کنند که دستورات برنامه با چه ترتیبی اجرا شوند.

به‌صورت پیش‌فرض، دستورات JavaScript از بالا به پایین و به‌ترتیب اجرا می‌شوند؛ اما با استفاده از ساختارهای کنترلی می‌توانیم:

- بر اساس شرایط مختلف تصمیم‌گیری کنیم.
- اجرای دستورات را به مسیرهای متفاوت هدایت کنیم.
- یک یا چند دستور را چندین بار تکرار کنیم.
- اجرای حلقه‌ها را متوقف کنیم یا به مرحله بعد برویم.

ساختارهای کنترلی را می‌توان به سه گروه اصلی تقسیم کرد:

1. **ساختارهای شرطی (Conditional Statements)**
2. **ساختارهای تکرار (Loops)**
3. **دستورات کنترل حلقه (Loop Control Statements)**

---

## 1. ساختارهای شرطی (Conditional Statements)

ساختارهای شرطی برای تصمیم‌گیری در برنامه استفاده می‌شوند.

با استفاده از این ساختارها می‌توانیم بررسی کنیم که آیا یک شرط برقرار است یا خیر و بر اساس نتیجه آن، دستورات متفاوتی را اجرا کنیم.

ساختارهای شرطی اصلی در JavaScript عبارت‌اند از:

- `if`
- `if / else`
- `if / else if / else`
- `switch`

---

## 2. دستور if

دستور `if` زمانی استفاده می‌شود که بخواهیم فقط در صورت برقرار بودن یک شرط، دستورات مشخصی اجرا شوند.

### ساختار کلی

```javascript
if (condition) {
    // دستوراتی که در صورت درست بودن شرط اجرا می‌شوند
}
```

در این ساختار:

- `if` کلمه کلیدی شرط است.
- `condition` شرطی است که بررسی می‌شود.
- `{}` محدوده دستورات وابسته به شرط را مشخص می‌کند.

اگر نتیجه شرط `true` باشد، دستورات داخل بلوک اجرا می‌شوند.

اگر نتیجه شرط `false` باشد، بلوک نادیده گرفته می‌شود.

### مثال

```javascript
let age = 20;

if (age >= 18) {
    console.log("You are an adult.");
}
```

خروجی:

```text
You are an adult.
```

چون مقدار `age` برابر با 20 است و شرط `age >= 18` برقرار است، دستور داخل بلوک اجرا می‌شود.

### مثال دیگر

```javascript
let score = 15;

if (score >= 10) {
    console.log("You passed.");
}
```

خروجی:

```text
You passed.
```

---

## 3. دستور if / else

زمانی که بخواهیم برای درست و نادرست بودن یک شرط، دو مسیر متفاوت داشته باشیم، از `if / else` استفاده می‌کنیم.

### ساختار کلی

```javascript
if (condition) {
    // دستورات مربوط به درست بودن شرط
} else {
    // دستورات مربوط به نادرست بودن شرط
}
```

در این ساختار:

- اگر شرط `true` باشد، بلوک `if` اجرا می‌شود.
- اگر شرط `false` باشد، بلوک `else` اجرا می‌شود.

### مثال

```javascript
let age = 16;

if (age >= 18) {
    console.log("You can vote.");
} else {
    console.log("You cannot vote yet.");
}
```

خروجی:

```text
You cannot vote yet.
```

### مثال بررسی زوج یا فرد بودن عدد

```javascript
let number = 7;

if (number % 2 === 0) {
    console.log("Even number");
} else {
    console.log("Odd number");
}
```

خروجی:

```text
Odd number
```

عملگر `%` باقی‌مانده تقسیم را برمی‌گرداند.

اگر باقی‌مانده تقسیم عدد بر 2 صفر باشد، عدد زوج است؛ در غیر این صورت فرد است.

---

## 4. دستور if / else if / else

زمانی که چندین شرط مختلف برای بررسی داشته باشیم، می‌توانیم از `else if` استفاده کنیم.

این ساختار امکان بررسی چندین حالت را فراهم می‌کند.

### ساختار کلی

```javascript
if (condition1) {
    // دستورات شرط اول
} else if (condition2) {
    // دستورات شرط دوم
} else if (condition3) {
    // دستورات شرط سوم
} else {
    // دستورات زمانی که هیچ‌کدام از شرایط برقرار نباشند
}
```

JavaScript شرایط را از بالا به پایین بررسی می‌کند.

به محض اینکه یکی از شرایط `true` باشد، بلوک مربوط به آن اجرا می‌شود و سایر شرایط بررسی نمی‌شوند.

### مثال: تعیین وضعیت نمره

```javascript
let score = 85;

if (score >= 90) {
    console.log("Excellent");
} else if (score >= 80) {
    console.log("Very Good");
} else if (score >= 70) {
    console.log("Good");
} else if (score >= 60) {
    console.log("Pass");
} else {
    console.log("Fail");
}
```

خروجی:

```text
Very Good
```

### نکته مهم درباره ترتیب شرط‌ها

ترتیب شرط‌ها اهمیت زیادی دارد.

مثلاً کد زیر اشتباه طراحی شده است:

```javascript
let score = 95;

if (score >= 60) {
    console.log("Pass");
} else if (score >= 90) {
    console.log("Excellent");
}
```

خروجی:

```text
Pass
```

چون شرط اول برقرار است، شرط دوم دیگر بررسی نمی‌شود.

روش صحیح:

```javascript
let score = 95;

if (score >= 90) {
    console.log("Excellent");
} else if (score >= 60) {
    console.log("Pass");
} else {
    console.log("Fail");
}
```

---

## 5. شرط‌های تو در تو (Nested if)

گاهی لازم است یک شرط را داخل شرط دیگری بررسی کنیم.

به این ساختار، شرط تو در تو یا Nested if گفته می‌شود.

### مثال

```javascript
let age = 22;
let hasLicense = true;

if (age >= 18) {
    if (hasLicense) {
        console.log("You can drive.");
    } else {
        console.log("You need a driving license.");
    }
} else {
    console.log("You are too young to drive.");
}
```

خروجی:

```text
You can drive.
```

در این مثال:

1. ابتدا سن بررسی می‌شود.
2. اگر سن حداقل 18 باشد، شرط داشتن گواهینامه بررسی می‌شود.
3. بر اساس نتیجه شرط دوم، پیام مناسب نمایش داده می‌شود.

### استفاده از عملگرهای منطقی به‌جای شرط تو در تو

در برخی شرایط می‌توانیم از عملگرهای منطقی استفاده کنیم تا کد ساده‌تر شود.

```javascript
let age = 22;
let hasLicense = true;

if (age >= 18 && hasLicense) {
    console.log("You can drive.");
} else {
    console.log("You cannot drive.");
}
```

عملگر `&&` زمانی نتیجه `true` می‌دهد که هر دو شرط درست باشند.

---

## 6. دستور switch

دستور `switch` برای زمانی مناسب است که بخواهیم مقدار یک عبارت را با چند مقدار مشخص مقایسه کنیم.

این دستور در بسیاری از موارد جایگزین مناسبی برای چندین `else if` است.

### ساختار کلی

```javascript
switch (expression) {
    case value1:
        // دستورات مربوط به مقدار اول
        break;

    case value2:
        // دستورات مربوط به مقدار دوم
        break;

    case value3:
        // دستورات مربوط به مقدار سوم
        break;

    default:
        // دستورات مربوط به سایر مقادیر
}
```

### اجزای switch

| بخش | کاربرد |
|---|---|
| `switch` | شروع ساختار انتخاب |
| `expression` | عبارت یا مقداری که بررسی می‌شود |
| `case` | تعریف یک حالت مشخص |
| `break` | خروج از ساختار switch |
| `default` | اجرای دستورات در صورت پیدا نشدن حالت مناسب |

### مثال: تعیین نام روز هفته

```javascript
let day = 3;

switch (day) {
    case 1:
        console.log("Saturday");
        break;

    case 2:
        console.log("Sunday");
        break;

    case 3:
        console.log("Monday");
        break;

    case 4:
        console.log("Tuesday");
        break;

    case 5:
        console.log("Wednesday");
        break;

    case 6:
        console.log("Thursday");
        break;

    case 7:
        console.log("Friday");
        break;

    default:
        console.log("Invalid day");
}
```

خروجی:

```text
Monday
```

### چرا از break استفاده می‌کنیم؟

دستور `break` باعث می‌شود اجرای ساختار `switch` متوقف شود.

اگر از `break` استفاده نکنیم، بعد از پیدا شدن یک `case` مناسب، اجرای دستورات `case`های بعدی نیز ادامه پیدا می‌کند.

به این رفتار **Fall-through** گفته می‌شود.

### مثال بدون break

```javascript
let number = 1;

switch (number) {
    case 1:
        console.log("One");

    case 2:
        console.log("Two");

    case 3:
        console.log("Three");

    default:
        console.log("Default");
}
```

خروجی:

```text
One
Two
Three
Default
```

### مثال استفاده صحیح از break

```javascript
let number = 1;

switch (number) {
    case 1:
        console.log("One");
        break;

    case 2:
        console.log("Two");
        break;

    case 3:
        console.log("Three");
        break;

    default:
        console.log("Unknown");
}
```

خروجی:

```text
One
```

### نکته مهم: مقایسه در switch

دستور `switch` برای مقایسه مقدارها از الگوریتمی مشابه مقایسه سخت‌گیرانه `===` استفاده می‌کند.

بنابراین نوع داده نیز اهمیت دارد.

```javascript
let value = "10";

switch (value) {
    case 10:
        console.log("Number");
        break;

    case "10":
        console.log("String");
        break;
}
```

خروجی:

```text
String
```

زیرا `"10"` یک رشته است، اما `10` یک عدد است.

### استفاده از چند case برای یک نتیجه

می‌توان چندین `case` را به یک بلوک مشترک هدایت کرد.

```javascript
let day = "Saturday";

switch (day) {
    case "Saturday":
    case "Sunday":
        console.log("Weekend");
        break;

    case "Monday":
    case "Tuesday":
    case "Wednesday":
    case "Thursday":
    case "Friday":
        console.log("Working day");
        break;

    default:
        console.log("Invalid day");
}
```

خروجی:

```text
Weekend
```

---

## 7. عملگر شرطی سه‌تایی (Ternary Operator)

عملگر سه‌تایی یک روش کوتاه برای نوشتن شرط‌های ساده است.

این عملگر جایگزین مناسبی برای شرط‌های ساده `if / else` محسوب می‌شود.

### ساختار کلی

```javascript
condition ? expression1 : expression2;
```

در این ساختار:

- اگر شرط درست باشد، `expression1` اجرا یا ارزیابی می‌شود.
- اگر شرط نادرست باشد، `expression2` اجرا یا ارزیابی می‌شود.

### مثال

```javascript
let age = 20;

let result = age >= 18 ? "Adult" : "Minor";

console.log(result);
```

خروجی:

```text
Adult
```

معادل همین کد با `if / else`:

```javascript
let age = 20;
let result;

if (age >= 18) {
    result = "Adult";
} else {
    result = "Minor";
}

console.log(result);
```

### مثال دیگر

```javascript
let score = 45;

let status = score >= 50 ? "Passed" : "Failed";

console.log(status);
```

خروجی:

```text
Failed
```

**نکته:** از عملگر سه‌تایی برای شرط‌های ساده استفاده کنید. برای منطق‌های پیچیده، `if / else` خوانایی بیشتری دارد.

---

# بخش دوم: حلقه‌ها (Loops)

## 8. آشنایی با حلقه‌ها

حلقه‌ها در JavaScript برای اجرای مکرر یک مجموعه از دستورات استفاده می‌شوند.

فرض کنید می‌خواهیم اعداد 1 تا 5 را چاپ کنیم.

بدون حلقه:

```javascript
console.log(1);
console.log(2);
console.log(3);
console.log(4);
console.log(5);
```

با استفاده از حلقه:

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

خروجی هر دو کد یکسان است.

اما استفاده از حلقه باعث کاهش حجم کد و افزایش قابلیت نگهداری آن می‌شود.

انواع اصلی حلقه‌ها در JavaScript عبارت‌اند از:

- `for`
- `while`
- `do...while`
- `for...of`
- `for...in`

---

## 9. حلقه for

حلقه `for` زمانی استفاده می‌شود که معمولاً تعداد تکرارها مشخص باشد یا بتوانیم آن را با یک شمارنده کنترل کنیم.

### ساختار کلی

```javascript
for (initialization; condition; update) {
    // دستورات تکرارشونده
}
```

حلقه `for` سه بخش اصلی دارد:

| بخش | کاربرد |
|---|---|
| Initialization | مقداردهی اولیه متغیر |
| Condition | بررسی شرط ادامه حلقه |
| Update | تغییر مقدار متغیر در هر تکرار |

### مثال

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

خروجی:

```text
1
2
3
4
5
```

### نحوه اجرای حلقه

در مثال بالا:

1. مقدار اولیه `i = 1` تعیین می‌شود.
2. شرط `i <= 5` بررسی می‌شود.
3. اگر شرط درست باشد، دستورات داخل حلقه اجرا می‌شوند.
4. مقدار `i` با استفاده از `i++` یک واحد افزایش پیدا می‌کند.
5. شرط دوباره بررسی می‌شود.
6. این فرایند تا زمانی که شرط نادرست شود ادامه پیدا می‌کند.

### مثال: چاپ اعداد زوج

```javascript
for (let i = 2; i <= 10; i += 2) {
    console.log(i);
}
```

خروجی:

```text
2
4
6
8
10
```

### مثال: شمارش معکوس

```javascript
for (let i = 10; i >= 1; i--) {
    console.log(i);
}
```

خروجی:

```text
10
9
8
7
6
5
4
3
2
1
```

### مثال: محاسبه مجموع اعداد

```javascript
let sum = 0;

for (let i = 1; i <= 5; i++) {
    sum += i;
}

console.log(sum);
```

خروجی:

```text
15
```

توضیح:

- ابتدا مقدار `sum` برابر صفر است.
- در هر تکرار مقدار `i` به `sum` اضافه می‌شود.
- در پایان مجموع اعداد 1 تا 5 برابر 15 خواهد بود.

---

## 10. حلقه for تو در تو (Nested for)

گاهی نیاز داریم یک حلقه را داخل حلقه دیگری قرار دهیم.

به این ساختار Nested Loop گفته می‌شود.

### مثال: جدول ضرب

```javascript
for (let i = 1; i <= 3; i++) {

    for (let j = 1; j <= 3; j++) {

        console.log(`${i} x ${j} = ${i * j}`);

    }

}
```

خروجی:

```text
1 x 1 = 1
1 x 2 = 2
1 x 3 = 3
2 x 1 = 2
2 x 2 = 4
2 x 3 = 6
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
```

در این مثال:

- حلقه بیرونی مسئول مقدار `i` است.
- حلقه داخلی برای هر مقدار `i` سه بار اجرا می‌شود.
- در مجموع دستورات داخلی 9 بار اجرا می‌شوند.

### مثال: چاپ الگوی ستاره‌ای

```javascript
for (let i = 1; i <= 5; i++) {

    let stars = "";

    for (let j = 1; j <= i; j++) {
        stars += "*";
    }

    console.log(stars);

}
```

خروجی:

```text
*
**
***
****
*****
```

---

## 11. حلقه while

حلقه `while` زمانی استفاده می‌شود که بخواهیم تا زمانی که یک شرط برقرار است، دستورات تکرار شوند.

در این حلقه ابتدا شرط بررسی می‌شود و سپس دستورات اجرا می‌شوند.

### ساختار کلی

```javascript
while (condition) {
    // دستورات تکرارشونده
}
```

اگر شرط از ابتدا `false` باشد، دستورات داخل حلقه حتی یک بار هم اجرا نمی‌شوند.

### مثال

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);

    i++;
}
```

خروجی:

```text
1
2
3
4
5
```

### نحوه اجرای حلقه

1. مقدار اولیه `i` برابر 1 تعیین می‌شود.
2. شرط `i <= 5` بررسی می‌شود.
3. در صورت درست بودن شرط، مقدار `i` چاپ می‌شود.
4. مقدار `i` یک واحد افزایش پیدا می‌کند.
5. شرط دوباره بررسی می‌شود.
6. با رسیدن `i` به 6، شرط نادرست شده و حلقه متوقف می‌شود.

### مثال: شمارش معکوس

```javascript
let number = 5;

while (number >= 1) {
    console.log(number);

    number--;
}
```

خروجی:

```text
5
4
3
2
1
```

### مثال: محاسبه مجموع اعداد

```javascript
let number = 1;
let sum = 0;

while (number <= 10) {
    sum += number;

    number++;
}

console.log(sum);
```

خروجی:

```text
55
```

---

## 12. حلقه do...while

حلقه `do...while` مشابه حلقه `while` است، با این تفاوت که شرط بعد از اجرای دستورات بررسی می‌شود.

بنابراین دستورات داخل این حلقه حداقل یک بار اجرا خواهند شد.

### ساختار کلی

```javascript
do {
    // دستورات تکرارشونده
} while (condition);
```

### مثال

```javascript
let i = 1;

do {
    console.log(i);

    i++;
} while (i <= 5);
```

خروجی:

```text
1
2
3
4
5
```

### تفاوت while و do...while

```javascript
let number = 10;

while (number < 5) {
    console.log("While");
}
```

خروجی:

```text
```

هیچ خروجی‌ای تولید نمی‌شود؛ زیرا شرط از ابتدا نادرست است.

اما:

```javascript
let number = 10;

do {
    console.log("Do While");
} while (number < 5);
```

خروجی:

```text
Do While
```

چون در `do...while` ابتدا دستورات اجرا می‌شوند و سپس شرط بررسی می‌شود.

---

## 13. حلقه for...of

حلقه `for...of` برای پیمایش مقادیر قابل تکرار (Iterable) استفاده می‌شود.

از جمله موارد قابل استفاده:

- آرایه‌ها (Arrays)
- رشته‌ها (Strings)
- مجموعه‌ها (Sets)
- نقشه‌ها (Maps)

### ساختار کلی

```javascript
for (let value of iterable) {
    // دستورات
}
```

### مثال: پیمایش آرایه

```javascript
let fruits = ["Apple", "Banana", "Orange"];

for (let fruit of fruits) {
    console.log(fruit);
}
```

خروجی:

```text
Apple
Banana
Orange
```

### مثال: پیمایش رشته

```javascript
let name = "Ali";

for (let character of name) {
    console.log(character);
}
```

خروجی:

```text
A
l
i
```

### مثال: محاسبه مجموع عناصر آرایه

```javascript
let numbers = [10, 20, 30, 40];

let sum = 0;

for (let number of numbers) {
    sum += number;
}

console.log(sum);
```

خروجی:

```text
100
```

**نکته:** حلقه `for...of` مستقیماً مقدار هر عنصر را در اختیار ما قرار می‌دهد، نه اندیس آن را.

---

## 14. حلقه for...in

حلقه `for...in` برای پیمایش کلیدهای قابل شمارش یک شیء (Object) استفاده می‌شود.

### ساختار کلی

```javascript
for (let key in object) {
    // دستورات
}
```

### مثال: پیمایش یک شیء

```javascript
let user = {
    name: "Ali",
    age: 25,
    city: "Tehran"
};

for (let key in user) {
    console.log(key);
}
```

خروجی:

```text
name
age
city
```

### دریافت مقدار هر ویژگی

برای دریافت مقدار هر ویژگی می‌توانیم از `object[key]` استفاده کنیم.

```javascript
let user = {
    name: "Ali",
    age: 25,
    city: "Tehran"
};

for (let key in user) {
    console.log(key + ": " + user[key]);
}
```

خروجی:

```text
name: Ali
age: 25
city: Tehran
```

### تفاوت for...of و for...in

| ویژگی | for...of | for...in |
|---|---|---|
| کاربرد اصلی | پیمایش مقادیر | پیمایش کلیدها |
| آرایه | مناسب | امکان‌پذیر، اما معمولاً نامناسب |
| رشته | مناسب | پیمایش اندیس‌ها |
| Object | به‌صورت مستقیم قابل استفاده نیست | مناسب |
| خروجی در آرایه | مقدار عنصر | اندیس عنصر |

مثال:

```javascript
let numbers = [10, 20, 30];

// for...of
for (let value of numbers) {
    console.log(value);
}

// for...in
for (let index in numbers) {
    console.log(index);
}
```

خروجی:

```text
10
20
30

0
1
2
```

**نکته مهم:** برای پیمایش آرایه‌ها معمولاً `for...of` یا متدهای آرایه مناسب‌تر هستند. برای اشیاء معمولی نیز بهتر است در صورت نیاز به پیمایش ویژگی‌های خود شیء، از `Object.keys()` یا `Object.entries()` استفاده کنید.

---

# بخش سوم: دستورات کنترل حلقه

## 15. دستور break

دستور `break` برای متوقف کردن اجرای حلقه استفاده می‌شود.

زمانی که JavaScript به دستور `break` برسد، اجرای حلقه به‌طور کامل متوقف می‌شود و برنامه به اولین دستور بعد از حلقه منتقل می‌شود.

### مثال

```javascript
for (let i = 1; i <= 10; i++) {

    if (i === 5) {
        break;
    }

    console.log(i);
}
```

خروجی:

```text
1
2
3
4
```

وقتی مقدار `i` به 5 می‌رسد، حلقه متوقف می‌شود.

### مثال در while

```javascript
let i = 1;

while (i <= 10) {

    if (i === 6) {
        break;
    }

    console.log(i);

    i++;
}
```

خروجی:

```text
1
2
3
4
5
```

---

## 16. دستور continue

دستور `continue` باعث می‌شود ادامه دستورات مربوط به تکرار فعلی اجرا نشود و حلقه به تکرار بعدی برود.

برخلاف `break`، این دستور کل حلقه را متوقف نمی‌کند.

### مثال

```javascript
for (let i = 1; i <= 5; i++) {

    if (i === 3) {
        continue;
    }

    console.log(i);
}
```

خروجی:

```text
1
2
4
5
```

وقتی مقدار `i` برابر 3 باشد، دستور `console.log()` اجرا نمی‌شود و حلقه سراغ تکرار بعدی می‌رود.

### مثال: چاپ اعداد فرد

```javascript
for (let i = 1; i <= 10; i++) {

    if (i % 2 === 0) {
        continue;
    }

    console.log(i);
}
```

خروجی:

```text
1
3
5
7
9
```

---

## 17. تفاوت break و continue

| ویژگی | break | continue |
|---|---|---|
| کاربرد | توقف کامل حلقه | رد کردن تکرار فعلی |
| ادامه حلقه | انجام نمی‌شود | انجام می‌شود |
| خروج از حلقه | بله | خیر |
| کاربرد رایج | پیدا کردن مقدار و توقف جست‌وجو | رد کردن مقادیر نامطلوب |

### مثال مقایسه‌ای

```javascript
// break

for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        break;
    }

    console.log(i);
}
```

خروجی:

```text
1
2
```

```javascript
// continue

for (let i = 1; i <= 5; i++) {
    if (i === 3) {
        continue;
    }

    console.log(i);
}
```

خروجی:

```text
1
2
4
5
```

---

## 18. حلقه‌های بی‌نهایت (Infinite Loops)

حلقه بی‌نهایت حلقه‌ای است که شرط توقف آن هیچ‌گاه برقرار نمی‌شود یا مسیر اجرای برنامه به توقف حلقه نمی‌رسد.

این اتفاق معمولاً به دلیل اشتباه در شرط یا به‌روزرسانی متغیرهای حلقه رخ می‌دهد.

### مثال حلقه بی‌نهایت با while

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);
}
```

در این مثال مقدار `i` هیچ‌گاه تغییر نمی‌کند؛ بنابراین شرط همیشه درست باقی می‌ماند.

### روش صحیح

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);

    i++;
}
```

### حلقه بی‌نهایت عمدی

گاهی اوقات به حلقه‌ای نیاز داریم که تا زمان وقوع یک رویداد مشخص ادامه پیدا کند.

```javascript
while (true) {

    console.log("Running...");

    // در شرایط مشخص از break استفاده می‌کنیم
    break;
}
```

**هشدار:** اجرای حلقه بی‌نهایت ناخواسته ممکن است باعث مصرف زیاد CPU و متوقف شدن پاسخ‌گویی برنامه شود.

---

# بخش چهارم: نکات تکمیلی و کاربردی

## 19. محدوده متغیرها در حلقه‌ها (Scope)

متغیرهایی که با `let` یا `const` داخل بلوک حلقه تعریف می‌شوند، فقط در همان محدوده قابل دسترسی هستند.

### مثال

```javascript
for (let i = 0; i < 3; i++) {
    console.log(i);
}

console.log(i);
```

خروجی:

```text
0
1
2

ReferenceError
```

زیرا متغیر `i` خارج از بلوک حلقه قابل دسترسی نیست.

### تفاوت var و let در حلقه

```javascript
for (var i = 0; i < 3; i++) {
    console.log(i);
}

console.log(i);
```

خروجی:

```text
0
1
2
3
```

متغیر `var` دارای محدوده تابعی است، نه محدوده بلوکی.

بنابراین معمولاً استفاده از `let` برای شمارنده حلقه انتخاب مناسب‌تری است.

---

## 20. استفاده از چند متغیر در حلقه for

در حلقه `for` می‌توان چند متغیر را هم‌زمان مقداردهی و به‌روزرسانی کرد.

### مثال

```javascript
for (let i = 1, j = 10; i <= 5; i++, j--) {
    console.log(`i = ${i}, j = ${j}`);
}
```

خروجی:

```text
i = 1, j = 10
i = 2, j = 9
i = 3, j = 8
i = 4, j = 7
i = 5, j = 6
```

---

## 21. استفاده از برچسب در حلقه‌ها (Labeled Statements)

در حلقه‌های تو در تو می‌توانیم از برچسب (Label) برای مشخص کردن حلقه موردنظر در دستورات `break` و `continue` استفاده کنیم.

### مثال

```javascript
outerLoop:

for (let i = 1; i <= 3; i++) {

    for (let j = 1; j <= 3; j++) {

        if (i === 2 && j === 2) {
            break outerLoop;
        }

        console.log(i, j);
    }
}
```

خروجی:

```text
1 1
1 2
1 3
2 1
```

در این مثال، `break outerLoop` باعث خروج از حلقه بیرونی می‌شود، نه فقط حلقه داخلی.

---

## 22. انتخاب حلقه مناسب

هر حلقه کاربرد مشخصی دارد.

| نوع حلقه | کاربرد پیشنهادی |
|---|---|
| `for` | زمانی که تعداد تکرار مشخص است یا شمارنده نیاز داریم |
| `while` | زمانی که تکرار به برقرار بودن یک شرط وابسته است |
| `do...while` | زمانی که اجرای حداقل یک‌باره دستورات ضروری است |
| `for...of` | پیمایش مقادیر آرایه‌ها و سایر Iterableها |
| `for...in` | پیمایش کلیدهای اشیاء |

### مثال کاربردی انتخاب حلقه

**استفاده از for برای تعداد مشخص:**

```javascript
for (let i = 0; i < 10; i++) {
    console.log(i);
}
```

**استفاده از while برای شرط نامشخص:**

```javascript
let password = "";

while (password.length < 8) {
    password = "12345678";
}

console.log("Password length is valid.");
```

**استفاده از do...while برای اجرای حداقل یک‌باره:**

```javascript
let count = 0;

do {
    console.log("This runs at least once.");

    count++;
} while (count < 1);
```

**استفاده از for...of برای پیمایش مقادیر:**

```javascript
let colors = ["Red", "Green", "Blue"];

for (let color of colors) {
    console.log(color);
}
```

**استفاده از for...in برای پیمایش ویژگی‌ها:**

```javascript
let product = {
    name: "Laptop",
    price: 1000
};

for (let key in product) {
    console.log(key, product[key]);
}
```

---

# بخش پنجم: مثال‌های عملی

## 23. مثال عملی: سیستم تعیین وضعیت قبولی دانش‌آموز

```javascript
let students = [
    { name: "Ali", score: 95 },
    { name: "Sara", score: 75 },
    { name: "Reza", score: 45 },
    { name: "Mina", score: 60 }
];

for (let student of students) {

    if (student.score >= 90) {
        console.log(student.name + ": Excellent");

    } else if (student.score >= 70) {
        console.log(student.name + ": Good");

    } else if (student.score >= 50) {
        console.log(student.name + ": Pass");

    } else {
        console.log(student.name + ": Fail");
    }

}
```

خروجی:

```text
Ali: Excellent
Sara: Good
Reza: Fail
Mina: Pass
```

در این مثال:

- از آرایه‌ای از اشیاء استفاده شده است.
- با `for...of` دانش‌آموزان پیمایش می‌شوند.
- با `if / else if / else` وضعیت هر دانش‌آموز مشخص می‌شود.

## 24. مثال عملی: محاسبه فاکتوریل

فاکتوریل یک عدد صحیح نامنفی برابر حاصل‌ضرب تمام اعداد صحیح مثبت کوچک‌تر یا مساوی آن عدد است.

مثلاً:

```text
5! = 5 × 4 × 3 × 2 × 1 = 120
```

کد:

```javascript
let number = 5;
let factorial = 1;

for (let i = 1; i <= number; i++) {
    factorial *= i;
}

console.log(factorial);
```

خروجی:

```text
120
```

نکته: فاکتوریل صفر برابر 1 است؛ به همین دلیل مقدار اولیه `factorial` را برابر 1 قرار می‌دهیم.

## 25. مثال عملی: پیدا کردن بزرگ‌ترین عدد آرایه

```javascript
let numbers = [12, 45, 7, 89, 23];

let max = numbers[0];

for (let number of numbers) {

    if (number > max) {
        max = number;
    }

}

console.log("Maximum:", max);
```

خروجی:

```text
Maximum: 89
```

## 26. مثال عملی: شمارش تعداد اعداد زوج و فرد

```javascript
let numbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

let evenCount = 0;
let oddCount = 0;

for (let number of numbers) {

    if (number % 2 === 0) {
        evenCount++;
    } else {
        oddCount++;
    }

}

console.log("Even:", evenCount);
console.log("Odd:", oddCount);
```

خروجی:

```text
Even: 5
Odd: 5
```

## 27. مثال عملی: منوی ساده با switch

```javascript
let selectedOption = 2;

switch (selectedOption) {

    case 1:
        console.log("Show Profile");
        break;

    case 2:
        console.log("Edit Profile");
        break;

    case 3:
        console.log("Settings");
        break;

    case 4:
        console.log("Logout");
        break;

    default:
        console.log("Invalid Option");

}
```

خروجی:

```text
Edit Profile
```

---

# بخش ششم: اشتباهات رایج

## 28. فراموش کردن افزایش شمارنده

کد اشتباه:

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);
}
```

مشکل: مقدار `i` تغییر نمی‌کند و حلقه بی‌نهایت می‌شود.

روش صحیح:

```javascript
let i = 1;

while (i <= 5) {
    console.log(i);

    i++;
}
```

## 29. استفاده نادرست از عملگر مقایسه

کد:

```javascript
let age = 18;

if (age = 18) {
    console.log("Adult");
}
```

در این کد از عملگر انتساب `=` استفاده شده است، نه عملگر مقایسه.

روش صحیح:

```javascript
let age = 18;

if (age === 18) {
    console.log("Adult");
}
```

## 30. فراموش کردن break در switch

کد:

```javascript
let day = 1;

switch (day) {
    case 1:
        console.log("Saturday");

    case 2:
        console.log("Sunday");
}
```

مشکل: هر دو بلوک اجرا می‌شوند.

روش صحیح:

```javascript
let day = 1;

switch (day) {
    case 1:
        console.log("Saturday");
        break;

    case 2:
        console.log("Sunday");
        break;
}
```

## 31. اشتباه در شرط پایان حلقه

```javascript
for (let i = 1; i < 5; i++) {
    console.log(i);
}
```

خروجی:

```text
1
2
3
4
```

اما:

```javascript
for (let i = 1; i <= 5; i++) {
    console.log(i);
}
```

خروجی:

```text
1
2
3
4
5
```

تفاوت `<` و `<=` در شرط حلقه بسیار مهم است.

---

# بخش هفتم: تمرین‌ها

برای تسلط بر ساختارهای کنترلی، تمرین‌های زیر را بدون مشاهده پاسخ حل کنید.

## تمرین 1: بررسی مثبت، منفی یا صفر بودن عدد

برنامه‌ای بنویسید که یک عدد دریافت کند و مشخص کند:

- عدد مثبت است.
- عدد منفی است.
- عدد صفر است.

## تمرین 2: تعیین سطح نمره

برنامه‌ای بنویسید که نمره دانش‌آموز را دریافت کند و بر اساس شرایط زیر وضعیت او را نمایش دهد:

| نمره | وضعیت |
|---|---|
| 90 تا 100 | Excellent |
| 80 تا 89 | Very Good |
| 70 تا 79 | Good |
| 50 تا 69 | Pass |
| کمتر از 50 | Fail |

همچنین نمرات خارج از محدوده 0 تا 100 را نامعتبر در نظر بگیرید.

## تمرین 3: چاپ اعداد 1 تا 100

با استفاده از حلقه `for` اعداد 1 تا 100 را چاپ کنید.

## تمرین 4: محاسبه مجموع اعداد زوج

با استفاده از حلقه `while` مجموع اعداد زوج بین 1 تا 100 را محاسبه کنید.

## تمرین 5: چاپ جدول ضرب

با استفاده از حلقه‌های تو در تو، جدول ضرب 1 تا 10 را چاپ کنید.

## تمرین 6: شمارش حروف یک رشته

برنامه‌ای بنویسید که تعداد کاراکترهای یک رشته را با استفاده از `for...of` شمارش کند.

## تمرین 7: پیدا کردن کوچک‌ترین عدد

با استفاده از حلقه‌ها، کوچک‌ترین عدد موجود در آرایه زیر را پیدا کنید:

```javascript
let numbers = [45, 12, 78, 3, 56, 9];
```

## تمرین 8: تشخیص عدد اول

برنامه‌ای بنویسید که مشخص کند یک عدد اول است یا خیر.

عدد اول عددی بزرگ‌تر از 1 است که فقط بر 1 و خودش بخش‌پذیر باشد.

## تمرین 9: ساخت ماشین حساب ساده

با استفاده از `switch` برنامه‌ای بنویسید که دو عدد و یک عملگر ریاضی دریافت کند و عملیات زیر را انجام دهد:

- جمع
- تفریق
- ضرب
- تقسیم

در عملیات تقسیم، تقسیم بر صفر را نیز مدیریت کنید.

## تمرین 10: حذف اعداد زوج از خروجی

با استفاده از حلقه `for` و دستور `continue` فقط اعداد فرد بین 1 تا 50 را چاپ کنید.

---

# بخش هشتم: جمع‌بندی

## 32. خلاصه ساختارهای کنترلی JavaScript

| ساختار | کاربرد |
|---|---|
| `if` | اجرای دستورات در صورت درست بودن شرط |
| `if / else` | انتخاب بین دو مسیر |
| `else if` | بررسی چند شرط مختلف |
| `switch` | انتخاب بر اساس مقادیر مشخص |
| `Ternary Operator` | نوشتن شرط‌های ساده به‌صورت کوتاه |
| `for` | تکرار با استفاده از شمارنده |
| `while` | تکرار تا زمانی که شرط برقرار است |
| `do...while` | اجرای حداقل یک‌باره دستورات |
| `for...of` | پیمایش مقادیر قابل تکرار |
| `for...in` | پیمایش کلیدهای اشیاء |
| `break` | خروج کامل از حلقه |
| `continue` | رد کردن تکرار فعلی |

## 33. نکات مهم برای برنامه‌نویسی بهتر

1. برای شرط‌های ساده از `if / else` استفاده کنید.
2. برای چندین حالت مشخص و ثابت، `switch` انتخاب مناسبی است.
3. برای شرط‌های کوتاه می‌توانید از عملگر سه‌تایی استفاده کنید.
4. زمانی که تعداد تکرارها مشخص است، معمولاً `for` انتخاب مناسبی است.
5. برای پیمایش مقادیر آرایه‌ها از `for...of` استفاده کنید.
6. برای پیمایش کلیدهای اشیاء از `for...in` استفاده کنید.
7. در حلقه‌های `while` و `for` مراقب حلقه‌های بی‌نهایت باشید.
8. از `break` برای خروج از حلقه و از `continue` برای رد کردن تکرار فعلی استفاده کنید.
9. از شرط‌های پیچیده و تو در توی غیرضروری خودداری کنید.
10. نام متغیرها را به‌گونه‌ای انتخاب کنید که هدف آن‌ها مشخص باشد.

---

## نتیجه‌گیری

ساختارهای کنترلی یکی از پایه‌ای‌ترین و مهم‌ترین مفاهیم JavaScript هستند.

با یادگیری این ساختارها می‌توانیم برنامه‌هایی بنویسیم که:

- بر اساس شرایط مختلف تصمیم‌گیری کنند.
- داده‌ها را بررسی و پردازش کنند.
- عملیات تکراری را به‌صورت خودکار انجام دهند.
- مسیر اجرای برنامه را مدیریت کنند.
- منطق پیچیده‌تری را با کدهای قابل نگهداری پیاده‌سازی کنند.

تسلط بر `if / else`، `switch`، حلقه‌های `for` و `while` و دستورات `break` و `continue` پیش‌نیاز مهمی برای یادگیری موضوعات بعدی JavaScript مانند آرایه‌ها، توابع، اشیاء و الگوریتم‌نویسی است.
