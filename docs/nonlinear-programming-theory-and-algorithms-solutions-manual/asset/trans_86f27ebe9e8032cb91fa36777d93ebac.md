

请注意，可行解必须位于以原点为中心的单位圆内；因此，没有可行解的第一个坐标可以大于1。因此，\(\bar{x}\)（其目标值为-1）是全局最优解。

### 5.15 X是开集，非约束函数在\(\bar{x}\)处连续，且索引在集合J中的函数在\(\bar{x}\)处是伪凹的。因此，根据与证明引理4.2.4中使用的相同论证，任何满足不等式\(\nabla g_i(\bar{x})^t d \le 0\)（对\(i \in J\)）和\(\nabla g_i(\bar{x})^t d < 0\)（对\(i \in I - J\)）的向量d都是\(\bar{x}\)处的可行方向。因此，如果\(\bar{x}\)是局部最小值，则以下方程组无解：

\(\nabla f(\bar{x})^t d < 0\)
\(\nabla g_i(\bar{x})^t d < 0\) for \(i \in I - J\)
\(\nabla g_i(\bar{x})^t d \le 0\) for \(i \in J\).

Accordingly, consider the following pair of primal and dual programs P and D, where \(y_0 \in R\) is a dummy variable:

P: Maximize \(y_0\)
subject to \(\nabla f(\bar{x})^t d + y_0 \le 0\)
\(\nabla g_i(\bar{x})^t d + y_0 \le 0, \forall i \in I - J\)
\(\nabla g_i(\bar{x})^t d \le 0, \forall i \in J\).

D: Minimize 0
subject to \(u_0 \nabla f(\bar{x}) + \sum_{i \in I} u_i \nabla g_i(\bar{x}) = 0\) (1)
\(u_0 + \sum_{i \in I - J} u_i = 1\) (2)
\((u_0, u_i, \text{for } i \in I) \ge 0\). (3)

Then, since the foregoing system has no solution, then we must have that P has an optimal value of zero (since if \(y_0 > 0\) for a feasible solution \((y_0, d)\), then P is unbounded, which means that D is feasible, i.e., (1) - (3) has a solution. If \(u_0 > 0\) in any such solution, then \(\bar{x}\) is a KKT point and we are done. Else, suppose that \(u_0 = 0\), which implies by (2) that \(I - J \neq \emptyset\). Furthermore, letting d belong to the given nonempty set in the exercise such that \(\nabla g_i(\bar{x})'d \le 0\) for \(i \in J\), and \(\nabla g_i(\bar{x})'d < 0\) for \(i \in I - J \neq \emptyset\), we have by taking the inner product of (2) with \(d\) that

\[\sum_{i \in J} u_i \nabla g_i(\bar{x})'d + \sum_{i \in I - J} u_i \nabla g_i(\bar{x})'d = 0,\]

which yields a contradiction since the first term above is nonpositive and the second term above is strictly negative because \(u_i > 0\) for at least one \(i \in I - J \neq \emptyset\). Thus \(u_0 > 0\), and so \(\bar{x}\) is a KKT point. \(\square\)

### 5.20 令\(g(d) \doteq d'd - 1 \le 0\)为非线性定义约束。则\(\nabla g(\bar{d})'d = 2\bar{d}'d\)。因此，\(G_{\bar{d}}\)是文中定义的集合\(G'\)，且根据引理5.2.1，我们有\(T \subseteq G_{\bar{d}}\)。因此，我们需要证明\(G_{\bar{d}} \subseteq T\)。令\(d\)为\(G_{\bar{d}}\)中的非零向量。如果\(\bar{d}'d < 0\)，即\(\nabla g(\bar{d})'d < 0\)，则很容易得到\(d \in D\)（详情见引理4.2.4的证明），因此\(d \in T\)。因此，假设\(\bar{d}'d = 0\)。则\(d\)与球面\(d'd \le 1\)相切。因此，由于\(C_2 < 0\)，且\(C_1 d \le 0\)与\(d \neq \bar{d}\)，存在可行点序列\(\{d_k\}\)，其中\(d_k \to \bar{d}\)，\(d_k \neq \bar{d}\)，且\(d_k'd_k = 1\)，使得\(\frac{d}{\|d\|} = \lim_{k \to \infty} \frac{d_k - \bar{d}}{\|d_k - \bar{d}\|}\)。因此，\(d \in T\)。

## 第6章：拉格朗奇对偶与鞍点最优性条件

### 6.2 对于图4.13所示的问题，扰动函数\(v(y)\)和集合\(G\)的可能草图与图6.1所示的非常相似（注意，\(G\)的上包络也随\(y\)增加，且图6.1中仅对\(G\)的部分视图（从上方）进行了阴影处理。因此，如图6.1所示，此情况下不存在对偶间隙。

### 6.3 设不等式的左边为\(\phi(\hat{x}, \hat{y})\)。因此，我们得到
\(\sup_{y \in Y} \inf_{x \in X} \phi(x, y) = \phi(\hat{x}, \hat{y}) = \inf_{x \in X} \phi(x, \hat{y}) \le \inf_{x \in X} \sup_{y \in Y} \phi(x, y). \quad \square\)

### 6.4 令\(y_{\lambda} = \lambda y_1 + (1 - \lambda)y_2\)，其中\(y_1\)和\(y_2 \in R^{m+\ell}\)，且\(\lambda \in [0, 1]\)。我们需要证明\(v(y_{\lambda}) \le \lambda v(y_1) + (1 - \lambda)v(y_2)\)。为此，令

\(X(y_1) = \{x : g_i(x) \le y_{1i}, i=1,...,m, h_i(x) = y_{1,m+i}, i=1,...,\ell, x \in X\}\)
\(X(y_2) = \{x : g_i(x) \le y_{2i}, i=1,...,m, h_i(x) = y_{2,m+i}, i=1,...,\ell, x \in X\}\)
\(X(y_{\lambda}) = \{x : g_i(x) \le y_{\lambda i}, i=1,...,m, h_i(x) = y_{\lambda,m+i}, i=1,...,\ell, x \in X\}\)

\(v(y_k) = f(x_k)\)，其中\(x_k\)在\(y = y_k\)时优化(6.9)，对\(k=1, 2\)，并令\(v(y_{\lambda}) = f(x^*)\)，其中\(x^*\)在\(y = y_{\lambda}\)时优化(6.9)。

根据扰动函数\(v(y)\)的定义，这意味着

\(x_k \in X(y_k)\)且\(f(x_k) = \min\{f(x) : x \in X(y_k)\}\)对\(k=1, 2\)成立，且
\(x^* \in X(y_{\lambda})\)且\(f(x^*) = \min\{f(x) : x \in X(y_{\lambda})\}\)。

在给定假设下（函数\(g_i(x)\)是凸的，函数\(h_i(x)\)是仿射的，且集合\(X\)是凸的），根据凸性定义，对于任何\(\lambda \in [0, 1]\)，我们有\(x_{\lambda} = \lambda x_1 + (1 - \lambda)x_2 \in X(y_{\lambda})\)。但是\(f(x^*) = \min\{f(x) : x \in X(y_{\lambda})\}\)，因此\(f(x^*) \le f(x_{\lambda})\)。这与\(f(x)\)的凸性共同意味着\(v(y_{\lambda}) = f(x^*) \le f(x_{\lambda}) \le \lambda f(x_1) + (1 - \lambda) f(x_2) = \lambda v(y_1) + (1 - \lambda) v(y_2)\)。证明完成。\(\square\)

### 6.5 示例6.3.5中方程(6.9)的扰动函数由以下给出

\( v(y) = \min\{-x_1 - x_2 : x_1 + 2x_2 \le 3 + y, \text{ with } x_1, x_2 \in \{0,1,2,3\}\} \).

因此，通过检查\((x_1, x_2)\)空间中不同离散解的组合，我们得到

| 值 | 条件 | 评估 |
| :--- | :--- | :--- |
| \(\infty\) | 如果 \( y < -3 \) | [在\((x_1, x_2) = (0,0)\)处计算] |
| \( 0 \) | 如果 \( -3 \le y < -2 \) | [在\((x_1, x_2) = (0,0)\)处计算] |
| \( -1 \) | 如果 \( -2 \le y < -1 \) | [在\((x_1, x_2) = (1,0)\)处计算] |
| \( -2 \) | 如果 \( -1 \le y < 0 \) | [在\((x_1, x_2) = (2,0)\)处计算] |
| \( -3 \) | 如果 \( 0 \le y < 2 \) | [在\((x_1, x_2) = (3,0)\)处计算] |
| \( -4 \) | 如果 \( 2 \le y < 4 \) | [在\((x_1, x_2) = (3,1)\)处计算] |
| \( -5 \) | 如果 \( 4 \le y < 6 \) | [在\((x_1, x_2) = (3,2)\)处计算] |
| \( -6 \) | 如果 \( y \ge 6 \) | [在\((x_1, x_2) = (3,3)\)处计算] |

请注意，最优原始解由\((\bar{x}_1, \bar{x}_2) = (3,0)\)给出，目标值为-3，这也恰好是底层线性规划松弛的最优解，其中我们将\(x_1\)和\(x_2\)限制在\([0, 3]\)中，从而预示了鞍点解的存在。确实，对于\(\bar{u} = 1\)，我们从示例6.3.5中看到\(\theta(\bar{u}) = -3\)，因此\((\bar{x}_1, \bar{x}_2, \bar{u})\)是鞍点解，且本例中不存在对偶间隙。此外，我们看到\(v(y) \ge 3 - y, \forall y\)，如定理6.2.7中的方程(6.10)所示，从而验证了不存在对偶间隙的必要充分条件。

### 6.7 记\( S = conv\{x \in X : Dx = d\} \)，并注意由于\(X\)是紧致离散集，\(S\)是一个多面体。因此，对于任何线性函数\(f(x)\)，我们有\(\min \{f(x) : Dx = d, x \in X\} = \min\{f(x) : x \in S\}\)。

因此，对于每个固定的\(\pi \in R^m\)，我们得到

\(\theta(\pi) = \min \{c'x + \pi'(Ax - b) : Dx = d, x \in X\} = \min \{c'x + \pi'(Ax - b) : x \in S\}.\)

现在，考虑LP：\(\min \{c'x : Ax = b, x \in S\}\)。然后，根据LP的强对偶性，我们得到

\(\min \{c'x : Ax = b, x \in S\} = \max_{\pi \in R^m} \min_{x \in S} \{c'x + \pi'(Ax - b)\} = \max_{\pi \in R^m} \theta(\pi). \quad (1)\)

这确立了所需结果。此外，问题DP的最优值由\(v^* = \min \{c'x : x \in S^*\}\)给出，其中

\(S^* \equiv conv \{x : Ax = b, Dx = d, x \in X\} \subseteq \{x : Ax = b, x \in S\}. \quad (2)\)

因此，我们得到\(v^* \ge \min \{c'x : Ax = b, x \in S\}\)，由(1)可得\(v^* \ge \max_{\pi \in R^m} \theta(\pi)\)，如果该不等式严格成立，则存在对偶间隙。

因此，(2)中的差距可能导致这种对偶间隙。

### 6.8 为方便起见，按照练习中所述互换x和y的角色，并注意练习6.7和第6.4节，我们有

\(v_1 = \max_\mu \bar{\theta}(\mu) = \max_\mu \min_{(x,y)} \{c'x + \mu'(x - y) : Ay = b, y \in Y, Dx = d, x \in X\}\)

and

\(v_2 = \max_\pi \theta(\pi) = \max_\pi \min_x \{c'x + \pi'(Ax - b) : Dx = d, x \in X\}.\)

令\(S_1 \equiv conv \{x \in X : Dx = d\}\)和\(S_2 \equiv conv \{y \in Y : Ay = b\}\)。

然后，根据练习6.7（另见第6.4节），我们有

\(v_1 = \min \{c'x : x \in S_1, y \in S_2, x = y\} \quad (1)\)

and

\(v_2 = \min \{c'x : Ax = b, x \in S_1\}. \quad (2)\)

因此，我们得到

\(v_2 = \min \{c'x : Ay = b, x = y, x \in S_1\}\)

