

\(\{(x_1, x_2) \ge 0 : x_1 + x_2 \le 8\}\) 的极点在 \((x_1, x_2)\)-空间中为 \((0, 0)\)、\((8, 0)\) 和 \((0, 8)\)，\(\{(x_3, x_4) \ge 0 : x_3 + 2x_4 \le 6\}\) 的极点在 \((x_3, x_4)\)-空间中为 \((0, 0)\)、\((6, 0)\) 和 \((0, 3)\)。因此，

\(\theta(u) = -8u_1 - 2u_2 + \min\{0, -16 + 8u_1 + 8u_2, 16 + 8u_1\} + \min\{0, 6 + 6u_1 - 12u_2, -9 + 3u_1 + 12u_2\}. \quad (1)\)

注意到 \((u_1, u_2) \ge 0\)，可得

\(\min\{0, -16 + 8u_1 + 8u_2, 16 + 8u_1\} = \begin{cases} 0 & \text{如果 } u_1 + u_2 \ge 2 \\ -16 + 8u_1 + 8u_2 & \text{如果 } u_1 + u_2 \le 2. \end{cases} \quad (2)\)

同样，

\(\min\{0, 6 + 6u_1 - 12u_2, -9 + 3u_1 + 12u_2\} = \begin{cases} 0 & \text{如果 } -u_1 + 2u_2 \le 1 \text{ 且 } u_1 + 4u_2 \ge 3 \\ 6 + 6u_1 - 12u_2 & \text{如果 } -u_1 + 2u_2 \ge 1 \text{ 且 } -u_1 + 8u_2 \ge 5 \\ -9 + 3u_1 + 12u_2 & \text{如果 } u_1 + 4u_2 \le 3 \text{ 且 } -u_1 + 8u_2 \le 5. \end{cases} \quad (3)\)

考察由 (2) 和 (3) 给出的六种可能组合，并将其代入 (1)，可得（在消除关于 \((u_1, u_2)\) 的冗余条件后），\(\theta(u) = \theta_i(u)\) 当 \(u \in U_i, i = 1, ..., 6\)，其中

\(\theta_1(u) = -8u_1 - 2u_2\) 且 \(U_1 = \{(u_1, u_2) \ge 0 : -u_1 + 2u_2 \le 1, u_1 + u_2 \ge 2, u_1 + 4u_2 \ge 3\}\)

\(\theta_2(u) = 6 - 2u_1 - 14u_2\) 且 \(U_2 = \{(u_1, u_2) \ge 0 : u_1 + u_2 \ge 2, -u_1 + 2u_2 \ge 1\}\)

\(\theta_3(u) = -9 - 5u_1 + 10u_2\) 且 \(U_3 = \{(u_1, u_2) \ge 0 : u_1 + u_2 \ge 2, u_1 + 4u_2 \le 3, -u_1 + 8u_2 \le 5\}\)

\(\theta_4(u) = -16 + 6u_2\) 且 \(U_4 = \{(u_1, u_2) \ge 0 : -u_1 + 2u_2 \le 1, u_1 + u_2 \le 2, u_1 + 4u_2 \ge 3\}\)

\(\theta_5(u) = -10 + 6u_1 - 6u_2\) 且
\(U_5 = \{(u_1, u_2) \ge 0 : u_1 + u_2 \le 2, -u_1 + 2u_2 \ge 1, -u_1 + 8u_2 \ge 5\}\)

\(\theta_6(u) = -25 + 3u_1 + 18u_2\) 且
\(U_6 = \{(u_1, u_2) \ge 0 : -u_1 + 8u_2 \le 5, u_1 + 4u_2 \le 3, u_1 + u_2 \le 2\}\)

- b. 注意到 \(u = (4, 0)\) 仅属于 \(U_1\)。因此，\(\theta\) 在 \((4, 0)\) 处可微，且 \(\nabla \theta(4, 0) = (-8, -2)\)。

- c. 当 \(u = (4, 0)\) 且 \(d = (-8, -2)\) 时，\(u + \lambda d = (4, 0) + \lambda(-8, -2)\) 的第二个坐标为 \(-2\lambda\)，对所有 \(\lambda > 0\) 均为负。由于 \(u_2 = 0\)，\(\theta(u)\) 在 \((4, 0)\) 处的梯度不是 \((4, 0)\) 处的可行方向。然而，将 \(d\) 投影到 \(\{d : d_2 \ge 0\}\) 上，可得 \(d' = (-8, 0)\) 是 \(\theta\) 在 \((4, 0)\) 处的一个可行方向。而且，\(\nabla \theta(4, 0) d' = 64 > 0\)。因此，\(d'\) 是一个改进的可行方向。

- d. 为保持可行性，必须有 \(4 - 8\lambda \ge 0\)，即 \(\lambda\) 应限制在区间 \([0, 1/2]\) 的值中。而且，

\(\theta(u + \lambda d') = \theta((4, 0) + \lambda(-8, 0)) = \theta([4 - 8\lambda, 0])\)
\(= \min\{(2 - 8\lambda)x_1 + (6 - 8\lambda)x_2 : x_1 + x_2 \le 8, x_1 \ge 0, x_2 \ge 0\}\)
\(= \min\{(5 - 8\lambda)x_3 + (1 - 8\lambda)x_4 : x_3 + 2x_4 \le 6, x_3 \ge 0, x_4 \ge 0\}\)
\(= -32(1 - 2\lambda)\)
\(= -32(1 - 2\lambda) + \min\{0, 16(1 - 4\lambda), 16(3 - 4\lambda)\}\)
\(= \min\{0, (6 - 5\lambda), 8\lambda, 3(1 - 8\lambda)\}\)
\(= -32(1 - 2\lambda) + \min\{0, 16(1 - 4\lambda)\}\)
\(+ \min\{0, 3(1 - 8\lambda)\}\) 当 \(0 \le \lambda \le 1/2\)。

因此，可得

\(\theta(u + \lambda d') = \begin{cases} -32 + 64\lambda & \text{当 } 0 \le \lambda < 1/8 \\ -29 + 40\lambda & \text{当 } 1/8 \le \lambda < 1/4 \\ -13 - 24\lambda & \text{当 } 1/4 \le \lambda \le 1/2. \end{cases}\)

\(\theta(u + \lambda d') = \theta([4 - 8\lambda, 0])\) 在 \(\lambda \in [0, 1/2]\) 上的最大值为 -19，在 \(\lambda = 1/4\) 处取得。

## 6.27 对于任意 \(u \ge 0\)，有

\(\theta(u) = \min_{x \ge 0} \{x + ug(x)\}.\)

- a. 对于这种情况，在 \(x \ge 0\) 范围内有：

\[
x + ug(x) = \begin{cases} x - \frac{2u}{x} & \text{对于 } x > 0 \\ 0 & \text{对于 } x = 0. \end{cases}
\]

当 \(u = 0\) 时，\(\theta(u) = 0\)（在 \(x = 0\) 处唯一取得）。

当 \(u > 0\) 时，\(\theta(u) = -\infty\)（当 \(x \to 0^+\) 时）。

而且，\(\xi\) 是 \(\theta\) 在 \(u = 0\) 处的次梯度，当且仅当

\(\theta(u) \le \theta(0) + u\xi, \forall u \ge 0\)

即，\(\theta(u) \le u\xi, \forall u \ge 0\)。

注意到 \(\theta\) 的形式，可知任何 \(\xi \in R\) 都是次梯度。（注意在 \(u = 0\) 处，\(\theta(u)\) 仅由 \(x = 0\) 计算得出，其中 \(g(0) = 0\) 是一个次梯度，但定理 6.3.3 不适用，因为 \(g\) 在 \(x = 0\) 处不连续。此外，如果考虑所有 \(u \in R\)，则当 \(u < 0\) 时 \(\theta(u) = 0\)，任何 \(\xi \le 0\) 都是 \(\theta\) 在 \(u = 0\) 处的次梯度。）

- b. 对于这种情况，在 \(x \ge 0\) 范围内有：

\[
x + ug(x) = \begin{cases} x - \frac{2u}{x} & \text{对于 } x > 0 \\ -u & \text{对于 } x = 0. \end{cases}
\]

当 \(u = 0\) 时，\(\theta(u) = 0\) 在 \(x = 0\) 处（唯一）取得。

当 \(u > 0\) 时，\(\theta(u) = -\infty\)（当 \(x \to 0^+\) 时）。

如上所述，任何 \(\xi \in R\) 都是 \(\theta\) 在 \(u = 0\) 处的次梯度。而且，如果考虑所有 \(u \in R\)，则对于 \(-8 \le u \le 0\)，可以验证 \(\theta(u) = -u\)（见下文 c 部分），因此任何 \(\xi \le -1\) 都是 \(\theta\) 在 \(u = 0\) 处的次梯度。

- c. 在这种情况下，可得

\[
x + ug(x) = \begin{cases} x + \frac{2u}{x} & \text{对于 } x > 0 \\ u & \text{对于 } x = 0. \end{cases}
\]

当 \(u=0\) 时，\(\theta(u) = 0\)，在 \(x=0\) 处唯一取得。

当 \(u > 0\) 时，\(\theta(u) = \min_{x>0}\{u, x + \frac{2u}{x}\}\)。

凸函数 \(x + \frac{2u}{x}\) 在 \(x > 0\) 上在 \(x = \sqrt{2u}\) 处取得最小值 \(2\sqrt{2u}\)。因此，当 \(u > 0\) 时，\(\theta(u) = \min\{u, 2\sqrt{2u}\}\)，即，

\[
\theta(u) = \begin{cases} 0 & \text{如果 } u = 0 \\ u & \text{如果 } u \le 8 \\ 2\sqrt{2u} & \text{如果 } u > 8. \end{cases}
\]

而且，任何 \(\xi \ge 1\) 都是次梯度，无论是仅考虑 \(u \ge 0\) 还是所有 \(u \in R\)，因为在这种情况下，当 \(u < 0\) 时 \(\theta(u) = -\infty\)。

## 6.29 假设 \(X \neq \emptyset\)。

- a. 对偶问题是：最大化 \(\theta(v)\)，其中 \(\theta(v) = \min\{f(x) + v^T(Ax - b) : x \in X\}\)。

- b. \(\theta(v)\) 凹性的证明与定理 6.3.1 的证明相同。或者，由于 \(X\) 是非空紧多面集，且对于每个固定的 \(v\)，函数 \(f(x) + v^T(Ax - b)\) 是凹的，根据定理 3.4.7，存在 \(X\) 的一个极点来计算 \(\theta(v)\)。因此，如果 \(vert(X)\) 表示 \(X\) 的极点的有限集合，则 \(\theta(v) = \min_{\tilde{x} \in vert(X)}\{f(\tilde{x}) + v^T(A\tilde{x} - b)\}\)。因此，对偶函数 \(\theta(v)\) 由有限个仿射函数的最小值给出，因而是分段线性和凹的[另见练习 3.9]。

- c. 对于给定的 \(\tilde{v}\)，令 \(X(\tilde{v})\) 表示在 \(X\) 上最小化 \(f(x) + \tilde{v}^T(Ax - b)\) 的问题的最优极点解集合。

然后，根据定理 6.3.7，\(\xi(\hat{v})\) 是 \(\theta(v)\) 在 \(\hat{v}\) 处的次梯度，当且仅当 \(\xi(\hat{v}) = Ax - b\) 对某个属于 \(X(\hat{v})\) 凸包的 \(x\) 成立。而且，将 \(\partial\theta(\hat{v})\) 表示为 \(\theta\) 在 \(\hat{v}\) 处的次微分（次梯度集合），\(d\) 是 \(\theta\) 在 \(\hat{v}\) 处的上升方向，当且仅当 \(\inf\{\xi^T d : \xi \in \partial\theta(\hat{v})\} > 0\)，即当且仅当 \(\min\{d^T(A\hat{x} - b) : \hat{x} \in X(\hat{v})\} > 0\)。因此，如果存在 \(x \in X(\hat{v})\) 使得 \(Ax = b\)，则 \(\theta(v)\) 在 \(\hat{v}\) 处的上升方向集合为空。否则，存在上升方向。在这种情况下，最陡上升方向 \(\hat{d}\) 可以通过使用定理 6.3.11 找到。即，\(\hat{d} = \hat{\xi}/\|\hat{\xi}\|\)，其中 \(\hat{\xi}\) 是 \(\theta(v)\) 在 \(\hat{v}\) 处具有最小欧几里得范数的次梯度。

要找到 \(\hat{\xi}\)，可以求解以下问题：在 \(x \in conv(X(\hat{v}))\) 的约束下最小化 \(\|Ax - b\|\)。如果 \(\hat{x}\) 是该问题的最优解，则 \(\hat{\xi} = A\hat{x} - b\)。

- d. 如果 \(X\) 不是有界的，那么对于每个 \(v\)，不一定存在最小化 \(f(x) + v^T(Ax - b)\) 且满足 \(x \in X\) 的问题的最优解。对于所有这样的向量，对偶函数值 \(\theta(v)\) 为 \(-\infty\)。然而，\(\theta(v)\) 在所有使得 \(\min\{f(x) + v^T(Ax - b) : x \in X\}\) 存在的向量 \(v\) 的集合上仍然是凹的且分段线性的。

