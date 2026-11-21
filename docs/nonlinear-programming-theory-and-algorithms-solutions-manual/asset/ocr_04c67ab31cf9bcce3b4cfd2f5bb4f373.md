Since \( r_1 = 0 \) and \( r_2 > 0 \) with \( x_2 = 0 \), the current solution \( x^2 \) is a KKT point. Because \( f \) is strictly convex (the Hessian of \( f \) is PD in the \( (x_1, x_2) \)-space), we get that \( x^2 \) is the unique global minimum.

+   d. Consider the following problem:
+   Minimize \( -x_1 - x_2 \)
+   subject to
+   \( x_1 + x_3 = 1 \)
+   \( x_2 + x_4 = 1 \)
+   \( (x_1, x_2, x_3, x_4) \ge 0 \).

Let \( x^k = (0, 1 - \frac{1}{k}, 1, \frac{1}{k})' \) for \( k \ge 3 \), so that we have \( \{x_2, x_3\} \) as basic variables, and \( \{x_1, x_4\} \) as nonbasic variables. At iteration \( k \), we have the following:

| | nb \( x_1 \) | b \( x_2 \) | b \( x_3 \) | nb \( x_4 \) |
|---|---|---|---|---|
| Solution \( x^k \) | 0 | \( 1 - \frac{1}{k} \) | 1 | \( \frac{1}{k} \) |
| \( \nabla f(x^k) \) | -1 | -1 | 0 | 0 |
| \( \nabla_B f(x^k) = \begin{bmatrix} 0 \\ -1 \end{bmatrix} \) Basic: \( x_3 \ x_2 \) | 1 | 0 | 1 | 0 |
| | | 0 | 1 | 0 | 1 |
| \( \mathbf{r} \) | -1 | 0 | 0 | 1 |

Thus, \( d_N = -r_N = \begin{bmatrix} 1 \\ -1 \end{bmatrix}' \), and \( d_B = 1 \begin{bmatrix} -1 \\ 0 \end{bmatrix} - 1 \begin{bmatrix} 0 \\ -1 \end{bmatrix} \), i.e.,

\( d_B = \begin{bmatrix} 1 \\ -1 \end{bmatrix} \)

Hence, \( d^k = [1, 1, -1, -1]' \).

As \( k \to \infty \), we get \( x^k \to \bar{x} \equiv [0, 1, 1, 0]' \) and