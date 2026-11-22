
Just as for the trapezoidal rule, we can obtain two of these conditions by assuming that Eq. (22.18) fits the integral of a constant and a linear function exactly. Then, to arrive at the other two conditions, we merely extend this reasoning by assuming that it also fits the integral of a parabolic (y = x^2) and a cubic (y = x^3) function. By doing this, we determine all four unknowns and in the bargain derive a linear two-point integration formula that is exact for cubics. The four equations to be solved are

```
c_0 f(x_0) + c_1 f(x_1) = \int_{-1}^{1} 1 \, dx = 2 \quad (22.19)
c_0 f(x_0) + c_1 f(x_1) = \int_{-1}^{1} x \, dx = 0 \quad (22.20)
c_0 f(x_0) + c_1 f(x_1) = \int_{-1}^{1} x^2 \, dx = \frac{2}{3} \quad (22.21)
c_0 f(x_0) + c_1 f(x_1) = \int_{-1}^{1} x^3 \, dx = 0 \quad (22.22)
```

Equations (22.19) through (22.22) can be solved simultaneously for

```
c_0 = c_1 = 1
x_0 = -\frac{1}{\sqrt{3}} = -0.5773503 \dots
x_1 = \frac{1}{\sqrt{3}} = 0.5773503 \dots
```

which can be substituted into Eq. (22.18) to yield the two-point Gauss-Legendre formula

```
I \cong f\left(\frac{-1}{\sqrt{3}}\right) + f\left(\frac{1}{\sqrt{3}}\right) \quad (22.23)
```

Thus, we arrive at the interesting result that the simple addition of the function values at \(x = 1/\sqrt{3}\) and \(-1/\sqrt{3}\) yields an integral estimate that is third-order accurate.

Notice that the integration limits in Eqs. (22.19) through (22.22) are from -1 to 1. This was done to simplify the mathematics and to make the formulation as general as possible. A simple change of variable can be used to translate other limits of integration into this form. This is accomplished by assuming that a new variable \(x_d\) is related to the original variable \(x\) in a linear fashion, as in

```
x = a_0 + a_1 x_d \quad (22.24)
```

If the lower limit, \(x = a\), corresponds to \(x_d = -1\), these values can be substituted into Eq. (22.24) to yield

```
a = a_0 + a_1(-1) \quad (22.25)
```

Similarly, the upper limit, \(x = b\), corresponds to \(x_d = 1\), to give

```
b = a_0 + a_1(1) \quad (22.26)
```

Equations (22.25) and (22.26) can be solved simultaneously for

$$a_0 = \frac{b+a}{2}$$ (22.27)

and

$$a_1 = \frac{b-a}{2}$$ (22.28)

which can be substituted into Eq. (22.24) to yield

$$x = \frac{(b+a) + (b-a)x_d}{2}$$ (22.29)

This equation can be differentiated to give

$$dx = \frac{b-a}{2} dx_d$$ (22.30)

Equations (22.29) and (22.30) can be substituted for x and dx, respectively, in the equation to be integrated. These substitutions effectively transform the integration interval without changing the value of the integral. The following example illustrates how this is done in practice.

### EXAMPLE 22.3 Two-Point Gauss-Legendre Formula

Problem Statement. Use Eq. (22.23) to evaluate the integral of

$$f(x) = 0.2 + 25x - 200x^2 + 675x^3 - 900x^4 + 400x^5$$

between the limits x = 0 to 0.8. Recall that this was the same problem that we solved in Chap. 21 using a variety of Newton-Cotes formulations. The exact value of the integral is 1.640533.

Solution. Before integrating the function, we must perform a change of variable so that the limits are from –1 to +1. To do this, we substitute a = 0 and b = 0.8 into Eq. (22.29) to yield

$$x = 0.4 + 0.4x_d$$

The derivative of this relationship is [Eq. (22.30)]

$$dx = 0.4 dx_d$$

Both of these can be substituted into the original equation to yield

$$\int_{0}^{0.8} (0.2 + 25x - 200x^2 + 675x^3 - 900x^4 + 400x^5) \, dx$$

$$= \int_{-1}^{1} [0.2 + 25(0.4 + 0.4x_d) - 200(0.4 + 0.4x_d)^2 + 675(0.4 + 0.4x_d)^3 - 900(0.4 + 0.4x_d)^4 + 400(0.4 + 0.4x_d)^5] 0.4 \, dx_d$$

Therefore, the right-hand side is in the form that is suitable for evaluation using Gauss quadrature. The transformed function can be evaluated at $-1/\sqrt{3}$ to be equal to 0.516741 and at \(1/\sqrt{3}\) to be equal to 1.305837. Therefore, the integral according to Eq. (22.23) is
\(I \cong 0.516741 + 1.305837 = 1.822578\)
which represents a percent relative error of -11.1 percent. This result is comparable in magnitude to a four-segment application of the trapezoidal rule (Table 21.1) or a single application of Simpson's 1/3 and 3/8 rules (Examples 21.4 and 21.6). This latter result is to be expected because Simpson's rules are also third-order accurate. However, because of the clever choice of base points, Gauss quadrature attains this accuracy on the basis of only two function evaluations.

## 22.4.3 Higher-Point Formulas

Beyond the two-point formula described in the previous section, higher-point versions can be developed in the general form

```
\(I \cong c_0 f(x_0) + c_1 f(x_1) + \cdots + c_{n-1} f(x_{n-1})\) (22.31)
```

where \(n\) is the number of points. Values for c's and x's for up to and including the six-point formula are summarized in Table 22.1.

### TABLE 22.1 Weighting factors c and function arguments x used in Gauss-Legendre formulas.

| Points | Weighting Factors | Function Arguments | Truncation Error |
| :--- | :--- | :--- | :--- |
| 2 | c<sub>1</sub> = 1.0000000<br>c<sub>2</sub> = 1.0000000 | x<sub>1</sub> = -0.577350269<br>x<sub>2</sub> = 0.577350269 | \(\cong f^{(4)}(\xi)\) |
| 3 | c<sub>1</sub> = 0.5555556<br>c<sub>2</sub> = 0.8888889<br>c<sub>3</sub> = 0.5555556 | x<sub>1</sub> = -0.774596669<br>x<sub>2</sub> = 0.0<br>x<sub>3</sub> = 0.774596669 | \(\cong f^{(6)}(\xi)\) |
| 4 | c<sub>1</sub> = 0.3478548<br>c<sub>2</sub> = 0.6521452<br>c<sub>3</sub> = 0.6521452<br>c<sub>4</sub> = 0.3478548 | x<sub>1</sub> = -0.861136312<br>x<sub>2</sub> = -0.339981044<br>x<sub>3</sub> = 0.339981044<br>x<sub>4</sub> = 0.861136312 | \(\cong f^{(8)}(\xi)\) |
| 5 | c<sub>1</sub> = 0.2369269<br>c<sub>2</sub> = 0.4786287<br>c<sub>3</sub> = 0.5688889<br>c<sub>4</sub> = 0.4786287<br>c<sub>5</sub> = 0.2369269 | x<sub>1</sub> = -0.906179846<br>x<sub>2</sub> = -0.538469310<br>x<sub>3</sub> = 0.0<br>x<sub>4</sub> = 0.538469310<br>x<sub>5</sub> = 0.906179846 | \(\cong f^{(10)}(\xi)\) |
| 6 | c<sub>1</sub> = 0.1713245<br>c<sub>2</sub> = 0.3607616<br>c<sub>3</sub> = 0.4679139<br>c<sub>4</sub> = 0.4679139<br>c<sub>5</sub> = 0.3607616<br>c<sub>6</sub> = 0.1713245 | x<sub>1</sub> = -0.932469514<br>x<sub>2</sub> = -0.661209386<br>x<sub>3</sub> = -0.238619186<br>x<sub>4</sub> = 0.238619186<br>x<sub>5</sub> = 0.661209386<br>x<sub>6</sub> = 0.932469514 | \(\cong f^{(12)}(\xi)\) |

### EXAMPLE 22.4 Three-Point Gauss-Legendre Formula

Problem Statement. Use the three-point formula from Table 22.1 to estimate the integral for the same function as in Example 22.3.

Solution. According to Table 22.1, the three-point formula is

$I = 0.5555556 f(-0.7745967) + 0.8888889 f(0) + 0.5555556 f(0.7745967)$

which is equal to

$I = 0.2813013 + 0.8732444 + 0.4859876 = 1.640533$

which is exact.

Because Gauss quadrature requires function evaluations at nonuniformly spaced points within the integration interval, it is not appropriate for cases where the function is unknown. Thus, it is not suited for engineering problems that deal with tabulated data. However, where the function is known, its efficiency can be a decided advantage. This is particularly true when numerous integral evaluations must be performed.

### EXAMPLE 22.5 Applying Gauss Quadrature to the Falling Parachutist Problem

Problem Statement. In Example 21.3, we used the multiple-application trapezoidal rule to evaluate

$d = \frac{gm}{c} \int_0^t [1 - e^{-(c/m)t}] dt$

where $g = 9.8, c = 12.5, \text{and } m = 68.1$. The exact value of the integral was determined by calculus to be 289.4351. Recall that the best estimate obtained using a 500-segment trapezoidal rule was 289.4348 with an $|\epsilon_t| \cong 1.15 \times 10^{-4}$ percent. Repeat this computation using Gauss quadrature.

Solution. After modifying the function, the following results are obtained:

- Two-point estimate = 290.0145
- Three-point estimate = 289.4393
- Four-point estimate = 289.4352
- Five-point estimate = 289.4351
- Six-point estimate = 289.4351

Thus, the five- and six-point estimates yield results that are exact to seven significant figures.

## 22.4.4 Error Analysis for Gauss Quadrature

The error for the Gauss-Legendre formulas is specified generally by (Carnahan et al., 1969)

$E_t = \frac{2^{2n+3}[(n+1)!]^4}{(2n+3)[(2n+2)!]^3} f^{(2n+2)}(\xi)$
