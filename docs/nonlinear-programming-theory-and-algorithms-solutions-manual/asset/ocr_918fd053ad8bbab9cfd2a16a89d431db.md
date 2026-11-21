generates the same direction as would be obtained by the convex simplex or the reduced gradient method in this case, and leads to the solution \( x^* \) in the next iterations, which is then verified to be a KKT point (optimal in this case) as in Parts (a) and (b) above.

![](bbox=[0.1, 0.18, 0.9, 0.53])

10.44 We first add slack variables \( x_3 \) and \( x_4 \) to the first two inequalities.

Start with \( x^1 = [0 \ 0 \ 6 \ 6 \ 4]^t \). \( I_1 = \{3, 4\} \)

# Iteration 1:

| | nb | nb | b | b |
|---|---|---|---|---|
| | \( x_1 \) | \( x_2 \) | \( x_3 \) | \( x_4 \) |
| Solution \( x^1 \) | 0 | 0 | 6 | 4 |
| \( \nabla f(x^1) \) | 3 | -4 | 0 | 0 |
| | 3 | 2 | 1 | 0 |
| \( \nabla_B f(x^1) = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \) | -1 | 2 | 0 | 1 |
| \( \mathbf{r} \) | 3 | -4 | 0 | 0 |

\( \alpha = 4, \beta = 0; \alpha > \beta; v = 2; d = [0 \ 1 \ -2 \ -2]^t \);