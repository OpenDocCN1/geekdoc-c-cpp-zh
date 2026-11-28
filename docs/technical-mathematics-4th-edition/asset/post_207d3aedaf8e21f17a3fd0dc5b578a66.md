
One basic property of complex roots follows.

## COMPLEX ROOTS THEOREM

If P(x) is a polynomial with real coefficients and a + bi is a root of P(x), then its conjugate, a - bi, is also a root.

This would not be true if P(x) was a polynomial with complex coefficients, but it is true when all the coefficients of P are real numbers.

HINT Remember, when solving polynomials, if you find enough roots so the remaining factor is quadratic, you can always find the last two roots by using the quadratic formula.

## EXAMPLE 17.12

Solve the equation $4x^3 - 9x^2 - 25x - 12 = 0$, given the fact that $-\frac{3}{4}$ is a root.

### SOLUTION

Using synthetic division, we get

|  | 4 | -9 | -25 | -12 |
|---|---|---|---|---|
| -3/4 |  | -3 | 9 | 12 |
|  | 4 | -12 | -16 | 0 |

So,

$4x^3 - 9x^2 - 25x - 12 = (x + \frac{3}{4})(4x^2 - 12x - 16)$
$= 4(x + \frac{3}{4})(x^2 - 3x - 4)$

We can factor $x^2 - 3x - 4$ as $(x - 4)(x + 1)$, and so

$4x^3 - 9x^2 - 25x - 12 = 4(x + \frac{3}{4})(x - 4)(x + 1)$

The roots of $P(x) = 4x^3 - 9x^2 - 25x - 12$ are $-\frac{3}{4}$, $4$, and $-1$.

## EXAMPLE 17.13

Solve $P(x) = x^4 + 5x^3 + 10x^2 + 20x + 24$ if you know that $2j$ is a root.

### SOLUTION

Since $2j$ is a root and the coefficients of $P$ are all real, its conjugate $-2j$ is also a root. So, two of the linear factors are $x - 2j$ and $x + 2j$. We can use synthetic division twice or divide the original polynomial by $(x - 2j)(x + 2j) = x^2 + 4$. We will use synthetic division twice:

|  | 1 | 5 | 10 | 20 | 24 |
|---|---|---|---|---|---|
| 2j |  | +2j | -4 + 10j | -20 + 12j | -24 |
| -2j | 1 | (5 + 2j) | (6 + 10j) | (0 + 12j) | 0 |
|  | 1 | -2j | 6 - 10j | -12j | 0 |

## EXAMPLE 17.13 (Cont.)

Thus,

$$x^4 + 5x^3 + 10x^2 + 20x + 24 = (x - 2j)(x + 2j)(x^2 + 5x + 6)$$
$$= (x - 2j)(x + 2j)(x + 3)(x + 2)$$

The four roots are $2j$, $-2j$, $-3$, and $-2$.

Notice that the second time we performed synthetic division it was done on the depressed equation that resulted from the first synthetic division.

## EXAMPLE 17.14

Solve $2x^4 - 17x^3 + 49x^2 - 51x + 9 = 0$ if 3 is a double root.

### SOLUTION

Since 3 is a double root, we know that two of the linear factors are $x - 3$ and $x - 3$. Using synthetic division twice, we get

```
3 | 2  -17   49  -51   9
  |     6  -33   48   -9
  ---------------------
    2  -11   16   -3   0
3 | 2  -11   16   -3   0
  |     6   -15    3
  -----------------
    2   -5    1    0
```

The last factor is $2x^2 - 5x + 1$. Using the quadratic formula, we see that its roots are

```
$$x = \frac{5 \pm \sqrt{(-5)^2 - 4(2)(1)}}{2(2)}$$ $$= \frac{5 \pm \sqrt{17}}{4}$$
```

Thus, the roots are $3$, $3$, $\frac{5 + \sqrt{17}}{4}$, and $\frac{5 - \sqrt{17}}{4}$.

## EXERCISE SET 17.2

In Exercises 1–22, solve the equations using synthetic division and the given roots.

- 1. $5x^3 - 8x + 3, r_1 = 1$
- 2. $2x^3 - 5x^2 - 11x + 4, r_1 = -4$
- 3. $9x^3 - 3x^2 - 81x + 27, r_1 = \frac{1}{3}$
- 4. $10x^3 - 4x^2 - 40x + 16, r_1 = \frac{2}{5}$
- 5. $x^4 - 3x^2 - 4, r_1 = j$
- 6. $3x^4 + 6x^3 - 189, r_1 = -3j$
- 7. $x^4 + 2x^3 - 4x^2 - 18x = 45, r_1 = -1 + 2j$
- 8. $2x^4 + 4x^3 + 2x^2 - 16x - 40, r_1 = -1 - 2j$
- 9. $x^4 - 3x^3 - 3x^2 + 7x + 6, r_1 = 2, r_2 = 3$
- 10. $x^4 - 3x^3 - 12x^2 + 52x - 48, r_1 = 2, r_2 = -4$
- 11. $3x^4 + 12x^3 + 6x^2 - 12x - 9, r_1 = r_2 = -1 \text{ (a double root)}$
- 12. $2x^4 + 6x^3 - 12x^2 - 24x + 16, r_1 = 2, r_2 = -2$
- 13. $6x^4 + 25x^3 + 33x^2 + x - 5, r_1 = -\frac{1}{2}, r_2 = \frac{1}{3}$
- 14. $12x^4 - 47x^3 + 55x^2 + 9x - 5, r_1 = \frac{4}{3}, r_2 = -\frac{1}{3}$
- 15. $3x^3 - 2x^2 - 3x + 2, r_1 = \frac{2}{3}, r_2 = 1$
- 16. $4x^4 + 3x^3 - 32x - 24, r_1 = 2, r_2 = -\frac{3}{4}$
- 17. $x^5 - x^4 + x^3 - 7x^2 + 10x - 4, r_1 = r_2 = r_3 = 1 \text{ (a triple root)}$
- 18. $x^5 - 5x^4 + 7x^3 - 2x^2 + 4x - 8, r_1 = r_2 = r_3 = 2$
- 19. $3x^5 - 2x^4 - 24x^3 + x^2 + 28x - 12, r_1 = 3, r_2 = -2, r_3 = \frac{1}{3}$
- 20. $3x^5 - 4x^4 + 5x^3 - 18x^2 - 28x - 8, r_1 = -\frac{2}{3}, r_2 = 2j$
- 21. $x^6 - 6x^5 + 3x^4 - 60x^3 - 61x^2 - 54x - 63, r_1 = j, r_2 = -3j$
- 22. $6x^6 - 19x^5 + 63x^4 - 152x^3 + 216x^2 - 304x + 240, r_1 = r_2 = 2j$

## [IN YOUR WORDS]

- 23. The polynomial $P(x) = x^3 + ix^2 - 4x - 4i$ has two real roots, 2 and -2, and one nonreal complex root, $i$. Explain why this does not violate the complex roots theorem.
- 24. Explain how to create a polynomial if you know its leading coefficient and its roots.

## 17.3 FINDING ROOTS OF HIGHER-DEGREE EQUATIONS

In Section 17.2, we determined the number of roots of a polynomial. We also learned that complex roots come in pairs and that once we are able to reduce the nonlinear factor to degree 2, we can use the quadratic formula.

### SOLVING EQUATIONS WITH A CALCULATOR

The TI-83 and TI-84 graphing calculators allow you to solve any polynomial of degrees 2–30. This is done by using the program PolySmlt2. The following directions are for PolySmlt2.

To use this program, which TI refers to as an application, press APPS and use the ▼ to scroll down until the cursor is on PolySmlt2 and press ENTER. You will see a screen that shows the Texas Instruments logo and the name and version of the program. Press any key and you will get the MAIN MENU screen with several options. Select option 1: PolyRootFinder

You will be presented with the heading “POLY ROOT FINDER MODE” and then several lines of options, and you should enter the degree (order) of the polynomial, whether you want real or complex roots, and if you want the roots as decimals (dec) or fractions (frac). Other options include representing numbers in normal, scientific, or engineering mode and the number of decimal points in the answer. The screen should look something like the one in Figure 17.1.

![](img/dc317dd5d49b1e251f8b6236a66beb18_868_0.png)

Figure 17.1

1. This is an updated version of the program PolySmlt and may need to be downloaded to your calculator. To download this software you need to go to the http://education.ti.com/ webpage. You must use TI™ Connect or TI-GRAPH LINK™ software and a TI-GRAPH LINK cable to install the application.

2. A faster method is to press APPS ALPHA P. This goes to all the apps that begin with the letter P. Then use the ▼ to scroll down until the cursor is on PolySmlt2.

Press the GRAPH button to advance to the next screen. You will then be asked to enter the coefficients starting with $a_n$, the coefficient of the $x^n$ term, through $a_0$, the constant term. Then press the SOLVE by pressing the GRAPH button, and after a pause the $n$ roots will be displayed. To solve another polynomial, press the Y= to select the MAIN option.

## EXAMPLE 17.15

![](img/dc317dd5d49b1e251f8b6236a66beb18_869_0.png)

Find all the roots of $P(x) = 3x^3 - x^2 - 10x + 8$.

### SOLUTION

In this polynomial, $P(x) = 3x^3 - x^2 - 10x + 8$, $n = 3$, so the degree of the polynomial is 3. We also have $a_3 = 3$, $a_2 = -1$, $a_1 = -10$, and $a_0 = 8$. The data is entered as shown in Figure 17.2a and the solution looks like that in Figure 17.2b. We see that the roots are $x_1 = -2$, $x_2 = 4/3 = 1 \frac{1}{3}$, and $x_3 = 1$. If you want to save any of these solutions, access the STO (Store) feature by pressing the TRACE key and selecting from the options you are given.

The solutions are $x_1 = -2$, $x_2 = 4/3 = \frac{4}{3}$, and $x_3 = 1$, and using the factor theorem, we can write the polynomial as $P(x) = 3(x + 2)(x - \frac{4}{3})(x - 1)$.

## EXAMPLE 17.16

![](img/dc317dd5d49b1e251f8b6236a66beb18_869_1.png)

Find all the roots of $P(x) = 4x^3 - 5x^2 - 2x + 3$.

### SOLUTION

In this polynomial, $P(x) = 4x^3 - 5x^2 - 2x + 3$ with $n = 3$, so the order of the polynomial is 3. We also have $a_3 = 4$, $a_2 = -5$, $a_1 = -2$, and $a_0 = 3$. The data is entered as in Example 17.15 and the solution looks like that in Figure 17.3a, with $x_1 = 1$, $x_2 = 1$, and $x_3 = -\frac{3}{4}$. If we look at the graph of this polynomial in the neighborhood of these roots we get Figure 17.3b. We can see that $x_1 = -\frac{3}{4} = -0.75$ is one place where the graph crosses the x-axis and it seems as if the graph just touches, but does not cross, the x-axis at $x = 1$. However, the resolution of the graphing calculator makes it difficult to tell whether the graph touches the x-axis.

We will check to see if $x = 1$ is a solution. Store 1 as x by pressing 1 STO X,T,\theta,n ENTER. Now, key in $4x^3 - 5x^2 - 2x + 3$ ENTER. The result is 0, which means that $P(1) = 0$. So, $x_1 = 1$ is a solution and so is $x_2 = 1$. Thus, 1 is a double real root and this polynomial has three real roots. In factored form, $P(x) = (x + 0.75)(x - 1)^2 = (4x + 3)(x - 1)^2$.

![](img/dc317dd5d49b1e251f8b6236a66beb18_869_2.png)

![](img/dc317dd5d49b1e251f8b6236a66beb18_869_3.png)
