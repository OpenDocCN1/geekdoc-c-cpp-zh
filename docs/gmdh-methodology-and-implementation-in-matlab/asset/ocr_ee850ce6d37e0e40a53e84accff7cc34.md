![](bbox=[0.15, 0.1, 0.85, 0.3])

Fig. 2.1. A node of the GMDH model structure. This node uses a second-order polynomial transfer function.

![](bbox=[0.1, 0.38, 0.9, 0.52])

Fig. 2.2. Computations at a layer of the GMDH algorithm.

matrix X. Figure 2.1 shows a typical computational node, and Fig. 2.2 shows computations at a layer of the GMDH algorithm.

```
$$y_i = a_{pq} + b_{pq} x_{ip} + c_{pq} x_{iq} + d_{pq} x_{ip}^2 + e_{pq} x_{iq}^2 + f_{pq} x_{ip} x_{iq},$$
$$
\begin{cases}
p = 1, 2, \dots, m, & p \neq q, \\
q = 1, 2, \dots, m, & q > p, \\
i = 1, 2, \dots, n.
\end{cases}$$
(2.1)
```

For each combination of independent variables (columns of X) we will find a set of coefficients of the regression, resulting in the coefficient matrix C. As we have m input variables, we will have m(m - 1)/2 different combinations of input variables, resulting in m(m - 1)/2 lines of the coefficient matrix C:

```
$$C = \{a_{pq}, b_{pq}, c_{pq}, d_{pq}, e_{pq}, f_{pq}\},$$
$$
\begin{cases}
p = 1, 2, \dots, m, & p \neq q, \\
q = 1, 2, \dots, m, & q > q.
\end{cases}$$
```