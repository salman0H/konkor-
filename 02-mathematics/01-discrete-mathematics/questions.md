# بانک سوالات: ریاضیات گسسته (Discrete Mathematics)

- **مجموعه امتحانی:** ریاضیات (Mathematics) — ضریب ۲
- **کنکور هدف:** کارشناسی ارشد مهندسی کامپیوتر ۱۴۰۶
- **تعداد سوالات ثبت‌شده:** ۸
- **دسترسی سریع:** [درسنامه و نکات (`notes.md`)](./notes.md) | [فهرست کل دروس (`README.md`)](../../README.md) | [اصول نگارش (`RULES.md`)](../../RULES.md)

## فهرست مباحث و سوالات
- **فصل ۱: حساب گزاره‌ها و منطق ریاضی** — سوالات ۱ تا ۸ *(یادآوری: در کنکور ۱۴۰۳ سوالات ۴۰ تا ۴۵ ریاضیات گسسته به ترکیبیات، اصل لانه کبوتری و نظریه گراف اختصاص داشته و سوالی از حساب گزاره‌ها مطرح نشده است.)*

## فصل ۱: حساب گزاره‌ها و منطق ریاضی

### سوال ۱ | مبحث: حساب گزاره‌ها | منبع: کنکور ۱۴۰۴ (سوال ۴۲ - دفترچه ۳۳۵C) | سطح: آسان

نقیض گزاره زیر چیست؟

> اگر آن ترک شیرازی به دست آرد دل ما را  
> به خال هندویش بخشم سمرقند و بخارا را

1. ترک شیرازی دل ما را به دست می‌آورد و به خال هندویش سمرقند و بخارا را نمی‌بخشم.
2. ترک شیرازی دل ما را به دست می‌آورد و به خال هندویش سمرقند یا بخارا را نمی‌بخشم.
3. اگر به خال هندوی ترک شیرازی سمرقند و بخارا را ببخشم آنگاه دل ما را به دست می‌آورد.
4. ترک شیرازی دل ما را به دست نمی‌آورد و به خال هندویش سمرقند و بخارا را نمی‌بخشم.

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۲
- **تحلیل تشریحی:**
  1. گزاره داده‌شده به فرم یک گزاره شرطی <span dir="ltr">$P \rightarrow (Q \wedge R)$</span> است که در آن:
     - <span dir="ltr">$P$</span>: «ترک شیرازی دل ما را به دست آرد»
     - <span dir="ltr">$Q$</span>: «به خال هندویش سمرقند را بخشم»
     - <span dir="ltr">$R$</span>: «به خال هندویش بخارا را بخشم»
  2. طبق قانون نقیض گزاره شرطی داریم:
     

<div dir="ltr">

$$
\neg(P \rightarrow S) \equiv P \wedge \neg S
$$

</div>

  3. با قرار دادن <span dir="ltr">$S \equiv Q \wedge R$</span> و اعمال قانون دمورگان (<span dir="ltr">$\neg(Q \wedge R) \equiv \neg Q \vee \neg R$</span>)، نقیض کل گزاره برابر است با:
     

<div dir="ltr">

$$
P \wedge (\neg Q \vee \neg R)
$$

</div>

  4. معادل فارسی این عبارت می‌شود: «ترک شیرازی دل ما را به دست می‌آورد و به خال هندویش سمرقند یا بخارا را نمی‌بخشم» (گزینه ۲).
- **نکته کلیدی حل تست:** نقیض گزاره شرطی <span dir="ltr">$P \rightarrow Q$</span> یک ترکیب عطفی به شکل <span dir="ltr">$P \wedge \neg Q$</span> است و هنگام نقیض کردن «سمرقند و بخارا»، طبق دمورگان «و» به «یا» تبدیل می‌شود.
- **نکات مرتبط در درسنامه:** ردیف ۵، ردیف ۶ و ردیف ۱۴ در [`notes.md`](./notes.md)

</details>

### سوال ۲ | مبحث: حساب گزاره‌ها و سورها | منبع: کنکور ۱۴۰۱ (سوال ۴۵ - دفترچه ۶۶۴B) | سطح: متوسط

کدام یک از هم‌ارزی‌های منطقی زیر، (به ترتیب الف و ب) همیشه برقرار است؟

- الف) <span dir="ltr">$\neg(\exists x [P(x) \wedge Q(x)]) \equiv \forall x [P(x) \rightarrow \neg Q(x)]$</span>
- ب) <span dir="ltr">$(((p \rightarrow q) \wedge ((q \wedge r) \rightarrow s) \wedge r) \rightarrow (p \rightarrow s)) \equiv \text{True}$</span>

1. درست، درست
2. نادرست، درست
3. درست، نادرست
4. نادرست، نادرست

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۱
- **تحلیل تشریحی:**
  - **بررسی گزاره (الف):** با استفاده از قانون دمورگان برای سورها (<span dir="ltr">$\neg \exists x \, A(x) \equiv \forall x \, \neg A(x)$</span>)، سپس دمورگان گزاره‌ای و تعریف شرطی داریم:
    

<div dir="ltr">

$$
\neg(\exists x [P(x) \wedge Q(x)]) \equiv \forall x \, \neg(P(x) \wedge Q(x)) \equiv \forall x [\neg P(x) \vee \neg Q(x)] \equiv \forall x [P(x) \rightarrow \neg Q(x)]
$$

</div>

    بنابراین هم‌ارزی (الف) **درست** است.
  - **بررسی گزاره (ب):** برای بررسی توتولوژی بودن عبارت شرطی، با فرض خلف فرض می‌کنیم مقدم درست باشد:
    1. <span dir="ltr">$p \rightarrow q$</span> درست است.
    2. <span dir="ltr">$(q \wedge r) \rightarrow s$</span> درست است.
    3. <span dir="ltr">$r$</span> درست است.
    اگر <span dir="ltr">$p$</span> نادرست باشد، <span dir="ltr">$p \rightarrow s$</span> خودبه‌خود درست است. اگر <span dir="ltr">$p$</span> درست باشد، از (۱) نتیجه می‌شود <span dir="ltr">$q$</span> درست است. چون <span dir="ltr">$r$</span> هم درست است، پس <span dir="ltr">$q \wedge r$</span> درست است و از (۲) نتیجه می‌شود <span dir="ltr">$s$</span> درست است؛ بنابراین <span dir="ltr">$p \rightarrow s$</span> درست خواهد بود. پس مقدم نمی‌تواند درست و تالی نادرست باشد و کل عبارت یک توتولوژی (<span dir="ltr">$\text{True}$</span>) است. در نتیجه (ب) نیز **درست** است.
- **نکته کلیدی حل تست:** برای بررسی توتولوژی بودن یک گزاره شرطی مرکب، روش «فرض خلف» (بررسی امکان درست بودن مقدم و نادرست بودن تالی به صورت هم‌زمان) بسیار سریع‌تر از رسم جدول ارزش است.
- **نکات مرتبط در درسنامه:** ردیف ۳، ردیف ۸ و ردیف ۱۲ در [`notes.md`](./notes.md)

</details>

### سوال ۳ | مبحث: منطق محمولات و توزیع‌پذیری سورها | منبع: کنکور ۱۴۰۰ (سوال ۴۵ - دفترچه ۸۳۰A) | سطح: متوسط

اگر <span dir="ltr">$P(x)$</span> و <span dir="ltr">$Q(x)$</span> دو گزاره‌نما باشند، کدام عبارت منطقی زیر همیشه درست است؟

- الف) <span dir="ltr">$[\exists x (P(x) \wedge Q(x))] \Leftrightarrow [(\exists x P(x)) \wedge (\exists x Q(x))]$</span>
- ب) <span dir="ltr">$[\forall x (P(x) \rightarrow Q(x))] \rightarrow [(\exists x P(x)) \rightarrow (\forall x Q(x))]$</span>

1. (الف) درست، (ب) درست
2. (الف) درست، (ب) نادرست
3. (الف) نادرست، (ب) درست
4. (الف) نادرست، (ب) نادرست

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۴
- **تحلیل تشریحی:**
  - **بررسی (الف):** سور وجودی (<span dir="ltr">$\exists$</span>) نسبت به ترکیب عطفی (<span dir="ltr">$\wedge$</span>) توزیع‌پذیر نیست (جهت برگشت از راست به چپ همیشه برقرار نیست). در مجموعه اعداد صحیح فرض کنیم <span dir="ltr">$P(x)$</span>: «<span dir="ltr">$x$</span> زوج است» و <span dir="ltr">$Q(x)$</span>: «<span dir="ltr">$x$</span> فرد است». آنگاه <span dir="ltr">$\exists x P(x)$</span> و <span dir="ltr">$\exists x Q(x)$</span> هر دو درست‌اند (سمت راست درست)، اما هیچ عددی هم‌زمان زوج و فرد نیست، پس <span dir="ltr">$\exists x (P(x) \wedge Q(x))$</span> نادرست است. در نتیجه (الف) **نادرست** است.
  - **بررسی (ب):** در مجموعه اعداد صحیح فرض کنید <span dir="ltr">$P(x): x > 0$</span> و <span dir="ltr">$Q(x): x > -1$</span>. در این حالت:
    - <span dir="ltr">$\forall x (P(x) \rightarrow Q(x))$</span> درست است (هر عدد مثبتی بزرگ‌تر از <span dir="ltr">$-1$</span> است).
    - <span dir="ltr">$\exists x P(x)$</span> درست است (مثلاً برای <span dir="ltr">$x = 1$</span>).
    - اما <span dir="ltr">$\forall x Q(x)$</span> نادرست است (مثلاً برای <span dir="ltr">$x = -5$</span> برقرار نیست).
    پس <span dir="ltr">$(\exists x P(x)) \rightarrow (\forall x Q(x))$</span> نادرست و مقدم عبارت کل درست است؛ در نتیجه کل گزاره (ب) نیز **نادرست** است.
- **نکته کلیدی حل تست:** سور <span dir="ltr">$\exists$</span> روی <span dir="ltr">$\vee$</span> و سور <span dir="ltr">$\forall$</span> روی <span dir="ltr">$\wedge$</span> توزیع‌پذیرند، اما سور <span dir="ltr">$\exists$</span> روی <span dir="ltr">$\wedge$</span> و سور <span dir="ltr">$\forall$</span> روی <span dir="ltr">$\vee$</span> توزیع‌پذیر نیستند.
- **نکات مرتبط در درسنامه:** ردیف ۹ در [`notes.md`](./notes.md)

</details>

### سوال ۴ | مبحث: هم‌ارزی عبارات سوری | منبع: کنکور ۱۳۹۸ (سوال ۴۸ - دفترچه ۹۳۴C) | سطح: متوسط

اگر <span dir="ltr">$M$</span> و <span dir="ltr">$F$</span> دو گزاره‌نما باشند، بزرگ‌ترین مجموعه عبارات هم‌ارز از بین عبارت‌های زیر چه اندازه‌ای دارد؟

- <span dir="ltr">$\forall x [M(x) \rightarrow \neg F(x)]$</span>
- <span dir="ltr">$\neg \exists x [F(x) \wedge M(x)]$</span>
- <span dir="ltr">$\forall x [F(x) \rightarrow \neg M(x)]$</span>
- <span dir="ltr">$\forall x [M(x) \rightarrow F(x)]$</span>
- <span dir="ltr">$\neg \forall x [\neg F(x) \vee \neg M(x)]$</span>
- <span dir="ltr">$\forall x [\neg (M(x) \wedge \neg F(x))]$</span>
- <span dir="ltr">$\neg \exists x [M(x) \wedge \neg F(x)]$</span>

1. ۱
2. ۲
3. ۳
4. ۴

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۳
- **تحلیل تشریحی:**
  هر یک از ۷ عبارت را با تبدیل شرطی به فصل و اعمال قوانین دمورگان ساده می‌کنیم:
  1. <span dir="ltr">$\forall x [M(x) \rightarrow \neg F(x)] \equiv \forall x [\neg M(x) \vee \neg F(x)]$</span>
  2. <span dir="ltr">$\neg \exists x [F(x) \wedge M(x)] \equiv \forall x [\neg F(x) \vee \neg M(x)]$</span> (هم‌ارز با ۱)
  3. <span dir="ltr">$\forall x [F(x) \rightarrow \neg M(x)] \equiv \forall x [\neg F(x) \vee \neg M(x)]$</span> (هم‌ارز با ۱ و ۲)
  4. <span dir="ltr">$\forall x [M(x) \rightarrow F(x)] \equiv \forall x [\neg M(x) \vee F(x)]$</span>
  5. <span dir="ltr">$\neg \forall x [\neg F(x) \vee \neg M(x)] \equiv \exists x [F(x) \wedge M(x)]$</span> (با هیچ‌کدام هم‌ارز نیست)
  6. <span dir="ltr">$\forall x [\neg (M(x) \wedge \neg F(x))] \equiv \forall x [\neg M(x) \vee F(x)]$</span> (هم‌ارز با ۴)
  7. <span dir="ltr">$\neg \exists x [M(x) \wedge \neg F(x)] \equiv \forall x [\neg M(x) \vee F(x)]$</span> (هم‌ارز با ۴ و ۶)

  بنابراین دو دسته عبارت هم‌ارز با اندازه ۳ داریم (<span dir="ltr">$\{1, 2, 3\}$</span> و <span dir="ltr">$\{4, 6, 7\}$</span>) و بزرگ‌ترین مجموعه عبارات هم‌ارز اندازه **۳** دارد.
- **نکته کلیدی حل تست:** سریع‌ترین روش مقایسه هم‌ارزی عبارات سوری، بازنویسی همه آن‌ها به فرم بدون <span dir="ltr">$\rightarrow$</span> و آوردن نقیض‌ها به داخل سورها با قوانین دمورگان است.
- **نکات مرتبط در درسنامه:** ردیف ۳، ردیف ۸ و ردیف ۱۳ در [`notes.md`](./notes.md)

</details>

### سوال ۵ | مبحث: قواعد استنتاج منطقی | منبع: کنکور ۱۳۹۶ (سوال ۴۸ - دفترچه ۳۲۱C) | سطح: متوسط

کدام یک از گزاره‌های زیر را حذف کنیم تا از سه گزاره‌ی باقی‌مانده نتیجه‌ی <span dir="ltr">$s \wedge r$</span> قابل استنتاج باشد؟

1. <span dir="ltr">$p \rightarrow \neg q$</span>
2. <span dir="ltr">$\neg p \rightarrow s$</span>
3. <span dir="ltr">$q \wedge r$</span>
4. <span dir="ltr">$s \rightarrow r$</span>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۴
- **تحلیل تشریحی:**
  برای آنکه <span dir="ltr">$s \wedge r$</span> استنتاج شود، باید هم <span dir="ltr">$s$</span> و هم <span dir="ltr">$r$</span> از مقدمات باقی‌مانده به دست آیند:
  1. با حذف گزینه ۴ (<span dir="ltr">$s \rightarrow r$</span>)، مقدمات باقی‌مانده عبارت‌اند از: <span dir="ltr">$p \rightarrow \neg q$</span>، <span dir="ltr">$\neg p \rightarrow s$</span> و <span dir="ltr">$q \wedge r$</span>.
  2. از <span dir="ltr">$q \wedge r$</span> با قاعده ساده‌سازی (Simplification) هر دو گزاره <span dir="ltr">$q$</span> و <span dir="ltr">$r$</span> به دست می‌آیند.
  3. از <span dir="ltr">$q$</span> (یعنی <span dir="ltr">$\neg(\neg q)$</span>) و <span dir="ltr">$p \rightarrow \neg q$</span>، با قاعده نقیض تالی (Modus Tollens) نتیجه می‌شود <span dir="ltr">$\neg p$</span>.
  4. از <span dir="ltr">$\neg p$</span> و <span dir="ltr">$\neg p \rightarrow s$</span>، با قاعده وضع مقدم (Modus Ponens) نتیجه می‌شود <span dir="ltr">$s$</span>.
  5. از ترکیب عطفی <span dir="ltr">$s$</span> و <span dir="ltr">$r$</span>، نتیجه <span dir="ltr">$s \wedge r$</span> حاصل می‌شود.
  در مقابل، با حذف هر یک از گزینه‌های ۱، ۲ یا ۳، امکان استنتاج یکی از متغیرهای <span dir="ltr">$s$</span> یا <span dir="ltr">$r$</span> از بین می‌رود.
- **نکته کلیدی حل تست:** مقدمه‌ای که نتیجه‌اش (<span dir="ltr">$r$</span>) قبلاً به‌صورت مستقیم از مقدمه دیگری (<span dir="ltr">$q \wedge r$</span>) استنتاج شده، اضافی است.
- **نکات مرتبط در درسنامه:** ردیف ۱۱ در [`notes.md`](./notes.md)

</details>

### سوال ۶ | مبحث: استنتاج در منطق محمولات | منبع: کنکور ۱۳۹۵ (سوال ۴۳ - دفترچه ۳۲۰A) | سطح: آسان

اگر بدانیم «موبایل یک اسباب‌بازی است» و «اسباب‌بازی‌ها بامزه‌اند» و «برخی از اسباب‌بازی‌ها مضر هستند»، آنگاه کدام یک از گزاره‌های زیر لزوماً درست **نیست**؟ («برخی» به معنی وجود حداقل یکی است.)

1. برخی از موبایل‌ها مضر هستند.
2. تمام موبایل‌های مضر بامزه‌اند.
3. برخی اسباب‌بازی‌های بامزه مضرند.
4. برخی موبایل‌ها بامزه‌اند.

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۱
- **تحلیل تشریحی:**
  مقدمات را به زبان منطق محمولات (با فرض ناتهی بودن مجموعه موبایل‌ها) می‌نویسیم:
  - مقدمه ۱: <span dir="ltr">$\forall x (M(x) \rightarrow T(x))$</span> (هر موبایل یک اسباب‌بازی است).
  - مقدمه ۲: <span dir="ltr">$\forall x (T(x) \rightarrow F(x))$</span> (هر اسباب‌بازی بامزه است).
  - مقدمه ۳: <span dir="ltr">$\exists x (T(x) \wedge H(x))$</span> (برخی اسباب‌بازی‌ها مضرند).

  بررسی گزینه‌ها:
  - از (۱) و (۲) با قیاس شرطی (Hypothetical Syllogism) نتیجه می‌شود <span dir="ltr">$\forall x (M(x) \rightarrow F(x))$</span> (همه موبایل‌ها بامزه‌اند). پس تمام موبایل‌های مضر نیز بامزه‌اند (گزینه ۲ درست) و موبایل‌ها بامزه‌اند (گزینه ۴ درست).
  - از (۲) و (۳) نتیجه می‌شود آن اسباب‌بازی مضری که وجود دارد حتماً بامزه هم هست: <span dir="ltr">$\exists x (T(x) \wedge F(x) \wedge H(x))$</span> (گزینه ۳ درست).
  - اما در **گزینه ۱**، ممکن است هیچ‌یک از اسباب‌بازی‌های مضر از نوع موبایل نباشند؛ پس «برخی از موبایل‌ها مضر هستند» لزوماً درست **نیست**.
- **نکته کلیدی حل تست:** از ترکیب دو گزاره «همه <span dir="ltr">$A$</span>ها <span dir="ltr">$B$</span> هستند» و «برخی <span dir="ltr">$B$</span>ها <span dir="ltr">$C$</span> هستند» نمی‌توان نتیجه گرفت «برخی <span dir="ltr">$A$</span>ها <span dir="ltr">$C$</span> هستند» (مغالطه عدم استغراق حد وسط).
- **نکات مرتبط در درسنامه:** ردیف ۱۱، ردیف ۱۵ و ردیف ۱۶ در [`notes.md`](./notes.md)

</details>

### سوال ۷ | مبحث: سورهای تودرتو در عالم اعداد صحیح | منبع: تمرین استاندارد جزوه | سطح: آسان

در عالم اعداد صحیح (<span dir="ltr">$\mathbb{Z}$</span>)، گزاره‌نمای <span dir="ltr">$P(x, y): 2y - x = y + x^2$</span> داده شده است. کدام‌یک از گزاره‌های زیر درست است؟

1. <span dir="ltr">$\forall y \, \exists x \, P(x, y)$</span>
2. <span dir="ltr">$\forall x \, \exists y \, P(x, y)$</span>
3. <span dir="ltr">$\exists x \, \forall y \, P(x, y)$</span>
4. <span dir="ltr">$\exists y \, \forall x \, P(x, y)$</span>

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۲
- **تحلیل تشریحی:**
  1. ابتدا معادله <span dir="ltr">$2y - x = y + x^2$</span> را مرتب می‌کنیم تا یک متغیر بر حسب متغیر دیگر نوشته شود:
     

<div dir="ltr">

$$
y = x^2 + x
$$

</div>

  2. **بررسی گزینه ۲ (<span dir="ltr">$\forall x \, \exists y \, P(x, y)$</span>):** چون عالم اعداد صحیح (<span dir="ltr">$\mathbb{Z}$</span>) تحت جمع و ضرب بسته است، به ازای هر عدد صحیح دلخواه <span dir="ltr">$x$</span>، مقدار <span dir="ltr">$y = x^2 + x$</span> قطعاً یک عدد صحیح خواهد بود. پس برای هر <span dir="ltr">$x$</span>، حداقل یک <span dir="ltr">$y$</span> صحیح وجود دارد و این گزینه **درست** است.
  3. **رد سایر گزینه‌ها:**
     - **گزینه ۱ (<span dir="ltr">$\forall y \, \exists x$</span>):** برای <span dir="ltr">$y = 1$</span> معادله <span dir="ltr">$x^2 + x = x(x+1) = 1$</span> هیچ جواب صحیحی ندارد، زیرا حاصل‌ضرب دو عدد صحیح متوالی همواره زوج است.
     - **گزینه ۳ (<span dir="ltr">$\exists x \, \forall y$</span>):** با ثابت گرفتن <span dir="ltr">$x$</span>، مقدار <span dir="ltr">$x^2 + x$</span> تنها یک عدد ثابت است و نمی‌تواند با همه مقادیر <span dir="ltr">$y$</span> برابر باشد.
     - **گزینه ۴ (<span dir="ltr">$\exists y \, \forall x$</span>):** با تغییر <span dir="ltr">$x$</span>، مقدار <span dir="ltr">$x^2 + x$</span> تغییر می‌کند و یک <span dir="ltr">$y$</span> ثابت نمی‌تواند برای همه <span dir="ltr">$x$</span>ها برقرار باشد.
- **نکته کلیدی حل تست:** هر وقت در عالم <span dir="ltr">$\mathbb{Z}$</span> بتوان یک متغیر (<span dir="ltr">$y$</span>) را بدون کسر و رادیکال بر حسب متغیر دیگر (<span dir="ltr">$x$</span>) نوشت، گزاره <span dir="ltr">$\forall x \, \exists y$</span> برقرار است.
- **نکات مرتبط در درسنامه:** ردیف ۱۷ در [`notes.md`](./notes.md)

</details>

### سوال ۸ | مبحث: استنتاج منطقی با رزولوشن | منبع: تمرین استاندارد جزوه | سطح: متوسط

از مقدمات زیر، چه نتیجه‌ای می‌توان گرفت؟

- اگر <span dir="ltr">$A$</span> سخت کار کند آنگاه <span dir="ltr">$B$</span> یا <span dir="ltr">$C$</span> خوشگذران هستند.
- اگر <span dir="ltr">$B$</span> خوشگذران باشد آنگاه <span dir="ltr">$A$</span> سخت کار نخواهد کرد.
- اگر <span dir="ltr">$D$</span> خوشگذران باشد آنگاه <span dir="ltr">$C$</span> خوشگذران نیست.

1. اگر <span dir="ltr">$A$</span> سخت کار کند آنگاه <span dir="ltr">$D$</span> خوشگذران نیست.
2. اگر <span dir="ltr">$B$</span> خوشگذران باشد آنگاه <span dir="ltr">$A$</span> سخت کار خواهد کرد.
3. اگر <span dir="ltr">$C$</span> خوشگذران باشد آنگاه <span dir="ltr">$B$</span> خوشگذران خواهد بود.
4. اگر <span dir="ltr">$C$</span> خوشگذران باشد آنگاه <span dir="ltr">$D$</span> خوشگذران هست.

<details>
<summary>مشاهده پاسخ کلیدی و تحلیل تشریحی</summary>

- **پاسخ صحیح:** گزینه ۱
- **تحلیل تشریحی:**
  1. تعریف گزاره‌ها: <span dir="ltr">$A$</span> («<span dir="ltr">$A$</span> سخت کار کند»)، <span dir="ltr">$B$</span> («<span dir="ltr">$B$</span> خوشگذران باشد»)، <span dir="ltr">$C$</span> («<span dir="ltr">$C$</span> خوشگذران باشد»)، <span dir="ltr">$D$</span> («<span dir="ltr">$D$</span> خوشگذران باشد»).
  2. تبدیل مقدمات به فرم فصلی با استفاده از <span dir="ltr">$p \rightarrow q \equiv \neg p \vee q$</span>:
     - مقدمه ۱: <span dir="ltr">$A \rightarrow (B \vee C) \equiv \neg A \vee B \vee C$</span>
     - مقدمه ۲: <span dir="ltr">$B \rightarrow \neg A \equiv \neg B \vee \neg A$</span>
     - مقدمه ۳: <span dir="ltr">$D \rightarrow \neg C \equiv \neg D \vee \neg C$</span>
  3. اعمال قاعده رزولوشن (Resolution):
     - از (۱) و (۲) با حذف <span dir="ltr">$B$</span> و <span dir="ltr">$\neg B$</span>:
       

<div dir="ltr">

$$
(\neg A \vee B \vee C) \wedge (\neg B \vee \neg A) \Rightarrow \neg A \vee \neg A \vee C \equiv \neg A \vee C
$$

</div>

     - از نتیجه قبل (<span dir="ltr">$\neg A \vee C$</span>) و مقدمه (۳) (<span dir="ltr">$\neg D \vee \neg C$</span>) با حذف <span dir="ltr">$C$</span> و <span dir="ltr">$\neg C$</span>:
       

<div dir="ltr">

$$
(\neg A \vee C) \wedge (\neg D \vee \neg C) \Rightarrow \neg A \vee \neg D
$$

</div>

  4. تبدیل به فرم شرطی:
     

<div dir="ltr">

$$
\neg A \vee \neg D \equiv A \rightarrow \neg D
$$

</div>

     یعنی: **«اگر <span dir="ltr">$A$</span> سخت کار کند آنگاه <span dir="ltr">$D$</span> خوشگذران نیست»** (گزینه ۱).
- **نکته کلیدی حل تست:** تبدیل تمام مقدمات شرطی به فرم فصلی و اعمال پی‌درپی قاعده رزولوشن، سریع‌ترین روش کشف نتیجه منطقی بدون خطاست.
- **نکات مرتبط در درسنامه:** ردیف ۳، ردیف ۱۱ و ردیف ۱۸ در [`notes.md`](./notes.md)

</details>
