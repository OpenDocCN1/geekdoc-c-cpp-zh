
## Box 18.2 Interpolation with Equally Spaced Data

If data is equally spaced and in ascending order, then the independent variable assumes values of

- $x_1 = x_0 + h$
- $x_2 = x_0 + 2h$
- $\vdots$
- $x_n = x_0 + nh$

where $h$ is the interval, or step size, between the data. On this basis, the finite divided differences can be expressed in concise form. For example, the second forward divided difference is

\(\frac{ \frac{f(x_2) - f(x_1)}{x_2 - x_1} - \frac{f(x_1) - f(x_0)}{x_1 - x_0} }{x_2 - x_0}\)

which can be expressed as

\(f[x_0, x_1, x_2] = \frac{f(x_2) - 2f(x_1) + f(x_0)}{2h^2}\) (B18.2.1)

because \(x_1 - x_0 = x_2 - x_1 = (x_2 - x_0)/2 = h\). Now recall that the second forward difference is equal to [numerator of Eq. (4.24)]

\(\Delta^2 f(x_0) = f(x_2) - 2f(x_1) + f(x_0)\)

Therefore, Eq. (B18.2.1) can be represented as

\(f[x_0, x_1, x_2] = \frac{\Delta^2 f(x_0)}{2h^2}\)

or, in general,

\(f[x_0, x_1, \dots, x_n] = \frac{\Delta^n f(x_0)}{n! h^n}\) (B18.2.2)

Using Eq. (B18.2.2), we can express Newton's interpolating polynomial [Eq. (18.15)] for the case of equispaced data as

\(f_n(x) = f(x_0) + \frac{\Delta f(x_0)}{h} (x - x_0) + \frac{\Delta^2 f(x_0)}{2! h^2} (x - x_0)(x - x_0 - h) + \dots + \frac{\Delta^n f(x_0)}{n! h^n} (x - x_0)(x - x_0 - h) \dots [x - x_0 - (n - 1)h] + R_n\) (B18.2.3)

where the remainder is the same as Eq. (18.16). This equation is known as Newton's formula, or the Newton-Gregory forward formula. It can be simplified further by defining a new quantity, \(\alpha\):

\(\alpha = \frac{x - x_0}{h}\)

This definition can be used to develop the following simplified expressions for the terms in Eq. (B18.2.3):

- $x - x_0 = \alpha h$
- $x - x_0 - h = \alpha h - h = h(\alpha - 1)$
- $\vdots$
- $x - x_0 - (n - 1)h = \alpha h - (n - 1)h = h(\alpha - n + 1)$

which can be substituted into Eq. (B18.2.3) to give

\(f_n(x) = f(x_0) + \Delta f(x_0)\alpha + \frac{\Delta^2 f(x_0)}{2!} \alpha(\alpha - 1) + \dots + \frac{\Delta^n f(x_0)}{n!} \alpha(\alpha - 1) \dots (\alpha - n + 1) + R_n\) (B18.2.4)

where

\(R_n = \frac{f^{(n+1)}(\xi)}{(n+1)!} h^{n+1} \alpha(\alpha - 1)(\alpha - 2) \dots (\alpha - n)\)

This concise notation will have utility in our derivation and error analyses of the integration formulas in Chap. 21.

In addition to the forward formula, backward and central Newton-Gregory formulas are also available. Carnahan, Luther, and Wilkes (1969) can be consulted for further information regarding interpolation for equally spaced data.

## 18.6 SPLINE INTERPOLATION

In the previous sections, nth-order polynomials were used to interpolate between n + 1 data points. For example, for eight points, we can derive a perfect seventh-order polynomial. This curve would capture all the meanderings (at least up to and including seventh derivatives) suggested by the points. However, there are cases where these functions can lead to erroneous results because of round-off error and overshoot. An alternative approach is to apply lower-order polynomials to subsets of data points. Such connecting polynomials are called spline functions.

For example, third-order curves employed to connect each pair of data points are called cubic splines. These functions can be constructed so that the connections between adjacent cubic equations are visually smooth. On the surface, it would seem that the third-order approximation of the splines would be inferior to the seventh-order expression. You might wonder why a spline would ever be preferable.

Figure 18.14 illustrates a situation where a spline performs better than a higher-order polynomial. This is the case where a function is generally smooth but undergoes an abrupt change somewhere along the region of interest. The step increase depicted in Fig. 18.14 is an extreme example of such a change and serves to illustrate the point.

Figure 18.14a through c illustrates how higher-order polynomials tend to swing through wild oscillations in the vicinity of an abrupt change. In contrast, the spline also connects the points, but because it is limited to lower-order changes, the oscillations are kept to a minimum. As such, the spline usually provides a superior approximation of the behavior of functions that have local, abrupt changes.

The concept of the spline originated from the drafting technique of using a thin, flexible strip (called a spline) to draw smooth curves through a set of points. The process is depicted in Fig. 18.15 for a series of five pins (data points). In this technique, the drafter places paper over a wooden board and hammers nails or pins into the paper (and board) at the location of the data points. A smooth cubic curve results from interweaving the strip between the pins. Hence, the name “cubic spline” has been adopted for polynomials of this type.

In this section, simple linear functions will first be used to introduce some basic concepts and problems associated with spline interpolation. Then we derive an algorithm for fitting quadratic splines to data. Finally, we present material on the cubic spline, which is the most common and useful version in engineering practice.

### 18.6.1 Linear Splines

The simplest connection between two points is a straight line. The first-order splines for a group of ordered data points can be defined as a set of linear functions,

```
f(x) = f(x_0) + m_0(x - x_0)    x_0 <= x <= x_1
f(x) = f(x_1) + m_1(x - x_1)    x_1 <= x <= x_2
.
.
f(x) = f(x_{n-1}) + m_{n-1}(x - x_{n-1})   x_{n-1} <= x <= x_n
```

![](img/fc7b42e05f5134f23c6670046af93d32_531_0.png)

FIGURE 18.14 A visual representation of a situation where the splines are superior to higher-order interpolating polynomials. The function to be fit undergoes an abrupt increase at x = 0. Parts (a) through (c) indicate that the abrupt change induces oscillations in interpolating polynomials because it is limited to third-order curves with smooth transitions, a linear spline (d) provides a much more acceptable approximation.

where $m_i$ is the slope of the straight line connecting the points:

$m_i = \frac{f(x_{i+1}) - f(x_i)}{x_{i+1} - x_i} \qquad (18.27)$

These equations can be used to evaluate the function at any point between $x_0$ and $x_n$ by first locating the interval within which the point lies. Then the appropriate equation is used to determine the function value within the interval. The method is obviously identical to linear interpolation.

![](img/fc7b42e05f5134f23c6670046af93d32_532_0.png)

FIGURE 18.15 The drafting technique of using a spline to draw smooth curves through a series of points. Notice how, at the end points, the spline straightens out. This is called a “natural” spline.

### EXAMPLE 18.8 First-Order Splines

Problem Statement. Fit the data in Table 18.1 with first-order splines. Evaluate the function at x = 5.

Solution. The data can be used to determine the slopes between points. For example, for the interval x = 4.5 to x = 7 the slope can be computed using Eq. (18.27):

$m = \frac{2.5 - 1.0}{7.0 - 4.5} = 0.60$

The slopes for the other intervals can be computed, and the resulting first-order splines are plotted in Fig. 18.16a. The value at x = 5 is 1.3.

| x | f(x) |
|---|---|
| 3.0 | 2.5 |
| 4.5 | 1.0 |
| 7.0 | 2.5 |
| 9.0 | 0.5 |

Visual inspection of Fig. 18.16a indicates that the primary disadvantage of first-order splines is that they are not smooth. In essence, at the data points where two splines meet (called a knot), the slope changes abruptly. In formal terms, the first derivative of the function is discontinuous at these points. This deficiency is overcome by using higher-order polynomial splines that ensure smoothness at the knots by equating derivatives at these points, as discussed in the next section.

### 18.6.2 Quadratic Splines

To ensure that the mth derivatives are continuous at the knots, a spline of at least m + 1 order must be used. Third-order polynomials or cubic splines that ensure continuous first and second derivatives are most frequently used in practice. Although third and higher derivatives could be discontinuous when using cubic splines, they usually cannot be detected visually and consequently are ignored.

FIGURE 18.16 Spline fits of a set of four points. [a] linear spline, [b] quadratic spline, and [c] cubic spline, with a cubic interpolating polynomial also plotted.

![](img/fc7b42e05f5134f23c6670046af93d32_533_0.png)
