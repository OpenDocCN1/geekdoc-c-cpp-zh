\(\nabla f(\hat{x})u_0 + \sum_{i \in I} u_i \nabla g_i(\hat{x}) = 0\)
\(u_0 \ge 0, u_i \ge 0\)
\((u_0, u_i \text{ for } i \in I) \neq (0, 0).\)

This means that the system \(A'y = 0, y \ge 0, y \neq 0\), where the columns of \(A'\) are \(\nabla f(\hat{x})\) and \(\nabla g_i(\hat{x}), i \in I\), has a solution (here \(y \equiv [u'_0, u'_i \text{ for } i \in I]'\)). Therefore, by Gordan's Theorem, the system \(Ad < 0\) has no solution. That is, no (nonzero) vector \(d\) exists such that \(\nabla f(\hat{x})'d < 0\) and \(\nabla g_i(\hat{x})'d < 0, i \in I\). This implies that the feasible set in the problem:

subject to           Minimize z

\(\nabla f(\hat{x})'d \le z\)
\(\nabla g_i(\hat{x})'d \le z \text{ for } i \in I,\)
\(d_j \ge -1 \text{ if } \frac{\partial f(\hat{x})}{\partial x_j} > 0\)
\(d_j \le 1 \text{ if } \frac{\partial f(\hat{x})}{\partial x_j} < 0\)

has no point for which \(z < 0\). However, \((\hat{z}, \hat{d}) = (0, 0)\) is a feasible solution for this problem, and therefore, it must be optimal.

A similar argument can be used to show that if \((\hat{z}, \hat{d}) = (0, 0)\) solves the foregoing problem, then \(\hat{x}\) is a Fritz John point for the problem: \(\min f(x) : g_i(x) \le 0, i = 1, ..., m\), noting that the restrictions on the \(d_j\)-components are simply used to bound the objective value from below in case there exists a \(d\) such that \(\nabla f(\hat{x})'d < 0\) and \(\nabla g_i(\hat{x})'d < 0, \forall i \in I\).

b. By the problem formulation, we have \(\hat{z} = \max\{\nabla f(\hat{x})'\hat{d}, \nabla g_i(\hat{x})'\hat{d} \text{ for } i \in I\}\). Since \(\hat{z} < 0\), we necessarily have \(\nabla f(\hat{x})'\hat{d} < 0\). Therefore, \(\hat{d}\) is an improving direction of \(f(x)\) at \(\hat{x}\). Furthermore, since \(\nabla g_i(\hat{x})'\hat{d} < 0, \forall i \in I\), there exists \(\hat{\lambda} > 0\) such that