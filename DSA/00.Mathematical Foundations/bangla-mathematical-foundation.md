# Phase 0 --- Mathematical Foundation

## Time & Space Complexity শেখার আগে প্রয়োজনীয় Mathematics

> **উদ্দেশ্য:** এই phase শেষ হলে exponent, logarithm, summation, series,
> factorial, induction এবং inequality বুঝে পরের phase-এ Time & Space
> Complexity শেখার জন্য প্রস্তুত হওয়া।

এই ফাইলটি Phase 0-এর সম্পূর্ণ study note ও checklist। প্রতিটি topic-এর
definition, intuition, formula, example এবং practice রাখা হয়েছে। একবারে
সব মুখস্থ করার দরকার নেই---বোঝো, নিজে হিসাব করো, তারপর practice করো।

---

# Learning Outcomes

এই phase শেষে তুমি পারবে:

- Power ও exponent-এর expression simplify করতে।
- Logarithm-এর মান এবং logarithm rules ব্যবহার করতে।
- Summation notation পড়তে ও expand করতে।
- Arithmetic এবং geometric series-এর sum বের করতে।
- Factorial ও তার growth বুঝতে।
- Mathematical induction দিয়ে statement prove করতে।
- Inequality ব্যবহার করে expression compare করতে।
- Algorithm analysis-এ ব্যবহৃত mathematical expression পড়তে।

## Suggested study order

Topic Priority

---

1\. Algebra essentials High
2\. Exponents and powers Very high
3\. Logarithms Very high
4\. Summation notation Very high
5\. Series High
6\. Factorial High
7\. Mathematical induction High
8\. Inequalities and comparisons High

---

# 1. Algebra Essentials

Complexity analysis-এ variable, expression, equation এবং function বারবার
ব্যবহার হবে।

## 1.1 Variable and Constant

- **Variable:** যে মান পরিবর্তিত হতে পারে। যেমন `n`, `i`, `x`।
- **Constant:** নির্দিষ্ট মান। যেমন `2`, `10`, `100`।

উদাহরণ:

```text
3n + 5
```

এখানে `n` variable; `3` ও `5` constant।

Algorithm analysis-এ সাধারণত `n` input size বোঝায়। কখনো দুইটি input size
থাকলে `n` ও `m` ব্যবহার করা হয়।

## 1.2 Algebraic Expression

Expression হলো number, variable এবং operator দিয়ে তৈরি mathematical
form।

উদাহরণ:

```text
3n + 5
n² + 2n + 1
n(n - 1) / 2
```

এগুলো simplify করতে জানতে হবে।

উদাহরণ:

```text
n + n + n = 3n
2n + 5n = 7n
n² + n² = 2n²
```

কিন্তু:

```text
n² + n ≠ 2n²
```

কারণ `n²` এবং `n` একই ধরনের term নয়।

## 1.3 Equation

Equation-এ দুই পাশ সমান থাকে।

উদাহরণ:

```text
2n + 4 = 10
2n = 6
n = 3
```

## 1.4 Polynomial

Polynomial হলো variable-এর non-negative integer power দিয়ে তৈরি
expression।

উদাহরণ:

```text
4n³ + 2n² + 7n + 9
```

এখানে degree হলো `3`, কারণ সর্বোচ্চ power 3।

আরও উদাহরণ:

- `5n + 2` → degree 1
- `3n² + n + 1` → degree 2
- `n⁴ + 2n` → degree 4

Complexity analysis-এ polynomial expression খুব সাধারণ।

## 1.5 Function

Function একটি input-এর জন্য output নির্ধারণ করে।

```text
f(n) = 2n + 3
```

যদি `n = 4` হয়:

```text
f(4) = 2(4) + 3 = 11
```

Complexity analysis-এ `T(n)` দিয়ে অনেক সময় input size `n`-এর জন্য
algorithm-এর running time বোঝানো হয়। এটি সাধারণত exact seconds নয়;
operation count বা growth model বোঝায়।

### Practice

1.  `3n + 2n + 7` simplify করো।
2.  `4n² + 3n² - n` simplify করো।
3.  `f(n) = n² + 2n`; `f(3)` কত?
4.  `2n + 8 = 20` হলে `n` কত?
5.  `7n⁴ + 2n² + 1`-এর degree কত?

---

# 2. Exponents and Powers

Exponent বা power বোঝায় কোনো সংখ্যাকে কতবার নিজের সঙ্গে গুণ করা হচ্ছে।

```text
2³ = 2 × 2 × 2 = 8
```

এখানে: - `2` হলো base - `3` হলো exponent - `8` হলো result

## 2.1 Common Powers

Expression Value

---

`2⁰` 1
`2¹` 2
`2²` 4
`2³` 8
`2⁴` 16
`2⁵` 32
`2¹⁰` 1024
`10²` 100
`10³` 1000

মনে রাখবে, যেকোনো non-zero number-এর zero power হলো 1:

```text
a⁰ = 1, যেখানে a ≠ 0
```

## 2.2 Exponent Rules

এই rules-গুলো অবশ্যই বুঝতে হবে।

### Rule 1: Same base multiplication

```text
aᵐ × aⁿ = aᵐ⁺ⁿ
```

উদাহরণ:

```text
2³ × 2²
= 2³⁺²
= 2⁵
= 32
```

### Rule 2: Same base division

```text
aᵐ / aⁿ = aᵐ⁻ⁿ
```

শর্ত: `a ≠ 0`।

উদাহরণ:

```text
2⁵ / 2² = 2³ = 8
```

### Rule 3: Power of a power

```text
(aᵐ)ⁿ = aᵐⁿ
```

উদাহরণ:

```text
(2²)³ = 2⁶ = 64
```

### Rule 4: Power of a product

```text
(ab)ⁿ = aⁿbⁿ
```

উদাহরণ:

```text
(2 × 3)² = 2² × 3² = 36
```

### Rule 5: Zero exponent

```text
a⁰ = 1
```

যেখানে `a ≠ 0`।

### Rule 6: Negative exponent

```text
a⁻ⁿ = 1 / aⁿ
```

উদাহরণ:

```text
2⁻³ = 1 / 2³ = 1/8
```

### Rule 7: Fractional exponent

```text
a¹/² = √a
a¹/³ = ∛a
aᵐ/ⁿ = ⁿ√(aᵐ)
```

উদাহরণ:

```text
16¹/² = √16 = 4
8¹/³ = ∛8 = 2
```

## 2.3 Exponential Growth

যখন variable exponent-এর জায়গায় থাকে, তখন exponential expression হয়।

```text
2ⁿ
```

কিছু value:

     n          2ⁿ

---

     1           2
     2           4
     3           8
     4          16
     5          32
    10       1,024
    20   1,048,576

প্রতি ধাপে `n` এক বাড়লে value দ্বিগুণ হচ্ছে।

এটি algorithm analysis-এ গুরুত্বপূর্ণ, কারণ exponential growth খুব দ্রুত বড় হয়।

## 2.4 Polynomial vs Exponential

Polynomial example:

```text
n², n³, n⁵
```

Exponential example:

```text
2ⁿ, 3ⁿ
```

যথেষ্ট বড় `n`-এর জন্য fixed-degree polynomial-এর তুলনায় exponential
function অনেক দ্রুত বাড়ে।

## 2.5 Why This Matters in Algorithms

ধরো একটি algorithm-এর কাজ:

```text
T(n) = n²
```

আরেকটির:

```text
T(n) = 2ⁿ
```

`n` ছোট থাকলে দুটোই manageable মনে হতে পারে। কিন্তু `n` বাড়ার সঙ্গে `2ⁿ`
অত্যন্ত দ্রুত বেড়ে যায়।

### Practice

1.  `2³ × 2⁴` simplify করো।
2.  `5⁶ / 5²` simplify করো।
3.  `(3²)³` simplify করো।
4.  `2⁻⁴` fraction আকারে লেখো।
5.  `81¹/²` কত?
6.  `27¹/³` কত?
7.  `2ⁿ`-এর value `n = 8` হলে কত?
8.  `n²` এবং `2ⁿ`-এর মধ্যে কোনটি exponential?

---

# 3. Logarithms

Time Complexity শেখার জন্য logarithm অত্যন্ত গুরুত্বপূর্ণ। Binary Search,
balanced tree এবং divide-and-conquer algorithm-এ logarithm দেখা যায়।

## 3.1 Logarithm কী?

Logarithm হলো exponent-এর উল্টো ধারণা।

যদি:

```text
2³ = 8
```

তাহলে:

```text
log₂(8) = 3
```

অর্থাৎ:

> 2-কে কত power দিলে 8 হবে? উত্তর 3।

General form:

```text
aᵇ = c
```

তাহলে:

```text
logₐ(c) = b
```

এখানে: - `a` = base - `c` = input/value - `b` = answer

শর্ত: `a > 0`, `a ≠ 1`, এবং `c > 0`।

## 3.2 Common Logarithm Values

Expression Value কারণ

---

`log₂(2)` 1 `2¹ = 2`
`log₂(4)` 2 `2² = 4`
`log₂(8)` 3 `2³ = 8`
`log₂(16)` 4 `2⁴ = 16`
`log₂(32)` 5 `2⁵ = 32`
`log₁₀(100)` 2 `10² = 100`
`log₁₀(1000)` 3 `10³ = 1000`

## 3.3 Logarithm Rules

### Rule 1: Product rule

```text
logₐ(xy) = logₐ(x) + logₐ(y)
```

উদাহরণ:

```text
log₂(8 × 4)
= log₂(8) + log₂(4)
= 3 + 2
= 5
```

### Rule 2: Quotient rule

```text
logₐ(x/y) = logₐ(x) - logₐ(y)
```

### Rule 3: Power rule

```text
logₐ(xⁿ) = n logₐ(x)
```

উদাহরণ:

```text
log₂(8²) = 2 log₂(8) = 2 × 3 = 6
```

### Rule 4: Change of base

```text
logₐ(x) = log_b(x) / log_b(a)
```

বিশেষভাবে:

```text
log₂(n) = log₁₀(n) / log₁₀(2)
```

### Rule 5: Log of 1

```text
logₐ(1) = 0
```

কারণ `a⁰ = 1`।

### Rule 6: Log of its base

```text
logₐ(a) = 1
```

কারণ `a¹ = a`।

## 3.4 Logarithm and Repeated Division

ধরো:

```text
n = 32
```

প্রতিবার 2 দিয়ে divide করি:

```text
32 → 16 → 8 → 4 → 2 → 1
```

মোট 5 বার divide করতে হয়েছে।

অর্থাৎ:

```text
log₂(32) = 5
```

সাধারণভাবে, `n`-কে বারবার `b` দিয়ে ভাগ করে 1-এর কাছাকাছি আনতে যত ধাপ
লাগে, তা logarithmic growth-এর সঙ্গে সম্পর্কিত।

## 3.5 Why Binary Search is O(log n)

Binary Search প্রতিটি ধাপে search space অর্ধেক করে।

```text
n → n/2 → n/4 → n/8 → ... → 1
```

ধরি, `k` ধাপ পরে size 1 হলো:

```text
n / 2ᵏ = 1
```

তাহলে:

```text
n = 2ᵏ
k = log₂(n)
```

তাই Binary Search-এর time complexity O(log n)।

## 3.6 Logarithm-এর Base

Complexity analysis-এ সাধারণত base লিখে না:

```text
O(log n)
```

কারণ Big-O-তে constant factor বাদ যায়। Change-of-base rule অনুযায়ী fixed
base-এর logarithm-গুলোর মধ্যে শুধু constant factor-এর পার্থক্য থাকে।

যেমন:

```text
log₂(n) = log₁₀(n) / log₁₀(2)
```

`1 / log₁₀(2)` একটি constant। তাই asymptotic complexity-তে base গুরুত্বপূর্ণ
থাকে না, যদি base fixed এবং 1-এর চেয়ে বড় হয়।

## 3.7 Floor and Ceiling

অনেক সময় logarithm পূর্ণসংখ্যা হয় না।

উদাহরণ:

```text
log₂(10) ≈ 3.32
```

- `floor(3.32) = 3` --- নিচের পূর্ণসংখ্যা
- `ceil(3.32) = 4` --- উপরের পূর্ণসংখ্যা

Algorithm-এর iteration count-এ `floor` বা `ceil` আসতে পারে। তবে
asymptotic analysis-এ এগুলো সাধারণত growth class পরিবর্তন করে না।

### Practice

1.  `log₂(64)` কত?
2.  `log₃(81)` কত?
3.  `log₁₀(10000)` কত?
4.  `log₂(1)` কত?
5.  `log₅(5)` কত?
6.  `log₂(8 × 16)` simplify করো।
7.  `log₂(32²)` simplify করো।
8.  `n = 128` হলে Binary Search-এর halving steps কত?
9.  `log₂(20)`-এর floor ও ceiling কত?

---

# 4. Summation Notation (Σ)

Summation notation হলো অনেকগুলো value যোগ করার সংক্ষিপ্ত mathematical
পদ্ধতি।

Greek letter `Σ` (Sigma) দিয়ে summation বোঝানো হয়।

## 4.1 Basic Meaning

```text
Σ(i = 1 to 5) i
```

এর অর্থ:

```text
1 + 2 + 3 + 4 + 5 = 15
```

এখানে: - `Σ` = যোগ করো - `i` = variable/index - `i = 1` = শুরু - `5` = শেষ

## 4.2 Expand the Summation

```text
Σ(i = 1 to n) i
```

Expand করলে:

```text
1 + 2 + 3 + ... + n
```

এটি খুব গুরুত্বপূর্ণ formula:

```text
1 + 2 + 3 + ... + n = n(n + 1) / 2
```

অর্থাৎ:

```text
Σ(i = 1 to n) i = n(n + 1) / 2
```

## 4.3 Important Summation Formulas

### Formula 1: Constant sum

```text
Σ(i = 1 to n) c = cn
```

উদাহরণ:

```text
Σ(i = 1 to 4) 3 = 3 + 3 + 3 + 3 = 12
```

### Formula 2: Sum of first n integers

```text
Σ(i = 1 to n) i = n(n + 1) / 2
```

### Formula 3: Sum of squares

```text
Σ(i = 1 to n) i² = n(n + 1)(2n + 1) / 6
```

### Formula 4: Sum of cubes

```text
Σ(i = 1 to n) i³ = [n(n + 1) / 2]²
```

### Formula 5: Constant multiple

```text
Σ(i = 1 to n) c·f(i) = c Σ(i = 1 to n) f(i)
```

### Formula 6: Sum of two expressions

```text
Σ(i = 1 to n) [f(i) + g(i)]
= Σ(i = 1 to n) f(i) + Σ(i = 1 to n) g(i)
```

## 4.4 Summation in Nested Loops

এই অংশটি algorithm analysis-এর জন্য খুব গুরুত্বপূর্ণ।

ধরো:

```javascript
for (let i = 1; i <= n; i++) {
  for (let j = 1; j <= i; j++) {
    console.log(i, j);
  }
}
```

Outer loop: - `i = 1` হলে inner loop 1 বার। - `i = 2` হলে inner loop 2
বার। - `i = 3` হলে inner loop 3 বার। - ... - `i = n` হলে inner loop n
বার।

মোট operation:

```text
1 + 2 + 3 + ... + n
```

Summation formula ব্যবহার করে:

```text
n(n + 1) / 2
= (n² + n) / 2
```

এখানে dominant term `n²`, তাই পরে asymptotic analysis-এ complexity হবে
Θ(n²)।

এই উদাহরণটি মুখস্থ নয়---কেন summation এসেছে, সেটি বুঝতে হবে।

## 4.5 Different Starting and Ending Values

```text
Σ(i = 3 to 6) i
= 3 + 4 + 5 + 6
= 18
```

আর:

```text
Σ(i = 0 to n) 1 = n + 1
```

কারণ 0 থেকে n পর্যন্ত মোট `n + 1`টি integer আছে।

### Practice

1.  `Σ(i = 1 to 5) i` expand করে হিসাব করো।
2.  `Σ(i = 1 to 4) 2` কত?
3.  `Σ(i = 1 to 5) i²` কত?
4.  `Σ(i = 1 to n) i`-এর formula লেখো।
5.  `Σ(i = 1 to n) 3i` simplify করো।
6.  `Σ(i = 2 to 5) i` হিসাব করো।
7.  এই loop-এর total inner iterations বের করো:

```javascript
for (let i = 1; i <= n; i++) {
  for (let j = 1; j <= i; j++) {
    // operation
  }
}
```

---

# 5. Series: Arithmetic and Geometric

Series হলো কোনো sequence-এর term-গুলো যোগ করলে যে sum পাওয়া যায়।

Sequence:

```text
1, 2, 3, 4, 5
```

Series:

```text
1 + 2 + 3 + 4 + 5
```

## 5.1 Arithmetic Sequence

যে sequence-এ পরপর দুইটি term-এর difference একই থাকে, সেটি arithmetic
sequence।

উদাহরণ:

```text
2, 5, 8, 11, 14, ...
```

প্রতিবার 3 যোগ হচ্ছে।

- First term = `a`
- Common difference = `d`
- Number of terms = `n`
- Last term = `l`

Nth term:

```text
aₙ = a + (n - 1)d
```

Sum:

```text
Sₙ = n/2 × [2a + (n - 1)d]
```

অথবা:

```text
Sₙ = n/2 × (first term + last term)
```

উদাহরণ:

```text
2 + 5 + 8 + 11 + 14
```

এখানে `a = 2`, `d = 3`, `n = 5`, `l = 14`।

```text
S₅ = 5/2 × (2 + 14)
   = 40
```

## 5.2 Geometric Sequence

যে sequence-এ প্রতিটি term আগের term-কে একই non-zero constant দিয়ে গুণ করে
পাওয়া যায়, সেটি geometric sequence।

উদাহরণ:

```text
2, 4, 8, 16, 32, ...
```

প্রতিবার 2 দিয়ে গুণ হচ্ছে।

- First term = `a`
- Common ratio = `r`
- Number of terms = `n`

Nth term:

```text
aₙ = a × rⁿ⁻¹
```

যদি `r ≠ 1`, তাহলে sum:

```text
Sₙ = a(rⁿ - 1) / (r - 1)
```

উদাহরণ:

```text
2 + 4 + 8 + 16
```

এখানে `a = 2`, `r = 2`, `n = 4`।

```text
S₄ = 2(2⁴ - 1)/(2 - 1)
   = 2 × 15
   = 30
```

## 5.3 Geometric Series with Ratio Less Than 1

উদাহরণ:

```text
1 + 1/2 + 1/4 + 1/8 + ...
```

এখানে common ratio `r = 1/2`।

যদি `|r| < 1` হয়, infinite geometric series-এর sum:

```text
S∞ = a / (1 - r)
```

উদাহরণ:

```text
1 / (1 - 1/2) = 2
```

এই ধরনের series algorithm analysis-এ গুরুত্বপূর্ণ, বিশেষ করে repeated
halving/doubling-এর হিসাবের সঙ্গে।

## 5.4 Why Series Matter in Complexity

ধরো একটি loop-এর কাজের পরিমাণ:

```text
n + n/2 + n/4 + n/8 + ... + 1
```

এটি geometric series।

এর total sum প্রায়:

```text
2n
```

তাই growth Θ(n)।

আরেকটি উদাহরণ:

```text
1 + 2 + 4 + 8 + ... + 2ᵏ
```

এখানে শেষ term exponential ভাবে বাড়ে। `n = 2ᵏ` ধরলে এই sum প্রায় `2n`।

### Practice

1.  `2, 5, 8, 11, ...` sequence-এর 10th term কত?
2.  `1 + 2 + 3 + ... + 20`-এর sum কত?
3.  `3 + 6 + 12 + 24`-এর sum কত?
4.  `1 + 1/2 + 1/4 + 1/8`-এর sum কত?
5.  `n + n/2 + n/4 + ... + 1`-এর মোট sum কেন O(n), ব্যাখ্যা করো।

---

# 6. Factorial

Factorial combinatorics, permutation এবং অনেক algorithm-এর complexity-তে
আসে।

## 6.1 Definition

কোনো positive integer `n`-এর factorial হলো 1 থেকে n পর্যন্ত সব integer-এর
গুণফল।

```text
n! = n × (n - 1) × (n - 2) × ... × 2 × 1
```

উদাহরণ:

```text
5! = 5 × 4 × 3 × 2 × 1 = 120
```

বিশেষ convention:

```text
0! = 1
```

## 6.2 Factorial Values

     n          n!

---

     0           1
     1           1
     2           2
     3           6
     4          24
     5         120
     6         720
     7       5,040
     8      40,320
    10   3,628,800

Factorial খুব দ্রুত বাড়ে।

## 6.3 Factorial Recurrence

```text
n! = n × (n - 1)!
```

Base case:

```text
0! = 1
```

এটি recursive definition-এর একটি সাধারণ উদাহরণ।

## 6.4 Factorial and Permutations

`n`টি distinct element-কে কতভাবে সাজানো যায়?

```text
n!
```

উদাহরণ: A, B, C-কে সাজানোর উপায়:

```text
ABC
ACB
BAC
BCA
CAB
CBA
```

মোট:

```text
3! = 6
```

তাই সব permutation generate করার algorithm-এর output size-ই `n!` হতে
পারে।

## 6.5 Factorial Growth

Factorial growth exponential growth-এর চেয়েও দ্রুত বাড়ে---যেমন `n!`-এর
তুলনায় fixed-base `cⁿ` যথেষ্ট বড় `n`-এর জন্য ধীরগতির হয়।

Algorithm analysis-এ factorial complexity সাধারণত খুব expensive।

### Practice

1.  `4!` কত?
2.  `6!` কত?
3.  `0!` কেন 1 ধরা হয়?
4.  5টি distinct element কতভাবে সাজানো যায়?
5.  `n! = n × (n - 1)!` relation-টি ব্যাখ্যা করো।

---

# 7. Mathematical Induction

Mathematical induction হলো কোনো statement সব positive integer-এর জন্য সত্য
প্রমাণ করার একটি পদ্ধতি।

Algorithm correctness এবং mathematical formula prove করতে এটি কাজে লাগে।

## 7.1 The Two Main Steps

ধরো, একটি statement `P(n)` সব `n ≥ 1`-এর জন্য prove করতে হবে।

### Step 1: Base Case

প্রথমে সবচেয়ে ছোট valid value-এর জন্য statement সত্য দেখাতে হবে।

সাধারণত `n = 1`।

### Step 2: Inductive Step

ধরে নাও `P(k)` সত্য।

এই assumption-কে **Inductive Hypothesis** বলে।

তারপর prove করো `P(k + 1)`-ও সত্য।

দুই ধাপ সফল হলে statement সব `n ≥ 1`-এর জন্য সত্য।

## 7.2 Example: Sum of First n Integers

Prove করতে হবে:

```text
1 + 2 + 3 + ... + n = n(n + 1)/2
```

### Base Case

`n = 1` হলে:

Left side:

```text
1
```

Right side:

```text
1(1 + 1)/2 = 1
```

দুই পাশ সমান। তাই base case true।

### Inductive Hypothesis

ধরে নিই `n = k`-এর জন্য সত্য:

```text
1 + 2 + ... + k = k(k + 1)/2
```

### Inductive Step

এখন prove করতে হবে `n = k + 1`-এর জন্য:

```text
1 + 2 + ... + k + (k + 1)
= (k + 1)(k + 2)/2
```

Inductive hypothesis ব্যবহার করি:

```text
= k(k + 1)/2 + (k + 1)
```

Common factor বের করি:

```text
= (k + 1)[k/2 + 1]
```

```text
= (k + 1)(k + 2)/2
```

যেটি prove করতে চেয়েছিলাম।

অতএব formula সব `n ≥ 1`-এর জন্য সত্য।

## 7.3 Why Induction Matters in DSA

Induction ব্যবহার করে prove করা যায়:

- Recursive algorithm-এর correctness
- Loop invariant সম্পর্কিত কিছু proof
- Mathematical summation formulas
- Binary tree-এর node/height সম্পর্কিত properties
- Recurrence-এর closed-form solution

## 7.4 Strong Induction --- Introduction

Ordinary induction-এ `P(k)` সত্য ধরে `P(k + 1)` prove করি।

Strong induction-এ `P(1), P(2), ..., P(k)` সবগুলো সত্য ধরে `P(k + 1)`
prove করা যায়।

কিছু recurrence এবং number theory problem-এ এটি কাজে লাগে।

### Practice

1.  Induction-এর Base Case কী?
2.  Inductive Hypothesis কী?
3.  `1 + 2 + ... + n = n(n+1)/2` formula-টি নিজে prove করো।
4.  Ordinary induction এবং strong induction-এর পার্থক্য লেখো।
5.  Induction দিয়ে prove করার সময় শুধু কয়েকটি value test করলেই কেন যথেষ্ট
    নয়?

---

# 8. Inequalities and Growth Comparison

Complexity analysis-এ দুইটি function-এর growth compare করতে inequality
দরকার হয়।

## 8.1 Common Inequality Symbols

Symbol Meaning

---

`>` Greater than
`<` Less than
`≥` Greater than or equal
`≤` Less than or equal
`=` Equal

উদাহরণ:

```text
n² ≥ n, যখন n ≥ 1
```

## 8.2 Comparing Functions

কিছু সাধারণ comparison:

যখন `n ≥ 1`:

```text
n² ≥ n
n³ ≥ n²
2ⁿ ≥ n + 1
```

তবে মনে রাখবে, function compare করার সময় domain এবং ছোট input-এর
exception খেয়াল করতে হয়।

## 8.3 Upper and Lower Bounds --- Intuition

ধরো:

```text
f(n) = 3n + 5
```

`n ≥ 1` হলে:

```text
3n + 5 ≤ 8n
```

অর্থাৎ `8n` হলো `f(n)`-এর একটি upper bound।

আবার:

```text
3n + 5 ≥ 3n
```

তাই `3n` একটি lower bound।

এই ধারণা পরের phase-এ Big-O, Big-Omega এবং Big-Theta বোঝার ভিত্তি তৈরি
করবে।

## 8.4 Absolute Value

Absolute value হলো কোনো সংখ্যার zero থেকে দূরত্ব।

```text
|5| = 5
|-5| = 5
```

Inequality এবং mathematical proof-এ absolute value ব্যবহৃত হয়।

## 8.5 Dominant Term --- Preliminary Idea

ধরো:

```text
f(n) = 5n³ + 2n² + 10n + 7
```

`n` অনেক বড় হলে `n³` term অন্য term-গুলোর তুলনায় দ্রুত বাড়ে।

এখানে `n³` dominant term।

এখনই Big-O-এর formal rule প্রয়োগ করতে হবে না। শুধু বুঝতে হবে, বড় input-এর
ক্ষেত্রে কোন term growth-এ সবচেয়ে বেশি প্রভাব ফেলে।

### Practice

1.  `n² ≥ n` কোন domain-এ সত্য?
2.  `4n + 7 ≤ 11n` কোন positive integer `n`-এর জন্য সত্য?
3.  `3n² + 2n + 9`-এর dominant term কোনটি?
4.  `n³` এবং `n²`-এর growth compare করো।
5.  `f(n) = 2n + 5`-এর একটি upper bound খুঁজে বের করো, যা `n ≥ 1`-এর জন্য
    সত্য।

---

# 9. Mixed Practice --- Mathematical Readiness Test

নিচের প্রশ্নগুলো নিজে solve করবে। Calculator ব্যবহার না করে যতটা সম্ভব হাতে
হিসাব করার চেষ্টা করবে।

## Level 1 --- Fundamentals

1.  `2⁵ × 2³` simplify করো।
2.  `3⁶ / 3²` simplify করো।
3.  `16¹/²` কত?
4.  `log₂(128)` কত?
5.  `log₃(243)` কত?
6.  `5!` কত?
7.  `Σ(i = 1 to 5) i` কত?
8.  `1 + 2 + ... + 10` কত?

## Level 2 --- Intermediate

9.  `Σ(i = 1 to n) 2i` simplify করো।
10. `1 + 2 + 4 + 8 + 16 + 32`-এর sum বের করো।
11. `log₂(64 × 8)` simplify করো।
12. `n(n + 1)/2` expand করো।
13. `2ⁿ`-এর value `n = 12` হলে কত?
14. 6টি distinct element-এর permutation কত?
15. `n + n/2 + n/4 + ...` ধরনের series-এর মোট growth intuitively explain
    করো।

## Level 3 --- Algorithm Preparation

16. এই code-এর inner loop মোট কতবার execute হয়?

```javascript
for (let i = 1; i <= n; i++) {
  for (let j = 1; j <= i; j++) {
    // operation
  }
}
```

17. এই sequence-এর total sum বের করো:

```text
1 + 2 + 4 + 8 + ... + 2ᵏ
```

18. Binary Search কেন logarithm-এর সঙ্গে সম্পর্কিত, equation দিয়ে explain
    করো।

19. Induction ব্যবহার করে prove করো:

```text
1 + 2 + ... + n = n(n + 1)/2
```

20. `n²`, `n³`, `2ⁿ`, `n!` --- এদের growth rate ছোট থেকে বড় ক্রমে সাজাও
    (sufficiently large n-এর জন্য)।

---

# 10. Phase 0 Completion Checklist

প্রতিটি item নিজে explain ও solve করতে পারলে check করবে।

## Algebra

- [ ] Variable, constant, expression এবং equation বুঝি।
- [ ] Polynomial এবং degree চিনতে পারি।
- [ ] Basic algebraic expression simplify করতে পারি।

## Exponents

- [ ] Exponent-এর সব basic rules জানি।
- [ ] Negative ও fractional exponent বুঝি।
- [ ] Polynomial এবং exponential expression-এর পার্থক্য বুঝি।

## Logarithms

- [ ] Logarithm-এর অর্থ exponent দিয়ে explain করতে পারি।
- [ ] Product, quotient ও power rules ব্যবহার করতে পারি।
- [ ] Change-of-base rule বুঝি।
- [ ] Repeated halving-এর সঙ্গে logarithm-এর সম্পর্ক বুঝি।

## Summation

- [ ] Sigma notation পড়তে ও expand করতে পারি।
- [ ] First n integers-এর sum বের করতে পারি।
- [ ] Squares ও cubes-এর summation formula জানি।
- [ ] Nested loop থেকে summation তৈরি করতে পারি।

## Series

- [ ] Arithmetic sequence ও series বুঝি।
- [ ] Geometric sequence ও series বুঝি।
- [ ] Finite geometric sum বের করতে পারি।
- [ ] Infinite geometric series-এর basic condition বুঝি।

## Factorial

- [ ] Factorial calculate করতে পারি।
- [ ] `0! = 1` convention বুঝি।
- [ ] Permutation-এর সঙ্গে factorial-এর সম্পর্ক বুঝি।

## Induction

- [ ] Base case identify করতে পারি।
- [ ] Inductive hypothesis লিখতে পারি।
- [ ] Inductive step prove করতে পারি।
- [ ] একটি summation formula induction দিয়ে prove করতে পারি।

## Inequalities

- [ ] Basic inequality solve করতে পারি।
- [ ] Upper bound ও lower bound-এর intuition বুঝি।
- [ ] Dominant term identify করতে পারি।

---

# 11. Phase 0 Final Assessment

পরের phase-এ যাওয়ার আগে এই assessment দেবে।

**Passing criteria:** - Level 1: অন্তত 80% correct - Level 2: অন্তত 70%
correct - Level 3: প্রতিটি প্রশ্নের reasoning explain করতে পারা - Induction
proof: নিজে লিখতে পারা - Logarithm ও summation: formula মুখস্থ না করে
derive/ব্যাখ্যা করতে পারা

ভুল হলে সংশ্লিষ্ট topic-এ ফিরে যাবে। দ্রুত শেষ করার চেয়ে পরিষ্কার
understanding বেশি গুরুত্বপূর্ণ।
