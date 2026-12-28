# درسنامه و نکات: ریاضیات گسسته (Discrete Mathematics)

- **مجموعه امتحانی:** ریاضیات (Mathematics) — ضریب ۲
- **کنکور هدف:** کارشناسی ارشد مهندسی کامپیوتر ۱۴۰۶
- **تعداد نکات ثبت‌شده:** ۲۲
- **دسترسی سریع:** [بانک سوالات (`questions.md`)](./questions.md) | [فهرست کل دروس (`README.md`)](../../README.md) | [اصول نگارش (`RULES.md`)](../../RULES.md)

## فهرست مباحث ثبت‌شده
- [فصل ۱: حساب گزاره‌ها و منطق ریاضی](#فصل-۱-حساب-گزاره‌ها-و-منطق-ریاضی) (ردیف‌های ۱ تا ۲۲)

## فصل ۱: حساب گزاره‌ها و منطق ریاضی

1. **[تعریف] گزاره (Proposition):** جمله خبری که دارای ارزش دقیقاً «درست» ($T$) یا «نادرست» ($F$) باشد.

2. **[تعریف] توتولوژی، تناقض و امکان‌پذیر:**
  - **توتولوژی (Tautology / همواره درست):** گزاره مرکبی که تحت تمام تفسیرهای ممکن (تمام سطرهای جدول صحت) همیشه درست باشد.
  - **تناقض (Contradiction / همواره نادرست):** گزاره مرکبی که همیشه نادرست باشد.
  - **امکان‌پذیر (Contingency):** گزاره‌ای که نه توتولوژی است و نه تناقض (در برخی حالات درست و در برخی نادرست است).

3. **[فرمول] تعریف عملگرهای پایه، گزاره شرطی و دوشرطی (همراه با جدول صحت):**
  رابطه هم‌ارزی گزاره شرطی و دوشرطی:

<div dir="ltr">

$$
p \rightarrow q \equiv \neg p \vee q
$$

$$
p \leftrightarrow q \equiv (p \rightarrow q) \wedge (q \rightarrow p) \equiv (p \wedge q) \vee (\neg p \wedge \neg q)
$$

</div>

  جدول صحت عملگرهای پایه منطقی:

<div dir="ltr">

| $p$ | $q$ | $\neg p$ | $p \wedge q$ | $p \vee q$ | $p \oplus q$ | $p \rightarrow q$ | $p \leftrightarrow q$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $T$ | $T$ | $F$ | $T$ | $T$ | $F$ | $T$ | $T$ |
| $T$ | $F$ | $F$ | $F$ | $T$ | $T$ | $F$ | $F$ |
| $F$ | $T$ | $T$ | $F$ | $T$ | $T$ | $T$ | $F$ |
| $F$ | $F$ | $T$ | $F$ | $F$ | $F$ | $T$ | $T$ |

</div>

4. **[مقایسه] عکس، معکوس و عکس نقیض گزاره شرطی:**
  برای گزاره شرطی اصلی:

<div dir="ltr">

$$
\text{اصل: } p \rightarrow q \qquad,\qquad \text{عکس (Converse): } q \rightarrow p
$$

$$
\text{معکوس (Inverse): } \neg p \rightarrow \neg q \qquad,\qquad \text{عکس نقیض (Contrapositive): } \neg q \rightarrow \neg p
$$

</div>

  - **عکس نقیض** همواره با **اصل گزاره شرطی** هم‌ارز است؛ **عکس** و **معکوس** با یکدیگر هم‌ارزند ولی با اصل هم‌ارز نیستند.

<div dir="ltr">

| $p$ | $q$ | $p \rightarrow q$ (اصل) | $\neg q \rightarrow \neg p$ (عکس نقیض) | $q \rightarrow p$ (عکس) | $\neg p \rightarrow \neg q$ (معکوس) |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $T$ | $T$ | $T$ | $T$ | $T$ | $T$ |
| $T$ | $F$ | $F$ | $F$ | $T$ | $T$ |
| $F$ | $T$ | $T$ | $T$ | $F$ | $F$ |
| $F$ | $F$ | $T$ | $T$ | $T$ | $T$ |

</div>

5. **[فرمول] قوانین دمورگان (De Morgan):**

<div dir="ltr">

$$
\neg(p \wedge q) \equiv \neg p \vee \neg q \qquad,\qquad \neg(p \vee q) \equiv \neg p \wedge \neg q
$$

</div>

  جدول صحت اثبات قوانین دمورگان:

<div dir="ltr">

| $p$ | $q$ | $\neg(p \wedge q)$ | $\neg p \vee \neg q$ | $\neg(p \vee q)$ | $\neg p \wedge \neg q$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $T$ | $T$ | $F$ | $F$ | $F$ | $F$ |
| $T$ | $F$ | $T$ | $T$ | $F$ | $F$ |
| $F$ | $T$ | $T$ | $T$ | $F$ | $F$ |
| $F$ | $F$ | $T$ | $T$ | $T$ | $T$ |

</div>

6. **[فرمول] نقیض گزاره شرطی:**

<div dir="ltr">

$$
\neg(p \rightarrow q) \equiv p \wedge \neg q
$$

$$
\neg\big(P \rightarrow (Q \wedge R)\big) \equiv P \wedge (\neg Q \vee \neg R)
$$

</div>

  جدول صحت نقیض گزاره شرطی:

<div dir="ltr">

| $p$ | $q$ | $p \rightarrow q$ | $\neg(p \rightarrow q)$ | $p \wedge \neg q$ |
| :---: | :---: | :---: | :---: | :---: |
| $T$ | $T$ | $T$ | $F$ | $F$ |
| $T$ | $F$ | $F$ | $T$ | $T$ |
| $F$ | $T$ | $T$ | $F$ | $F$ |
| $F$ | $F$ | $T$ | $F$ | $F$ |

</div>

7. **[فرمول] قوانین جذب، توزیع‌پذیری، جابجایی و شرکت‌پذیری:**
  - **قوانین جذب (Absorption) و توزیع‌پذیری:**

<div dir="ltr">

$$
p \vee (p \wedge q) \equiv p \qquad,\qquad p \wedge (p \vee q) \equiv p
$$

$$
p \vee (q \wedge r) \equiv (p \vee q) \wedge (p \vee r) \qquad,\qquad p \wedge (q \vee r) \equiv (p \wedge q) \vee (p \wedge r)
$$

</div>

  - **جابجایی و شرکت‌پذیری:** برای عملگرهای عطف، فصل و دوشرطی برقرار است، اما برای عملگر شرطی برقرار **نیست**.

8. **[فرمول] قوانین دمورگان برای سورها (منطق محمولات):**

<div dir="ltr">

$$
\neg \forall x \, P(x) \equiv \exists x \, \neg P(x) \qquad,\qquad \neg \exists x \, P(x) \equiv \forall x \, \neg P(x)
$$

</div>

9. **[مقایسه] توزیع‌پذیری سورها روی عطف و فصل:**
  - **توزیع‌پذیری مجاز (هم‌ارزی دوطرفه):**

<div dir="ltr">

$$
\forall x \big(P(x) \wedge Q(x)\big) \equiv \forall x \, P(x) \wedge \forall x \, Q(x)
$$

$$
\exists x \big(P(x) \vee Q(x)\big) \equiv \exists x \, P(x) \vee \exists x \, Q(x)
$$

</div>

  - **توزیع‌پذیری غیرمجاز (فقط استلزام یک‌طرفه است و برگشت ندارد):**

<div dir="ltr">

$$
\exists x \big(P(x) \wedge Q(x)\big) \rightarrow \big(\exists x \, P(x) \wedge \exists x \, Q(x)\big)
$$

$$
\big(\forall x \, P(x) \vee \forall x \, Q(x)\big) \rightarrow \forall x \big(P(x) \vee Q(x)\big)
$$

</div>

10. **[تعریف] فرم‌های نرمال (CNF و DNF):**
  - **CNF (فرم نرمال عطفی):** ترکیب عطفی از بندهایی (Clauses) که هر بند ترکیب فصلی از لیترال‌هاست (مبنای روش رزولوشن):

<div dir="ltr">

$$
(p \vee \neg q) \wedge (r \vee s)
$$

</div>

  - **DNF (فرم نرمال فصلی):** ترکیب فصلی از ترکیب‌های عطفی لیترال‌ها:

<div dir="ltr">

$$
(p \wedge \neg q) \vee (r \wedge s)
$$

</div>

11. **[فرمول] قواعد استنتاج کلیدی:**

<div dir="ltr">

$$
\begin{aligned}
\text{Modus Ponens (وضع مقدم):} &\quad \big(p \wedge (p \rightarrow q)\big) \rightarrow q \\
\text{Modus Tollens (نقیض تالی):} &\quad \big(\neg q \wedge (p \rightarrow q)\big) \rightarrow \neg p \\
\text{Hypothetical Syllogism (قیاس شرطی):} &\quad \big((p \rightarrow q) \wedge (q \rightarrow r)\big) \rightarrow (p \rightarrow r) \\
\text{Disjunctive Syllogism (قیاس فصلی):} &\quad \big((p \vee q) \wedge \neg p\big) \rightarrow q \\
\text{Simplification (ساده‌سازی):} &\quad (p \wedge q) \rightarrow p \\
\text{Resolution (رزولوشن):} &\quad \big((p \vee q) \wedge (\neg p \vee r)\big) \rightarrow (q \vee r)
\end{aligned}
$$

</div>

12. **[نکته تستی] روش سریع بررسی توتولوژی بودن گزاره شرطی مرکب:**
  به جای رسم جدول صحت کامل برای عبارات چندمتغیره، از روش «فرض خلف» استفاده کنید: بررسی کنید آیا می‌توان هم‌زمان مقدم را درست ($T$) و تالی را نادرست ($F$) قرار داد یا خیر؛ اگر به تناقض رسیدید، گزاره توتولوژی است.

13. **[نکته تستی] روش استاندارد مقایسه هم‌ارزی عبارات سوری:**
  تمام عبارات را با حذف عملگر شرطی به فرم فصلی ببرید و با اعمال دمورگان، نقیض‌ها را به داخل سورها منتقل کنید تا مقایسه هم‌ارزی مستقیم و بدون خطا شود:

<div dir="ltr">

$$
A \rightarrow B \equiv \neg A \vee B
$$

</div>

14. **[تله کنکوری] نقیض گزاره شرطی، شرطی نیست:**
  طراحان معمولاً نقیض گزاره شرطی را به‌اشتباه در گزینه‌ها به‌صورت شرطی قرار می‌دهند، در حالی که نقیض آن یک ترکیب عطفی است:

<div dir="ltr">

$$
\neg(P \rightarrow Q) \equiv P \wedge \neg Q \qquad (\text{و نه } \neg P \rightarrow \neg Q \text{ یا } P \rightarrow \neg Q)
$$

</div>

15. **[تله کنکوری] عدم تقارن «همه» و «برخی» در ترجمه به منطق:**
  - گزاره «همه $A$ها $B$ هستند» با عملگر **شرطی** ترجمه می‌شود (نه عطفی).
  - گزاره «برخی $A$ها $B$ هستند» با عملگر **عطفی** ترجمه می‌شود (نه شرطی).

<div dir="ltr">

$$
\text{همه: } \forall x \big(A(x) \rightarrow B(x)\big) \qquad,\qquad \text{برخی: } \exists x \big(A(x) \wedge B(x)\big)
$$

</div>

16. **[تله کنکوری] مغالطه حد وسط در قیاس‌های وجودی:**
  از ترکیب «همه $A$ها $B$ هستند» و «برخی $B$ها $C$ هستند» **نمی‌توان** نتیجه گرفت «برخی $A$ها $C$ هستند»؛ ممکن است هیچ عضوی از $A$ در اشتراک $B$ و $C$ نباشد.

17. **[نکته تستی] تشخیص ترتیب سورهای تودرتو در عالم اعداد صحیح:**
  هرگاه در عالم اعداد صحیح بتوان یک متغیر (مثل $y$) را بدون کسر و رادیکال به‌صورت چندجمله‌ای با ضرایب صحیح بر حسب متغیر دیگر ($x$) نوشت، به ازای هر ورودی صحیح یک خروجی صحیح وجود دارد و سور عمومی-وجودی برقرار است:

<div dir="ltr">

$$
y = x^2 + x \;\implies\; \forall x \in \mathbb{Z} \; \exists y \in \mathbb{Z} \; P(x, y)
$$

</div>

  برای رد جهت معکوس به ویژگی‌های عددی مثل زوج بودن حاصل‌ضرب دو عدد صحیح متوالی یا وجود کران پایین در دامنه (مثل صفر در اعداد صحیح غیرمنفی) دقت کنید.

18. **[نکته تستی] استنتاج سریع از چند مقدمه شرطی با روش رزولوشن:**
  همه مقدمات شرطی را با تبدیل شرطی به ترکیب فصلی بنویسید، سپس متغیرهای متضاد را مرحله‌به‌مرحله با قاعده رزولوشن حذف کنید و عبارت فصلی نهایی را دوباره به فرم شرطی برگردانید.

19. **[فرمول] شمارش توابع منطقی برای تاتولوژی شدن شرطی (نکته کنکور ۱۴۰۵):**
  فرض کنید تابع منطقی $f$ روی $n$ گزاره اتمی دارای جدول صحت با تعداد سطرهای درست و نادرست زیر باشد:

<div dir="ltr">

$$
T_f + F_f = 2^n
$$

$$
\text{تعداد توابع } g \text{ برای تاتولوژی بودن } (f \rightarrow g) = 2^{F_f}
$$

$$
\text{تعداد توابع } g \text{ برای تاتولوژی بودن } (g \rightarrow f) = 2^{T_f}
$$

</div>

  - در ترکیب XOR از $k$ گزاره مستقل، دقیقاً نیمی از حالات درست و نیمی نادرست هستند:

<div dir="ltr">

$$
T_{\text{XOR}} = F_{\text{XOR}} = 2^{k-1}
$$

</div>

20. **[تله کنکوری] توزیع سور عمومی روی ترکیب شرطی (نکته کنکور ۱۳۹۳):**
  - استلزام از بیرون به داخل **همواره درست (تاتولوژی)** است:

<div dir="ltr">

$$
\forall x \big[p(x) \Rightarrow q(x)\big] \;\Rightarrow\; \big[\forall x \, p(x) \Rightarrow \forall x \, q(x)\big] \quad (\text{همواره درست})
$$

</div>

  - اما جهت معکوس آن **نادرست** است:

<div dir="ltr">

$$
\big[\forall x \, p(x) \Rightarrow \forall x \, q(x)\big] \;\Rightarrow\; \forall x \big[p(x) \Rightarrow q(x)\big] \quad (\text{نادرست})
$$

</div>

  - **مثال نقض برای جهت معکوس:** در دامنه دو عضوی، اگر برای عضو اول مقدم نادرست باشد ولی برای عضو دوم مقدم درست و تالی نادرست باشد، سمت چپ درست و سمت راست نادرست می‌شود:

<div dir="ltr">

$$
D = \{1, 2\} \quad,\quad p(1)=F,\; q(1)=F \quad,\quad p(2)=T,\; q(2)=F
$$

</div>

21. **[فرمول] تبدیل شکل اصلی عطفی (PCNF) به شکل اصلی فصلی (PDNF) (نکته کنکور ۱۳۸۵ و ۱۳۸۶):**
  برای یک تابع منطقی با $n$ متغیر، اندیس‌های مینترم‌ها (در PDNF) دقیقاً **متمم** اندیس‌های ماکسترم‌ها (در PCNF) هستند:

<div dir="ltr">

$$
\text{PCNF} = \prod M_S \;\iff\; \text{PDNF} = \sum m_{\{0, 1, \dots, 2^n - 1\} \setminus S}
$$

</div>

  جدول صحت مینترم‌ها و ماکسترم‌های استاندارد سه‌متغیره (و مقایسه دو قرارداد شماره‌گذاری):

<div dir="ltr">

| اندیس استاندارد ($T=1, F=0$) | $P$ | $Q$ | $R$ | مینترم استاندارد ($m_i$) | ماکسترم استاندارد ($M_i$) | اندیس ترمبلی-منوهار ($T=0, F=1$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $0$ | $0$ | $0$ | $0$ | $\neg P \wedge \neg Q \wedge \neg R$ | $P \vee Q \vee R$ | $7$ |
| $1$ | $0$ | $0$ | $1$ | $\neg P \wedge \neg Q \wedge R$ | $P \vee Q \vee \neg R$ | $6$ |
| $2$ | $0$ | $1$ | $0$ | $\neg P \wedge Q \wedge \neg R$ | $P \vee \neg Q \vee R$ | $5$ |
| $3$ | $0$ | $1$ | $1$ | $\neg P \wedge Q \wedge R$ | $P \vee \neg Q \vee \neg R$ | $4$ |
| $4$ | $1$ | $0$ | $0$ | $P \wedge \neg Q \wedge \neg R$ | $\neg P \vee Q \vee R$ | $3$ |
| $5$ | $1$ | $0$ | $1$ | $P \wedge \neg Q \wedge R$ | $\neg P \vee Q \vee \neg R$ | $2$ |
| $6$ | $1$ | $1$ | $0$ | $P \wedge Q \wedge \neg R$ | $\neg P \vee \neg Q \vee R$ | $1$ |
| $7$ | $1$ | $1$ | $1$ | $P \wedge Q \wedge R$ | $\neg P \vee \neg Q \vee \neg R$ | $0$ |

</div>

  *(تذکر: در سوالات دهه ۸۰ با مرجع ترمبلی-منوهار، گاهی ارزش درست با بیت ۰ و نادرست با بیت ۱ کدگذاری شده است، ولی اصل متمم بودن اندیس‌های PCNF و PDNF در هر دو قرارداد دقیقاً یکسان و برقرار است.)*

22. **[نکته تستی] اثبات نامعتبر بودن استدلال، هم‌ارزی تاتولوژی‌ها و اصل فرگه (نکته کنکور ۱۳۸۸، ۱۳۸۳ و ۱۳۸۲):**
  - برای اثبات **نامعتبر بودن** یک استدلال، کافی است یک ارزش‌دهی (مثال نقض) بیابیم که هم‌زمان همه مقدمات را درست ($T$) و نتیجه را نادرست ($F$) کند (سریع‌ترین راه: از نادرست کردن نتیجه شروع کنید):

<div dir="ltr">

$$
\{P_1, P_2, \dots, P_k\} \not\vdash C \;\iff\; \exists \text{ assignment: } (P_1 = \dots = P_k = T) \wedge (C = F)
$$

</div>

  - تمام تاتولوژی‌ها با یکدیگر هم‌ارز منطقی هستند؛ به‌عنوان مثال نقیض تالی با قیاس فصلی هم‌ارز است و **اصل فرگه** نیز همواره یک تاتولوژی است:

<div dir="ltr">

$$
\big((p \rightarrow q) \wedge \neg q\big) \rightarrow \neg p \;\equiv\; \big((p \vee q) \wedge \neg p\big) \rightarrow q \;\equiv\; T
$$

$$
\big[A \rightarrow (B \rightarrow C)\big] \rightarrow \big[(A \rightarrow B) \rightarrow (A \rightarrow C)\big] \;\equiv\; T
$$

</div>

  جدول صحت هم‌ارزی دو تاتولوژی معروف (نقیض تالی و قیاس فصلی):

<div dir="ltr">

| $p$ | $q$ | $(p \rightarrow q) \wedge \neg q$ | $\big((p \rightarrow q) \wedge \neg q\big) \rightarrow \neg p$ | $(p \vee q) \wedge \neg p$ | $\big((p \vee q) \wedge \neg p\big) \rightarrow q$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $T$ | $T$ | $F$ | $T$ | $F$ | $T$ |
| $T$ | $F$ | $F$ | $T$ | $F$ | $T$ |
| $F$ | $T$ | $F$ | $T$ | $T$ | $T$ |
| $F$ | $F$ | $T$ | $T$ | $F$ | $T$ |

</div>
