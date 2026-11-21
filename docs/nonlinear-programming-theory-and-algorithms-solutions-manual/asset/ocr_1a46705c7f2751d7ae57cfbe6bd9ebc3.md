Notice that \(\nabla Q(d; \bar{x}) = \nabla f(\bar{x}) + H(\bar{x})d\), which yields \(\nabla Q(0; \bar{x}) = \nabla f(\bar{x})\). Therefore, if \(d^* = 0\) solves the problem QA, then there exist scalars \(u_j \ge 0, j \in J_0\), and a vector \(v\) such that
\(\nabla f(\bar{x}) - \sum_{j \in J_0} u_j e_j + A'v = 0\).

This implies that \(\bar{x}\) is a KKT point for the original problem.

c. Suppose that \(d^* \neq 0\). Then the optimal objective value of Problem QA is given by \(Q(d^*; \bar{x}) < 0\), since \(d=0\) is a feasible solution. Therefore, since \(\nabla f(\bar{x})'d^* + \frac{1}{2} d^{*'} H(\bar{x}) d^* < 0\) and \(H(\bar{x})\) is a positive definite matrix, we necessarily have \(\nabla f(\bar{x})'d^* < 0\). Thus, \(d^*\) is an improving feasible direction for Problem P at \(\bar{x}\), where the feasibility of \(d^*\) follows directly from the formulation of the constraints of Problem QA.

# 10.20 The KKT conditions are given as follows:

+   4x_1 - 2x_2 + 4x_1 u_1 + u_2 - u_3 = 4
+   -2x_1 + 4x_2 - u_1 + 5u_2 - u_4 = 6
+   u_1(2x_1^2 - x_2) = 0, u_2(x_1 + 5x_2 - 5) = 0
+   u_3 x_1 = 0, u_4 x_2 = 0
+   x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ for } i = 1, 2, 3, 4.

The above KKT system has the following unique solution:

+   \(\bar{x}_1 = (\sqrt{201} - 1)/20\)
+   \(\bar{x}_2 = (101 - \sqrt{201})/100\)
+   \(\bar{u}_1 = 0.82243058, \bar{u}_2 = 0.93345463, \text{ and } \bar{u}_3 = \bar{u}_4 = 0.\)

By Theorem 9.3.1, a suitable value for \(\mu\) is any real number such that \(\mu \ge 0.93345463\). The Hessian \(H\) of the objective function \(f(x)\) is given by \(H = \begin{bmatrix} 4 & -2 \\ -2 & 4 \end{bmatrix}\). Its eigenvalues are \(\lambda_1 = 6\) and \(\lambda_2 = 2\). The vectors