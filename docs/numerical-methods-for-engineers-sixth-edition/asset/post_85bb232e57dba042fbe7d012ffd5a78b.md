
![](img/fc7b42e05f5134f23c6670046af93d32_644_0.png)

**FIGURE 21.14** Use of the trapezoidal rule to determine the integral of unevenly spaced data. Notice how the shaded segments could be evaluated with Simpson's rule to attain higher accuracy.

The data from Example 21.7 is depicted in Fig. 21.14. Notice that some adjacent segments are of equal width and, consequently, could have been evaluated using Simpson's rules. This usually leads to more accurate results, as illustrated by the following example.

### EXAMPLE 21.8 Inclusion of Simpson's Rules in the Evaluation of Uneven Data

**Problem Statement.** Recompute the integral for the data in Table 21.3, but use Simpson's rules for those segments where they are appropriate.

**Solution.** The first segment is evaluated with the trapezoidal rule:

$$I = 0.12 \frac{1.309729 + 0.2}{2} = 0.09058376$$

Because the next two segments from $x = 0.12$ to $0.32$ are of equal length, their integral can be computed with Simpson's 1/3 rule:

$$I = 0.2 \frac{1.743393 + 4(1.305241) + 1.309729}{6} = 0.2758029$$

The next three segments are also equal and, as such, may be evaluated with the 3/8 rule to give $I = 0.2726663$. Similarly, the 1/3 rule can be applied to the two segments from $x = 0.44$ to $0.64$ to give $I = 0.6684701$. Finally, the last two segments, which are of unequal length, can be evaluated with the trapezoidal rule to give values of $0.1663479$ and $0.1297500$, respectively. The area of these individual segments can be summed to yield

a total integral of 1.603641. This represents an error of $\epsilon_t = 2.2\%$, which is superior to the result using the trapezoidal rule in Example 21.7.

## Computer Program for Unequally Spaced Data.

It is a fairly simple proposition to program Eq. (21.22). Such an algorithm is listed in Fig. 21.15a.

However, as demonstrated in Example 21.8, the approach is enhanced if it implements Simpson's rules wherever possible. For this reason, we have developed a second algorithm that incorporates this capability. As depicted in Fig. 21.15b, the algorithm checks the length of adjacent segments. If two consecutive segments are of equal length, Simpson's 1/3 rule is applied. If three are equal, the 3/8 rule is used. When adjacent segments are of unequal length, the trapezoidal rule is implemented.

**FIGURE 21.15** Pseudocode for integrating unequally spaced data. [a] Trapezoidal rule and (b) combination Simpson's and trapezoidal rules.

```
FUNCTION Trapun (x, y, n)
LOCAL i, sum
sum = 0
DOFOR i = 1, n
sum = sum + (xi - xi-1)*(yi-1 + yi)/2
END DO
Trapun = sum
END Trapun
```

```
FUNCTION Uneven (n, x, f)
h = xi - x0
k = 1
sum = 0.
DOFOR j = 1, n
hf = x(j+1) - xj
IF ABS (h - hf) < .00001 THEN
IF k = 3 THEN
sum = sum + Simp13 (h, fj-3, fj-2, fj-1)
k = k + 1
ELSE
k = k + 1
END IF
ELSE
IF k = 1 THEN
sum = sum + Trap (h, fj-1, fj)
ELSE
IF k = 2 THEN
sum = sum + Simp13 (h, fj-2, fj-1, fj)
ELSE
sum = sum + Simp38 (h, fj-3, fj-2, fj-1, fj)
END IF
k = 1
END IF
END IF
h = hf
END DO
Uneven = sum
END Uneven
```

| Segments (n) | Points | Name | Formula | Truncation Error |
|---|---|---|---|---|
| 2 | 1 | Midpoint method | (b - a) f[x1] | [1/3]h^3 f''(ξ) |
| 3 | 2 | | (b - a)/2 [f[x1] + f[x2]] | [3/4]h^3 f''(ξ) |
| 4 | 3 | | (b - a)/3 [2f[x1] - f[x2] + 2f[x3]] | [14/45]h^5 f^(4)(ξ) |
| 5 | 4 | | (b - a)/24 [11f[x1] + f[x2] + f[x3] + 11f[x4]] | [95/144]h^5 f^(4)(ξ) |
| 6 | 5 | | (b - a)/20 [11f[x1] - 14f[x2] + 26f[x3] - 14f[x4] + 11f[x5]] | [41/140]h^7 f^(6)(ξ) |

Thus, not only does it allow evaluation of unequal segment data, but if equally spaced information is used, it reduces to using Simpson's rules. As such, it represents a basic, all-purpose algorithm for the determination of the integral of tabulated data.

## 21.4 OPEN INTEGRATION FORMULAS

Recall from Fig. 21.3b that open integration formulas have limits that extend beyond the range of the data. Table 21.4 summarizes the Newton-Cotes open integration formulas. The formulas are expressed in the form of Eq. (21.5) so that the weighting factors are evident. As with the closed versions, successive pairs of the formulas have the same-order error. The even-segment-odd-point formulas are usually the methods of preference because they require fewer points to attain the same accuracy as the odd-segment-even-point formulas.

The open formulas are not often used for definite integration. However, as discussed in Chap. 22, they have utility for analyzing improper integrals. In addition, they will have relevance to our discussion of multistep methods for solving ordinary differential equations in Chap. 26.

## 21.5 MULTIPLE INTEGRALS

Multiple integrals are widely used in engineering. For example, a general equation to compute the average of a two-dimensional function can be written as (recall Eq. PT6.4)

$$\bar{f} = \frac{\int_c^d (\int_a^b f(x,y) \, dx) \, dy}{(d-c)(b-a)} \quad (21.23)$$

The numerator is called a double integral.

![](img/fc7b42e05f5134f23c6670046af93d32_647_0.png)

**FIGURE 21.16** Double integral as the area under the function surface.

The techniques discussed in this chapter (and the following chapter) can be readily employed to evaluate multiple integrals. A simple example would be to take the double integral of a function over a rectangular area (Fig. 21.16). Recall from calculus that such integrals can be computed as iterated integrals

$$\int_{c}^{d} \left( \int_{a}^{b} f(x, y) \, dx \right) dy = \int_{a}^{b} \left( \int_{c}^{d} f(x, y) \, dy \right) dx \quad (21.24)$$

Thus, the integral in one of the dimensions is evaluated first. The result of this first integration is integrated in the second dimension. Equation (21.24) states that the order of integration is not important.

A numerical double integral would be based on the same idea. First, methods like the multiple-segment trapezoidal or Simpson’s rule would be applied in the first dimension with each value of the second dimension held constant. Then the method would be applied to integrate the second dimension. The approach is illustrated in the following example.

### EXAMPLE 21.9 Using Double Integral to Determine Average Temperature

**Problem Statement.** Suppose that the temperature of a rectangular heated plate is described by the following function:

$$T(x, y) = 2xy + 2x - x^2 - 2y^2 + 72$$

If the plate is 8-m long (x dimension) and 6-m wide (y dimension), compute the average temperature.

![](img/fc7b42e05f5134f23c6670046af93d32_648_0.png)

**Solution.** First, let us merely use two-segment applications of the trapezoidal rule in each dimension. The temperatures at the necessary x and y values are depicted in Fig. 21.17. Note that a simple average of these values is 47.33. The function can also be evaluated analytically to yield a result of 58.66667.

To make the same evaluation numerically, the trapezoidal rule is first implemented along the x dimension for each y value. These values are then integrated along the y dimension to give the final result of 2688. Dividing this by the area yields the average temperature as 2688/(6 x 8) = 56.

Now we can apply a single-segment Simpson's 1/3 rule in the same fashion. This results in an integral of 2816 and an average of 58.66667, which is exact. Why does this occur? Recall that Simpson's 1/3 rule yielded perfect results for cubic polynomials. Since the highest order term in the function is second order, the same exact result occurs for the present case.

For higher-order algebraic functions as well as transcendental functions, it would be necessary to use multi-segment applications to attain accurate integral estimates. In addition, Chap. 22 introduces techniques that are more efficient than the Newton-Cotes formulas for evaluating integrals of given functions. These often provide a superior means to implement the numerical integrations for multiple integrals.

## PROBLEMS

- 21.1 Evaluate the following integral:

  \(\int_0^{\pi/2} (8 + 4 \cos x) \, dx\)

  (a) analytically; (b) single application of the trapezoidal rule; (c) multiple-application trapezoidal rule, with n = 2 and 4; (d) single application of Simpson's 1/3 rule; (e) multiple-application Simpson's 1/3 rule, with n = 4; (f) single application of Simpson's 3/8 rule; and (g) multiple-application Simpson's rule, with n = 5. For each of the numerical estimates (b) through (g), determine the percent relative error based on (a).

- 21.2 Evaluate the following integral:

  \(\int_0^3 (1 - e^{-x}) \, dx\)
