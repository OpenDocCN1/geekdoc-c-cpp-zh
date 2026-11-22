
## Newton-Cotes Integration Formulas

The Newton-Cotes formulas are the most common numerical integration schemes. They are based on the strategy of replacing a complicated function or tabulated data with an approximating function that is easy to integrate:

$$I = \int_a^b f(x) dx \cong \int_a^b f_n(x) dx$$ (21.1)

where $f_n(x) = a$ polynomial of the form

$$f_n(x) = a_0 + a_1 x + \cdots + a_{n-1} x^{n-1} + a_n x^n$$

where $n$ is the order of the polynomial. For example, in Fig. 21.1a, a first-order polynomial (a straight line) is used as an approximation. In Fig. 21.1b, a parabola is employed for the same purpose.

The integral can also be approximated using a series of polynomials applied piecewise to the function or data over segments of constant length. For example, in Fig. 21.2, three straight-line segments are used to approximate the integral. Higher-order polynomials can be utilized for the same purpose. With this background, we now recognize that the “strip method” in Fig. PT.6 employed a series of zero-order polynomials (that is, constants) to approximate the integral.

Closed and open forms of the Newton-Cotes formulas are available. The closed forms are those where the data points at the beginning and end of the limits of integration are known (Fig. 21.3a). The open forms have integration limits that extend beyond the range of the data (Fig. 21.3b). In this sense, they are akin to extrapolation as discussed in Sec. 18.5. Open Newton-Cotes formulas are not generally used for definite integration.

**FIGURE 21.1** The approximation of an integral by the area under (a) a single straight line and (b) a single parabola.

![](img/fc7b42e05f5134f23c6670046af93d32_622_0.png)

**FIGURE 21.2** The approximation of an integral by the area under three straight-line segments.

![](img/fc7b42e05f5134f23c6670046af93d32_623_0.png)

**FIGURE 21.3** The difference between [a] closed and [b] open integration formulas.

![](img/fc7b42e05f5134f23c6670046af93d32_623_1.png)

However, they are utilized for evaluating improper integrals and for the solution of ordinary differential equations. This chapter emphasizes the closed forms. However, material on open Newton-Cotes formulas is briefly introduced at the end of this chapter.

## 21.1 THE TRAPEZOIDAL RULE

The trapezoidal rule is the first of the Newton-Cotes closed integration formulas. It corresponds to the case where the polynomial in Eq. (21.1) is first-order:

$$I = \int_a^b f(x) dx \cong \int_a^b f_1(x) dx$$

Recall from Chap. 18 that a straight line can be represented as [Eq. (18.2)]

$$f_1(x) = f(a) + \frac{f(b) - f(a)}{b - a}(x - a)$$ (21.2)

The area under this straight line is an estimate of the integral of f(x) between the limits a and b:

$$I = \int_a^b \left[ f(a) + \frac{f(b) - f(a)}{b - a}(x - a) \right] dx$$

The result of the integration (see Box 21.1 for details) is

$$I = (b - a) \frac{f(a) + f(b)}{2}$$ (21.3)

which is called the trapezoidal rule.

### Box 21.1 Derivation of Trapezoidal Rule

Before integration, Eq. (21.2) can be expressed as
$$f(x) = \frac{f(b) - f(a)}{b - a} x + f(a) - \frac{a f(b) - a f(a)}{b - a}$$
Grouping the last two terms gives
$$f(x) = \frac{f(b) - f(a)}{b - a} x + \frac{b f(a) - a f(a) - a f(b) + a f(a)}{b - a}$$
or
$$f(x) = \frac{f(b) - f(a)}{b - a} x + \frac{b f(a) - a f(b)}{b - a}$$
which can be integrated between x = a and x = b to yield
$$I = \frac{f(b) - f(a)}{b - a} \frac{x^2}{2} + \frac{b f(a) - a f(b)}{b - a} x \Big|_a^b$$

This result can be evaluated to give
$$I = \frac{f(b) - f(a)}{b - a} \frac{(b^2 - a^2)}{2} + \frac{b f(a) - a f(b)}{b - a} (b - a)$$
Now, since $b^2 - a^2 = (b - a)(b + a)$,
$$I = [f(b) - f(a)] \frac{b + a}{2} + b f(a) - a f(b)$$
Multiplying and collecting terms yields
$$I = (b - a) \frac{f(a) + f(b)}{2}$$
which is the formula for the trapezoidal rule.

Geometrically, the trapezoidal rule is equivalent to approximating the area of the trapezoid under the straight line connecting f(a) and f(b) in Fig. 21.4. Recall from geometry that the formula for computing the area of a trapezoid is the height times the average of the bases (Fig. 21.5a). In our case, the concept is the same but the trapezoid is on its side (Fig. 21.5b). Therefore, the integral estimate can be represented as

I ≅ width x average height (21.4)

or

$$I \cong (b - a) \times \text{average height}$$

where, for the trapezoidal rule, the average height is the average of the function values at the end points, or \([f(a) + f(b)]/2\).

All Newton-Cotes closed formulas can be expressed in the general format of Eq. (21.5). In fact, they differ only with respect to the formulation of the average height.

**FIGURE 21.4** Graphical depiction of the trapezoidal rule.

![](img/fc7b42e05f5134f23c6670046af93d32_625_0.png)

**FIGURE 21.5** (a) The formula for computing the area of a trapezoid: height times the average of the bases. (b) For the trapezoidal rule, the concept is the same but the trapezoid is on its side.

![](img/fc7b42e05f5134f23c6670046af93d32_625_1.png)

### 21.1.1 Error of the Trapezoidal Rule

When we employ the integral under a straight-line segment to approximate the integral under a curve, we obviously can incur an error that may be substantial (Fig. 21.6). An estimate for the local truncation error of a single application of the trapezoidal rule is (Box 21.2)

$$E_t = -\frac{1}{12} f''(\xi)(b - a)^3$$

where \(\xi\) lies somewhere in the interval from \(a\) to \(b\). Equation (21.6) indicates that if the function being integrated is linear, the trapezoidal rule will be exact. Otherwise, for functions with second- and higher-order derivatives (that is, with curvature), some error can occur.

**FIGURE 21.6** Graphical depiction of the use of a single application of the trapezoidal rule to approximate the integral of \(f(x) = 0.2 + 25x - 200x^2 + 67.5x^3 - 90x^4 + 400x^5\) from \(x = 0\) to \(0.8\).

![](img/fc7b42e05f5134f23c6670046af93d32_626_0.png)

### Box 21.2 Derivation and Error Estimate of the Trapezoidal Rule

An alternative derivation of the trapezoidal rule is possible by integrating the forward Newton-Gregory interpolating polynomial. Recall that for the first-order version with error term, the integral would be (Box 18.2)

$$I = \int_a^b [f(a) + \Delta f(a)\alpha + \frac{f''(\xi)}{2}\alpha(\alpha-1)h^2] \, dx$$ (B21.2.1)

To simplify the analysis, realize that because \(\alpha = (x - a)/h\), \(dx = h \, d\alpha\)

Inasmuch as \(h = b - a\) (for the one-segment trapezoidal rule), the limits of integration \(a\) and \(b\) correspond to 0 and 1, respectively. Therefore, Eq. (B21.2.1) can be expressed as

$$I = h \int_0^1 [f(a) + \Delta f(a)\alpha + \frac{f''(\xi)}{2}\alpha(\alpha-1)h^2] \, d\alpha$$

If it is assumed that, for small \(h\), the term \(f''(\xi)\) is approximately constant, this equation can be integrated:

$$I = h [\alpha f(a) + \frac{\alpha^2}{2}\Delta f(a) + (\frac{\alpha^3}{6} - \frac{\alpha^2}{4}) f''(\xi) h^2]_0^1$$

and evaluated as

$$I = h [f(a) + \frac{\Delta f(a)}{2} - \frac{1}{12} f''(\xi) h^3]$$

Because \(\Delta f(a) = f(b) - f(a)\), the result can be written as

$$I = \underbrace{h \frac{f(a) + f(b)}{2}}_{\text{Trapezoidal rule}} - \underbrace{\frac{1}{12} f''(\xi) h^3}_{\text{Truncation error}}$$

Thus, the first term is the trapezoidal rule and the second is an approximation for the error.

### EXAMPLE 21.1 Single Application of the Trapezoidal Rule

Problem Statement. Use Eq. (21.3) to numerically integrate

$$f(x) = 0.2 + 25x - 200x^2 + 67.5x^3 - 90x^4 + 400x^5$$

from \(a = 0\) to \(b = 0.8\). Recall from Sec. PT6.2 that the exact value of the integral can be determined analytically to be 1.640533.

Solution. The function values

- f(0) = 0.2
- f(0.8) = 0.232

can be substituted into Eq. (21.3) to yield

$$I \cong 0.8 \times \frac{0.2 + 0.232}{2} = 0.1728$$

which represents an error of

$$E_t = 1.640533 - 0.1728 = 1.467733$$

which corresponds to a percent relative error of \(\epsilon_t = 89.5\%\). The reason for this large error is evident from the graphical depiction in Fig. 21.6. Notice that the area under the straight line neglects a significant portion of the integral lying above the line.

In actual situations, we would have no foreknowledge of the true value. Therefore, an approximate error estimate is required. To obtain this estimate, the function's second
