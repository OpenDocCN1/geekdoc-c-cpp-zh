
## EXAMPLE 20.35

Find the eighth term of $(x - 2)^{17}$.

### SOLUTION

The eighth term will be

$$
\binom{17}{7} x^{10}(-2)^7 = \frac{17!}{7!10!} x^{10}(-2)^7
$$

$$
= 19,448x^{10}(-128)
$$

$$
= -2,489,344x^{10}
$$

## BINOMIAL SERIES

If we rewrite the binomial in the form $1 + x$, then we obtain the binomial series

$$
(1 + x)^n = 1 + nx + \binom{n}{2}x^2 + \binom{n}{3}x^3 + \dots + \binom{n}{n-1}x^{n-1} + x^n
$$

It can be shown that the binomial series is valid for any real number $n$ if $|x| < 1$. If $n$ is negative or a rational number, we then get an infinite series.

$$
(1 + x)^n = 1 + nx + \frac{n(n-1)}{2!}x^2 + \frac{n(n-1)(n-2)}{3!}x^3 \dots
$$

Normally, with an infinite binomial series, we calculate as many terms as are needed. One application of the binomial series is to find numerical approximations, particularly if you want more accuracy than you can get from a calculator or computer.

## EXAMPLE 20.36

Find the value of $\sqrt[7]{0.875}$ to three significant digits.

### SOLUTION

We can rewrite $\sqrt[7]{0.875} = (1 - 0.125)^{1/7}$. We will use the binomial series with $n = \frac{1}{7}$ and $x = -0.125$.

$$
\sqrt[7]{0.875} = 1 + \frac{1}{7}(-0.125) + \frac{\frac{1}{7}(\frac{-6}{7})}{2!}(-0.125)^2 + \frac{\frac{1}{7}(\frac{-6}{7})(\frac{-13}{7})}{6}(-0.125)^3 + \dots
$$

We can omit the terms after the fourth one, because they are not significant.

$$
\sqrt[7]{0.875} \approx 1 - 0.0179 - 0.0010 - 0.0001 = 0.981
$$

Checking this on a calculator, you get $0.9811 \dots$, which is the same to three significant digits.

## EXAMPLE 20.37

Approximate $\lim_{n \to \infty} (1 + \frac{1}{n})^n$ and show that it is the number $e$.

### SOLUTION

This is a binomial series and

$$
(1 + \frac{1}{n})^n = 1 + n(\frac{1}{n}) + \frac{n(n-1)}{2!}(\frac{1}{n})^2 + \frac{n(n-1)(n-2)}{3!}(\frac{1}{n})^3 + \dots
$$

$$
= 1 + 1 + \frac{1}{2!}\left(\frac{n-1}{n}\right) + \frac{1}{3!}\left(\frac{n-1}{n}\right)\left(\frac{n-2}{n}\right) + \cdots
$$

$$
= 1 + 1 + \frac{1}{2!}\left(1 - \frac{1}{n}\right) + \frac{1}{3!}\left(1 - \frac{1}{n}\right)\left(1 - \frac{2}{n}\right) + \cdots
$$

Since $\lim_{n \to \infty} \frac{1}{n} = 0$, this is equivalent to

$$
1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \frac{1}{4!} + \cdots
$$

If you calculate these values, you will get 2.7083333. Including more values will show that

$$
\lim_{n \to \infty} 1 + 1 + \frac{1}{2!} + \frac{1}{3!} + \cdots + \frac{1}{n!} + \cdots = 2.71828 \cdots = e
$$

## EXERCISE SET 20.5

In Exercises 1–8, expand and simplify the given expression by use of Pascal's triangle.

- 1. $(a+1)^4$
- 2. $(2x+b)^5$
- 3. $(3x-1)^4$
- 4. $(x-2y)^5$
- 5. $\left(\frac{x}{2} + d\right)^6$
- 6. $\left(\frac{xy-a}{3}\right)^6$
- 7. $\left(\frac{a}{2} - \frac{4}{b}\right)^5$
- 8. $\left(\frac{x}{3} + \frac{2}{y}\right)^4$

In Exercises 9–16, expand and simplify the given expression by use of the binomial formula.

- 9. $(a+b)^7$
- 10. $(a+b)^9$
- 11. $(t-a)^8$
- 12. $(x-2a)^7$
- 13. $(2a-1)^6$
- 14. $(a^2-3)^9$
- 15. $\left(x^3y + \frac{a}{2}\right)^7$
- 16. $\left(\frac{a}{3} - \frac{xy}{2}\right)^6$

In Exercises 17–22, find the first four terms of each binomial expansion.

- 17. $(x+y)^{12}$
- 18. $(x-5)^{10}$
- 19. $(1-a)^{-2}$
- 20. $(1+x)^{1/2}$
- 21. $(1+b)^{-1/3}$
- 22. $(1-y)^{-1/4}$

In Exercises 23–30, approximate the values of the given expression to three decimal places using the binomial series. Check your result with a calculator.

- 23. $(1.11)^4 = (1+0.11)^4$
- 24. $(0.85)^5 = (1-0.15)^5$
- 25. $\sqrt{1.1}$
- 26. $\sqrt[3]{1.01}$
- 27. $\sqrt[6]{1.04}$
- 28. $\sqrt[6]{0.98}$
- 29. $\sqrt[4]{0.95}$
- 30. $\sqrt[4]{0.925}$

In Exercises 31–36, find the indicated term of the given binomial expression.

- 31. The sixth term of $(x + y)^{15}$
- 32. The eighth term of $(a + b)^{20}$
- 33. The fifth term of $(2x - y)^{12}$
- 34. The fourth term of $(3x - 2y)^{10}$
- 35. The term involving $b^4$ in $(a + b)^{15}$
- 36. The term involving $x^3$ in $(x + y)^{15}$

## Solve Exercises 37–40.

- 37. **Nuclear physics** The energy of an electron traveling at speed $v$ in special relativity theory is $mc^2 \left(1 - \frac{v^2}{c^2}\right)^{-1/2}$, where $m$ is the electron mass and $c$ is the speed of light. The factor $mc^2$ is called the rest mass energy (or the energy when $v = 0$). (a) Find the first three terms of the expansion of $\left(1 - \frac{v^2}{c^2}\right)^{-1/2}$. (b) Multiply the result of (a) by $mc^2$ to get the energy at speed $v$.

- 38. **Nuclear physics** The velocity $v$ of electrons from a high-energy accelerator is very near the velocity of light, $c$. Given the voltage $V$ of the accelerator, we often need to calculate the ratio $v/c$. This ratio can be calculated from the formula $\frac{v}{c} = \sqrt{1 - \frac{1}{4V^2}}$, where $V$ = number of million volts.
  - (a) Find the first two terms of the expansion of $\sqrt{1 - \frac{1}{4V^2}}$.
  - (b) Use your answer from (a) to determine $1 - \frac{v}{c}$, given the following values of $V$.
  - (Remember, $V$ is the number of million volts.)
  - (i) 100 million volts
  - (ii) 500 MV (1 MV = 1 megavolt = 1 million volts)
  - (iii) 125 billion volts
  - (iv) 250 GV (1 GV = 1 gigavolt = 1 billion volts)

- 39. **Physics** At a point in a magnetic field, the field strength is given by

$$
H = \frac{2m\ell}{(r^2 + \ell^2)^{3/2}}
$$

Use the binomial series to find the first three terms of the expression $(r^2 + \ell^2)^{3/2}$ by expressing it as

$$
(r^2)^{3/2} \left(1 + \frac{\ell^2}{r^2}\right)^{3/2}
$$

- 40. In the formula for a derivative in calculus, the following expression may occur:

$$
\frac{(x + h)^4 - x^4}{h}
$$

Expand and simplify this expression.

## [ IN YOUR WORDS ]

- 41. Describe the binomial formula. What is the binomial formula used for?
- 42. What is Pascal's triangle and what does it have to do with the binomial formula?

## CHAPTER 20 REVIEW

### IMPORTANT TERMS AND CONCEPTS

- Arithmetic sequence
- Common difference
- Sum of first n terms
- Binomial formula
- Binomial theorem
- Geometric sequence
- Common ratio
- Sum of first n terms
- Limit
- Partial sum
- Pascal's triangle
- Recursion formula
- Sequence
- Arithmetic
- Finite
- Geometric
- Infinite
- Series
- Arithmetic
- Binomial
- Convergent
- Divergent
- Finite
- Geometric
- Infinite
- Summation notation

### REVIEW EXERCISES

In Exercises 1–4, find the first six terms with the specified general term.

- 1. $a_n = \frac{1}{n + 2}$
- 2. $b_n = \frac{3}{2n - 1}$
- 3. $\left\{ \frac{(-1)^n}{n(2n + 1)} \right\}$
- 4. $\left\{ \frac{n^2 + 1}{3n - 1} \right\}$

In Exercises 5–8, find the first six terms of the recursively defined sequence.

- 5. $a_1 = 1, a_n = \frac{a_{n-1}}{n}$
- 6. $a_1 = 5, a_n = a_{n-1} - n$
- 7. $a_1 = 1, a_2 = 3, a_n = a_{n-1} + a_{n-2}$
- 8. $a_1 = 1, a_2 = 2, a_n = (a_{n-1})(a_{n-2})$

In Exercises 9–14, determine whether the given sequence is an arithmetic sequence, a geometric sequence, or neither. For the arithmetic and geometric sequences, find the common difference or ratio and the indicated term.

- 9. 10, 7, 4, ... (10th term)
- 10. 8, 2, ... (8th term)
- 11. -1, 3, 7, ... (7th term)
- 12. 7, 4, 0, -5, ... (9th term)
- 13. 3, -1/2, ... (10th term)
- 14. 2.05, 20.5, 205, ... (7th term)

Solve Exercises 15–17.

- 15. For an arithmetic sequence, $a_7 = 12$ and $a_8 = 18$. What is $a_1$?
- 16. For a geometric sequence, $a_6 = 9$ and $a_7 = \frac{9}{7}$. What is $a_8$?
- 17. Write the first four terms of (a) $\sum_{k=1}^{30} 4\left(\frac{1}{3}\right)^k$ and (b) $\sum_{k=0}^{25} \frac{k + 2}{k + 1}$.

In Exercises 18–20, evaluate the given sum.

- 18. $\sum_{k=1}^{4} (k + 1)$
- 19. $\sum_{k=0}^{5} (3k - 1)$
- 20. $\sum_{n=1}^{4} \frac{(-1)^n n}{2^n + 1}$

In Exercises 21–24, determine whether the terms of the given series form an arithmetic or geometric series and find the indicated sum.

- 21. $4 + 9 + 14 + \cdots ; S_{10}$
- 22. $2, -5, -12, \cdots ; S_{12}$
- 23. $1 + \frac{1}{3} + \frac{1}{9} + \cdots ; S_{14}$
- 24. $\sqrt{5} + 1 + 2\sqrt{5} + 2 + 3\sqrt{5} + 3 \cdots ; S_8$

In Exercises 25–30, determine which of the infinite geometric series converge and which diverge. For those that converge, find the sum.

- 25. $\frac{1}{3} + \frac{1}{6} + \frac{1}{12} + \cdots$
- 26. $8 + 6 + 4.5 + \cdots$
- 27. $0.03 + 0.3 + 3 + \cdots$
- 28. $1.5 - 0.15 + 0.015 + \cdots$
- 29. $\sum_{n=1}^{\infty} \left(\frac{1}{\sqrt{3}}\right)^n$
- 30. $\sum_{n=0}^{\infty} (\sqrt{2})^{-n}$

In Exercises 31 and 32, use infinite series to find the rational numbers corresponding to the given decimal number.

- 31. $0.185185 \dots$
- 32. $0.611111 \dots$

In Exercises 33–36, expand and simplify the given binomial expression.

- 33. $(a + 2)^5$
- 34. $(3x - y)^6$
- 35. $\left(\frac{x}{2} - 3y^2\right)^6$
- 36. $\left(\frac{2a^3}{5} + \frac{5b}{2}\right)^5$

In Exercises 37–40, find the first four terms of the given binomial expansion.

- 37. $(2x + y)^{15}$
- 38. $(1 + ax^2)^{10}$
- 39. $(1 - x)^{-5}$
- 40. $(1 + b)^{-1/4}$

Solve Exercises 41–50.

- 41. What is the seventh term of $(x + 2y)^{20}$?
- 42. What is the fifth term of $(a - 3b)^{12}$?
- 43. Approximate $\sqrt[3]{1.02}$ to three decimal places using the binomial expansion. Check your work with a calculator.
- 44. Approximate $\sqrt[6]{0.98}$.
- 45. **Finance** If you invest \$400 at 6% compounded monthly for 10 years, how much will you have at the end of that time?
- 46. Some copying machines make reduced copies. Suppose that you copy a page 20 cm wide and it comes out $\frac{4}{5}$ as wide. Then you copy this, and so on. How wide is the fifth copy?
- 47. If you lay the original and five copies from Exercise 46 side by side on the floor, how far will they extend?
- 48. Suppose that you continued the copying process that you began in Exercise 46 indefinitely. If you lay the original and all the copies side by side on the floor, how far would they extend?
- 49. **Physics** A ball starting from rest rolls down a uniform incline so that it covers 10 in. during the first second, 25 in. during the second second, 40 in. during the third second, and so on. How long will it take until it covers 250 ft in 1 sec?
- 50. **Business** A company had sales of \$250,000 during its first year of operation. Sales increased by \$40,000 per year during each successive year. What were the sales of the company in the 10th year? What were the total sales of the company for the first 10 years?
