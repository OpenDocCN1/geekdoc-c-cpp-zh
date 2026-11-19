Hence, by choosing $y_2 = 0$,

$4x_1 - 1 \ge 0$ (3.23)

and by choosing $y_1 = 0$,

$8x_2 - 1 \ge 0.$ (3.24)

From (3.20), (3.21), (3.23), and (3.24)

$x_1 \ge 0, 4x_1 - 1 \ge 0 \text{ and } x_1(4x_1 - 1) = 0$
$x_2 \ge 0, 8x_2 - 1 \ge 0 \text{ and } x_2(8x_2 - 1) = 0.$

If $x_1 = 0$, then $4x_1 - 1 = -1 \ngeq 0$. Therefore, $x_1 = 1/4$. On the other hand, if $x_2 = 0$, then $8x_2 - 1 = -1 \ngeq 0$. Therefore, $x_2 = 1/8$. We will also be able to use Karush-Kuhn-Tucker theorem with its multipliers, but in that case, Corollary 1(iii) is more direct. We simultaneously get the characterization of the minimizers and their existence.

# Example 3.4 (Mixed case of equalities and inequalities).

Consider the objective function

$f(x_1, x_2, x_3) \stackrel{\text{def}}{=} \frac{1}{2} \left[ x_1^2 + x_2^2 + x_3^2 \right]$

$U \stackrel{\text{def}}{=} \{ (x_1, x_2, x_3) : 3x_1 + 2x_2 + x_3 = 4 \text{ and } x_1 \le 0 \}.$

Since $f$ is polynomial, it is infinitely differentiable and its gradient and Hessian matrix are given by

\(\nabla f(x) = \begin{bmatrix} x_1 \ x_2 \ x_3 \end{bmatrix} \text{ and } Hf(x) = \begin{bmatrix} 1 & 0 & 0 \ 0 & 1 & 0 \ 0 & 0 & 1 \end{bmatrix}.\) (3.25)

The function $f$ is then strictly convex on $\mathbb{R}^3$. It is easy to check that the set $U$ is closed and convex. Therefore, all minima $x = (x_1, x_2, x_3)$ of $f$ with respect to $U$ (if they exist) are characterized by

$3x_1 + 2x_2 + x_3 = 4 \text{ and } x_1 \le 0$

and {

\(\forall y = (y_1, y_2, y_3) \text{ such that } 3y_1 + 2y_2 + y_3 = 4 \text{ and } y_1 \le 0,\)
\(\nabla f(x) \cdot (y - x) = x_1(y_1 - x_1) + x_2(y_2 - x_2) + x_3(y_3 - x_3) \ge 0.\)

By eliminating $x_3$ and $y_3$, this condition becomes: for all $y_1 \le 0$ and all $y_2 \in \mathbb{R}$,

$x_1(y_1 - x_1) + x_2(y_2 - x_2) - (4 - 3x_1 - 2x_2)(3y_1 - x_1) + 2(y_2 - x_2)) \ge 0.$

By factoring, we get for all $y_1 \le 0$ and all $y_2 \in \mathbb{R}$,

$[x_1 - 3(4 - 3x_1 - 2x_2)](y_1 - x_1) + [x_2 - 2(4 - 3x_1 - 2x_2)](y_2 - x_2) \ge 0$
$[10x_1 + 6x_2 - 12](y_1 - x_1) + [5x_2 + 6x_1 - 8](y_2 - x_2) \ge 0.$