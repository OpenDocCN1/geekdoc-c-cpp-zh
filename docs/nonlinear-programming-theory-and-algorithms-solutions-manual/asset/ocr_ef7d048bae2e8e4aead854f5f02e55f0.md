But, for any given positive vector \(x\), the product of its components is a constant, and so the above inequality implies that \(\frac{1}{n} \sum_{j=1}^n x_j \ge \left( \prod_{j=1}^n x_j \right)^{1/n}\). Furthermore, if any component is zero, then this latter inequality holds trivially. \(\square\)

+   4.27 a. \(d=0\) is a feasible solution and it gives the objective function value equal to 0. Therefore, \(\bar{z} \le 0\).

+   b. If \(\bar{z} < 0\), then \(\nabla f(\bar{x})^T \bar{d} < 0\). By Theorem 4.1.2, \(\bar{d}\) is a descent direction. Furthermore, by the concavity of \(g_i(x)\) at \(\bar{x}\), \(i \in I\), since \(g_i(\bar{x}) = 0\), there exists a \(\delta > 0\) such that \(g_i(\bar{x} + \lambda \bar{d}) \le \lambda \nabla g_i(\bar{x})^T \bar{d}\) for \(\lambda \in (0, \delta)\). Since the vector \(\bar{d}\) is a feasible solution to the given problem, we necessarily have \(\nabla g_i(\bar{x})^T \bar{d} \le 0\) for \(i \in I\), and thus \(g_i(\bar{x} + \lambda \bar{d}) \le 0\) for \(\lambda \in (0, \delta)\). All the remaining constraint functions are continuous at \(\bar{x}\), and so again there exists a \(\delta'_1 > 0\) such that \(g_i(\bar{x} + \lambda \bar{d}) \le 0\) for \(\lambda \in (0, \delta'_1)\), \(\forall i = 1, ..., m\). This shows that \(\bar{d}\) is a feasible descent direction at \(\bar{x}\).

+   c. If \(\bar{z} = 0\), then the dual to the given linear program has an optimal solution of objective function value zero. This dual problem can be formulated as follows:

```
Maximize
\(-v_1^T e - v_2^T e\)
subject to
\(-\sum_{i \in I} \nabla g_i(\bar{x}) u_i - v_1 + v_2 = \nabla f(\bar{x})\)
\(u_i \ge 0 \text{ for } i \in I, v_1 \ge 0, v_2 \ge 0,\)
```

where \(e \in R^n\) is a vector of ones. Thus if \(\bar{z} = 0\), then \(v_1\) and \(v_2\) are necessarily equal to 0 at an optimal dual solution, and so there exist nonnegative numbers \(u_i, i \in I\), such that \(\nabla f(\bar{x}) + \sum_{i \in I} \nabla g_i(\bar{x}) u_i = 0\).

Thus, \(\bar{x}\) satisfies the KKT conditions.

+   4.28 Consider the unit simplex \(S = \{ y : e^T y = 1, y \ge 0 \}\), which is essentially an \((n-1)\)-dimensional body. Its center is given by \(y_0 = (\frac{1}{n}, ..., \frac{1}{n})^T\).