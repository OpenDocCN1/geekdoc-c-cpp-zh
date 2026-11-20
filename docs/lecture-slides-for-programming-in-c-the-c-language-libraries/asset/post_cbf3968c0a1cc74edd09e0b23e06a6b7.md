
- finite-precision number representation only capable of representing small fixed number of digits
- due to limited number of digits, many values cannot be represented exactly
- in cases that desired value cannot be represented exactly, choose nearest representable value (i.e., round to nearest representable value)
- finite-precision representations can suffer from error due to roundoff, underflow, and overflow
- two general classes of finite-precision representations:
  1. fixed-point representations
  2. floating-point representations

- fixed-point representation: radix point remains fixed at same position in number
- if radix point fixed to right of least significant digit position, integer format results

| Integer Format | $a_{n-1} a_{n-2} \cdots a_1 a_0 \cdot$ |
|---|---|

- if radix point fixed to left of most significant digit position, purely fractional format results

| Fractional Format | $\cdot a_{n-1} a_{n-2} \cdots a_1 a_0$ |
|---|---|

- fixed-point representations quite limited in range of values that can be represented
- numbers that vary greatly in magnitude cannot be represented easily using fixed-point representations
- one solution to range problem would be for programmer to maintain scaling factor for each fixed-point number, but this is clumsy and error prone

## Floating-Point Number Representations

- floating-point representation: radix point is not fixed at particular position within number; instead radix point allowed to move and scaling factor automatically maintained to track position of radix point
- in general, floating-point value represents number x of form

  $$x = sr^e,$$
- s is signed integer with fixed number of digits, and called significand
- e is signed integer with fixed number of digits, and called exponent
- r is integer satisfying r ≥ 2, and called radix
- in practice, r typically 2
- for fixed r, representation of particular x not unique if no constraints placed on s and e (e.g., 5 · 10⁰ = 0.5 · 10¹ = 0.05 · 10²)

- to maximize number of significant digits in significand, s and e usually chosen such that first nonzero digit in significand is to immediate left of radix point (i.e., 1 ≤ |s| < r); number in this form called **normalized**; otherwise called **denormalized**
- other definitions of normalized/denormalized sometimes used but above one consistent with IEEE 754 standard
- Example:

```
0.75 = 0.11₂ = 1.1₂ · 2⁻¹
1.25 = 1.01₂ = 1.01₂ · 2⁰
-0.5 = -0.1₂ = -1.0₂ · 2⁻¹
```

- most widely used standard for (binary) floating-point arithmetic
- specifies four floating-point formats: single, double, single extended, and double extended
- single and double formats called basic formats
- radix 2
- three integer parameters determine values representable in given format:
- number p of significand bits (i.e., precision)
- maximum exponent Emax
- minimum exponent Emin
- parameters for four formats are as follows:

| Parameter | Single | Single Extended | Double | Double Extended |
| :--- | :--- | :--- | :--- | :--- |
| p | 24 | ≥ 32 | 53 | ≥ 64 |
| Emax | 127 | > 1023 | 1023 | ≥ 16383 |
| Emin | −126 | ≤ −1022 | −1022 | ≤ −16382 |
| Exponent bias | 127 | unspecified | 1023 | unspecified |

- with each format, numbers of following form can be represented

  $$(-1)^s 2^E (b_0.b_1 b_2 \cdots b_{p-1})$$

where $s \in \{0, 1\}$, $E$ is integer satisfying $E_{\min} \le E \le E_{\max}$, and $b_i \in \{0, 1\}$

- in addition, can represent four special values: $+\infty$, $-\infty$, signaling NaN, and quiet NaN
- NaNs produced by:
  - operations with at least one NaN operand
  - operations yielding indeterminate forms, such as 0/0, $(\pm\infty)/(\pm\infty)$, $0 \cdot (\pm\infty)$, $(\pm\infty) \cdot 0$, $(+\infty) + (-\infty)$, and $(-\infty) + (\infty)$
  - real operations that yield complex results, such as square root of negative number, logarithm of negative number, inverse sine/cosine of number that lies outside $[-1, 1]$

- always represent number in normalized form whenever possible; in such cases, b_0 = 1 and b_0 need not be stored explicitly as part of significand
- bit patterns with reserved exponent values (i.e., exponent values that lie outside the range E_{min} \le E \le E_{max}) used to represent ±0, ±∞, denormalized numbers, and NaNs
- each of (basic) formats consist of three fields:
  - a sign bit, s
  - a biased exponent, e = E + bias
  - a fraction, f = .b_1 b_2 ... b_{p-1}
- only difference between formats is size of biased exponent and fraction fields
- value represented by basic format number related to its sign, exponent, and fraction field, but relationship is complicated by the presence of zeros, infinities, and NaNs
- “strange” combination of biased and sign-magnitude formats used to encode floating-point value chosen so that nonnegative floating-point values ordered in same way as integers, allowing integer comparison to compare floating-point numbers

### single format:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1619_0.png)

### double format:

![](img/da2ec4e77cea642206efbf3f8d9a5caf_1619_1.png)

### summary of encodings:

| Case | Exponent | Fraction | Value |
|---|---|---|---|
| Normal | \(E_{min} \le E \le E_{max}\) | — | \((-1)^s 2^E (1+f)\) |
| Denormal | \(E = E_{min} - 1\) | \(f \ne 0\) | \((-1)^s 2^{E_{min}} f\) |
| Zero | \(E = E_{min} - 1\) | \(f = 0\) | \((-1)^s 0\) |
| Infinity | \(E = E_{max} + 1\) | \(f = 0\) | \((-1)^s \infty\) |
| NaN | \(E = E_{max} + 1\) | \(f \ne 0\) | NaN |

- How would the number 5.25₁₀ be represented in single format?
- 5.25₁₀ = 101.01₂ · 2⁰ = 1.0101₂ · 2²
- Therefore, s = 0, e = 2₁₀ + 127₁₀ = 129₁₀ = 10000001₂, and f = 0101000···0, resulting in the word:

| 0 | 10000001 | 01010000000000000000000 |
|---|---|---|
| s | e | f |

- How would the number –9.125₁₀ be represented in double format?
- –9.125₁₀ = –1001.001₂ · 2⁰ = –1.001001₂ · 2³
- Therefore, s = 1, e = 3₁₀ + 1023₁₀ = 1026₁₀ = 10000000010₂, and f = 001001000···0, resulting in the word:

| 1 | 10000000010 | 0010010000000000000000000000000000000000000000000000 |
|---|---|---|
| s | e | f |

- Understand the impact of using finite-precision arithmetic.
- Do not make invalid assumptions about the set of values that can be represented by a particular fixed-point or floating-point type.
- Integer arithmetic can *overflow*. Be careful to avoid overflow.
- Floating-point arithmetic can *overflow and underflow*.
- Perhaps, more importantly, however, floating-point arithmetic has *roundoff error*. If you are not deeply troubled by the presence of roundoff error, you should be as it can cause major problems in many situations.

1. D. Goldberg. What every computer scientist should know about floating-point arithmetic.
   ACM Computing Surveys, 23(1):5–48, Mar. 1991
2. IEEE Std. 754-1985 — IEEE standard for binary floating-point arithmetic, 1985
3. IEEE Std. 754-2008 — IEEE standard for floating-point arithmetic, 2008

- John Farrier, Demystifying Floating Point, CppCon, Bellevue, WA, USA, Sept. 24, 2015. Available online at https://youtu.be/k12BJGSc2Nc.

## Section 6.5

## Interval Arithmetic

## Interval Arithmetic

- interval arithmetic is technique for placing bounds on error in numerical computation
- often values provided as input to numerical computation not known exactly, rather only known to within certain tolerance
- uncertainty may be due to measurement error or other factors
- consider numerous measured quantities that are provided as input to some numerical computation
- since measured quantity never known exactly (as measurement always introduces uncertainty), more natural to represent quantity by range
- therefore, would be convenient to have form of arithmetic that operates on values that correspond to ranges
- this is essentially what interval arithmetic does
- interval arithmetic represents each value as range of possibilities and defines set of rules for performing arithmetic on these ranges
