that has the same minimizers as the square of the distance

$$f(x) = \frac{1}{2}[(x_1 - 5)^2 + (x_2 - 3)^2]$$

with respect to $U$. There exists a global minimum since $f$ is continuous and has the growth property at infinity and $U$ is closed. Let

$g_1(x) = x_2, \quad g_2(x) = x_1 + 1, \quad g_3(x) = x_1 + x_2 + 2$

for which

$U = \bigcap_{j=1}^3 \{x : g_j(x) \le 0\}.$

Since all functions are differentiable and even $C^{(1)}$, we are in the conditions of application of the Karush–Kuhn–Tucker theorem (Theorem 3.1): there exist $\lambda_j \ge 0, 0 \le j \le 3$, not all zero, such that

$0 = \lambda_1 g_1(x) = \lambda_1 x_2, \qquad x_2 \le 0$
$0 = \lambda_2 g_2(x) = \lambda_2 (x_1 + 1), \qquad x_1 + 1 \le 0$
$0 = \lambda_3 g_3(x) = \lambda_3 (x_1 + x_2 + 2), \qquad x_1 + x_2 + 2 \le 0,$

and

$\lambda_0 \nabla f(x) + \sum_{j=1}^3 \lambda_j \nabla g_j(x) = 0.$

The last identity is equivalent to

$\lambda_0(x_1 - 5) + \lambda_2 + \lambda_3 = 0$
$\lambda_0(x_2 - 3) + \lambda_1 + \lambda_3 = 0.$

We first test the value $\lambda_0 = 0$. In that case, we would have

$0 \le \lambda_1 = \lambda_2 = -\lambda_3 \le 0 \Rightarrow \lambda_1 = \lambda_2 = \lambda_3 = 0$

that yields a contradiction. Set $\lambda_0 = 1$.

If $x_2 = 0$, then $x_1 \le -2$, which implies that

$x_1 + 1 \le -1 \Rightarrow \lambda_2 = 0.$

We are left with

$\lambda_1 \ge 0, \lambda_3(x_1 + 2) = 0, x_1 + 2 \le 0, x_1 - 5 + \lambda_3 = 0, -3 + \lambda_1 + \lambda_3 = 0.$

If $\lambda_3 = 0$, then $x_1 = 5$ and $\lambda_1 = 3$. But the condition $x_1 \le -2$ is violated. If $\lambda_3 > 0$, then $x_1 = -2$ and

$\lambda_3 = 7, \lambda_1 = 3 - \lambda_3 = 3 - 7 = -4 < 0$