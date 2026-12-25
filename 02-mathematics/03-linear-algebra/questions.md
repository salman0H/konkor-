# بانک سوالات: جبر خطی (Linear Algebra)

- **مجموعه امتحانی:** ریاضیات (Mathematics) — ضریب ۲
- **کنکور هدف:** کارشناسی ارشد مهندسی کامپیوتر ۱۴۰۶
- **تعداد سوالات ثبت‌شده:** ۱۶
- **دسترسی سریع:** [درسنامه و نکات (`notes.md`)](./notes.md) | [فهرست کل دروس (`README.md`)](../../README.md) | [اصول نگارش (`RULES.md`)](../../RULES.md)

## فهرست مباحث و سوالات
- **فصل ۱: دستگاه معادلات خطی، گاوس-جردن و سیستم‌های بدوضعیت** — سوالات ۱ تا ۱۰
- **فصل ۲: فضای برداری <span dir="ltr">$\mathbb{R}^n$</span>، ترکیب خطی و زیرفضاها** — سوالات ۱۱ تا ۱۶

## فصل ۱: دستگاه معادلات خطی، گاوس-جردن و سیستم‌های بدوضعیت

### سوال ۱ | مبحث: حل دستگاه معادلات خطی با گاوس-جردن | منبع: تمرین جزوه | سطح: آسان

دستگاه معادلات خطی زیر را با روش حذفی گاوس-جردن (Gauss-Jordan Elimination) حل کنید:

<div dir="ltr">

$$
\begin{cases} x_1 + x_2 + x_3 = 2 \\ 2x_1 + 3x_2 + x_3 = 3 \\ x_1 - x_2 - 2x_3 = -6 \end{cases}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** <span dir="ltr">$x_1 = -1, \quad x_2 = 1, \quad x_3 = 2$</span>
- **تحلیل تشریحی:**
  ماتریس افزوده <span dir="ltr">$[A \mid b]$</span> را تشکیل می‌دهیم و با عملیات سطری مقدماتی سمت چپ را به ماتریس همانی <span dir="ltr">$I_3$</span> تبدیل می‌کنیم:

  

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 1 & 1 & 2 \\ 2 & 3 & 1 & 3 \\ 1 & -1 & -2 & -6 \end{array}\right]
$$

</div>

  1. **صفر کردن زیر لولای اول (<span dir="ltr">$a_{11} = 1$</span>):** با اعمال <span dir="ltr">$R_2 \leftarrow R_2 - 2R_1$</span> و <span dir="ltr">$R_3 \leftarrow R_3 - R_1$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 1 & 1 & 2 \\ 0 & 1 & -1 & -1 \\ 0 & -2 & -3 & -8 \end{array}\right]
$$

</div>

  2. **صفر کردن هم‌زمان بالا و پایین لولای دوم (<span dir="ltr">$a_{22} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - R_2$</span> و <span dir="ltr">$R_3 \leftarrow R_3 + 2R_2$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 0 & 2 & 3 \\ 0 & 1 & -1 & -1 \\ 0 & 0 & -5 & -10 \end{array}\right]
$$

</div>

  3. **یک کردن لولای سوم (<span dir="ltr">$a_{33} = -5 \to 1$</span>):** با اعمال <span dir="ltr">$R_3 \leftarrow -\frac{1}{5}R_3$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 0 & 2 & 3 \\ 0 & 1 & -1 & -1 \\ 0 & 0 & 1 & 2 \end{array}\right]
$$

</div>

  4. **صفر کردن بالای لولای سوم:** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - 2R_3$</span> و <span dir="ltr">$R_2 \leftarrow R_2 + R_3$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 0 & 0 & -1 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 2 \end{array}\right]
$$

</div>

  - **چک نهایی در معادله سوم:** <span dir="ltr">$(-1) - (1) - 2(2) = -6$</span> (درست است).
- **تفسیر هندسی سه‌بعدی:** سه صفحه دقیقاً در نقطه یکتای <span dir="ltr">$(-1, 1, 2)$</span> همدیگر را قطع می‌کنند:

  ![نمودار سه‌بعدی جواب یکتا](./assets/case1-unique-solution-3d.png)

- **نکته کلیدی حل تست:** با توجه به اینکه <span dir="ltr">$a_{11} = 1$</span> و پس از گام اول <span dir="ltr">$a_{22} = 1$</span> بود، با پاک‌سازی هم‌زمان بالا و پایین لولای دوم تا مرحله آخر هیچ کسری وارد محاسبات نشد.
- **نکات مرتبط در درسنامه:** ردیف‌های ۱ تا ۸ در [`notes.md`](./notes.md)

</details>

### سوال ۲ | مبحث: حل دستگاه معادلات خطی با عملگرهای سطری مقدماتی | منبع: تمرین جزوه (مثال سوم) | سطح: آسان

جواب دستگاه معادله زیر را با عملگرهای سطری مقدماتی (روش گاوس-جردن) به دست آورید:

<div dir="ltr">

$$
\begin{cases} x_1 - 2x_2 + 4x_3 = 12 \\ 2x_1 - x_2 + 5x_3 = 18 \\ -x_1 + 3x_2 - 3x_3 = -8 \end{cases}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** <span dir="ltr">$x_1 = 2, \quad x_2 = 1, \quad x_3 = 3$</span>
- **تحلیل تشریحی:**
  ماتریس افزوده اولیه (<span dir="ltr">$\Delta_0$</span>):

  

<div dir="ltr">

$$
\Delta_0 = \left[\begin{array}{ccc|c} 1 & -2 & 4 & 12 \\ 2 & -1 & 5 & 18 \\ -1 & 3 & -3 & -8 \end{array}\right]
$$

</div>

  1. **صفر کردن زیر لولای اول (<span dir="ltr">$a_{11} = 1$</span>):** با اعمال <span dir="ltr">$R_2 \leftarrow R_2 - 2R_1$</span> و <span dir="ltr">$R_3 \leftarrow R_3 + R_1$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & -2 & 4 & 12 \\ 0 & 3 & -3 & -6 \\ 0 & 1 & 1 & 4 \end{array}\right]
$$

</div>

  2. **ساده‌سازی سطر دوم برای ایجاد لولای واحد:** چون تمام درایه‌های سطر دوم بر <span dir="ltr">$3$</span> بخش‌پذیرند، با اعمال <span dir="ltr">$R_2 \leftarrow \frac{1}{3}R_2$</span> به <span dir="ltr">$\Delta_1$</span> می‌رسیم:
     

<div dir="ltr">

$$
\Delta_1 = \left[\begin{array}{ccc|c} 1 & -2 & 4 & 12 \\ 0 & 1 & -1 & -2 \\ 0 & 1 & 1 & 4 \end{array}\right]
$$

</div>

  3. **صفر کردن هم‌زمان بالا و پایین لولای دوم (<span dir="ltr">$a_{22} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 + 2R_2$</span> و <span dir="ltr">$R_3 \leftarrow R_3 - R_2$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 0 & 2 & 8 \\ 0 & 1 & -1 & -2 \\ 0 & 0 & 2 & 6 \end{array}\right]
$$

</div>

  4. **یک کردن لولای سوم:** با اعمال <span dir="ltr">$R_3 \leftarrow \frac{1}{2}R_3$</span> به <span dir="ltr">$\Delta_2$</span> می‌رسیم:
     

<div dir="ltr">

$$
\Delta_2 = \left[\begin{array}{ccc|c} 1 & 0 & 2 & 8 \\ 0 & 1 & -1 & -2 \\ 0 & 0 & 1 & 3 \end{array}\right]
$$

</div>

  5. **صفر کردن بالای لولای سوم (تکمیل فرم RREF):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - 2R_3$</span> و <span dir="ltr">$R_2 \leftarrow R_2 + R_3$</span>:
     

<div dir="ltr">

$$
\Delta_3 = \left[\begin{array}{ccc|c} 1 & 0 & 0 & 2 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 3 \end{array}\right]
$$

</div>

  - **چک نهایی در معادله سوم:** <span dir="ltr">$-(2) + 3(1) - 3(3) = -2 + 3 - 9 = -8$</span> (درست است).
- **نکته کلیدی حل تست:** سطرهای مضرب (مثل <span dir="ltr">$[0 \;\; 3 \;\; -3 \mid -6]$</span> و <span dir="ltr">$[0 \;\; 0 \;\; 2 \mid 6]$</span>) را بلافاصله ساده کنید تا لولای واحد بدون ورود کسر به دست آید و سپس هم‌زمان بالا و پایین ستون را صفر کنید.
- **نکات مرتبط در درسنامه:** ردیف‌های ۱ تا ۸ در [`notes.md`](./notes.md)

</details>

### سوال ۳ | مبحث: حل دستگاه معادلات خطی ۴×۴ با گاوس-جردن | منبع: تمرین جزوه (مثال پنجم) | سطح: متوسط

جواب دستگاه معادله زیر را به دست آورید:

<div dir="ltr">

$$
\begin{cases} x_1 + x_2 + 2x_3 + 6x_4 = 11 \\ 2x_1 + 3x_2 + 6x_3 + 19x_4 = 36 \\ 3x_2 + 4x_3 + 15x_4 = 28 \\ x_1 - x_2 - x_3 - 6x_4 = -12 \end{cases}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** <span dir="ltr">$x_1 = -1, \quad x_2 = -2, \quad x_3 = 1, \quad x_4 = 2$</span>
- **تحلیل تشریحی:**
  ماتریس افزوده اولیه <span dir="ltr">$[A \mid b]$</span> (توجه کنید ضریب <span dir="ltr">$x_1$</span> در معادله سوم برابر <span dir="ltr">$0$</span> است):

  

<div dir="ltr">

$$
\left[\begin{array}{cccc|c} 1 & 1 & 2 & 6 & 11 \\ 2 & 3 & 6 & 19 & 36 \\ 0 & 3 & 4 & 15 & 28 \\ 1 & -1 & -1 & -6 & -12 \end{array}\right]
$$

</div>

  1. **صفر کردن زیر لولای اول (<span dir="ltr">$a_{11} = 1$</span>):** چون درایه اول سطر سوم از قبل <span dir="ltr">$0$</span> است، فقط <span dir="ltr">$R_2 \leftarrow R_2 - 2R_1$</span> و <span dir="ltr">$R_4 \leftarrow R_4 - R_1$</span> را اعمال می‌کنیم:
     

<div dir="ltr">

$$
\left[\begin{array}{cccc|c} 1 & 1 & 2 & 6 & 11 \\ 0 & 1 & 2 & 7 & 14 \\ 0 & 3 & 4 & 15 & 28 \\ 0 & -2 & -3 & -12 & -23 \end{array}\right]
$$

</div>

  2. **صفر کردن هم‌زمان بالا و پایین لولای دوم (<span dir="ltr">$a_{22} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - R_2$</span>، <span dir="ltr">$R_3 \leftarrow R_3 - 3R_2$</span> و <span dir="ltr">$R_4 \leftarrow R_4 + 2R_2$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{cccc|c} 1 & 0 & 0 & -1 & -3 \\ 0 & 1 & 2 & 7 & 14 \\ 0 & 0 & -2 & -6 & -14 \\ 0 & 0 & 1 & 2 & 5 \end{array}\right]
$$

</div>

  3. **یک کردن لولای سوم و پاک‌سازی ستون سوم:** تمام درایه‌های سطر سوم بر <span dir="ltr">$-2$</span> بخش‌پذیرند؛ ابتدا <span dir="ltr">$R_3 \leftarrow -\frac{1}{2}R_3$</span> را اعمال می‌کنیم تا سطر سوم به <span dir="ltr">$[0 \;\; 0 \;\; 1 \;\; 3 \mid 7]$</span> تبدیل شود. سپس (چون سطر اول در ستون سوم از قبل <span dir="ltr">$0$</span> است) با <span dir="ltr">$R_2 \leftarrow R_2 - 2R_3$</span> و <span dir="ltr">$R_4 \leftarrow R_4 - R_3$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{cccc|c} 1 & 0 & 0 & -1 & -3 \\ 0 & 1 & 0 & 1 & 0 \\ 0 & 0 & 1 & 3 & 7 \\ 0 & 0 & 0 & -1 & -2 \end{array}\right]
$$

</div>

  4. **یک کردن لولای چهارم و پاک‌سازی بالای آن:** ابتدا <span dir="ltr">$R_4 \leftarrow -R_4$</span> را اعمال می‌کنیم تا به <span dir="ltr">$[0 \;\; 0 \;\; 0 \;\; 1 \mid 2]$</span> برسیم، سپس <span dir="ltr">$R_1 \leftarrow R_1 + R_4$</span>، <span dir="ltr">$R_2 \leftarrow R_2 - R_4$</span> و <span dir="ltr">$R_3 \leftarrow R_3 - 3R_4$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{cccc|c} 1 & 0 & 0 & 0 & -1 \\ 0 & 1 & 0 & 0 & -2 \\ 0 & 0 & 1 & 0 & 1 \\ 0 & 0 & 0 & 1 & 2 \end{array}\right]
$$

</div>

  - **چک نهایی در معادلات اصلی:**
    - معادله دوم: <span dir="ltr">$2(-1) + 3(-2) + 6(1) + 19(2) = -2 - 6 + 6 + 38 = 36$</span> (درست است)
    - معادله چهارم: <span dir="ltr">$(-1) - (-2) - (1) - 6(2) = -1 + 2 - 1 - 12 = -12$</span> (درست است)
- **نکته کلیدی حل تست:** در دستگاه‌های ۴×۴، هرگاه متغیری در یک معادله غایب بود (مثل <span dir="ltr">$x_1$</span> در معادله سوم)، جای آن در ماتریس افزوده حتماً عدد <span dir="ltr">$0$</span> بگذارید تا ستون‌ها جابه‌جا نشوند؛ همچنین ساده‌سازی فوری سطرهای مضرب (مثل تقسیم سطر سوم بر <span dir="ltr">$-2$</span>) از ایجاد کسر جلوگیری می‌کند.
- **نکات مرتبط در درسنامه:** ردیف‌های ۱ تا ۸ در [`notes.md`](./notes.md)

</details>

### سوال ۴ | مبحث: حل هم‌زمان دستگاه برای چند بردار ثابت | منبع: تمرین جزوه (مثال ششم) | سطح: متوسط

جواب دستگاه معادله زیر را به ازای هر سه بردار ثابت <span dir="ltr">$B_1, B_2, B_3$</span> به‌صورت هم‌زمان به دست آورید:

<div dir="ltr">

$$
\begin{cases} x_1 - x_2 + 3x_3 = b_1 \\ 2x_1 - x_2 + 4x_3 = b_2 \\ -x_1 + 2x_2 - 4x_3 = b_3 \end{cases} \qquad \text{برای } \begin{bmatrix} b_1 \\ b_2 \\ b_3 \end{bmatrix} = \begin{bmatrix} 8 \\ 11 \\ -11 \end{bmatrix},\; \begin{bmatrix} 0 \\ 1 \\ 2 \end{bmatrix},\; \begin{bmatrix} 3 \\ 3 \\ -4 \end{bmatrix}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:**
  

<div dir="ltr">

$$
X_1 = \begin{bmatrix} 1 \\ -1 \\ 2 \end{bmatrix}, \quad X_2 = \begin{bmatrix} 0 \\ 3 \\ 1 \end{bmatrix}, \quad X_3 = \begin{bmatrix} -2 \\ 1 \\ 2 \end{bmatrix}
$$

</div>

- **تحلیل تشریحی:**
  هر سه بردار ثابت را کنار ماتریس ضرایب قرار می‌دهیم (<span dir="ltr">$[A \mid B_1 \; B_2 \; B_3]$</span>):

  

<div dir="ltr">

$$
\left[\begin{array}{ccc|ccc} 1 & -1 & 3 & 8 & 0 & 3 \\ 2 & -1 & 4 & 11 & 1 & 3 \\ -1 & 2 & -4 & -11 & 2 & -4 \end{array}\right]
$$

</div>

  1. **پاک‌سازی زیر لولای اول (<span dir="ltr">$a_{11} = 1$</span>):** با اعمال <span dir="ltr">$R_2 \leftarrow R_2 - 2R_1$</span> و <span dir="ltr">$R_3 \leftarrow R_3 + R_1$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|ccc} 1 & -1 & 3 & 8 & 0 & 3 \\ 0 & 1 & -2 & -5 & 1 & -3 \\ 0 & 1 & -1 & -3 & 2 & -1 \end{array}\right]
$$

</div>

  2. **پاک‌سازی هم‌زمان بالا و پایین لولای دوم (<span dir="ltr">$a_{22} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 + R_2$</span> و <span dir="ltr">$R_3 \leftarrow R_3 - R_2$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|ccc} 1 & 0 & 1 & 3 & 1 & 0 \\ 0 & 1 & -2 & -5 & 1 & -3 \\ 0 & 0 & 1 & 2 & 1 & 2 \end{array}\right]
$$

</div>

  3. **پاک‌سازی بالای لولای سوم (<span dir="ltr">$a_{33} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - R_3$</span> و <span dir="ltr">$R_2 \leftarrow R_2 + 2R_3$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|ccc} 1 & 0 & 0 & 1 & 0 & -2 \\ 0 & 1 & 0 & -1 & 3 & 1 \\ 0 & 0 & 1 & 2 & 1 & 2 \end{array}\right]
$$

</div>

  - **چک نهایی در معادله سوم (<span dir="ltr">$-x_1 + 2x_2 - 4x_3 = b_3$</span>):**
    - برای <span dir="ltr">$X_1$</span>: <span dir="ltr">$-1 + 2(-1) - 4(2) = -11$</span> ✅
    - برای <span dir="ltr">$X_2$</span>: <span dir="ltr">$0 + 2(3) - 4(1) = 2$</span> ✅
    - برای <span dir="ltr">$X_3$</span>: <span dir="ltr">$-(-2) + 2(1) - 4(2) = -4$</span> ✅
- **نکته کلیدی حل تست:** قرار دادن همه بردارهای سمت راست کنار هم در یک ماتریس افزوده واحد، باعث می‌شود عملیات سطری روی ماتریس ضرایب فقط یک‌بار انجام شود.
- **نکات مرتبط در درسنامه:** ردیف ۱۲ در [`notes.md`](./notes.md)

</details>

### سوال ۵ | مبحث: تبدیل ماتریس غیرمربعی به فرم RREF | منبع: تمرین جزوه (مثال هفتم) | سطح: متوسط

ماتریس <span dir="ltr">$3 \times 5$</span> زیر را به فرم سطری پلکانی کاهش‌یافته (RREF) تبدیل کنید:

<div dir="ltr">

$$
A = \begin{bmatrix} 0 & 0 & 2 & -2 & 2 \\ 3 & 3 & -3 & 9 & 12 \\ 4 & 4 & -2 & 11 & 12 \end{bmatrix}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:**
  

<div dir="ltr">

$$
\text{RREF}(A) = \begin{bmatrix} 1 & 1 & 0 & 0 & 17 \\ 0 & 0 & 1 & 0 & -5 \\ 0 & 0 & 0 & 1 & -6 \end{bmatrix}
$$

</div>

- **تحلیل تشریحی:**
  1. **جابجایی سطر برای ایجاد لولای اول در ستون اول:** چون <span dir="ltr">$a_{11} = 0$</span> است و درایه‌های سطر دوم همگی بر <span dir="ltr">$3$</span> بخش‌پذیرند، ابتدا <span dir="ltr">$R_1 \leftrightarrow R_2$</span> و سپس <span dir="ltr">$R_1 \leftarrow \frac{1}{3}R_1$</span> را اعمال می‌کنیم:
     

<div dir="ltr">

$$
\begin{bmatrix} 1 & 1 & -1 & 3 & 4 \\ 0 & 0 & 2 & -2 & 2 \\ 4 & 4 & -2 & 11 & 12 \end{bmatrix}
$$

</div>

  2. **صفر کردن زیر لولای اول:** با اعمال <span dir="ltr">$R_3 \leftarrow R_3 - 4R_1$</span>:
     

<div dir="ltr">

$$
\begin{bmatrix} 1 & 1 & -1 & 3 & 4 \\ 0 & 0 & 2 & -2 & 2 \\ 0 & 0 & 2 & -1 & -4 \end{bmatrix}
$$

</div>

  3. **عبور از ستون دوم و ایجاد لولای دوم در ستون سوم:** چون در ستون دوم زیر سطر اول همه درایه‌ها صفرند، ستون دوم بدون لولا (متغیر آزاد) می‌ماند و به ستون سوم می‌رویم. با اعمال <span dir="ltr">$R_2 \leftarrow \frac{1}{2}R_2$</span> سطر دوم به <span dir="ltr">$[0 \;\; 0 \;\; 1 \;\; -1 \;\; 1]$</span> تبدیل می‌شود؛ سپس با <span dir="ltr">$R_1 \leftarrow R_1 + R_2$</span> و <span dir="ltr">$R_3 \leftarrow R_3 - 2R_2$</span>:
     

<div dir="ltr">

$$
\begin{bmatrix} 1 & 1 & 0 & 2 & 5 \\ 0 & 0 & 1 & -1 & 1 \\ 0 & 0 & 0 & 1 & -6 \end{bmatrix}
$$

</div>

  4. **صفر کردن بالای لولای سوم (<span dir="ltr">$a_{34} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - 2R_3$</span> و <span dir="ltr">$R_2 \leftarrow R_2 + R_3$</span>:
     

<div dir="ltr">

$$
\begin{bmatrix} 1 & 1 & 0 & 0 & 17 \\ 0 & 0 & 1 & 0 & -5 \\ 0 & 0 & 0 & 1 & -6 \end{bmatrix}
$$

</div>

- **نکته کلیدی حل تست:** وقتی تمام درایه‌های زیرین یک ستون صفر شدند، آن ستون فاقد لولا باقی می‌ماند و جستجوی لولای بعدی به ستون سمت راست منتقل می‌شود.
- **نکات مرتبط در درسنامه:** ردیف ۹ و ردیف ۱۰ در [`notes.md`](./notes.md)

</details>

### سوال ۶ | مبحث: دستگاه دارای بی‌نهایت جواب و فرم هندسی خط | منبع: تمرین جزوه (مثال هشتم) | سطح: متوسط

جواب کلی دستگاه معادله زیر را به دست آورید و معادله خط متناظر با جواب‌ها (نقطه گذرنده و بردار هادی) را بنویسید:

<div dir="ltr">

$$
\begin{cases} 3x_1 - 3x_2 + 3x_3 = 9 \\ 2x_1 - x_2 + 4x_3 = 7 \\ 3x_1 - 5x_2 - x_3 = 7 \end{cases}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:**
  - **جواب کلی پارامتری:** <span dir="ltr">$x_1 = 4 - 3r, \quad x_2 = 1 - 2r, \quad x_3 = r \quad (r \in \mathbb{R})$</span>
  - **تفسیر هندسی (خط در <span dir="ltr">$\mathbb{R}^3$</span>):** گذرنده از نقطه <span dir="ltr">$X_0 = (4, 1, 0)$</span> با بردار هادی <span dir="ltr">$\vec{v} = (-3, -2, 1)$</span>
- **تحلیل تشریحی:**
  ماتریس افزوده اولیه (<span dir="ltr">$\Delta_0$</span>):
  

<div dir="ltr">

$$
\Delta_0 = \left[\begin{array}{ccc|c} 3 & -3 & 3 & 9 \\ 2 & -1 & 4 & 7 \\ 3 & -5 & -1 & 7 \end{array}\right]
$$

</div>

  1. **ساده‌سازی سطر اول و صفر کردن زیر لولای اول:** ابتدا <span dir="ltr">$R_1 \leftarrow \frac{1}{3}R_1$</span> تا <span dir="ltr">$[1 \;\; -1 \;\; 1 \mid 3]$</span> شود، سپس <span dir="ltr">$R_2 \leftarrow R_2 - 2R_1$</span> و <span dir="ltr">$R_3 \leftarrow R_3 - 3R_1$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & -1 & 1 & 3 \\ 0 & 1 & 2 & 1 \\ 0 & -2 & -4 & -2 \end{array}\right]
$$

</div>

  2. **صفر کردن بالا و پایین لولای دوم (<span dir="ltr">$a_{22} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 + R_2$</span> و <span dir="ltr">$R_3 \leftarrow R_3 + 2R_2$</span>:
     

<div dir="ltr">

$$
\Delta_1 = \text{rref}(\Delta_0) = \left[\begin{array}{ccc|c} 1 & 0 & 3 & 4 \\ 0 & 1 & 2 & 1 \\ 0 & 0 & 0 & 0 \end{array}\right]
$$

</div>

  3. **استخراج جواب کلی:** سطر سوم معادله بدیهی <span dir="ltr">$0 = 0$</span> است و ستون سوم فاقد لولاست؛ پس <span dir="ltr">$x_3 = r \in \mathbb{R}$</span> متغیر آزاد است:
     

<div dir="ltr">

$$
\begin{cases} x_1 + 3x_3 = 4 \implies x_1 = 4 - 3r \\ x_2 + 2x_3 = 1 \implies x_2 = 1 - 2r \\ x_3 = r \end{cases}
$$

</div>

     - نمونه‌های عددی جواب: به ازای <span dir="ltr">$r = 1 \implies (1, -1, 1)$</span> و به ازای <span dir="ltr">$r = 2 \implies (-2, -3, 2)$</span>.
  4. **فرم متقارن خط در فضا:**
     

<div dir="ltr">

$$
r = \frac{x_1 - 4}{-3} = \frac{x_2 - 1}{-2} = \frac{x_3 - 0}{1}
$$

</div>

     بنابراین مجموعه جواب‌ها خطی گذرنده از <span dir="ltr">$X_0 = (4, 1, 0)$</span> با بردار هادی <span dir="ltr">$\vec{v} = (-3, -2, 1)$</span> است:

  ![نمودار سه‌بعدی بی‌نهایت جواب خطی](./assets/case2-infinite-line-3d.png)

- **نکته کلیدی حل تست:** ظاهر شدن سطر کاملاً صفر <span dir="ltr">$[0 \;\; 0 \;\; 0 \mid 0]$</span> به معنای وجود متغیر آزاد و بی‌نهایت جواب است (نه ناسازگاری).
- **نکات مرتبط در درسنامه:** ردیف ۴ و ردیف ۱۳ در [`notes.md`](./notes.md)

</details>

### سوال ۷ | مبحث: دستگاه دارای بی‌نهایت جواب با دو متغیر آزاد (صفحه) | منبع: تمرین جزوه (مثال نهم) | سطح: متوسط

جواب کلی دستگاه معادله زیر را به دست آورید و تفسیر هندسی آن را مشخص کنید:

<div dir="ltr">

$$
\begin{cases} x_1 + 2x_2 - x_3 + 3x_4 = 4 \\ 2x_1 + 4x_2 - 2x_3 + 7x_4 = 10 \\ -x_1 - 2x_2 + x_3 - 4x_4 = -6 \end{cases}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:**
  - **جواب کلی (بی‌نهایت جواب با ۲ متغیر آزاد <span dir="ltr">$x_2, x_3$</span>):**
    

<div dir="ltr">

$$
\begin{cases} x_1 = -2x_2 + x_3 - 2 \\ x_4 = 2 \end{cases} \qquad (x_2, x_3 \in \mathbb{R})
$$

</div>

  - **تفسیر هندسی:** معادله <span dir="ltr">$x_1 + 2x_2 - x_3 = -2$</span> یک **صفحه** در فضای <span dir="ltr">$(x_1, x_2, x_3)$</span> گذرنده از نقطه <span dir="ltr">$X_0 = (-2, 0, 0)$</span> با بردار نرمال <span dir="ltr">$\vec{N} = (1, 2, -1)$</span> است (با مقدار ثابت <span dir="ltr">$x_4 = 2$</span>).
- **تحلیل تشریحی:**
  ماتریس افزوده اولیه (<span dir="ltr">$\Delta_0$</span>):
  

<div dir="ltr">

$$
\Delta_0 = \left[\begin{array}{cccc|c} 1 & 2 & -1 & 3 & 4 \\ 2 & 4 & -2 & 7 & 10 \\ -1 & -2 & 1 & -4 & -6 \end{array}\right]
$$

</div>

  1. **صفر کردن زیر لولای اول (<span dir="ltr">$a_{11} = 1$</span>):** با اعمال <span dir="ltr">$R_2 \leftarrow R_2 - 2R_1$</span> و <span dir="ltr">$R_3 \leftarrow R_3 + R_1$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{cccc|c} 1 & 2 & -1 & 3 & 4 \\ 0 & 0 & 0 & 1 & 2 \\ 0 & 0 & 0 & -1 & -2 \end{array}\right]
$$

</div>

  2. **پاک‌سازی ستون چهارم (لولای دوم در <span dir="ltr">$a_{24} = 1$</span>):** با اعمال <span dir="ltr">$R_3 \leftarrow R_3 + R_2$</span> به <span dir="ltr">$\Delta_1$</span> و سپس <span dir="ltr">$R_1 \leftarrow R_1 - 3R_2$</span> به فرم نهایی <span dir="ltr">$\Delta_2$</span> (RREF) می‌رسیم:
     

<div dir="ltr">

$$
\Delta_2 = \left[\begin{array}{cccc|c} 1 & 2 & -1 & 0 & -2 \\ 0 & 0 & 0 & 1 & 2 \\ 0 & 0 & 0 & 0 & 0 \end{array}\right]
$$

</div>

  3. **استخراج جواب کلی:** ستون‌های ۲ و ۳ فاقد لولا هستند، پس <span dir="ltr">$x_2$</span> و <span dir="ltr">$x_3$</span> متغیرهای آزادند:
     

<div dir="ltr">

$$
\begin{cases} x_1 + 2x_2 - x_3 = -2 \implies x_1 = -2x_2 + x_3 - 2 \\ x_4 = 2 \end{cases}
$$

</div>

  - **چک نهایی برای نقطه <span dir="ltr">$X_0 = (-2, 0, 0)$</span> و <span dir="ltr">$x_4 = 2$</span>:** در معادله دوم داریم <span dir="ltr">$2(-2) + 0 - 0 + 7(2) = 10$</span> ✅

  ![نمودار سه‌بعدی بی‌نهایت جواب صفحه‌ای](./assets/case3-infinite-plane-3d.png)

- **نکته کلیدی حل تست:** وقتی دو متغیر آزاد داریم، مجموعه جواب‌ها به جای خط یک **صفحه** تشکیل می‌دهد که ضرایب متغیرها در معادله سطر اول، مؤلفه‌های بردار نرمال <span dir="ltr">$\vec{N}$</span> را می‌دهند.
- **نکات مرتبط در درسنامه:** ردیف ۴ و ردیف ۱۵ در [`notes.md`](./notes.md)

</details>

### سوال ۸ | مبحث: تشخیص دستگاه ناسازگار (بی‌جواب) با RREF | منبع: تمرین جزوه (مثال دهم) | سطح: آسان

نشان دهید دستگاه معادله زیر جواب ندارد:

<div dir="ltr">

$$
\begin{cases} x_1 + x_2 + 5x_3 = 3 \\ x_2 + 3x_3 = -1 \\ x_1 + 2x_2 + 8x_3 = 3 \end{cases}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** دستگاه **ناسازگار (بی‌جواب)** است، زیرا در فرم RREF به سطر متناقض <span dir="ltr">$0 = 1$</span> می‌رسیم.
- **تحلیل تشریحی:**
  ماتریس افزوده اولیه:
  

<div dir="ltr">

$$
\Delta_0 = \left[\begin{array}{ccc|c} 1 & 1 & 5 & 3 \\ 0 & 1 & 3 & -1 \\ 1 & 2 & 8 & 3 \end{array}\right]
$$

</div>

  1. **صفر کردن زیر لولای اول:** با اعمال <span dir="ltr">$R_3 \leftarrow R_3 - R_1$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 1 & 5 & 3 \\ 0 & 1 & 3 & -1 \\ 0 & 1 & 3 & 0 \end{array}\right]
$$

</div>

  2. **پاک‌سازی بالا و پایین لولای دوم (<span dir="ltr">$a_{22} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - R_2$</span> و <span dir="ltr">$R_3 \leftarrow R_3 - R_2$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 0 & 2 & 4 \\ 0 & 1 & 3 & -1 \\ 0 & 0 & 0 & 1 \end{array}\right]
$$

</div>

  3. **تکمیل فرم RREF (صفر کردن بالای لولای ستون چهارم):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - 4R_3$</span> و <span dir="ltr">$R_2 \leftarrow R_2 + R_3$</span>:
     

<div dir="ltr">

$$
\text{RREF} = \left[\begin{array}{ccc|c} 1 & 0 & 2 & 0 \\ 0 & 1 & 3 & 0 \\ 0 & 0 & 0 & 1 \end{array}\right]
$$

</div>

  4. **نتیجه‌گیری:** سطر سوم معادل <span dir="ltr">$0x_1 + 0x_2 + 0x_3 = 1$</span> یعنی <span dir="ltr">$0 = 1$</span> است که تناقض دارد؛ از نظر هندسی هر دو صفحه در یک خط موازی با بقیه قطع می‌شوند (منشور سه‌پهلو) و هیچ نقطه مشترکی بین هر سه صفحه وجود ندارد:

  ![نمودار سه‌بعدی دستگاه بی‌جواب](./assets/case4-no-solution-3d.png)

- **نکته کلیدی حل تست:** به‌محض مشاهده دو سطر با ضرایب یکسان در سمت چپ و مقادیر ثابت متفاوت در سمت راست (مثل <span dir="ltr">$[0 \;\; 1 \;\; 3 \mid -1]$</span> و <span dir="ltr">$[0 \;\; 1 \;\; 3 \mid 0]$</span>)، بدون ادامه عملیات می‌توان قطعی حکم به بی‌جواب بودن دستگاه داد.
- **نکات مرتبط در درسنامه:** ردیف ۴ و ردیف ۱۶ در [`notes.md`](./notes.md)

</details>

### سوال ۹ | مبحث: حل دستگاه معادلات همگن | منبع: تمرین جزوه (اسلاید دستگاه همگن) | سطح: متوسط

جواب کلی دستگاه معادلات همگن زیر را با استفاده از فرم سطری پلکانی کاهش‌یافته (RREF) به دست آورید:

<div dir="ltr">

$$
\begin{cases} x_1 + x_2 - x_4 = 0 \\ x_1 + 2x_2 - x_3 + 2x_4 = 0 \\ -x_1 - 2x_2 + 2x_3 - 3x_4 = 0 \end{cases}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:**
  

<div dir="ltr">

$$
X = \begin{bmatrix} x_1 \\ x_2 \\ x_3 \\ x_4 \end{bmatrix} = r \begin{bmatrix} 3 \\ -2 \\ 1 \\ 1 \end{bmatrix}, \qquad r \in \mathbb{R}
$$

</div>

  *(به ازای <span dir="ltr">$r = 0$</span> جواب بدیهی مبدأ مختصات و به ازای <span dir="ltr">$r \neq 0$</span> بی‌نهایت جواب غیربدیهی به دست می‌آید.)*
- **تحلیل تشریحی:**
  چون بردار سمت راست کاملاً صفر است و تحت عملیات سطری تغییر نمی‌کند، عملیات را روی ماتریس ضرایب <span dir="ltr">$A$</span> انجام می‌دهیم:
  

<div dir="ltr">

$$
A = \begin{bmatrix} 1 & 1 & 0 & -1 \\ 1 & 2 & -1 & 2 \\ -1 & -2 & 2 & -3 \end{bmatrix}
$$

</div>

  1. **صفر کردن زیر لولای اول (<span dir="ltr">$a_{11} = 1$</span>):** با اعمال <span dir="ltr">$R_2 \leftarrow R_2 - R_1$</span> و <span dir="ltr">$R_3 \leftarrow R_3 + R_1$</span>:
     

<div dir="ltr">

$$
\begin{bmatrix} 1 & 1 & 0 & -1 \\ 0 & 1 & -1 & 3 \\ 0 & -1 & 2 & -4 \end{bmatrix}
$$

</div>

  2. **صفر کردن بالا و پایین لولای دوم (<span dir="ltr">$a_{22} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - R_2$</span> و <span dir="ltr">$R_3 \leftarrow R_3 + R_2$</span>:
     

<div dir="ltr">

$$
\begin{bmatrix} 1 & 0 & 1 & -4 \\ 0 & 1 & -1 & 3 \\ 0 & 0 & 1 & -1 \end{bmatrix}
$$

</div>

  3. **صفر کردن بالای لولای سوم (<span dir="ltr">$a_{33} = 1$</span>):** با اعمال <span dir="ltr">$R_1 \leftarrow R_1 - R_3$</span> و <span dir="ltr">$R_2 \leftarrow R_2 + R_3$</span>:
     

<div dir="ltr">

$$
\text{RREF}(A) = \begin{bmatrix} 1 & 0 & 0 & -3 \\ 0 & 1 & 0 & 2 \\ 0 & 0 & 1 & -1 \end{bmatrix}
$$

</div>

  4. **نوشتن جواب کلی:** ستون چهارم فاقد لولاست، پس <span dir="ltr">$x_4 = r \in \mathbb{R}$</span> متغیر آزاد است:
     

<div dir="ltr">

$$
x_1 = 3r, \quad x_2 = -2r, \quad x_3 = r, \quad x_4 = r
$$

</div>

  - **چک نهایی برای <span dir="ltr">$r = 1 \implies (3, -2, 1, 1)$</span>:** در معادله سوم داریم <span dir="ltr">$-3 - 2(-2) + 2(1) - 3(1) = -3 + 4 + 2 - 3 = 0$</span> ✅
- **نکته کلیدی حل تست:** این دستگاه همگن ۳ معادله و ۴ مجهول (<span dir="ltr">$n > m$</span>) دارد؛ بنابراین پیش از شروع حل مطمئنیم که حتماً بی‌نهایت جواب غیرصفر خواهد داشت.
- **نکات مرتبط در درسنامه:** ردیف ۱۷ در [`notes.md`](./notes.md)

</details>

### سوال ۱۰ | مبحث: سیستم‌های بدوضعیت، خطای گرد کردن و محورگیری | منبع: تمرین جزوه (مثال یازدهم) | سطح: متوسط

فرض کنید برای محاسبه جواب دستگاه زیر از کامپیوتری استفاده شود که فقط ۳ رقم اعشار / باارزش می‌تواند ذخیره کند. جواب واقعی و جواب به‌دست‌آمده توسط کامپیوتر (بدون محورگیری و با محورگیری) را مقایسه کنید:

<div dir="ltr">

$$
\begin{cases} 47x + 28y = 19 \\ 89x + 53y = 36 \end{cases}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ دقیق (تحلیلی):** <span dir="ltr">$x = 1, \quad y = -1$</span> *(دترمینان ماتریس ضرایب برابر <span dir="ltr">$47 \times 53 - 28 \times 89 = 2491 - 2492 = -1$</span> است، بنابراین دستگاه به‌شدت بدوضعیت است).*
- **تحلیل تشریحی:**
  1. **محاسبه با ۳ رقم اعشار — بدون محورگیری (<span dir="ltr">$R_2 \leftarrow R_2 - \frac{89}{47}R_1$</span>):**
     - ضریب حذفی: <span dir="ltr">$m = \frac{89}{47} \approx 1.894$</span> (بزرگ‌تر از <span dir="ltr">$1$</span>، باعث تقویت خطا)
     - درایه جدید <span dir="ltr">$y$</span>: <span dir="ltr">$53 - 1.894(28) = 53 - 53.032 = -0.032$</span>
     - سمت راست جدید: <span dir="ltr">$36 - 1.894(19) = 36 - 35.986 = 0.014$</span>
     - نتیجه: <span dir="ltr">$y = \frac{0.014}{-0.032} = -0.438$</span> و <span dir="ltr">$x = \frac{19 - 28(-0.438)}{47} = 0.665$</span> (خطای بسیار زیاد نسبت به <span dir="ltr">$(1, -1)$</span>).
     *(در حالت ۳ رقم باارزش <span dir="ltr">$0.d_1 d_2 d_3 \times 10^n$</span> با <span dir="ltr">$m = 1.89$</span> حتی علامت‌ها برعکس می‌شود: <span dir="ltr">$y = +1.0, \; x = -0.191$</span>!)*
  2. **محاسبه با محورگیری (<span dir="ltr">$R_1 \leftrightarrow R_2$</span> برای انتخاب لولای بزرگ‌تر <span dir="ltr">$89$</span>):**
     - ضریب حذفی: <span dir="ltr">$m = \frac{47}{89} \approx 0.528$</span> (کوچک‌تر از <span dir="ltr">$1$</span>، بدون تقویت خطای گرد کردن)
     - با دقت ۳ رقم اعشار: <span dir="ltr">$28 - 0.528(53) = 0.016$</span> و <span dir="ltr">$19 - 0.528(36) = -0.008 \implies y = -0.500, \; x = 0.702$</span> (نزدیک‌تر به جواب واقعی نسبت به حالت بدون محورگیری).
- **نکته کلیدی حل تست:** محورگیری جزئی (انتخاب بزرگ‌ترین قدر مطلق در ستون به‌عنوان لولا) ضریب حذفی را به <span dir="ltr">$|m| \le 1$</span> محدود می‌کند و از بزرگ‌نمایی خطای round-off جلوگیری می‌کند؛ با این حال در دستگاه‌های بسیار بدوضعیت، افزایش دقت ممیز شناور نیز ضروری است.
- **نکات مرتبط در درسنامه:** ردیف ۱۸ و ردیف ۱۹ در [`notes.md`](./notes.md)

</details>

## فصل ۲: فضای برداری <span dir="ltr">$\mathbb{R}^n$</span>، ترکیب خطی و زیرفضاها

### سوال ۱۱ | مبحث: ترکیب خطی بردارها در <span dir="ltr">$\mathbb{R}^3$</span> | منبع: تمرین جزوه (مثال دوازدهم) | سطح: آسان

بررسی کنید آیا بردار <span dir="ltr">$v = (8, 0, 5)$</span> ترکیب خطی بردارهای <span dir="ltr">$u_1 = (1, 2, 3)$</span>، <span dir="ltr">$u_2 = (0, 1, 4)$</span> و <span dir="ltr">$u_3 = (2, -1, 1)$</span> هست یا نه، و سپس ضرایب ترکیب خطی را محاسبه کنید.

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** **بله**، ترکیب خطی است با ضرایب <span dir="ltr">$c_1 = 2, \quad c_2 = -1, \quad c_3 = 3$</span>؛ یعنی:
  

<div dir="ltr">

$$
v = 2u_1 - u_2 + 3u_3
$$

</div>

- **تحلیل تشریحی:**
  معادله برداری <span dir="ltr">$v = c_1 u_1 + c_2 u_2 + c_3 u_3$</span> را به شکل دستگاه خطی و ماتریس افزوده می‌نویسیم:

  

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 0 & 2 & 8 \\ 2 & 1 & -1 & 0 \\ 3 & 4 & 1 & 5 \end{array}\right]
$$

</div>

  1. **صفر کردن زیر لولای اول (<span dir="ltr">$a_{11} = 1$</span>):** با <span dir="ltr">$R_2 \leftarrow R_2 - 2R_1$</span> و <span dir="ltr">$R_3 \leftarrow R_3 - 3R_1$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 0 & 2 & 8 \\ 0 & 1 & -5 & -16 \\ 0 & 4 & -5 & -19 \end{array}\right]
$$

</div>

  2. **صفر کردن زیر لولای دوم (<span dir="ltr">$a_{22} = 1$</span>):** با <span dir="ltr">$R_3 \leftarrow R_3 - 4R_2$</span>:
     

<div dir="ltr">

$$
\left[\begin{array}{ccc|c} 1 & 0 & 2 & 8 \\ 0 & 1 & -5 & -16 \\ 0 & 0 & 15 & 45 \end{array}\right]
$$

</div>

  3. **یک کردن لولای سوم (<span dir="ltr">$R_3 \leftarrow \frac{1}{15}R_3$</span>) و پاک‌سازی بالای آن:**
     - <span dir="ltr">$c_3 = 3$</span>
     - <span dir="ltr">$c_2 = -16 + 5(3) = -1$</span>
     - <span dir="ltr">$c_1 = 8 - 2(3) = 2$</span>
  - **چک نهایی:** <span dir="ltr">$2(1,2,3) - (0,1,4) + 3(2,-1,1) = (2+0+6,\; 4-1-3,\; 6-4+3) = (8, 0, 5)$</span> ✅
- **نکته کلیدی حل تست:** برای بررسی ترکیب خطی بودن <span dir="ltr">$\vec{v}$</span>، بردارهای <span dir="ltr">$\vec{u}_i$</span> را **ستونی** بچینید و سازگاری دستگاه <span dir="ltr">$[u_1 \; u_2 \; u_3 \mid v]$</span> را چک کنید.
- **نکات مرتبط در درسنامه:** ردیف ۲۳ در [`notes.md`](./notes.md)

</details>

### سوال ۱۲ | مبحث: اثبات زیرفضای برداری در <span dir="ltr">$\mathbb{R}^3$</span> | منبع: تمرین جزوه (مثال سیزدهم) | سطح: آسان

نشان دهید مجموعه زیر یک زیرفضای برداری از <span dir="ltr">$\mathbb{R}^3$</span> است:

<div dir="ltr">

$$
W = \{(a,\; b,\; a+b) \mid a, b \in \mathbb{R}\}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** <span dir="ltr">$W$</span> نسبت به جمع برداری و ضرب اسکالر بسته است (و شامل بردار صفر است)، پس یک **زیرفضا از <span dir="ltr">$\mathbb{R}^3$</span>** است.
- **تحلیل تشریحی:**
  1. **ناتهی بودن (عضویت بردار صفر):** با قرار دادن <span dir="ltr">$a = 0, b = 0$</span> بردار <span dir="ltr">$(0, 0, 0) \in W$</span> است.
  2. **بستار تحت جمع برداری:** دو عضو دلخواه <span dir="ltr">$w_1 = (a_1, b_1, a_1 + b_1)$</span> و <span dir="ltr">$w_2 = (a_2, b_2, a_2 + b_2)$</span> از <span dir="ltr">$W$</span> انتخاب می‌کنیم:
     

<div dir="ltr">

$$
w_1 + w_2 = \big((a_1 + a_2),\; (b_1 + b_2),\; (a_1 + a_2) + (b_1 + b_2)\big)
$$

</div>

     چون مؤلفه سوم دقیقاً برابر مجموع مؤلفه اول و دوم است، پس <span dir="ltr">$w_1 + w_2 \in W$</span>.
  3. **بستار تحت ضرب اسکالر:** برای هر <span dir="ltr">$k \in \mathbb{R}$</span>:
     

<div dir="ltr">

$$
k w_1 = \big(ka_1,\; kb_1,\; k(a_1 + b_1)\big) = \big(ka_1,\; kb_1,\; ka_1 + kb_1\big) \in W
$$

</div>

  - **تفسیر هندسی:** مجموعه <span dir="ltr">$W$</span> همان صفحه <span dir="ltr">$x_1 + x_2 - x_3 = 0$</span> است که از مبدأ مختصات می‌گذرد (پنل ۳ در `rn-vector-properties-visual.png`).
- **نکته کلیدی حل تست:** هر مجموعه‌ای که تمام مؤلفه‌هایش ترکیب خطی همگن از پارامترهای آزاد باشند (بدون عدد ثابت و بدون توان)، قطعاً یک زیرفضا است.
- **نکات مرتبط در درسنامه:** ردیف ۲۴ و ردیف ۲۵ در [`notes.md`](./notes.md)

</details>

### سوال ۱۳ | مبحث: رد زیرفضای برداری با مثال نقض | منبع: تمرین جزوه (مثال چهاردهم) | سطح: آسان

نشان دهید مجموعه زیر یک زیرفضای برداری از <span dir="ltr">$\mathbb{R}^3$</span> **نیست**:

<div dir="ltr">

$$
W = \{(a,\; a^2,\; b) \mid a, b \in \mathbb{R}\}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** <span dir="ltr">$W$</span> نسبت به ضرب اسکالر (و جمع برداری) بسته **نیست**، پس زیرفضا نیست.
- **تحلیل تشریحی:**
  اگرچه بردار صفر <span dir="ltr">$(0, 0, 0)$</span> در <span dir="ltr">$W$</span> عضو است (به ازای <span dir="ltr">$a=0, b=0$</span>)، اما شرط بستار نقض می‌شود:
  - **نقض بستار ضرب اسکالر:** بردار <span dir="ltr">$w_1 = (1, 1, 0) \in W$</span> را در نظر بگیرید (<span dir="ltr">$a=1, b=0$</span>). با ضرب در اسکالر <span dir="ltr">$k = 2$</span>:
    

<div dir="ltr">

$$
2w_1 = (2, 2, 0)
$$

</div>

    اما در <span dir="ltr">$W$</span> مؤلفه دوم باید مربع مؤلفه اول باشد (<span dir="ltr">$2^2 = 4 \neq 2$</span>)؛ بنابراین <span dir="ltr">$2w_1 \notin W$</span>.
  - **نقض بستار جمع:** برای <span dir="ltr">$w_1 = (1, 1, 0)$</span> و <span dir="ltr">$w_2 = (1, 1, 0)$</span> داریم <span dir="ltr">$w_1 + w_2 = (2, 2, 0) \notin W$</span>.
  - **تفسیر هندسی:** <span dir="ltr">$W$</span> یک سطح خمیده سهمیوار (<span dir="ltr">$x_2 = x_1^2$</span>) است؛ وقتی بردار روی سطح را ۲ برابر می‌کنیم از سطح بیرون می‌افتد (پنل ۴ در `rn-vector-properties-visual.png`).
- **نکته کلیدی حل تست:** عضویت بردار صفر شرط **لازم** است اما **کافی نیست**؛ وجود هر عبارت غیرخطی مثل <span dir="ltr">$a^2$</span> بلافاصله زیرفضا بودن را رد می‌کند.
- **نکات مرتبط در درسنامه:** ردیف ۲۴ و ردیف ۲۵ در [`notes.md`](./notes.md)

</details>

### سوال ۱۴ | مبحث: اثبات زیرفضا بودن مجموعه جواب‌های دستگاه همگن | منبع: تمرین جزوه (مثال پانزدهم) | سطح: متوسط

نشان دهید مجموعه جواب‌های دستگاه معادلات همگن زیر یک زیرفضا از <span dir="ltr">$\mathbb{R}^4$</span> است و شکل کلی جواب‌ها را به دست آورید:

<div dir="ltr">

$$
\begin{cases} x_1 - x_2 + x_3 + 2x_4 = 0 \\ x_1 - 3x_3 + 2x_4 = 0 \\ 2x_1 - x_2 - 2x_3 + 4x_4 = 0 \end{cases}
$$

</div>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** مجموعه جواب‌ها یک زیرفضا از <span dir="ltr">$\mathbb{R}^4$</span> با دو متغیر آزاد <span dir="ltr">$x_3 = r, \; x_4 = s$</span> است:
  

<div dir="ltr">

$$
X = r \begin{bmatrix} 3 \\ 4 \\ 1 \\ 0 \end{bmatrix} + s \begin{bmatrix} -2 \\ 0 \\ 0 \\ 1 \end{bmatrix}, \qquad r, s \in \mathbb{R}
$$

</div>

- **تحلیل تشریحی:**
  1. **اثبات عمومی زیرفضا بودن (برای هر دستگاه همگن <span dir="ltr">$AX = 0$</span>):**
     - <span dir="ltr">$A\vec{0} = \vec{0}$</span> (مبدأ عضو مجموعه جواب‌هاست).
     - اگر <span dir="ltr">$X_1$</span> و <span dir="ltr">$X_2$</span> دو جواب دستگاه باشند (<span dir="ltr">$AX_1 = 0$</span> و <span dir="ltr">$AX_2 = 0$</span>)، آنگاه:
       

<div dir="ltr">

$$
A(X_1 + X_2) = AX_1 + AX_2 = 0 + 0 = 0 \implies X_1 + X_2 \in W
$$

</div>

     - و برای هر اسکالر <span dir="ltr">$k \in \mathbb{R}$</span>:
       

<div dir="ltr">

$$
A(kX_1) = k(AX_1) = k \cdot 0 = 0 \implies kX_1 \in W
$$

</div>

     پس مجموعه جواب‌ها نسبت به جمع و ضرب اسکالر بسته و یک زیرفضا از <span dir="ltr">$\mathbb{R}^4$</span> است.
  2. **یافتن جواب کلی با RREF:**
     

<div dir="ltr">

$$
A = \begin{bmatrix} 1 & -1 & 1 & 2 \\ 1 & 0 & -3 & 2 \\ 2 & -1 & -2 & 4 \end{bmatrix}
$$

</div>

     با <span dir="ltr">$R_2 \leftarrow R_2 - R_1$</span> و <span dir="ltr">$R_3 \leftarrow R_3 - 2R_1$</span>:
     

<div dir="ltr">

$$
\begin{bmatrix} 1 & -1 & 1 & 2 \\ 0 & 1 & -4 & 0 \\ 0 & 1 & -4 & 0 \end{bmatrix}
$$

</div>

     سپس <span dir="ltr">$R_3 \leftarrow R_3 - R_2$</span> و <span dir="ltr">$R_1 \leftarrow R_1 + R_2$</span>:
     

<div dir="ltr">

$$
\text{RREF}(A) = \begin{bmatrix} 1 & 0 & -3 & 2 \\ 0 & 1 & -4 & 0 \\ 0 & 0 & 0 & 0 \end{bmatrix}
$$

</div>

     با قرار دادن <span dir="ltr">$x_3 = r$</span> و <span dir="ltr">$x_4 = s$</span>:
     

<div dir="ltr">

$$
x_1 = 3r - 2s, \quad x_2 = 4r, \quad x_3 = r, \quad x_4 = s
$$

</div>

- **نکته کلیدی حل تست:** سطر سوم دقیقاً مجموع سطر اول و دوم بود (<span dir="ltr">$R_3 = R_1 + R_2$</span>)؛ بنابراین سطر سوم صفر شده و ۲ متغیر آزاد (فضای جواب دوبعدی در <span dir="ltr">$\mathbb{R}^4$</span>) ایجاد می‌شود.
- **نکات مرتبط در درسنامه:** ردیف ۱۷ و ردیف ۲۶ در [`notes.md`](./notes.md)

</details>

### سوال ۱۵ | مبحث: خواص فضای برداری و زیرفضاها در <span dir="ltr">$\mathbb{R}^3$</span> | منبع: تألیفی استاندارد کنکور | سطح: متوسط

کدام یک از زیرمجموعه‌های زیر یک **زیرفضای برداری** از <span dir="ltr">$\mathbb{R}^3$</span> است؟

1. <span dir="ltr">$W_1 = \{(x, y, z) \in \mathbb{R}^3 \mid x + 2y - z = 1\}$</span>
2. <span dir="ltr">$W_2 = \{(x, y, z) \in \mathbb{R}^3 \mid x \ge 0,\; y \ge 0,\; z \ge 0\}$</span>
3. <span dir="ltr">$W_3 = \{(x, y, z) \in \mathbb{R}^3 \mid 3x - y + 4z = 0 \text{ و } x + 2z = 0\}$</span>
4. <span dir="ltr">$W_4 = \{(x, y, z) \in \mathbb{R}^3 \mid x \cdot y = 0\}$</span>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۳
- **تحلیل تشریحی:**
  - **گزینه ۱ (<span dir="ltr">$W_1$</span>):** بردار صفر <span dir="ltr">$(0, 0, 0)$</span> در معادله <span dir="ltr">$0 + 0 - 0 = 1$</span> صدق نمی‌کند؛ پس زیرفضا نیست.
  - **گزینه ۲ (<span dir="ltr">$W_2$</span>):** نسبت به ضرب در اسکالر منفی بسته نیست (مثلاً <span dir="ltr">$(1, 1, 1) \in W_2$</span> اما <span dir="ltr">$(-1)(1, 1, 1) = (-1, -1, -1) \notin W_2$</span>).
  - **گزینه ۳ (<span dir="ltr">$W_3$</span>):** مجموعه جواب‌های یک دستگاه معادلات خطی **همگن** (اشتراک دو صفحه گذرنده از مبدأ) است؛ بنابراین همواره یک زیرفضای برداری از <span dir="ltr">$\mathbb{R}^3$</span> است.
  - **گزینه ۴ (<span dir="ltr">$W_4$</span>):** اجتماع دو صفحه <span dir="ltr">$x = 0$</span> و <span dir="ltr">$y = 0$</span> است و نسبت به جمع بسته نیست؛ مثلاً <span dir="ltr">$(1, 0, 0) \in W_4$</span> و <span dir="ltr">$(0, 1, 0) \in W_4$</span> اما مجموعشان <span dir="ltr">$(1, 1, 0)$</span> شرط <span dir="ltr">$x \cdot y = 0$</span> را نقض می‌کند.
- **نکته کلیدی حل تست:** با تست ۵ ثانیه‌ای مبدأ و خطی بودن، گزینه‌های ۱، ۲ و ۴ فوراً حذف می‌شوند.
- **نکات مرتبط در درسنامه:** ردیف ۲۵، ردیف ۲۶ و ردیف ۲۷ در [`notes.md`](./notes.md)

</details>

### سوال ۱۶ | مبحث: خواص بردارها، نامساوی کوشی-شوارتز و زیرفضاها در <span dir="ltr">$\mathbb{R}^n$</span> | منبع: تألیفی استاندارد کنکور | سطح: متوسط

کدام گزاره در فضای برداری <span dir="ltr">$\mathbb{R}^n$</span> همواره **نادرست** است؟

1. اشتراک دو زیرفضای برداری <span dir="ltr">$W_1$</span> و <span dir="ltr">$W_2$</span> از <span dir="ltr">$\mathbb{R}^n$</span> همواره یک زیرفضای برداری از <span dir="ltr">$\mathbb{R}^n$</span> است.
2. برای هر دو بردار <span dir="ltr">$\vec{u}, \vec{v} \in \mathbb{R}^n$</span> همواره <span dir="ltr">$|\vec{u} \cdot \vec{v}| \le \|\vec{u}\| \|\vec{v}\|$</span> برقرار است.
3. اجتماع دو زیرفضای برداری <span dir="ltr">$W_1$</span> و <span dir="ltr">$W_2$</span> از <span dir="ltr">$\mathbb{R}^n$</span> همواره یک زیرفضای برداری از <span dir="ltr">$\mathbb{R}^n$</span> است.
4. برای هر بردار <span dir="ltr">$\vec{u} \in \mathbb{R}^n$</span> و هر اسکالر <span dir="ltr">$k \in \mathbb{R}$</span> داریم <span dir="ltr">$\|k\vec{u}\| = |k|\|\vec{u}\|$</span>.

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۳
- **تحلیل تشریحی:**
  - **گزینه ۱:** درست است (اشتراک هر تعداد زیرفضا همیشه زیرفضا است).
  - **گزینه ۲:** درست است (نامساوی کوشی-شوارتز در <span dir="ltr">$\mathbb{R}^n$</span>).
  - **گزینه ۳:** **نادرست است!** اجتماع دو زیرفضا (مثلاً محور <span dir="ltr">$x$</span> و محور <span dir="ltr">$y$</span> در <span dir="ltr">$\mathbb{R}^2$</span>) نسبت به جمع برداری بسته نیست؛ اجتماع <span dir="ltr">$W_1 \cup W_2$</span> فقط زمانی زیرفضا است که یکی زیرمجموعه دیگری باشد.
  - **گزینه ۴:** درست است (خاصیت همگنی نرم اقلیدسی).
- **نکته کلیدی حل تست:** یکی از پرتکرارترین تله‌های کنکور جبر خطی، تفاوت اشتراک (همیشه زیرفضا) و اجتماع (معمولاً غیرزیرفضا) دو زیرفضای برداری است.
- **نکات مرتبط در درسنامه:** ردیف ۲۲ و ردیف ۲۷ در [`notes.md`](./notes.md)

</details>
