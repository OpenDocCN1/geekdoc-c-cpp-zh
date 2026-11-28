
## EXAMPLE 14.2 (Cont.)

(d) $\sqrt{-0.5}\sqrt{-7} = (j\sqrt{0.5})(j\sqrt{7}) = j^2\sqrt{(0.5)(7)} = -\sqrt{3.5}$

(e) $(2\sqrt{-5})(\sqrt{-7})(3\sqrt{-14}) = (2j\sqrt{5})(j\sqrt{7})(3j\sqrt{14}) = 6j^3 \sqrt{5 \cdot 7 \cdot 14} = 4j^2 \sqrt{10} = -42j\sqrt{10}$

Note that $\sqrt{5} \cdot 7 \cdot 14 = 7\sqrt{10}$ and that $j^3 = -j$.

## COMPLEX NUMBERS

When an imaginary number and a real number are added, we get a complex number. A complex number is of the form $a + bj$, where $a$ and $b$ are real numbers. When $a = 0$ and $b \neq 0$, we have a number of the form $bj$, which is a pure imaginary number. When $b = 0$, we get a number of the form $a$, which is a real number.

## RECTANGULAR FORM OF A COMPLEX NUMBER

The form $a + bj$ is known as the rectangular form of a complex number, where $a$ is the real part and $b$ is the imaginary part.

Two complex numbers are equal if both the real parts are equal and the imaginary parts are equal. Symbolically, we express this as follows.

### EQUALITY OF COMPLEX NUMBERS

If $a + bj$ and $c + dj$ are two complex numbers, then $a + bj = c + dj$, if and only if $a = c$ and $b = d$.

> **HINT** Two complex numbers, $a + bj$ and $c + dj$, are equal if the real parts are equal, that is, if $a = c$, and if the imaginary parts are equal, that is, if $b = d$.

## EXAMPLE 14.3

Solve $4 + 3j = 7j + x + 2 + yj$ for $x$ and $y$.

**SOLUTION** Here we need to determine both $x$ and $y$. The best way is to rearrange the terms so that the known values are on one side of the equation and the variables are on the other.

$4 + 3j = 7j + x + 2 + yj$

or

$4 + 3j - (2 + 7j) = x + yj$

$x + yj = 4 + 3j - (2 + 7j)$

$x + yj = 2 - 4j$

So, $x = 2$ and $y = -4$, since the real parts must be equal and the imaginary parts must also be equal.

## EXAMPLE 14.4

Simplify and express in the form $a + bj$: (a) $7(3 + 2j)$, (b) $j(5 - 3j)$, and (c) $(4 - \sqrt{-12})/2$.

**SOLUTIONS**

- (a) $7(3 + 2j) = 21 + 14j$
- (b) $j(5 - 3j) = 5j - 3j^2 = 5j - 3(-1) = 3 + 5j$
- (c) $(4 - \sqrt{-12})/2 = (4 - 2j\sqrt{3})/2 = 4/2 - (2j\sqrt{3})/2 = 2 - j\sqrt{3}$

Notice that, in this last example, we had to divide each term of the numerator by 2 in order to get the final answer in the form $a + bj$.

## CONJUGATES OF COMPLEX NUMBERS

Every complex number has a conjugate. As you will see in Section 14.2, conjugates are particularly useful when you are dividing by a complex number.

![](img/dc317dd5d49b1e251f8b6236a66beb18_706_0.png)

### CONJUGATE OF A COMPLEX NUMBER

The conjugate of a complex number $a + bj$ is the complex number $a - bj$.

To form the conjugate of a complex number, you need to change only the sign of the imaginary part of the complex number.

## EXAMPLE 14.5

- (a) The conjugate of $3 + 4j$ is $3 - 4j$.
- (b) The conjugate of $5 - 2j$ is $5 + 2j$.
- (c) The conjugate of $-7j$ is $7j$, since $-7j = 0 - 7j$ and its conjugate is $0 + 7j = 7j$.
- (d) The conjugate of $15$ is $15$, since $15 = 15 + 0j$ and its conjugate is $15 - 0j = 15$.

**NOTE** The conjugate of $a + bi$ is $a - bi$ and the conjugate of $a - bi$ is $a + bi$. Thus, each number is the conjugate of the other.

## EXAMPLE 14.6

Use the quadratic formula to solve $x^2 + 2x + 10 = 0$.

**SOLUTION** The discriminant is $b^2 - 4ac$. Here $a = 1$, $b = 2$, and $c = 10$, so the discriminant is $2^2 - 4(1)(10) = 4 - 40 = -36$. Since the discriminant is negative, this trinomial has no real number roots. The quadratic formula states that the solutions of $ax^2 + bx + c = 0$ are $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$. Use the values of $a = 1$, $b = 2$, and $c = 10$ with the quadratic formula. From above we know that $b^2 - 4ac = -36$, so

$x = \frac{-2 \pm \sqrt{-36}}{2} = \frac{-2}{2} \pm \frac{\sqrt{36}}{2}j = -1 \pm \frac{6}{2}j = -1 \pm 3j$

Thus, the roots are $x = -1 + 3j$ and $x = -1 - 3j$. Notice that these roots are complex conjugates of each other.

## EXAMPLE 14.7

Use the quadratic formula to solve $2x^2 + 3x + 5 = 0$.

**SOLUTION** Here $a = 2$, $b = 3$, and $c = 5$, and the discriminant is $-31$. Thus, this quadratic equation has no real number solutions. Using the quadratic formula, we obtain

$x = \frac{-3 \pm \sqrt{-31}}{4} = \frac{-3 \pm j\sqrt{31}}{4}$

Writing these in the form $a + bi$, we get $x = \frac{-3}{4} + \frac{\sqrt{31}}{4}j$ and $x = \frac{-3}{4} - \frac{\sqrt{31}}{4}j$. As you can see, these roots are complex conjugates of each other.

## APPLICATION ELECTRONICS

## EXAMPLE 14.8

The susceptance, $B$, in siemens (S) of an ac circuit that contains $R$ resistance and $X$ reactance, both in $\Omega$, is given by $B = \frac{X}{R^2 + X^2}$. Find the value of $X$ when $B = 0.1 \text{ S}$ and $R = \sqrt{34} \approx 5.831 \Omega$.

**SOLUTION** Substituting the values for $B$ and $R$ in the given equation, we get

$0.1 = \frac{X}{(\sqrt{34}j)^2 + X^2} = \frac{X}{34 + X^2}$

Multiplying both sides by the denominator produces the equation:

$0.1(34 + X^2) = X$

$0.1(34 + X^2) - X = 0$

$3.4 + 0.1X^2 - X = 0$

$0.1X^2 - X + 3.4 = 0$

This is a quadratic equation with $a = 0.1, b = -1, \text{ and } c = 3.4$. Substituting these values in the quadratic formula, we obtain

$X = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a} = \frac{-(-1) \pm \sqrt{(-1)^2 - 4(0.1)(3.4)}}{2(0.1)} = \frac{1 \pm \sqrt{-0.36}}{0.2} = \frac{1 \pm \sqrt{0.36j}}{0.2} = \frac{1}{0.2} \pm \frac{\sqrt{0.36j}}{0.2} = \frac{1}{0.2} \pm \frac{0.6j}{0.2} = 5 \pm 3j$

The reactance is either $5 + 3j\Omega$ or $5 - 3j\Omega$.

In Chapter 17, we will show that if a polynomial has only real number coefficients and has one complex root, then the conjugate of that complex number is also a root.

## EXERCISE SET 14.1

In Exercises 1–12, simplify and express each radical in terms of $j$.

- 1. $\sqrt{-25}$
- 2. $\sqrt{-81}$
- 3. $\sqrt{-0.04}$
- 4. $\sqrt{-1.44}$
- 5. $\sqrt{-75}$
- 6. $-\sqrt{-72}$
- 7. $-3\sqrt{-20}$
- 8. $5\sqrt{-30}$
- 9. $\sqrt{-\frac{9}{16}}$
- 10. $\sqrt{-\frac{25}{36}}$
- 11. $-4\sqrt{-\frac{9}{16}}$
- 12. $-3\sqrt{-\frac{10}{81}}$

In Exercises 13–38, simplify each problem.

- 13. $(\sqrt{-11})^2$
- 14. $(\sqrt{-7})^2$
- 15. $(3\sqrt{-2})^2$
- 16. $(-2\sqrt{-3})^2$
- 17. $\sqrt{-4}\sqrt{-25}$
- 18. $\sqrt{-9}\sqrt{-16}$
- 19. $(\sqrt{-49})(2\sqrt{-9})$
- 20. $(3\sqrt{-16})(\sqrt{-36})$
- 21. $(\sqrt{-5})(-\sqrt{-5})$
- 22. $(-\sqrt{-7})(\sqrt{7})$
- 23. $j^7$
- 24. $j^{26}$
- 25. $\sqrt{-\frac{1}{4}}\sqrt{\frac{16}{9}}$
- 26. $\sqrt{\frac{1}{25}}\sqrt{-\frac{49}{9}}$
- 27. $\sqrt{-\frac{3}{25}}\sqrt{\frac{4}{16}}$
- 28. $\sqrt{\frac{725}{36}}\sqrt{-\frac{49}{9}}$
- 29. $\sqrt{-\frac{25}{36}}\sqrt{-\frac{9}{16}}$
- 30. $\sqrt{-81}\sqrt{-\frac{9}{64}}$
- 31. $(\sqrt{-0.5})(\sqrt{0.5})$
- 32. $(\sqrt{-0.8})(\sqrt{-0.2})$
- 33. $(-2\sqrt{2.7})(\sqrt{-3})$
- 34. $(-4\sqrt{1.6})(2\sqrt{-0.4})$
- 35. $(\sqrt{-5})(\sqrt{-6})(\sqrt{-2})$
- 36. $(\sqrt{-3})(\sqrt{-9})(\sqrt{-15})$
- 37. $(-\sqrt{-7})^2(-\sqrt{2})^2j^3$
- 38. $(\sqrt{-3})^2(\sqrt{-5})^2(\sqrt{-2})$

In Exercises 39–48, solve each problem for the variables $x$ and $y$.

- 39. $x + yj = 7 - 2j$
- 40. $x + yj = -9 + 2j$
- 41. $x + 5 + yj = 15 - 3j$
- 42. $6j - x + yj = 4 + 2j$
- 43. $x - 5j + 2 = 4 - 3j + yj$
- 44. $2x - 4j = 6j + 4 - yj$
- 45. $1\frac{1}{3}x + \frac{3}{4}j = 2j - \frac{1}{4} + yj$
- 46. $\frac{2}{3}x - \frac{2}{3}j + 1 = 5 - \frac{4}{3}j - yj$
- 47. $1.2x + 3 + yj = 7.2 - 4.3j$
- 48. $3.7j - 1.5x = -4.8 + 2.4j + 0.5yj$

In Exercises 49–70, simplify each problem and express it in the form $a + bi$.

- 49. $2(4 + 5j)$
- 50. $3(2 - 4j)$
- 51. $-5(2 + j)$
- 52. $-3(4 + 7j)$
- 53. $j(3 - 2j)$
- 54. $j(5 + 4j)$
- 55. $2j(4 + 3j)$
- 56. $-3j(2 - 5j)$
- 57. $\frac{1}{2}(6 - 8j)$
- 58. $\frac{4}{3}(6 + 9j)$
- 59. $\frac{5 - 10j}{5}$
- 60. $\frac{6 + 12j}{3}$
- 61. $\frac{6 + \sqrt{-18}}{3}$
- 62. $\frac{7 - \sqrt{-98}}{7}$
- 63. $\frac{8 - \sqrt{-24}}{4}$
- 64. $\frac{9 + \sqrt{-27}}{6}$
- 65. $\frac{2}{3}(\frac{3}{4} - \frac{1}{3}j)$
- 66. $\frac{1}{2}(\frac{5}{8} + \frac{9}{4}j)$
- 67. $-\frac{5}{3}(-\frac{3}{8} + \frac{16}{15}j)$
- 68. $-\frac{7}{4}(\frac{21}{8} - \frac{35}{16}j)$
- 69. $1.5(2.4 - 3j)$
- 70. $-7.2(-0.25 + 1.75j)$

In Exercises 71–80, write the conjugate of the given numbers.

- 71. $7 + 2j$
- 72. $9 + \frac{1}{2}j$
- 73. $6 - 5j$
- 74. $\frac{1}{2} - 9j$
- 75. $19$
- 76. $7j$
- 77. $-8j$
- 78. $-11$
- 79. $\sqrt{2} + 7.3j$
- 80. $-4.5 - \sqrt{19}j$

In Exercises 81–88, use the quadratic formula to solve each of the problems. Express your answers in the form $a + bi$.

- 81. $x^2 + x + 2.5 = 0$
- 82. $x^2 + 2x + 5 = 0$
- 83. $x^2 + 9 = 0$
- 84. $x^2 + 25 = 0$
- 85. $2x^2 + 3x + 7 = 0$
- 86. $2x^2 + 7x + 9 = 0$
- 87. $5x^2 + 2x + 5 = 0$
- 88. $3x^2 + 2x + 10 = 0$
