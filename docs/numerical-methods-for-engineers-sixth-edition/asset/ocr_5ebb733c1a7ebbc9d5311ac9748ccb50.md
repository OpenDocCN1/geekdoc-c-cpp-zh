where \( a = x_0, b = x_2 \), and \( x_1 \) is the point midway between \( a \) and \( b \), which is given by \( (b+a)/2 \). Notice that, according to Eq. (21.15), the middle point is weighted by two-thirds and the two end points by one-sixth.

It can be shown that a single-segment application of Simpson's 1/3 rule has a truncation error of (Box 21.3)

```
\( E_t = -\frac{1}{90} h^5 f^{(4)}(\xi) \)
```

or, because \( h = (b-a)/2 \),

```
\( E_t = -\frac{(b-a)^5}{2880} f^{(4)}(\xi) \) (21.16)
```

where \( \xi \) lies somewhere in the interval from \( a \) to \( b \). Thus, Simpson's 1/3 rule is more accurate than the trapezoidal rule. However, comparison with Eq. (21.6) indicates that it is more accurate than expected. Rather than being proportional to the third derivative, the error is proportional to the fourth derivative. This is because, as shown in Box 21.3, the coefficient of the third-order term goes to zero during the integration of the interpolating polynomial. Consequently, Simpson's 1/3 rule is third-order accurate even though it is based on only three points. In other words, it yields exact results for cubic polynomials even though it is derived from a parabola!

# EXAMPLE 21.4 Single Application of Simpson's 1/3 Rule

Problem Statement. Use Eq. (21.15) to integrate

```
\( f(x) = 0.2 + 25x - 200x^2 + 675x^3 - 900x^4 + 400x^5 \)
```

from \( a = 0 \) to \( b = 0.8 \). Recall that the exact integral is 1.640533.

Solution.

```
\( f(0) = 0.2 \quad f(0.4) = 2.456 \quad f(0.8) = 0.232 \)
```

Therefore, Eq. (21.15) can be used to compute

```
\( I \cong \frac{0.8}{6} [0.2 + 4(2.456) + 0.232] = 1.367467 \)
```

which represents an exact error of

```
\( E_t = 1.640533 - 1.367467 = 0.2730667 \quad \epsilon_t = 16.6\% \)
```

which is approximately 5.1 times more accurate than for a single application of the trapezoidal rule (Example 21.1).

The estimated error is (Eq. (21.16])

```
\( E_a = -\frac{(0.8)^5}{2880} (-2400) = 0.2730667 \)
```

where \( -2400 \) is the average fourth derivative for the interval as obtained using Eq. (PT6.4). As was the case in Example 21.1, the error is approximate (\( E_a \)) because the average fourth