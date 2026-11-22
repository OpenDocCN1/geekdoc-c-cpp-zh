![](bbox=[0.42, 0.06, 0.77, 0.46])

FIGURE 4.5 Loglog plot of the remainder \( R_1 \) of the first-order Taylor series approximation of the function \( f(x) = x^4 \) versus step size \( h \). A line with a slope of 2 is also shown to indicate that as \( h \) decreases, the error becomes proportional to \( h^2 \).

# TABLE 4.2 Comparison of the exact value of the function \( f(x) = x^4 \) with the first-order Taylor series approximation. Both the function and the approximation are evaluated at \( x + h \), where \( x = 1 \).

| h | True | First-Order Approximation | R1 |
|---|---|---|---|
| 1 | 16 | 5 | 11 |
| 0.5 | 5.0625 | 3 | 2.0625 |
| 0.25 | 2.441406 | 2 | 0.441406 |
| 0.125 | 1.601807 | 1.5 | 0.101807 |
| 0.0625 | 1.274429 | 1.25 | 0.024429 |
| 0.03125 | 1.130982 | 1.125 | 0.005982 |
| 0.015625 | 1.063980 | 1.0625 | 0.001480 |

This leads to the conclusion that the discrepancy will decrease as \( h \) is reduced. Also, at sufficiently small values of \( h \), the error should become proportional to \( h^2 \). That is, as \( h \) is halved, the error will be quartered. This behavior is confirmed by Table 4.2 and Fig. 4.5.

Thus, we conclude that the error of the first-order Taylor series approximation decreases as \( m \) approaches 1 and as \( h \) decreases. Intuitively, this means that the Taylor series