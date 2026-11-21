Note that the feasible region (denote this by X) of Problem P is convex. Hence, a necessary condition for \(\bar{x} \in X\) to be an optimal solution for Problem P is that

```
\(\nabla f(\bar{x})^t (x - \bar{x}) \ge 0, \forall x \in X,\) (1)
```

because if there exists an \(\hat{x} \in X\) such that \(\nabla f(\bar{x})^t (\hat{x} - \bar{x}) < 0\), then \(d \equiv (\hat{x} - \bar{x})\) would be an improving (since f is differentiable) and feasible (since X is convex) direction.

For \(\bar{x} = (2, 4)^t\), we have \(\nabla f(\bar{x}) = \begin{bmatrix} 2(2-4) \\ 2(4-6) \end{bmatrix} = \begin{bmatrix} -4 \\ -4 \end{bmatrix}\).

Hence,

```
\(\nabla f(\bar{x})^t (x - \bar{x}) = [-4, -4] = \begin{bmatrix} x_1 - 2 \\ x_2 - 4 \end{bmatrix} = -4x_1 - 4x_2 + 24.\) (2)
```

But \(x_1^2 \le x_2 \le 4, \forall x \in X \Rightarrow x_2 \le 4\) and \(-2 \le x_1 \le 2\), and so \(-4x_1 \ge -8\) and \(-4x_2 \ge -16\). Hence, \(\nabla f(\bar{x})^t (x - \bar{x}) \ge 0\) from (2).

Furthermore, observe that the objective function of Problem P (denoted by f(x)) is (strictly) convex since its Hessian is given by \(\begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix}\), which is positive definite. Hence, by Corollary 2 to Theorem 3.4.3, we have that (1) is also sufficient for optimality to P, and so \(\bar{x} = (2, 4)^t\) (uniquely) solves Problem P.

3.48 Suppose that \(\lambda_1\) and \(\lambda_2\) are in the interval \((0, \delta)\), and such that \(\lambda_2 > \lambda_1\). We need to show that \(f(x + \lambda_2 d) \ge f(x + \lambda_1 d)\).

Let \(\alpha = \lambda_1 / \lambda_2\). Note that \(\alpha \in (0, 1)\), and \(x + \lambda_1 d = \alpha(x + \lambda_2 d) + (1 - \alpha)x\). Therefore, by the convexity of f, we obtain \(f(x + \lambda_1 d) \le \alpha f(x + \lambda_2 d) + (1 - \alpha)f(x)\), which leads to \(f(x + \lambda_1 d) \le f(x + \lambda_2 d)\) since, by assumption, \(f(x) \le f(x + \lambda d)\) for any \(\lambda \in (0, \delta)\).