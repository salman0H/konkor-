# درسنامه و نکات: ریاضیات گسسته (Discrete Mathematics)

- **مجموعه امتحانی:** ریاضیات (Mathematics) — ضریب ۲
- **کنکور هدف:** کارشناسی ارشد مهندسی کامپیوتر ۱۴۰۶
- **تعداد نکات ثبت‌شده:** ۱۸
- **دسترسی سریع:** [بانک سوالات (`questions.md`)](./questions.md) | [فهرست کل دروس (`README.md`)](../../README.md) | [اصول نگارش (`RULES.md`)](../../RULES.md)

## فهرست مباحث ثبت‌شده
- [فصل ۱: حساب گزاره‌ها و منطق ریاضی](#فصل-۱-حساب-گزاره‌ها-و-منطق-ریاضی) (ردیف‌های ۱ تا ۱۸)

## فصل ۱: حساب گزاره‌ها و منطق ریاضی

1. **[تعریف] گزاره (Proposition):** جمله خبری که دارای ارزش دقیقاً «درست» (<span dir="ltr">$T$</span>) یا «نادرست» (<span dir="ltr">$F$</span>) باشد.
2. **[تعریف] توتولوژی، تناقض و امکان‌پذیر:**
   - **توتولوژی (Tautology / همواره درست):** گزاره مرکبی که تحت تمام تفسیرهای ممکن (تمام سطرهای جدول ارزش) همیشه درست باشد.
   - **تناقض (Contradiction / همواره نادرست):** گزاره مرکبی که همیشه نادرست باشد.
   - **امکان‌پذیر (Contingency):** گزاره‌ای که نه توتولوژی است و نه تناقض (در برخی حالات درست و در برخی نادرست است).
3. **[فرمول] تعریف گزاره شرطی و دوشرطی:**
   - شرطی: 

<div dir="ltr">

$$
p \rightarrow q \equiv \neg p \vee q
$$

</div>

   - دوشرطی: 

<div dir="ltr">

$$
p \leftrightarrow q \equiv (p \rightarrow q) \wedge (q \rightarrow p) \equiv (p \wedge q) \vee (\neg p \wedge \neg q)
$$

</div>

4. **[مقایسه] عکس، معکوس و عکس نقیض گزاره شرطی <span dir="ltr">$p \rightarrow q$</span>:**
   - **عکس (Converse):** <span dir="ltr">$q \rightarrow p$</span> (هم‌ارز با اصل نیست).
   - **معکوس (Inverse):** <span dir="ltr">$\neg p \rightarrow \neg q$</span> (هم‌ارز با عکس است، نه با اصل).
   - **عکس نقیض (Contrapositive):** <span dir="ltr">$\neg q \rightarrow \neg p$</span> (**هم‌ارز با اصل گزاره شرطی** <span dir="ltr">$p \rightarrow q$</span> است).
5. **[فرمول] قوانین دمورگان (De Morgan):**
   

<div dir="ltr">

$$
\neg(p \wedge q) \equiv \neg p \vee \neg q \qquad,\qquad \neg(p \vee q) \equiv \neg p \wedge \neg q
$$

</div>

6. **[فرمول] نقیض گزاره شرطی:**
   

<div dir="ltr">

$$
\neg(p \rightarrow q) \equiv p \wedge \neg q
$$

</div>

   و در حالت کلی با تالی مرکب: <span dir="ltr">$\neg(P \rightarrow (Q \wedge R)) \equiv P \wedge (\neg Q \vee \neg R)$</span>.
7. **[فرمول] قوانین جذب، توزیع‌پذیری، جابجایی و شرکت‌پذیری:**
   - **جذب (Absorption):** <span dir="ltr">$p \vee (p \wedge q) \equiv p$</span> و <span dir="ltr">$p \wedge (p \vee q) \equiv p$</span>
   - **توزیع‌پذیری:** <span dir="ltr">$p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r)$</span> و <span dir="ltr">$p \wedge (q \vee r) \equiv (p \wedge q) \vee (p \wedge r)$</span>
   - **جابجایی و شرکت‌پذیری:** برای <span dir="ltr">$\vee$</span>، <span dir="ltr">$\wedge$</span> و <span dir="ltr">$\leftrightarrow$</span> برقرار است، اما برای عملگر شرطی (<span dir="ltr">$\rightarrow$</span>) برقرار **نیست**.
8. **[فرمول] قوانین دمورگان برای سورها (منطق محمولات):**
   

<div dir="ltr">

$$
\neg \forall x \, P(x) \equiv \exists x \, \neg P(x) \qquad,\qquad \neg \exists x \, P(x) \equiv \forall x \, \neg P(x)
$$

</div>

9. **[مقایسه] توزیع‌پذیری سورها روی <span dir="ltr">$\wedge$</span> و <span dir="ltr">$\vee$</span>:**
   - **توزیع‌پذیری مجاز (هم‌ارزی دوطرفه):**
     - <span dir="ltr">$\forall x (P(x) \wedge Q(x)) \equiv \forall x P(x) \wedge \forall x Q(x)$</span>
     - <span dir="ltr">$\exists x (P(x) \vee Q(x)) \equiv \exists x P(x) \vee \exists x Q(x)$</span>
   - **توزیع‌پذیری غیرمجاز (فقط یک‌طرفه است و برگشت ندارد):**
     - <span dir="ltr">$\exists x (P(x) \wedge Q(x)) \rightarrow (\exists x P(x) \wedge \exists x Q(x))$</span>
     - <span dir="ltr">$(\forall x P(x) \vee \forall x Q(x)) \rightarrow \forall x (P(x) \vee Q(x))$</span>
10. **[تعریف] فرم‌های نرمال (CNF و DNF):**
    - **CNF (فرم نرمال عطفی):** ترکیب عطفی (<span dir="ltr">$\wedge$</span>) از بندهایی (Clauses) که هر بند ترکیب فصلی (<span dir="ltr">$\vee$</span>) از لیترال‌هاست؛ مانند <span dir="ltr">$(p \vee \neg q) \wedge (r \vee s)$</span>. مبنای روش رزولوشن است.
    - **DNF (فرم نرمال فصلی):** ترکیب فصلی (<span dir="ltr">$\vee$</span>) از ترکیب‌های عطفی (<span dir="ltr">$\wedge$</span>) لیترال‌ها؛ مانند <span dir="ltr">$(p \wedge \neg q) \vee (r \wedge s)$</span>.
11. **[فرمول] قواعد استنتاج کلیدی:**
    - **وضع مقدم (Modus Ponens):** از <span dir="ltr">$p$</span> و <span dir="ltr">$p \rightarrow q$</span> نتیجه می‌شود <span dir="ltr">$q$</span>.
    - **نقیض تالی (Modus Tollens):** از <span dir="ltr">$\neg q$</span> و <span dir="ltr">$p \rightarrow q$</span> نتیجه می‌شود <span dir="ltr">$\neg p$</span>.
    - **قیاس شرطی (Hypothetical Syllogism):** از <span dir="ltr">$p \rightarrow q$</span> و <span dir="ltr">$q \rightarrow r$</span> نتیجه می‌شود <span dir="ltr">$p \rightarrow r$</span>.
    - **قیاس فصلی (Disjunctive Syllogism):** از <span dir="ltr">$p \vee q$</span> و <span dir="ltr">$\neg p$</span> نتیجه می‌شود <span dir="ltr">$q$</span>.
    - **ساده‌سازی (Simplification):** از <span dir="ltr">$p \wedge q$</span> هر یک از <span dir="ltr">$p$</span> و <span dir="ltr">$q$</span> به‌تنهایی استنتاج می‌شوند.
    - **رزولوشن (Resolution):** از <span dir="ltr">$p \vee q$</span> و <span dir="ltr">$\neg p \vee r$</span> نتیجه می‌شود <span dir="ltr">$q \vee r$</span>.
12. **[نکته تستی] روش سریع بررسی توتولوژی بودن گزاره شرطی مرکب:** به جای رسم جدول ارزش، از روش «فرض خلف» استفاده کنید: بررسی کنید آیا می‌توان هم‌زمان مقدم را درست (<span dir="ltr">$T$</span>) و تالی را نادرست (<span dir="ltr">$F$</span>) قرار داد یا خیر؛ اگر به تناقض رسیدید، گزاره توتولوژی است.
13. **[نکته تستی] روش استاندارد مقایسه هم‌ارزی عبارات سوری:** تمام عبارات را با جایگزینی <span dir="ltr">$A \rightarrow B \equiv \neg A \vee B$</span> به فرم بدون شرطی ببرید و با اعمال دمورگان، نقیض‌ها را به داخل سورها منتقل کنید تا مقایسه هم‌ارزی مستقیم و بدون خطا شود.
14. **[تله کنکوری] نقیض گزاره شرطی، شرطی نیست:** طراحان معمولاً نقیض <span dir="ltr">$P \rightarrow Q$</span> را به‌اشتباه در گزینه‌ها به شکل <span dir="ltr">$\neg P \rightarrow \neg Q$</span> یا <span dir="ltr">$P \rightarrow \neg Q$</span> قرار می‌دهند؛ در حالی که نقیض شرطی یک ترکیب عطفی به شکل <span dir="ltr">$P \wedge \neg Q$</span> است.
15. **[تله کنکوری] عدم تقارن «همه» و «برخی» در ترجمه به منطق:** گزاره «همه <span dir="ltr">$A$</span>ها <span dir="ltr">$B$</span> هستند» معادل <span dir="ltr">$\forall x (A(x) \rightarrow B(x))$</span> است (با شرطی، نه <span dir="ltr">$\wedge$</span>)، در حالی که «برخی <span dir="ltr">$A$</span>ها <span dir="ltr">$B$</span> هستند» معادل <span dir="ltr">$\exists x (A(x) \wedge B(x))$</span> است (با عطفی، نه <span dir="ltr">$\rightarrow$</span>).
16. **[تله کنکوری] مغالطه حد وسط در قیاس‌های وجودی:** از ترکیب «همه <span dir="ltr">$A$</span>ها <span dir="ltr">$B$</span> هستند» و «برخی <span dir="ltr">$B$</span>ها <span dir="ltr">$C$</span> هستند» **نمی‌توان** نتیجه گرفت «برخی <span dir="ltr">$A$</span>ها <span dir="ltr">$C$</span> هستند»؛ ممکن است هیچ عضوی از <span dir="ltr">$A$</span> در اشتراک <span dir="ltr">$B$</span> و <span dir="ltr">$C$</span> نباشد.
17. **[نکته تستی] تشخیص ترتیب سورهای تودرتو در عالم اعداد صحیح (<span dir="ltr">$\mathbb{Z}$</span>):** هرگاه در عالم <span dir="ltr">$\mathbb{Z}$</span> بتوان یک متغیر (مثل <span dir="ltr">$y$</span>) را بدون کسر و رادیکال به‌صورت چندجمله‌ای با ضرایب صحیح بر حسب متغیر دیگر (<span dir="ltr">$x$</span>) نوشت (مانند <span dir="ltr">$y = x^2 + x$</span>)، به ازای هر ورودی صحیح <span dir="ltr">$x$</span> یک خروجی صحیح <span dir="ltr">$y$</span> وجود دارد و گزاره <span dir="ltr">$\forall x \, \exists y \, P(x, y)$</span> درست است. برای رد جهت معکوس (<span dir="ltr">$\forall y \, \exists x$</span>) به ویژگی‌های عددی مثل زوج بودن <span dir="ltr">$x(x+1)$</span> دقت کنید.
18. **[نکته تستی] استنتاج سریع از چند مقدمه شرطی با روش رزولوشن:** همه مقدمات شرطی را با رابطه <span dir="ltr">$p \rightarrow q \equiv \neg p \vee q$</span> به ترکیب فصلی تبدیل کنید، سپس متغیرهای متضاد (<span dir="ltr">$B$</span> و <span dir="ltr">$\neg B$</span>، <span dir="ltr">$C$</span> و <span dir="ltr">$\neg C$</span>) را مرحله‌به‌مرحله با قاعده رزولوشن حذف کنید و عبارت فصلی نهایی را دوباره به فرم شرطی برگردانید.
