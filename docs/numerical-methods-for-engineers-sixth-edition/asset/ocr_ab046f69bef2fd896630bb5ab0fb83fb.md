$t = 0$ to $1.35$. Use this information to evaluate the coefficients of Eq. (19.11) by a least-squares fit.

Solution. The data required to evaluate the coefficients with \(\omega = 4.189\) are

| t | y | y cos(w0t) | y sin(w0t) |
|---|---|---|---|
| 0 | 2.200 | 2.200 | 0.000 |
| 0.15 | 1.595 | 1.291 | 0.938 |
| 0.30 | 1.031 | 0.319 | 0.980 |
| 0.45 | 0.722 | -0.223 | 0.687 |
| 0.60 | 0.786 | -0.636 | 0.462 |
| 0.75 | 1.200 | -1.200 | 0.000 |
| 0.90 | 1.805 | -1.460 | -1.061 |
| 1.05 | 2.369 | -0.732 | -2.253 |
| 1.20 | 2.678 | 0.829 | -2.547 |
| 1.35 | 2.614 | 2.114 | -1.536 |
| \(\Sigma\) | 17.000 | 2.502 | -4.330 |

These results can be used to determine [Eqs. (19.14) through (19.16)]

\(A_0 = \frac{17.000}{10} = 1.7 \quad A_1 = \frac{2}{10} 2.502 = 0.500 \quad B_1 = \frac{2}{10} (-4.330) = -0.866\)

Thus, the least-squares fit is

\(y = 1.7 + 0.500 \cos(\omega_0 t) - 0.866 \sin(\omega_0 t)\)

The model can also be expressed in the format of Eq. (19.2) by calculating [Eq. (19.8)]

\(\theta = \arctan \left( \frac{-0.866}{0.500} \right) = 1.0472\)

and [Eq. (19.9)]

\(C_1 = \sqrt{(0.5)^2 + (-0.866)^2} = 1.00\)

to give

\(y = 1.7 + \cos(\omega_0 t + 1.0472)\)

or alternatively, as a sine by using [Eq. (19.10)]

\(y = 1.7 + \sin(\omega_0 t + 2.618)\)

The foregoing analysis can be extended to the general model

\(f(t) = A_0 + A_1 \cos(\omega_0 t) + B_1 \sin(\omega_0 t) + A_2 \cos(2\omega_0 t) + B_2 \sin(2\omega_0 t)\)
\(+ \cdots + A_n \cos(m\omega_0 t) + B_n \sin(m\omega_0 t)\)