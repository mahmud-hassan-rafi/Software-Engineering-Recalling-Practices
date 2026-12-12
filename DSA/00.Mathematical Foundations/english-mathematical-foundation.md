# Phase 0 --- Mathematical Foundations

## Mathematics Required for Time and Space Complexity

> **Objective:** Build the mathematical foundation needed to understand,
> derive, and prove algorithmic time and space complexity. This phase
> covers algebra, exponents, logarithms, summations, series, factorials,
> mathematical induction, and inequalities.

Work through the topics in order. Focus on understanding why each rule
works, not simply memorizing formulas.

## Learning Outcomes

By the end of this phase, you should be able to: - Simplify algebraic
and polynomial expressions. - Apply exponent and power rules. -
Understand logarithms and use logarithmic identities. - Read, expand,
and evaluate summation notation. - Calculate arithmetic and geometric
series. - Understand factorials and their growth. - Prove mathematical
statements using induction. - Compare functions using inequalities and
growth rates. - Read mathematical expressions commonly used in algorithm
analysis.

## Recommended Study Order

Topic Priority

---

Algebra Essentials High
Exponents and Powers Very High
Logarithms Very High
Summation Notation Very High
Arithmetic and Geometric Series High
Factorials High
Mathematical Induction High
Inequalities and Growth Comparison High

---

# 1. Algebra Essentials

Complexity analysis uses variables, expressions, equations, and
functions extensively.

## 1.1 Variables and Constants

- **Variable:** A symbol whose value can change, such as `n`, `i`, or
  `x`.
- **Constant:** A fixed value, such as `2`, `10`, or `100`.

Example: `3n + 5`

Here, `n` is a variable, while `3` and `5` are constants. In algorithm
analysis, `n` commonly represents input size. When an algorithm receives
two independent input sizes, we may use `n` and `m`.

## 1.2 Algebraic Expressions

An algebraic expression consists of variables, constants, and
mathematical operators.

Examples:

```text
3n + 5
n² + 2n + 1
n(n - 1) / 2
```

Simplification examples:

```text
n + n + n = 3n
2n + 5n = 7n
n² + n² = 2n²
```

But:

```text
n² + n ≠ 2n²
```

The terms `n²` and `n` are not like terms.

## 1.3 Equations

An equation states that two expressions are equal.

```text
2n + 4 = 10
2n = 6
n = 3
```

## 1.4 Polynomials

A polynomial is an expression made from variables raised to non-negative
integer powers, multiplied by constants, and combined using addition or
subtraction.

Example:

```text
4n³ + 2n² + 7n + 9
```

The **degree** is the highest exponent. This polynomial has degree `3`.

- `5n + 2` → degree 1
- `3n² + n + 1` → degree 2
- `n⁴ + 2n` → degree 4

## 1.5 Functions

A function maps an input to an output.

```text
f(n) = 2n + 3
f(4) = 2(4) + 3 = 11
```

In complexity analysis, `T(n)` often represents an algorithm's
running-time function for input size `n`. It usually models an operation
count or growth function, not necessarily exact elapsed seconds.

### Practice

1.  Simplify `3n + 2n + 7`.
2.  Simplify `4n² + 3n² - n`.
3.  Given `f(n) = n² + 2n`, calculate `f(3)`.
4.  Solve `2n + 8 = 20`.
5.  Find the degree of `7n⁴ + 2n² + 1`.

---

# 2. Exponents and Powers

An exponent tells us how many times a number is multiplied by itself.

```text
2³ = 2 × 2 × 2 = 8
```

Here, `2` is the base and `3` is the exponent.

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

For any non-zero number, `a⁰ = 1`.

## 2.2 Exponent Rules

**Same base multiplication**

```text
aᵐ × aⁿ = aᵐ⁺ⁿ
2³ × 2² = 2⁵ = 32
```

**Same base division**

```text
aᵐ / aⁿ = aᵐ⁻ⁿ   (a ≠ 0)
2⁵ / 2² = 2³ = 8
```

**Power of a power**

```text
(aᵐ)ⁿ = aᵐⁿ
(2²)³ = 2⁶ = 64
```

**Power of a product**

```text
(ab)ⁿ = aⁿbⁿ
(2 × 3)² = 2² × 3² = 36
```

**Zero exponent**

```text
a⁰ = 1   (a ≠ 0)
```

**Negative exponent**

```text
a⁻ⁿ = 1 / aⁿ
2⁻³ = 1/8
```

**Fractional exponent**

```text
a¹/² = √a
a¹/³ = ∛a
aᵐ/ⁿ = ⁿ√(aᵐ)
```

Examples: `16¹/² = 4`, `8¹/³ = 2`.

## 2.3 Exponential Growth

An expression is exponential when the variable appears in the exponent.

```text
2ⁿ
```

     n          2ⁿ

---

     1           2
     2           4
     3           8
     4          16
     5          32
    10       1,024
    20   1,048,576

Every time `n` increases by one, the value doubles.

## 2.4 Polynomial vs. Exponential Expressions

Polynomial examples: `n²`, `n³`, `n⁵`.

Exponential examples: `2ⁿ`, `3ⁿ`.

For sufficiently large `n`, an exponential function with a fixed base
greater than 1 grows faster than any fixed-degree polynomial.

### Why This Matters in Algorithms

Compare:

```text
T₁(n) = n²
T₂(n) = 2ⁿ
```

As `n` increases, `2ⁿ` grows dramatically faster.

### Practice

1.  Simplify `2³ × 2⁴`.
2.  Simplify `5⁶ / 5²`.
3.  Simplify `(3²)³`.
4.  Express `2⁻⁴` as a fraction.
5.  Calculate `81¹/²`.
6.  Calculate `27¹/³`.
7.  Calculate `2ⁿ` when `n = 8`.
8.  Which expression is exponential: `n²` or `2ⁿ`?

---

# 3. Logarithms

Logarithms are essential for understanding Time Complexity. They appear
in Binary Search, balanced trees, and divide-and-conquer algorithms.

## 3.1 What Is a Logarithm?

A logarithm is the inverse operation of exponentiation.

If:

```text
2³ = 8
```

Then:

```text
log₂(8) = 3
```

In other words: To what power must 2 be raised to obtain 8? The answer
is 3.

General form:

```text
aᵇ = c  ⇔  logₐ(c) = b
```

Conditions: `a > 0`, `a ≠ 1`, and `c > 0`.

## 3.2 Common Logarithm Values

Expression Value Reason

---

`log₂(2)` 1 `2¹ = 2`
`log₂(4)` 2 `2² = 4`
`log₂(8)` 3 `2³ = 8`
`log₂(16)` 4 `2⁴ = 16`
`log₂(32)` 5 `2⁵ = 32`
`log₁₀(100)` 2 `10² = 100`
`log₁₀(1000)` 3 `10³ = 1000`

## 3.3 Logarithm Rules

**Product rule**

```text
logₐ(xy) = logₐ(x) + logₐ(y)
```

**Quotient rule**

```text
logₐ(x/y) = logₐ(x) - logₐ(y)
```

**Power rule**

```text
logₐ(xⁿ) = n logₐ(x)
```

**Change of base**

```text
logₐ(x) = log_b(x) / log_b(a)
```

For example:

```text
log₂(n) = log₁₀(n) / log₁₀(2)
```

**Logarithm of 1**

```text
logₐ(1) = 0
```

**Logarithm of its base**

```text
logₐ(a) = 1
```

## 3.4 Logarithms and Repeated Division

Consider `n = 32`:

```text
32 → 16 → 8 → 4 → 2 → 1
```

It takes 5 divisions by 2 to reach 1. Therefore:

```text
log₂(32) = 5
```

More generally, the number of repeated divisions by a fixed base needed
to reduce a value to approximately 1 is logarithmic in that value.

## 3.5 Why Binary Search Is O(log n)

Binary Search reduces the search space by half at each step:

```text
n → n/2 → n/4 → n/8 → ... → 1
```

Suppose the search space reaches 1 after `k` steps:

```text
n / 2ᵏ = 1
n = 2ᵏ
k = log₂(n)
```

Thus, Binary Search has O(log n) time complexity.

## 3.6 Logarithm Bases in Complexity Analysis

In complexity notation, we commonly write `O(log n)` without specifying
the base.

Logarithms with different fixed bases greater than 1 differ only by a
constant factor, according to the change-of-base rule. Constant factors
do not change the asymptotic growth class.

## 3.7 Floor and Ceiling

Example:

```text
log₂(10) ≈ 3.32
```

- `floor(3.32) = 3`: greatest integer less than or equal to the value.
- `ceil(3.32) = 4`: smallest integer greater than or equal to the
  value.

### Practice

1.  Calculate `log₂(64)`.
2.  Calculate `log₃(81)`.
3.  Calculate `log₁₀(10000)`.
4.  Calculate `log₂(1)`.
5.  Calculate `log₅(5)`.
6.  Simplify `log₂(8 × 16)`.
7.  Simplify `log₂(32²)`.
8.  If `n = 128`, how many halvings are required to reach 1?
9.  Find the floor and ceiling of `log₂(20)`.

---

# 4. Summation Notation (Σ)

Summation notation is a compact mathematical way to represent the
addition of multiple terms. The Greek letter `Σ` (Sigma) represents
summation.

## 4.1 Basic Meaning

```text
Σ(i = 1 to 5) i
```

Means:

```text
1 + 2 + 3 + 4 + 5 = 15
```

- `Σ`: Add the terms.
- `i`: The index variable.
- `i = 1`: The starting value.
- `5`: The ending value.

## 4.2 Expanding a Summation

```text
Σ(i = 1 to n) i
```

Expands to:

```text
1 + 2 + 3 + ... + n
```

Important formula:

```text
1 + 2 + 3 + ... + n = n(n + 1) / 2
```

## 4.3 Important Summation Formulas

**Sum of a constant**

```text
Σ(i = 1 to n) c = cn
```

**Sum of the first n integers**

```text
Σ(i = 1 to n) i = n(n + 1) / 2
```

**Sum of squares**

```text
Σ(i = 1 to n) i² = n(n + 1)(2n + 1) / 6
```

**Sum of cubes**

```text
Σ(i = 1 to n) i³ = [n(n + 1) / 2]²
```

**Constant multiple**

```text
Σ(i = 1 to n) c·f(i) = c Σ(i = 1 to n) f(i)
```

**Sum of two expressions**

```text
Σ(i = 1 to n) [f(i) + g(i)]
= Σ(i = 1 to n) f(i) + Σ(i = 1 to n) g(i)
```

## 4.4 Summation in Nested Loops

Consider:

```javascript
for (let i = 1; i <= n; i++) {
  for (let j = 1; j <= i; j++) {
    console.log(i, j);
  }
}
```

The inner loop runs 1 time when `i = 1`, 2 times when `i = 2`, 3 times
when `i = 3`, and so on, up to `n` times.

Total operations:

```text
1 + 2 + 3 + ... + n
= n(n + 1) / 2
= (n² + n) / 2
```

The dominant term is `n²`. In asymptotic analysis, this function belongs
to Θ(n²).

The important skill is deriving the summation from the loop, not
memorizing the result.

## 4.5 Different Starting and Ending Values

```text
Σ(i = 3 to 6) i = 3 + 4 + 5 + 6 = 18
Σ(i = 0 to n) 1 = n + 1
```

There are `n + 1` integers from 0 through `n`, inclusive.

### Practice

1.  Expand and evaluate `Σ(i = 1 to 5) i`.
2.  Evaluate `Σ(i = 1 to 4) 2`.
3.  Evaluate `Σ(i = 1 to 5) i²`.
4.  Write the formula for `Σ(i = 1 to n) i`.
5.  Simplify `Σ(i = 1 to n) 3i`.
6.  Evaluate `Σ(i = 2 to 5) i`.
7.  Find the total number of inner-loop iterations in the nested loop
    above.

---

# 5. Arithmetic and Geometric Series

A series is the sum of the terms in a sequence.

Sequence: `1, 2, 3, 4, 5`

Series: `1 + 2 + 3 + 4 + 5`

## 5.1 Arithmetic Sequence

An arithmetic sequence has a constant difference between consecutive
terms.

Example:

```text
2, 5, 8, 11, 14, ...
```

Each term increases by 3.

- First term = `a`
- Common difference = `d`
- Number of terms = `n`
- Last term = `l`

Nth term:

```text
aₙ = a + (n - 1)d
```

Sum of the first `n` terms:

```text
Sₙ = n/2 × [2a + (n - 1)d]
```

Or:

```text
Sₙ = n/2 × (first term + last term)
```

Example:

```text
2 + 5 + 8 + 11 + 14
S₅ = 5/2 × (2 + 14) = 40
```

## 5.2 Geometric Sequence

A geometric sequence has a constant ratio between consecutive terms.

Example:

```text
2, 4, 8, 16, 32, ...
```

Each term is multiplied by 2.

- First term = `a`
- Common ratio = `r`
- Number of terms = `n`

Nth term:

```text
aₙ = a × rⁿ⁻¹
```

For `r ≠ 1`, the sum is:

```text
Sₙ = a(rⁿ - 1) / (r - 1)
```

Example:

```text
2 + 4 + 8 + 16
S₄ = 2(2⁴ - 1)/(2 - 1) = 30
```

## 5.3 Geometric Series with a Ratio Less Than 1

Example:

```text
1 + 1/2 + 1/4 + 1/8 + ...
```

The common ratio is `r = 1/2`.

For an infinite geometric series with `|r| < 1`:

```text
S∞ = a / (1 - r)
```

Example:

```text
S∞ = 1 / (1 - 1/2) = 2
```

This type of series is useful when analyzing repeated halving or
doubling.

## 5.4 Why Series Matter in Complexity Analysis

Consider:

```text
n + n/2 + n/4 + n/8 + ... + 1
```

This is a geometric series. Its sum is bounded by approximately `2n`, so
its growth is Θ(n).

Another example:

```text
1 + 2 + 4 + 8 + ... + 2ᵏ
```

The final term grows exponentially. If `n = 2ᵏ`, the sum is
approximately `2n`.

### Practice

1.  Find the 10th term of `2, 5, 8, 11, ...`.
2.  Calculate `1 + 2 + 3 + ... + 20`.
3.  Calculate `3 + 6 + 12 + 24`.
4.  Calculate `1 + 1/2 + 1/4 + 1/8`.
5.  Explain why `n + n/2 + n/4 + ... + 1` has O(n) total growth.

---

# 6. Factorials

Factorials appear in combinatorics, permutations, and the complexity
analysis of many algorithms.

## 6.1 Definition

The factorial of a positive integer `n` is the product of all positive
integers from 1 through `n`.

```text
n! = n × (n - 1) × (n - 2) × ... × 2 × 1
5! = 5 × 4 × 3 × 2 × 1 = 120
```

A special convention is:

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

Factorials grow very quickly.

## 6.3 Factorial Recurrence

```text
n! = n × (n - 1)!
```

Base case:

```text
0! = 1
```

This is a common example of a recursive mathematical definition.

## 6.4 Factorials and Permutations

The number of ways to arrange `n` distinct elements is:

```text
n!
```

For A, B, and C, the arrangements are:

```text
ABC
ACB
BAC
BCA
CAB
CBA
```

There are `3! = 6` arrangements.

An algorithm that generates every permutation may therefore have an
output size of `n!`.

## 6.5 Factorial Growth

For any fixed constant `c`, `n!` eventually grows faster than `cⁿ`.
Factorial-time algorithms are generally extremely expensive for large
inputs.

### Practice

1.  Calculate `4!`.
2.  Calculate `6!`.
3.  Why is `0!` defined as 1?
4.  How many arrangements are possible for 5 distinct elements?
5.  Explain `n! = n × (n - 1)!`.

---

# 7. Mathematical Induction

Mathematical induction is a method for proving that a statement is true
for every integer in a specified range. It is useful for proving
algorithm correctness and mathematical formulas.

## 7.1 The Two Main Steps

Suppose we want to prove a statement `P(n)` for every integer `n ≥ 1`.

**Step 1: Base Case**

Show that the statement is true for the smallest valid value, usually
`n = 1`.

**Step 2: Inductive Step**

Assume that `P(k)` is true for some integer `k`. This assumption is
called the **Inductive Hypothesis**. Then prove that `P(k + 1)` is also
true.

If both steps are valid, the statement holds for every integer `n ≥ 1`.

## 7.2 Example: Sum of the First n Integers

Prove:

```text
1 + 2 + 3 + ... + n = n(n + 1)/2
```

**Base Case**

For `n = 1`:

```text
Left-hand side = 1
Right-hand side = 1(1 + 1)/2 = 1
```

Both sides are equal. The base case is true.

**Inductive Hypothesis**

Assume the statement is true for `n = k`:

```text
1 + 2 + ... + k = k(k + 1)/2
```

**Inductive Step**

Prove the statement for `n = k + 1`:

```text
1 + 2 + ... + k + (k + 1)
= (k + 1)(k + 2)/2
```

Using the inductive hypothesis:

```text
= k(k + 1)/2 + (k + 1)
= (k + 1)[k/2 + 1]
= (k + 1)(k + 2)/2
```

This is exactly what we wanted to prove. Therefore, the formula is true
for every integer `n ≥ 1`.

## 7.3 Why Induction Matters in DSA

Induction can be used to prove: - The correctness of recursive
algorithms. - Properties related to loop invariants. - Mathematical
summation formulas. - Relationships between binary tree nodes and
height. - Closed-form solutions to some recurrence relations.

## 7.4 Strong Induction --- Introduction

In ordinary induction, we assume `P(k)` and prove `P(k + 1)`.

In strong induction, we assume that `P(1), P(2), ..., P(k)` are all
true, then use those assumptions to prove `P(k + 1)`.

Strong induction is useful in certain recurrence and number-theory
problems.

### Practice

1.  What is a base case?
2.  What is an inductive hypothesis?
3.  Prove `1 + 2 + ... + n = n(n + 1)/2` independently.
4.  Explain the difference between ordinary induction and strong
    induction.
5.  Why is testing a formula for only a few values insufficient to prove
    it for all positive integers?

---

# 8. Inequalities and Growth Comparison

Inequalities are needed to compare functions and establish bounds in
complexity analysis.

## 8.1 Common Inequality Symbols

Symbol Meaning

---

`>` Greater than
`<` Less than
`≥` Greater than or equal to
`≤` Less than or equal to
`=` Equal to

Example:

```text
n² ≥ n, for n ≥ 1
```

## 8.2 Comparing Functions

Some common comparisons, for `n ≥ 1`:

```text
n² ≥ n
n³ ≥ n²
2ⁿ ≥ n + 1
```

Always pay attention to the domain and exceptions for small inputs.

## 8.3 Upper and Lower Bounds --- Intuition

Consider:

```text
f(n) = 3n + 5
```

For `n ≥ 1`:

```text
3n + 5 ≤ 8n
```

Therefore, `8n` is an upper bound for `f(n)` on this domain.

Also:

```text
3n + 5 ≥ 3n
```

So `3n` is a lower bound.

These ideas prepare you for the formal definitions of Big-O, Big-Omega,
and Big-Theta in the next phase.

## 8.4 Absolute Value

Absolute value represents a number's distance from zero.

```text
|5| = 5
|-5| = 5
```

It is used in mathematical proofs and inequalities.

## 8.5 Dominant Term --- Preliminary Idea

Consider:

```text
f(n) = 5n³ + 2n² + 10n + 7
```

As `n` becomes large, the `n³` term grows faster than the other terms.
Therefore, `n³` is the dominant term.

Do not apply formal Big-O rules yet. For now, understand which term has
the greatest influence on the expression's growth for large inputs.

### Practice

1.  For which values of `n` is `n² ≥ n` true?
2.  For which positive integers is `4n + 7 ≤ 11n` true?
3.  Identify the dominant term in `3n² + 2n + 9`.
4.  Compare the growth of `n³` and `n²`.
5.  Find an upper bound for `f(n) = 2n + 5` that holds for `n ≥ 1`.

---

# 9. Mixed Practice --- Mathematical Readiness Test

Solve these questions independently. Try to calculate by hand before
using a calculator.

## Level 1 --- Fundamentals

1.  Simplify `2⁵ × 2³`.
2.  Simplify `3⁶ / 3²`.
3.  Calculate `16¹/²`.
4.  Calculate `log₂(128)`.
5.  Calculate `log₃(243)`.
6.  Calculate `5!`.
7.  Evaluate `Σ(i = 1 to 5) i`.
8.  Calculate `1 + 2 + ... + 10`.

## Level 2 --- Intermediate

9.  Simplify `Σ(i = 1 to n) 2i`.
10. Calculate `1 + 2 + 4 + 8 + 16 + 32`.
11. Simplify `log₂(64 × 8)`.
12. Expand `n(n + 1)/2`.
13. Calculate `2ⁿ` when `n = 12`.
14. Find the number of permutations of 6 distinct elements.
15. Explain intuitively why `n + n/2 + n/4 + ...` has linear growth.

## Level 3 --- Algorithm Preparation

16. Find the total number of inner-loop iterations:

```javascript
for (let i = 1; i <= n; i++) {
  for (let j = 1; j <= i; j++) {
    // operation
  }
}
```

17. Find the sum:

```text
1 + 2 + 4 + 8 + ... + 2ᵏ
```

18. Explain why Binary Search is related to logarithms. Use an equation
    in your explanation.

19. Prove the following using mathematical induction:

```text
1 + 2 + ... + n = n(n + 1)/2
```

20. Arrange these growth rates from slowest to fastest for sufficiently
    large `n`:

```text
n², n³, 2ⁿ, n!
```

---

# 10. Phase 0 Completion Checklist

Check each item only when you can explain and solve it independently.

## Algebra

- [ ] I understand variables, constants, expressions, and equations.
- [ ] I can identify polynomials and their degrees.
- [ ] I can simplify basic algebraic expressions.

## Exponents

- [ ] I understand the basic exponent rules.
- [ ] I understand negative and fractional exponents.
- [ ] I can distinguish polynomial and exponential expressions.

## Logarithms

- [ ] I can explain logarithms using exponents.
- [ ] I can apply product, quotient, and power rules.
- [ ] I understand the change-of-base rule.
- [ ] I understand the relationship between repeated halving and
      logarithms.

## Summation

- [ ] I can read and expand Sigma notation.
- [ ] I can calculate the sum of the first `n` integers.
- [ ] I know the summation formulas for squares and cubes.
- [ ] I can derive a summation from nested loops.

## Series

- [ ] I understand arithmetic sequences and series.
- [ ] I understand geometric sequences and series.
- [ ] I can calculate finite geometric sums.
- [ ] I understand the basic condition for an infinite geometric
      series.

## Factorials

- [ ] I can calculate factorials.
- [ ] I understand the convention `0! = 1`.
- [ ] I understand the relationship between factorials and
      permutations.

## Induction

- [ ] I can identify a base case.
- [ ] I can write an inductive hypothesis.
- [ ] I can complete an inductive step.
- [ ] I can prove a summation formula using induction.

## Inequalities

- [ ] I can solve basic inequalities.
- [ ] I understand the intuition behind upper and lower bounds.
- [ ] I can identify a dominant term.

---

# 11. Phase 0 Final Assessment

Complete this assessment before moving to the next phase.

**Suggested passing criteria:** - Level 1: At least 80% correct. - Level
2: At least 70% correct. - Level 3: Explain the reasoning behind every
answer. - Induction proof: Complete it independently. - Logarithms and
summations: Explain or derive the formulas instead of relying only on
memorization.

If you make mistakes, revisit the relevant topic. A clear understanding
is more valuable than finishing quickly.
