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