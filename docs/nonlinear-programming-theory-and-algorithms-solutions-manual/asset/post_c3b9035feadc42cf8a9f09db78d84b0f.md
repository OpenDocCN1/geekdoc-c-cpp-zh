
The extreme points of \(\{(x_1, x_2) \ge 0 : x_1 + x_2 \le 8\}\) are \((0, 0)\), \((8, 0)\), and \((0, 8)\) in the \((x_1, x_2)\)-space, and the extreme points of \(\{(x_3, x_4) \ge 0 : x_3 + 2x_4 \le 6\}\) are \((0, 0)\), \((6, 0)\), and \((0, 3)\) in the \((x_3, x_4)\)-space. Thus,

\(\theta(u) = -8u_1 - 2u_2 + \min\{0, -16 + 8u_1 + 8u_2, 16 + 8u_1\} + \min\{0, 6 + 6u_1 - 12u_2, -9 + 3u_1 + 12u_2\}. \quad (1)\)

Noting that \((u_1, u_2) \ge 0\), we get that

\(\min\{0, -16 + 8u_1 + 8u_2, 16 + 8u_1\} = \begin{cases} 0 & \text{if } u_1 + u_2 \ge 2 \\ -16 + 8u_1 + 8u_2 & \text{if } u_1 + u_2 \le 2. \end{cases} \quad (2)\)

Similarly,

\(\min\{0, 6 + 6u_1 - 12u_2, -9 + 3u_1 + 12u_2\} = \begin{cases} 0 & \text{if } -u_1 + 2u_2 \le 1 \text{ and } u_1 + 4u_2 \ge 3 \\ 6 + 6u_1 - 12u_2 & \text{if } -u_1 + 2u_2 \ge 1 \text{ and } -u_1 + 8u_2 \ge 5 \\ -9 + 3u_1 + 12u_2 & \text{if } u_1 + 4u_2 \le 3 \text{ and } -u_1 + 8u_2 \le 5. \end{cases} \quad (3)\)

Examining the six possible combinations given by (2) and (3), and incorporating these within (1), we get that (upon eliminating redundant conditions on \((u_1, u_2)\), \(\theta(u) = \theta_i(u)\) if \(u \in U_i, i = 1, ..., 6\), where

\(\theta_1(u) = -8u_1 - 2u_2\) and \(U_1 = \{(u_1, u_2) \ge 0 : -u_1 + 2u_2 \le 1, u_1 + u_2 \ge 2, u_1 + 4u_2 \ge 3\}\)

\(\theta_2(u) = 6 - 2u_1 - 14u_2\) and \(U_2 = \{(u_1, u_2) \ge 0 : u_1 + u_2 \ge 2, -u_1 + 2u_2 \ge 1\}\)

\(\theta_3(u) = -9 - 5u_1 + 10u_2\) and \(U_3 = \{(u_1, u_2) \ge 0 : u_1 + u_2 \ge 2, u_1 + 4u_2 \le 3, -u_1 + 8u_2 \le 5\}\)

\(\theta_4(u) = -16 + 6u_2\) and \(U_4 = \{(u_1, u_2) \ge 0 : -u_1 + 2u_2 \le 1, u_1 + u_2 \le 2, u_1 + 4u_2 \ge 3\}\)

\(\theta_5(u) = -10 + 6u_1 - 6u_2\) and
\(U_5 = \{(u_1, u_2) \ge 0 : u_1 + u_2 \le 2, -u_1 + 2u_2 \ge 1, -u_1 + 8u_2 \ge 5\}\)

\(\theta_6(u) = -25 + 3u_1 + 18u_2\) and
\(U_6 = \{(u_1, u_2) \ge 0 : -u_1 + 8u_2 \le 5, u_1 + 4u_2 \le 3, u_1 + u_2 \le 2\}\)

- b. Note that \(u = (4, 0)\) belongs to \(U_1\) alone. Thus, \(\theta\) is differentiable at \((4, 0)\), with \(\nabla \theta(4, 0) = (-8, -2)\).

- c. When \(u = (4, 0)\) and \(d = (-8, -2)\), the second coordinate of \(u + \lambda d = (4, 0) + \lambda(-8, -2)\) is \(-2\lambda\), which is negative for all \(\lambda > 0\). Since \(u_2 = 0\), we have that the gradient of \(\theta(u)\) at \((4, 0)\) is not a feasible direction at \((4, 0)\). However, projecting \(d\) onto \(\{d : d_2 \ge 0\}\), we get that \(d' = (-8, 0)\) is a feasible direction for \(\theta\) at \((4, 0)\). Moreover, \(\nabla \theta(4, 0) d' = 64 > 0\). Thus, \(d'\) is an improving, feasible direction.

- d. To maintain feasibility, we must have \(4 - 8\lambda \ge 0\), i.e., \(\lambda\) should be restricted to values in the interval \([0, 1/2]\). Moreover,

\(\theta(u + \lambda d') = \theta((4, 0) + \lambda(-8, 0)) = \theta([4 - 8\lambda, 0])\)
\(= \min\{(2 - 8\lambda)x_1 + (6 - 8\lambda)x_2 : x_1 + x_2 \le 8, x_1 \ge 0, x_2 \ge 0\}\)
\(= \min\{(5 - 8\lambda)x_3 + (1 - 8\lambda)x_4 : x_3 + 2x_4 \le 6, x_3 \ge 0, x_4 \ge 0\}\)
\(= -32(1 - 2\lambda)\)
\(= -32(1 - 2\lambda) + \min\{0, 16(1 - 4\lambda), 16(3 - 4\lambda)\}\)
\(= \min\{0, (6 - 5\lambda), 8\lambda, 3(1 - 8\lambda)\}\)
\(= -32(1 - 2\lambda) + \min\{0, 16(1 - 4\lambda)\}\)
\(+ \min\{0, 3(1 - 8\lambda)\}\) when \(0 \le \lambda \le 1/2\).

Thus, we get

\(\theta(u + \lambda d') = \begin{cases} -32 + 64\lambda & \text{for } 0 \le \lambda < 1/8 \\ -29 + 40\lambda & \text{for } 1/8 \le \lambda < 1/4 \\ -13 - 24\lambda & \text{for } 1/4 \le \lambda \le 1/2. \end{cases}\)

The maximum of \(\theta(u + \lambda d') = \theta([4 - 8\lambda, 0])\) over \(\lambda \in [0, 1/2]\) is -19, and is attained at \(\lambda = 1/4\).

## 6.27 For any \(u \ge 0\), we have

\(\theta(u) = \min_{x \ge 0} \{x + ug(x)\}.\)

- a. For this case, we have (over \(x \ge 0\)) :

\[
x + ug(x) = \begin{cases} x - \frac{2u}{x} & \text{for } x > 0 \\ 0 & \text{for } x = 0. \end{cases}
\]

When \(u = 0\), we get \(\theta(u) = 0\) (achieved uniquely at \(x = 0\)).

When \(u > 0\), we get \(\theta(u) = -\infty\) (as \(x \to 0^+\)).

Moreover, \(\xi\) is a subgradient of \(\theta\) at \(u = 0\) if and only if

\(\theta(u) \le \theta(0) + u\xi, \forall u \ge 0\)

i.e., \(\theta(u) \le u\xi, \forall u \ge 0\).

Noting the form of \(\theta\), we get that any \(\xi \in R\) is a subgradient. (Note that at \(u = 0\), we get \(\theta(u)\) is evaluated by only \(x = 0\), where \(g(0) = 0\), which is a subgradient, but Theorem 6.3.3 does not apply since \(g\) is not continuous at \(x = 0\). Furthermore, if we consider all \(u \in R\), then \(\theta(u) = 0\) for \(u < 0\), and any \(\xi \le 0\) is a subgradient of \(\theta\) at \(u = 0\).)

- b. For this case, we have (over \(x \ge 0\)) :

\[
x + ug(x) = \begin{cases} x - \frac{2u}{x} & \text{for } x > 0 \\ -u & \text{for } x = 0. \end{cases}
\]

When \(u = 0\), we get \(\theta(u) = 0\) evaluated (uniquely) at \(x = 0\).

When \(u > 0\), we get \(\theta(u) = -\infty\) (as \(x \to 0^+\)).

As above, any \(\xi \in R\) is a subgradient of \(\theta\) at \(u = 0\). Moreover, if we consider all of \(u \in R\), then for \(-8 \le u \le 0\), it can be verified that \(\theta(u) = -u\) (see Part (c) below), so then any \(\xi \le -1\) is a subgradient of \(\theta\) at \(u = 0\).

- c. In this case, we get

\[
x + ug(x) = \begin{cases} x + \frac{2u}{x} & \text{for } x > 0 \\ u & \text{for } x = 0. \end{cases}
\]

When \(u=0\), we get \(\theta(u) = 0\), evaluated uniquely at \(x=0\).

When \(u > 0\), we get \(\theta(u) = \min_{x>0}\{u, x + \frac{2u}{x}\}\).

The convex function \(x + \frac{2u}{x}\) over \(x > 0\) achieves a minimum at \(x = \sqrt{2u}\) of value \(2\sqrt{2u}\). Hence, when \(u > 0\), we get \(\theta(u) = \min\{u, 2\sqrt{2u}\}\), i.e.,

\[
\theta(u) = \begin{cases} 0 & \text{if } u = 0 \\ u & \text{if } u \le 8 \\ 2\sqrt{2u} & \text{if } u > 8. \end{cases}
\]

Moreover, any \(\xi \ge 1\) is a subgradient, considering either just \(u \ge 0\) or all of \(u \in R\), since in this case, \(\theta(u) = -\infty\) when \(u < 0\).

## 6.29 Assume that \(X \neq \emptyset\).

- a. The dual problem is: maximize \(\theta(v)\), where \(\theta(v) = \min\{f(x) + v^T(Ax - b) : x \in X\}\).

- b. The proof of concavity of \(\theta(v)\) is identical to that of Theorem 6.3.1. Alternatively, since \(X\) is a nonempty compact polyhedral set, and for each fixed \(v\), since the function \(f(x) + v^T(Ax - b)\) is concave, we have by Theorem 3.4.7 that there exists an extreme point of \(X\) that evaluates \(\theta(v)\). Thus, if \(vert(X)\) denotes the finite set of extreme points of \(X\), we have that \(\theta(v) = \min_{\tilde{x} \in vert(X)}\{f(\tilde{x}) + v^T(A\tilde{x} - b)\}\). Thus, the dual function \(\theta(v)\) is given by the minimum of a finite number of affine functions, and so is piecewise linear and concave [see also Exercise 3.9].

- c. For a given \(\tilde{v}\), let \(X(\tilde{v})\) denote the set of optimal extreme point solutions to the problem of minimizing \(f(x) + \tilde{v}^T(Ax - b)\) over \(X\).

Then, by Theorem 6.3.7, \(\xi(\hat{v})\) is a subgradient of \(\theta(v)\) at \(\hat{v}\) if and only if \(\xi(\hat{v}) = Ax - b\) for some \(x\) in the convex hull of \(X(\hat{v})\). Moreover, denoting \(\partial\theta(\hat{v})\) as the subdifferential (set of subgradients) of \(\theta\) at \(\hat{v}\), we have that \(d\) is an ascent direction for \(\theta\) at \(\hat{v}\) if and only if \(\inf\{\xi^T d : \xi \in \partial\theta(\hat{v})\} > 0\), i.e., if and only if \(\min\{d^T(A\hat{x} - b) : \hat{x} \in X(\hat{v})\} > 0\). Hence, if \(Ax = b\) for some \(x \in X(\hat{v})\), then the set of ascent directions of \(\theta(v)\) at \(\hat{v}\) is empty. Otherwise, an ascent direction exists. In this case, the steepest ascent direction, \(\hat{d}\), can be found by employing Theorem 6.3.11. Namely, \(\hat{d} = \hat{\xi}/\|\hat{\xi}\|\), where \(\hat{\xi}\) is a subgradient of \(\theta(v)\) at \(\hat{v}\) with the smallest Euclidean norm.

To find \(\hat{\xi}\), we can solve the following problem: minimize \(\|Ax - b\|\) subject to \(x \in conv(X(\hat{v}))\). If \(\hat{x}\) is an optimal solution for this problem, then \(\hat{\xi} = A\hat{x} - b\).

- d. If \(X\) is not bounded, then it is not necessarily true that for each \(v\) there exists an optimal solution for the problem to minimize \(f(x) + v^T(Ax - b)\) subject to \(x \in X\). For all such vectors the dual function value \(\theta(v)\) is \(-\infty\). However, \(\theta(v)\) is still concave and piecewise linear over the set of all vectors \(v\) for which \(\min\{f(x) + v^T(Ax - b) : x \in X\}\) exists.
