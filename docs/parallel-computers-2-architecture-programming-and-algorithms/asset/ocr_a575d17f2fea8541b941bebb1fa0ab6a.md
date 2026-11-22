![](bbox=[0.26, 0.1, 0.74, 0.43])

FIGURE 2.7 Measurements of \( r_\infty \) and \( n_{1/2} \) on one cpu of the CRAY X-MP/22. Time, \( t \), as a function of vector length, \( n \), for a single vector operation. (a) Dyadic operations \( A = B \times C \). (b) All vector triadic operations \( A = D \times B + C \). (c) CYBER 205 triad \( A = s*B + C \). All vectors obtained from and returned to common memory. (Figure courtesy of North-Holland from Parallel Computing.)

# TABLE 2.1 Measured values of \( r_\infty \) and \( n_{1/2} \) on a single cpu of a CRAY X-MP for memory-to-memory operations. CRAY-1 values are in parentheses. The start-up time is \( t_0 = n_{1/2}/r_\infty \).

| Operation: statement 10 of code (1.5) | \( r_\infty \) (Mflop/s) | \( n_{1/2} \) (flop) | \( t_0 \) (\(\mu\)s) |
|---|---|---|---|
| Dyadic | 70 | 53 | 0.75 |
| A(I) = B(I)+C(I) | | | |
| (CRAY-1 values) | (22) | (18) | (0.82) |
| All vector triad | 107 | 45 | 0.42 |
| A(I) = D(I)*B(I) + C(I) | | | |
| CYBER 205 triad | 148 | 60 | 0.40 |
| A(I) = s*B(I)+C(I) | | | |
| Scalar code | 5 | 4 | 0.80 |
| A(I) = B(I)*C(I) | | | |