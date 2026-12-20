# متغیرها و انواع داده‌ها در JavaScript

## فهرست مطالب

- [مقدمه](#مقدمه)
- [متغیر چیست؟](#متغیر-چیست)
- [تعریف متغیرها در JavaScript](#تعریف-متغیرها-در-javascript)
  - [کلمه کلیدی let](#1-کلمه-کلیدی-let)
  - [کلمه کلیدی const](#2-کلمه-کلیدی-const)
  - [تفاوت let و const](#3-تفاوت-let-و-const)
  - [قوانین نام‌گذاری متغیرها](#قوانین-نامگذاری-متغیرها)
- [آشنایی با انواع داده‌ها](#آشنایی-با-انواع-دادهها)
  - [String](#1-string-رشته)
  - [Number](#2-number-عدد)
  - [Boolean](#3-boolean-بولی)
  - [Array](#4-array-آرایه)
  - [Object](#5-object-شیء)
- [بررسی نوع داده با typeof](#بررسی-نوع-داده-با-typeof)
- [تبدیل انواع داده‌ها](#تبدیل-انواع-دادهها)
- [مقداردهی مجدد و تغییر داده‌ها](#مقداردهی-مجدد-و-تغییر-دادهها)
- [مثال کاربردی](#مثال-کاربردی)
- [تمرین‌ها](#تمرینها)
- [جمع‌بندی](#جمعبندی)

---

## مقدمه

JavaScript یکی از محبوب‌ترین زبان‌های برنامه‌نویسی در توسعه وب است. در این زبان، برای ذخیره اطلاعات و کار با داده‌ها از مفهومی به نام **متغیر (Variable)** استفاده می‌کنیم.

متغیرها به ما کمک می‌کنند اطلاعاتی مانند نام، سن، قیمت محصولات، وضعیت کاربران و اطلاعات مختلف دیگر را در برنامه ذخیره و مدیریت کنیم.

برای استفاده صحیح از متغیرها، ابتدا باید با نحوه تعریف آن‌ها و انواع داده‌های موجود در JavaScript آشنا شویم.

## متغیر چیست؟

متغیر (Variable) فضایی نام‌گذاری‌شده برای نگهداری یک مقدار در حافظه برنامه است.

برای مثال:

```javascript
let username = "Ali";
let age = 25;
let isStudent = true;
```

در این مثال سه متغیر تعریف کرده‌ایم:

- `username` برای ذخیره نام کاربر
- `age` برای ذخیره سن کاربر
- `isStudent` برای مشخص کردن وضعیت دانشجو بودن کاربر

ساختار کلی تعریف متغیر:

```javascript
keyword variableName = value;
```

در این ساختار:

- `keyword`: کلمه کلیدی تعریف متغیر
- `variableName`: نام متغیر
- `value`: مقدار ذخیره‌شده در متغیر

در JavaScript مدرن معمولاً از دو کلمه کلیدی `let` و `const` برای تعریف متغیرها استفاده می‌کنیم.

---

## تعریف متغیرها در JavaScript

### 1. کلمه کلیدی let

کلمه کلیدی `let` برای تعریف متغیرهایی استفاده می‌شود که ممکن است مقدار آن‌ها در طول اجرای برنامه تغییر کند.

مثال:

```javascript
let age = 20;

console.log(age); // 20

age = 25;

console.log(age); // 25
```

در این مثال:

1. متغیری به نام `age` با مقدار اولیه 20 تعریف کردیم.
2. مقدار آن را با دستور `console.log()` نمایش دادیم.
3. مقدار متغیر را به 25 تغییر دادیم.
4. مقدار جدید را نمایش دادیم.

**نکته:** هنگام تغییر مقدار متغیری که با `let` تعریف شده است، نیازی به نوشتن مجدد کلمه `let` نیست.

```javascript
let score = 10;

// صحیح
score = 20;

// اشتباه
// let score = 30;
```

البته تعریف مجدد یک متغیر `let` با همان نام در یک محدوده (Scope) مجاز نیست.

#### ویژگی‌های let

- امکان تغییر مقدار متغیر وجود دارد.
- امکان مقداردهی اولیه ندادن وجود دارد.
- دارای محدوده دسترسی Block Scope است.
- امکان تعریف مجدد با همان نام در یک Scope وجود ندارد.

مثال:

```javascript
let username;

username = "Reza";

console.log(username);
```

خروجی:

```text
Reza
```

### 2. کلمه کلیدی const

کلمه کلیدی `const` برای تعریف متغیرهایی استفاده می‌شود که قرار نیست مجدداً مقداردهی شوند.

مثال:

```javascript
const pi = 3.14;

console.log(pi);
```

خروجی:

```text
3.14
```

اگر بخواهیم مقدار یک متغیر `const` را تغییر دهیم، با خطا مواجه می‌شویم.

```javascript
const age = 20;

age = 25; // Error
```

خطای بالا به این دلیل رخ می‌دهد که متغیرهای تعریف‌شده با `const` قابلیت مقداردهی مجدد ندارند.

#### ویژگی‌های const

- هنگام تعریف باید مقدار اولیه داشته باشد.
- امکان مقداردهی مجدد ندارد.
- دارای محدوده دسترسی Block Scope است.
- امکان تعریف مجدد با همان نام در یک Scope وجود ندارد.

مثال:

```javascript
const username = "Ali";

console.log(username);
```

تعریف متغیر `const` بدون مقدار اولیه مجاز نیست:

```javascript
const age; // SyntaxError
```

#### نکته مهم درباره const و آرایه‌ها و اشیاء

یکی از نکات مهم JavaScript این است که `const` به معنی غیرقابل تغییر بودن کامل داده نیست؛ بلکه به این معنی است که نمی‌توان متغیر را به یک مقدار یا مرجع جدید اختصاص داد.

برای مثال:

```javascript
const user = {
    name: "Ali",
    age: 25
};

// تغییر ویژگی‌های Object مجاز است
user.age = 30;

console.log(user.age); // 30

// مقداردهی مجدد متغیر مجاز نیست
// user = {}; // Error
```

همین موضوع درباره آرایه‌ها نیز صدق می‌کند:

```javascript
const numbers = [1, 2, 3];

// افزودن عنصر جدید
numbers.push(4);

console.log(numbers);
// [1, 2, 3, 4]

// مقداردهی مجدد مجاز نیست
// numbers = [5, 6, 7]; // Error
```

اگر بخواهیم یک Object را به‌صورت سطحی غیرقابل تغییر کنیم، می‌توانیم از `Object.freeze()` استفاده کنیم:

```javascript
const user = {
    name: "Ali",
    age: 25
};

Object.freeze(user);

user.age = 30;

console.log(user.age); // 25
```

توجه داشته باشید که `Object.freeze()` به‌صورت پیش‌فرض فقط سطح اول شیء را قفل می‌کند و برای اشیای تو در تو نیاز به راهکار جداگانه داریم.

### 3. تفاوت let و const

جدول زیر تفاوت‌های اصلی این دو کلمه کلیدی را نشان می‌دهد:

| ویژگی | let | const |
|---|---|---|
| تغییر مقدار | مجاز | غیرمجاز |
| مقدار اولیه | اختیاری | اجباری |
| تعریف مجدد در یک Scope | غیرمجاز | غیرمجاز |
| Block Scope | دارد | دارد |
| کاربرد | مقادیر متغیر | ارجاع‌های ثابت |

مثال:

```javascript
let counter = 0;

counter++;

console.log(counter); // 1
```

در مقابل:

```javascript
const siteName = "My Website";

// siteName = "New Website"; // Error
```

**بهترین روش استفاده:**

- تا حد امکان از `const` استفاده کنید.
- زمانی از `let` استفاده کنید که نیاز به تغییر مقدار متغیر دارید.
- از `var` در کدنویسی مدرن JavaScript تا حد امکان استفاده نکنید.

### تفاوت var با let و const

در JavaScript قدیمی‌تر از `var` برای تعریف متغیرها استفاده می‌شد.

```javascript
var name = "Ali";

var name = "Reza";

console.log(name); // Reza
```

اما `var` برخلاف `let` و `const` دارای Function Scope است و امکان تعریف مجدد آن در یک محدوده وجود دارد.

مثال تفاوت Scope:

```javascript
if (true) {
    var x = 10;
    let y = 20;
}

console.log(x); // 10

// console.log(y); // ReferenceError
```

در این مثال، متغیر `var` خارج از بلوک قابل دسترسی است، اما متغیر `let` فقط داخل همان بلوک قابل دسترسی است.

---

## قوانین نام‌گذاری متغیرها

برای نام‌گذاری متغیرها در JavaScript باید قوانین مشخصی را رعایت کنیم.

### قوانین اصلی

1. نام متغیر باید با حرف، `_` یا `$` شروع شود.
2. نام متغیر نمی‌تواند با عدد شروع شود.
3. استفاده از فاصله در نام متغیر مجاز نیست.
4. نام متغیر نباید یکی از کلمات رزروشده JavaScript باشد.
5. JavaScript به حروف کوچک و بزرگ حساس است (Case Sensitive).

مثال‌های صحیح:

```javascript
let username = "Ali";
let userAge = 25;
let _price = 100;
let $value = 200;
let user1 = "Reza";
```

مثال‌های اشتباه:

```javascript
// let 1user = "Ali";
// let user name = "Ali";
// let let = 10;
```

### استاندارد نام‌گذاری Camel Case

در JavaScript معمولاً از استاندارد `camelCase` برای نام‌گذاری متغیرها استفاده می‌شود.

مثال:

```javascript
let firstName = "Ali";
let lastName = "Ahmadi";
let userEmailAddress = "ali@example.com";
```

در این روش، کلمه اول با حرف کوچک شروع می‌شود و کلمات بعدی با حرف بزرگ آغاز می‌شوند.

---

## آشنایی با انواع داده‌ها

در JavaScript هر مقدار دارای یک نوع داده (Data Type) است.

به‌طور کلی انواع داده‌ها در JavaScript به دو دسته تقسیم می‌شوند:

1. Primitive Data Types
2. Non-Primitive Data Types

### انواع داده‌های Primitive

این دسته شامل موارد زیر است:

- String
- Number
- Boolean
- Undefined
- Null
- Symbol
- BigInt

در این آموزش روی پنج نوع داده پرکاربرد تمرکز می‌کنیم.

---

### 1. String (رشته)

نوع داده `String` برای ذخیره و نگهداری متن استفاده می‌شود.

هر مقداری که به‌صورت متن تعریف شود، یک String محسوب می‌شود.

برای تعریف رشته می‌توان از سه روش استفاده کرد:

- Single Quotes: `' '`
- Double Quotes: `" "`
- Backticks: `` ` ` ``

مثال:

```javascript
let firstName = "Ali";
let lastName = 'Ahmadi';

const message = `Hello JavaScript`;

console.log(firstName);
console.log(lastName);
console.log(message);
```

خروجی:

```text
Ali
Ahmadi
Hello JavaScript
```

#### ترکیب رشته‌ها (String Concatenation)

برای اتصال چند رشته به یکدیگر می‌توان از عملگر `+` استفاده کرد.

```javascript
let firstName = "Ali";
let lastName = "Ahmadi";

let fullName = firstName + " " + lastName;

console.log(fullName);
```

خروجی:

```text
Ali Ahmadi
```

#### استفاده از Template Literals

یکی از روش‌های کاربردی برای ترکیب متن و متغیرها، استفاده از Backticks است.

```javascript
let name = "Ali";
let age = 25;

let message = `My name is ${name} and I am ${age} years old.`;

console.log(message);
```

خروجی:

```text
My name is Ali and I am 25 years old.
```

در این روش می‌توانیم متغیرها و عبارت‌های JavaScript را داخل `${}` قرار دهیم.

#### متدهای پرکاربرد String

```javascript
let text = "Hello JavaScript";

// تعداد کاراکترها
console.log(text.length);

// تبدیل به حروف بزرگ
console.log(text.toUpperCase());

// تبدیل به حروف کوچک
console.log(text.toLowerCase());

// بررسی وجود یک عبارت
console.log(text.includes("JavaScript"));

// جایگزینی بخشی از متن
console.log(text.replace("Hello", "Hi"));

// استخراج بخشی از متن
console.log(text.slice(0, 5));

// حذف فاصله‌های ابتدا و انتها
console.log(text.trim());
```

---

### 2. Number (عدد)

نوع داده `Number` برای ذخیره اعداد صحیح و اعشاری استفاده می‌شود.

مثال:

```javascript
let age = 25;
let price = 99.99;
let temperature = -10;

console.log(age);
console.log(price);
console.log(temperature);
```

خروجی:

```text
25
99.99
-10
```

در JavaScript برای اعداد صحیح و اعشاری معمولاً از یک نوع داده به نام `Number` استفاده می‌شود.

#### عملیات ریاضی با Number

```javascript
let a = 10;
let b = 5;

console.log(a + b); // جمع: 15
console.log(a - b); // تفریق: 5
console.log(a * b); // ضرب: 50
console.log(a / b); // تقسیم: 2
console.log(a % b); // باقی‌مانده: 0
console.log(a ** b); // توان: 100000
```

#### عملگرهای افزایش و کاهش

```javascript
let count = 10;

count++;

console.log(count); // 11

count--;

console.log(count); // 10
```

#### مقادیر خاص در Number

JavaScript چند مقدار خاص برای کار با اعداد دارد:

```javascript
console.log(Infinity);
console.log(-Infinity);
console.log(NaN);
```

- `Infinity`: نشان‌دهنده بی‌نهایت مثبت است.
- `-Infinity`: نشان‌دهنده بی‌نهایت منفی است.
- `NaN`: مخفف Not a Number است و نشان می‌دهد نتیجه یک عملیات عددی معتبر نیست.

مثال:

```javascript
let result = "Hello" / 2;

console.log(result); // NaN
```

#### متدهای پرکاربرد Number

```javascript
let price = 123.456;

// گرد کردن عدد
console.log(Math.round(price));

// گرد کردن به پایین
console.log(Math.floor(price));

// گرد کردن به بالا
console.log(Math.ceil(price));

// بزرگ‌ترین عدد
console.log(Math.max(10, 20, 30));

// کوچک‌ترین عدد
console.log(Math.min(10, 20, 30));

// عدد تصادفی بین 0 و 1
console.log(Math.random());
```

---

### 3. Boolean (بولی)

نوع داده `Boolean` فقط دو مقدار دارد:

- `true`
- `false`

از این نوع داده برای بررسی شرایط، تصمیم‌گیری و کنترل جریان برنامه استفاده می‌شود.

مثال:

```javascript
let isLoggedIn = true;
let isAdmin = false;

console.log(isLoggedIn);
console.log(isAdmin);
```

خروجی:

```text
true
false
```

#### استفاده از Boolean در شرط‌ها

```javascript
let age = 20;

if (age >= 18) {
    console.log("You are an adult.");
} else {
    console.log("You are not an adult.");
}
```

خروجی:

```text
You are an adult.
```

#### عملگرهای مقایسه‌ای

عملگرهای مقایسه‌ای نتیجه‌ای از نوع Boolean تولید می‌کنند.

| عملگر | مفهوم |
|---|---|
| `==` | برابری با تبدیل نوع احتمالی |
| `===` | برابری مقدار و نوع |
| `!=` | نابرابری با تبدیل نوع احتمالی |
| `!==` | نابرابری مقدار یا نوع |
| `>` | بزرگ‌تر |
| `<` | کوچک‌تر |
| `>=` | بزرگ‌تر یا مساوی |
| `<=` | کوچک‌تر یا مساوی |

مثال:

```javascript
console.log(10 > 5);    // true
console.log(10 < 5);    // false
console.log(10 === 10); // true
console.log(10 === "10"); // false
console.log(10 == "10");  // true
```

**نکته:** بهتر است در بیشتر مواقع از `===` و `!==` استفاده کنید تا مقایسه بدون تبدیل خودکار نوع داده انجام شود.

#### عملگرهای منطقی

| عملگر | مفهوم |
|---|---|
| `&&` | AND |
| `\|\|` | OR |
| `!` | NOT |

مثال:

```javascript
let age = 25;
let hasLicense = true;

console.log(age >= 18 && hasLicense); // true

console.log(age < 18 || hasLicense); // true

console.log(!hasLicense); // false
```

#### مقادیر Truthy و Falsy

در JavaScript برخی مقادیر هنگام تبدیل به Boolean به `false` تبدیل می‌شوند که به آن‌ها Falsy می‌گوییم.

مقادیر اصلی Falsy:

```javascript
false
0
-0
0n
""
null
undefined
NaN
```

سایر مقادیر معمولاً Truthy هستند.

مثال:

```javascript
if ("Hello") {
    console.log("This value is truthy");
}

if (0) {
    console.log("This will not execute");
}
```

---

### 4. Array (آرایه)

آرایه (Array) یک ساختار داده برای ذخیره چندین مقدار در یک متغیر است.

برای تعریف آرایه از علامت `[]` استفاده می‌کنیم.

مثال:

```javascript
let fruits = ["Apple", "Banana", "Orange"];

console.log(fruits);
```

خروجی:

```text
["Apple", "Banana", "Orange"]
```

#### دسترسی به عناصر آرایه

برای دسترسی به عناصر آرایه از Index استفاده می‌کنیم.

نکته مهم این است که شماره‌گذاری عناصر آرایه از صفر شروع می‌شود.

```javascript
let fruits = ["Apple", "Banana", "Orange"];

console.log(fruits[0]); // Apple
console.log(fruits[1]); // Banana
console.log(fruits[2]); // Orange
```

#### تغییر عناصر آرایه

```javascript
let fruits = ["Apple", "Banana", "Orange"];

fruits[1] = "Mango";

console.log(fruits);
```

خروجی:

```text
["Apple", "Mango", "Orange"]
```

#### ویژگی length

برای دریافت تعداد عناصر آرایه از `length` استفاده می‌کنیم.

```javascript
let numbers = [10, 20, 30, 40];

console.log(numbers.length); // 4
```

#### متدهای پرکاربرد Array

**1. push()**

افزودن عنصر به انتهای آرایه:

```javascript
let numbers = [1, 2, 3];

numbers.push(4);

console.log(numbers);
// [1, 2, 3, 4]
```

**2. pop()**

حذف آخرین عنصر آرایه:

```javascript
let numbers = [1, 2, 3];

numbers.pop();

console.log(numbers);
// [1, 2]
```

**3. unshift()**

افزودن عنصر به ابتدای آرایه:

```javascript
let numbers = [2, 3];

numbers.unshift(1);

console.log(numbers);
// [1, 2, 3]
```

**4. shift()**

حذف اولین عنصر آرایه:

```javascript
let numbers = [1, 2, 3];

numbers.shift();

console.log(numbers);
// [2, 3]
```

**5. includes()**

بررسی وجود یک مقدار در آرایه:

```javascript
let fruits = ["Apple", "Banana", "Orange"];

console.log(fruits.includes("Banana")); // true
console.log(fruits.includes("Mango"));  // false
```

**6. indexOf()**

پیدا کردن شماره اندیس یک عنصر:

```javascript
let fruits = ["Apple", "Banana", "Orange"];

console.log(fruits.indexOf("Banana")); // 1
```

**7. slice()**

دریافت بخشی از آرایه بدون تغییر آرایه اصلی:

```javascript
let numbers = [1, 2, 3, 4, 5];

let result = numbers.slice(1, 3);

console.log(result);  // [2, 3]
console.log(numbers); // [1, 2, 3, 4, 5]
```

**8. splice()**

افزودن، حذف یا جایگزینی عناصر آرایه با تغییر آرایه اصلی:

```javascript
let numbers = [1, 2, 3, 4];

numbers.splice(1, 2);

console.log(numbers);
// [1, 4]
```

**9. map()**

ساخت آرایه جدید با اعمال یک عملیات روی تمام عناصر:

```javascript
let numbers = [1, 2, 3];

let doubled = numbers.map(function(number) {
    return number * 2;
});

console.log(doubled);
// [2, 4, 6]
```

**10. filter()**

ساخت آرایه جدید از عناصری که شرط مشخصی را دارند:

```javascript
let numbers = [1, 2, 3, 4, 5, 6];

let evenNumbers = numbers.filter(function(number) {
    return number % 2 === 0;
});

console.log(evenNumbers);
// [2, 4, 6]
```

**11. find()**

پیدا کردن اولین عنصری که شرط موردنظر را داشته باشد:

```javascript
let numbers = [10, 20, 30, 40];

let result = numbers.find(function(number) {
    return number > 20;
});

console.log(result); // 30
```

#### آرایه با انواع داده مختلف

در JavaScript می‌توان انواع داده مختلف را داخل یک آرایه قرار داد.

```javascript
let mixedArray = [
    "Ali",
    25,
    true,
    null,
    [1, 2, 3],
    { city: "Tehran" }
];

console.log(mixedArray);
```

---

### 5. Object (شیء)

Object یکی از مهم‌ترین ساختارهای داده در JavaScript است.

از Object برای ذخیره اطلاعات به‌صورت مجموعه‌ای از ویژگی‌ها (Properties) و مقادیر (Values) استفاده می‌کنیم.

هر ویژگی شامل یک کلید (Key) و یک مقدار (Value) است.

برای تعریف Object از `{}` استفاده می‌کنیم.

مثال:

```javascript
const user = {
    name: "Ali",
    age: 25,
    email: "ali@example.com",
    isActive: true
};

console.log(user);
```

در این مثال:

- `name` کلید است.
- `"Ali"` مقدار آن است.
- `age` کلید است.
- `25` مقدار آن است.

#### دسترسی به ویژگی‌های Object

دو روش اصلی برای دسترسی به ویژگی‌های Object وجود دارد.

**روش اول: Dot Notation**

```javascript
const user = {
    name: "Ali",
    age: 25
};

console.log(user.name); // Ali
console.log(user.age);  // 25
```

**روش دوم: Bracket Notation**

```javascript
const user = {
    name: "Ali",
    age: 25
};

console.log(user["name"]); // Ali
console.log(user["age"]);  // 25
```

روش دوم زمانی کاربرد دارد که نام کلید را به‌صورت یک متغیر داشته باشیم یا نام کلید شامل کاراکترهای خاص باشد.

مثال:

```javascript
const user = {
    name: "Ali",
    age: 25
};

let property = "name";

console.log(user[property]); // Ali
```

#### تغییر ویژگی‌های Object

```javascript
const user = {
    name: "Ali",
    age: 25
};

user.age = 30;

console.log(user.age); // 30
```

#### افزودن ویژگی جدید

```javascript
const user = {
    name: "Ali"
};

user.city = "Tehran";

console.log(user);
```

خروجی:

```javascript
{
    name: "Ali",
    city: "Tehran"
}
```

#### حذف ویژگی از Object

برای حذف یک ویژگی از Object می‌توان از `delete` استفاده کرد.

```javascript
const user = {
    name: "Ali",
    age: 25,
    city: "Tehran"
};

delete user.city;

console.log(user);
```

#### متدها در Object

در JavaScript می‌توان داخل Object تابع تعریف کرد.

به تابعی که به‌عنوان ویژگی یک Object ذخیره می‌شود، Method می‌گوییم.

```javascript
const user = {
    name: "Ali",
    age: 25,

    introduce: function() {
        console.log(`My name is ${this.name}`);
    }
};

user.introduce();
```

خروجی:

```text
My name is Ali
```

در این مثال، کلمه کلیدی `this` به Object فعلی اشاره می‌کند.

#### متدهای کاربردی Object

**Object.keys()**

دریافت کلیدهای Object:

```javascript
const user = {
    name: "Ali",
    age: 25
};

console.log(Object.keys(user));
// ["name", "age"]
```

**Object.values()**

دریافت مقادیر Object:

```javascript
console.log(Object.values(user));
// ["Ali", 25]
```

**Object.entries()**

دریافت کلیدها و مقادیر به‌صورت آرایه‌های دوتایی:

```javascript
console.log(Object.entries(user));
// [["name", "Ali"], ["age", 25]]
```

**Object.assign()**

کپی ویژگی‌های یک یا چند Object در یک Object دیگر:

```javascript
const user = {
    name: "Ali"
};

const additionalInfo = {
    age: 25
};

const result = Object.assign({}, user, additionalInfo);

console.log(result);
// { name: "Ali", age: 25 }
```

روش جدیدتر و رایج‌تر برای ترکیب Objectها استفاده از Spread Operator است:

```javascript
const user = {
    name: "Ali"
};

const additionalInfo = {
    age: 25
};

const result = {
    ...user,
    ...additionalInfo
};

console.log(result);
```

---

## بررسی نوع داده با typeof

در JavaScript برای تشخیص نوع داده یک مقدار می‌توان از عملگر `typeof` استفاده کرد.

مثال:

```javascript
console.log(typeof "Hello"); // string

console.log(typeof 100); // number

console.log(typeof true); // boolean

console.log(typeof undefined); // undefined

console.log(typeof 10n); // bigint
```

نکته مهم: خروجی `typeof` برای آرایه و Object معمولی یکسان است.

```javascript
console.log(typeof [1, 2, 3]);
// object

console.log(typeof { name: "Ali" });
// object
```

برای تشخیص آرایه بهتر است از `Array.isArray()` استفاده کنیم.

```javascript
let numbers = [1, 2, 3];

console.log(Array.isArray(numbers));
// true
```

نکته جالب دیگر:

```javascript
console.log(typeof null);
// object
```

این رفتار یک ویژگی تاریخی JavaScript است و به معنای Object بودن واقعی `null` نیست.

---

## تبدیل انواع داده‌ها

گاهی لازم است یک نوع داده را به نوع دیگری تبدیل کنیم.

به این فرایند Type Conversion می‌گوییم.

تبدیل داده‌ها به دو روش انجام می‌شود:

1. تبدیل صریح (Explicit Conversion)
2. تبدیل ضمنی (Implicit Conversion)

### تبدیل به String

برای تبدیل مقدار به رشته از `String()` استفاده می‌کنیم.

```javascript
let age = 25;

let result = String(age);

console.log(result); // "25"

console.log(typeof result); // string
```

### تبدیل به Number

برای تبدیل مقدار به عدد از `Number()` استفاده می‌کنیم.

```javascript
let value = "100";

let result = Number(value);

console.log(result); // 100

console.log(typeof result); // number
```

اگر رشته قابل تبدیل به عدد نباشد، نتیجه `NaN` خواهد بود.

```javascript
let value = "Hello";

console.log(Number(value)); // NaN
```

### تبدیل به Boolean

برای تبدیل مقدار به Boolean از `Boolean()` استفاده می‌کنیم.

```javascript
console.log(Boolean(1)); // true

console.log(Boolean(0)); // false

console.log(Boolean("Hello")); // true

console.log(Boolean("")); // false

console.log(Boolean(null)); // false
```

### تبدیل ضمنی نوع داده

در بعضی مواقع JavaScript به‌صورت خودکار نوع داده‌ها را تبدیل می‌کند.

مثال:

```javascript
console.log("10" + 5);
// "105"
```

در این مثال، عدد 5 به رشته تبدیل شده و سپس دو رشته به هم متصل شده‌اند.

مثال دیگر:

```javascript
console.log("10" - 5);
// 5
```

در اینجا رشته `"10"` به عدد تبدیل شده است.

به همین دلیل بهتر است در برنامه‌های حساس، تبدیل نوع داده را به‌صورت صریح انجام دهیم.

---

## مقداردهی مجدد و تغییر داده‌ها

یکی از موضوعات مهم در JavaScript تفاوت بین Primitive و Reference Types است.

### Primitive Types

مقادیر Primitive مانند String، Number و Boolean هنگام انتساب به متغیر دیگر، به‌صورت مقدار کپی می‌شوند.

مثال:

```javascript
let a = 10;

let b = a;

b = 20;

console.log(a); // 10
console.log(b); // 20
```

تغییر مقدار `b` روی `a` تأثیری ندارد.

### Reference Types

آرایه‌ها و Objectها از نوع Reference Type هستند.

هنگام انتساب یک Object به متغیر دیگر، مرجع آن Object کپی می‌شود.

مثال:

```javascript
const user1 = {
    name: "Ali"
};

const user2 = user1;

user2.name = "Reza";

console.log(user1.name); // Reza
console.log(user2.name); // Reza
```

در این مثال هر دو متغیر به یک Object در حافظه اشاره می‌کنند.

#### کپی مستقل Object

برای ایجاد یک کپی سطحی (Shallow Copy) می‌توان از Spread Operator استفاده کرد.

```javascript
const user1 = {
    name: "Ali",
    age: 25
};

const user2 = {
    ...user1
};

user2.name = "Reza";

console.log(user1.name); // Ali
console.log(user2.name); // Reza
```

برای آرایه نیز می‌توانیم از همین روش استفاده کنیم:

```javascript
const numbers1 = [1, 2, 3];

const numbers2 = [...numbers1];

numbers2.push(4);

console.log(numbers1); // [1, 2, 3]
console.log(numbers2); // [1, 2, 3, 4]
```

توجه داشته باشید که Spread Operator کپی عمیق ایجاد نمی‌کند و داده‌های تو در تو همچنان ممکن است مرجع مشترک داشته باشند.

---

## مثال کاربردی

در مثال زیر با استفاده از متغیرها و انواع داده مختلف، اطلاعات یک کاربر را ذخیره و نمایش می‌دهیم.

```javascript
// تعریف اطلاعات کاربر

const user = {
    firstName: "Ali",
    lastName: "Ahmadi",
    age: 25,
    isStudent: true,

    skills: [
        "HTML",
        "CSS",
        "JavaScript"
    ]
};

// تعریف متغیر قابل تغییر

let score = 85;

// نمایش اطلاعات

console.log("First Name:", user.firstName);

console.log("Last Name:", user.lastName);

console.log("Age:", user.age);

console.log("Is Student:", user.isStudent);

console.log("Skills:", user.skills);

console.log("Score:", score);

// تغییر مقدار متغیر

score = 95;

console.log("New Score:", score);

// بررسی وضعیت نمره

if (score >= 90) {
    console.log("Excellent!");
} else {
    console.log("Keep Practicing!");
}
```

خروجی:

```text
First Name: Ali
Last Name: Ahmadi
Age: 25
Is Student: true
Skills: ["HTML", "CSS", "JavaScript"]
Score: 85
New Score: 95
Excellent!
```

---

## تمرین‌ها

برای تسلط بیشتر روی این مفاهیم، تمرین‌های زیر را انجام دهید.

### تمرین 1: تعریف متغیرها

سه متغیر با نام‌های زیر تعریف کنید:

- `firstName` برای ذخیره نام
- `lastName` برای ذخیره نام خانوادگی
- `age` برای ذخیره سن

سپس اطلاعات را با استفاده از `console.log()` نمایش دهید.

### تمرین 2: کار با let و const

یک متغیر با `let` و یک متغیر با `const` تعریف کنید.

سپس:

1. مقدار متغیر `let` را تغییر دهید.
2. تلاش کنید مقدار متغیر `const` را تغییر دهید.
3. تفاوت رفتار آن‌ها را بررسی کنید.

### تمرین 3: کار با String

یک متغیر با مقدار `"JavaScript"` تعریف کنید و موارد زیر را انجام دهید:

- تعداد کاراکترها را نمایش دهید.
- متن را به حروف بزرگ تبدیل کنید.
- متن را به حروف کوچک تبدیل کنید.
- بررسی کنید آیا کلمه `"Script"` داخل متن وجود دارد یا خیر.

### تمرین 4: عملیات ریاضی

دو متغیر عددی تعریف کنید و عملیات زیر را روی آن‌ها انجام دهید:

- جمع
- تفریق
- ضرب
- تقسیم
- باقی‌مانده

### تمرین 5: کار با Array

یک آرایه از نام پنج میوه ایجاد کنید.

سپس:

1. اولین عنصر را نمایش دهید.
2. آخرین عنصر را نمایش دهید.
3. یک میوه جدید اضافه کنید.
4. آخرین عنصر را حذف کنید.
5. تعداد عناصر آرایه را نمایش دهید.

### تمرین 6: کار با Object

یک Object برای ذخیره اطلاعات دانشجو ایجاد کنید.

ویژگی‌های آن شامل موارد زیر باشد:

- نام
- نام خانوادگی
- سن
- رشته تحصیلی
- وضعیت دانشجو بودن

سپس اطلاعات را نمایش دهید و مقدار سن را تغییر دهید.

### تمرین 7: پروژه کوچک

یک سیستم ساده مدیریت محصولات ایجاد کنید.

اطلاعات هر محصول شامل موارد زیر باشد:

- نام محصول
- قیمت
- موجودی
- وضعیت موجود بودن

سپس:

1. اطلاعات سه محصول را در قالب آرایه‌ای از Objectها ذخیره کنید.
2. اطلاعات محصولات را نمایش دهید.
3. قیمت یکی از محصولات را تغییر دهید.
4. محصول جدیدی به آرایه اضافه کنید.
5. فقط محصولات موجود را نمایش دهید.

---

## جمع‌بندی

در این آموزش با مفاهیم پایه‌ای متغیرها و انواع داده‌ها در JavaScript آشنا شدیم.

مهم‌ترین نکاتی که باید به خاطر داشته باشید:

- برای تعریف متغیرهای قابل تغییر از `let` استفاده می‌کنیم.
- برای تعریف متغیرهایی که نباید مجدداً مقداردهی شوند از `const` استفاده می‌کنیم.
- نوع داده `String` برای ذخیره متن است.
- نوع داده `Number` برای ذخیره اعداد استفاده می‌شود.
- نوع داده `Boolean` فقط شامل `true` و `false` است.
- نوع داده `Array` برای ذخیره مجموعه‌ای از مقادیر استفاده می‌شود.
- نوع داده `Object` برای ذخیره اطلاعات به‌صورت کلید و مقدار کاربرد دارد.
- با `typeof` می‌توان نوع داده را بررسی کرد.
- با `String()`، `Number()` و `Boolean()` می‌توان تبدیل نوع داده انجام داد.
- آرایه‌ها و Objectها از Reference Type هستند.

### پیشنهاد برای یادگیری بیشتر

پس از یادگیری این مباحث، بهتر است به سراغ موضوعات زیر بروید:

1. Operators در JavaScript
2. Conditional Statements (`if`, `else`, `switch`)
3. Loops (`for`, `while`, `forEach`)
4. Functions
5. Scope و Hoisting
6. Array Methods
7. Object Methods
8. Destructuring و Spread Operator

---

**موفق باشید! 🚀**

یادگیری JavaScript را با تمرین و نوشتن کدهای واقعی ادامه دهید.
