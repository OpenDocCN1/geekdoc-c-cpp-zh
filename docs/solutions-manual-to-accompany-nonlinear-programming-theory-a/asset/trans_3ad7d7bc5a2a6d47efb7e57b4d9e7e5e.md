

$d_j = 0 \quad \text{否则.}$

- b. 假设 $\nabla_j \neq 0$ 对于至少一个 $j$ 成立（否则 $d=0$ 是最优的）。方向寻找问题如下：

最小化 $\sum_{j=1}^n \nabla_j d_j$
受约束于
$d_j \le 0$ 对于满足 $x_j = b_j$ 的 $j$ (1)
$d_j \ge 0$ 对于满足 $x_j = a_j$ 的 $j$ (2)
$\sum_{j=1}^n d_j^2 \le 1$. (3)

可以轻易验证，向量 $d^* \equiv [d_j^*, j=1,...,n]$，其中

$d_j^* = \begin{cases} -\nabla_j / \left( \sum_{i \in I} \nabla_i^2 \right)^{1/2} & \text{如果 } j \in I \\ 0 & \text{如果 } j \notin I, \end{cases}$

且其中 $I = \{j : x_j > a_j \text{ 且 } \nabla_j \ge 0, \text{ 或 } x_j < b_j \text{ 且 } \nabla_j < 0\}$ 是该问题的一个可行解。为了证明 $d^*$ 是一个最优解，我们首先表明向量 $d^*$ 是该问题的一个 KKT 点。为此，令 $u_j$（对于满足 $x_j = b_j$ 或 $x_j = a_j$ 的 $j$）和 $w$ 分别表示与约束 (1) - (3) 相关的拉格朗日乘数。KKT 系统（除了已在上文验证过的原始可行性限制外）由以下给出：

\(\nabla_j + u_j + 2wd_j = 0\) 对于满足 $x_j = b_j$ 的 $j$
\(\nabla_j - u_j + 2wd_j = 0$ 对于满足 $x_j = a_j$ 的 $j$
\(\nabla_j + 2wd_j = 0\) 对于满足 $a_j < x_j < b_j$ 的 $j$
\(u_j d_j = 0\) 且 \(u_j \ge 0\) 对于所有满足 $x_j = a_j$ 或 $x_j = b_j$ 的 $j$
\(w \left( \sum_{j=1}^n d_j^2 - 1 \right) = 0, w \ge 0.\)

可以轻易验证，如果 \( d_j = d^*_j, j=1,...,n \)，则

\( u_j = 0 \text{ 如果 } j \in I \)
\( u_j = -\nabla_j \text{ 如果 } j \notin I \text{ 且 } \nabla_j < 0 \)
\( u_j = \nabla_j \text{ 如果 } j \notin I \text{ 且 } \nabla_j \ge 0 \)
\( w = \frac{1}{2} \left( \sum_{j \in I} \nabla_j^2 \right)^{1/2} \)

满足该问题的 KKT 系统。因此，\( d^* \) 是方向寻找问题的一个 KKT 点。此外，该问题的目标函数是线性的，所有约束函数都是凸的。因此，根据定理 4.3.8，我们可以断言 \( d^* \) 是一个最优解。\(\square\)

- c. 注意 \( \nabla f(x) = \begin{bmatrix} 6x_1 - 2x_2 - 4 \\ -2x_1 + 8x_2 - 3 \end{bmatrix} \)，且黑塞矩阵为 \( H = \begin{bmatrix} 6 & -2 \\ -2 & 8 \end{bmatrix}$，它是正定的。因此，\( f \) 是严格凸的。在下面的计算中，为了记号方便，所有向量均以行向量形式给出。第 (a) 部分中的方法产生以下结果：

### 迭代 1.

\( x^1 = [-2 \quad -3], \nabla f(x^1) = [-10 \quad -23], f(x^1) = 53 \)

\( d^1 = [1 \quad 1], \lambda_1 = \min\{\frac{33}{10}, 2\} = 2. \)

### 迭代 2.

\( x^2 = [0 \quad -1], \nabla f(x^2) = [-2 \quad -11], f(x^2) = 7 \)

\( d^2 = [0 \quad 1], \lambda_2 = \min\{\frac{11}{8}, 2\} = 11/8. \)

### 迭代 3.

\( x^3 = [0 \quad 3/8], \nabla f(x^3) = [-19/4 \quad 0], f(x^3) = -9/16, \)
\( d^3 = [0 \ -1]. \)

\(\nabla f(x^3)\) 与 \(d^3\) 的内积为零，因此我们停止。向量 \([0 \ 3/8]\) 是该问题的一个 KKT 点。由于定理 4.3.8 的假设成立，我们可以得出这是一个最优解。

第 (b) 部分中的方法产生以下结果：

### 迭代 1.

\(x^1 = [-2 \ -3], \ \nabla f(x^1) = [-10 \ -23], \ f(x^1) = 53, \ I = \{1, 2\}\)
\(d^1 = \frac{1}{\sqrt{629}}[10 \ 23], \ \lambda_1 = \min(\frac{629\sqrt{629}}{3912}, \ 2) = 2.\)

### 迭代 2.

\(x^2 = [0 \ -1], \ \nabla f(x^2) = [-2 \ -11], \ f(x^2) = 7, \ I = \{2\}\)
\(d^2 = [0 \ 1], \ \lambda_2 = \min(\frac{11}{8}, \ 2) = 11/8.\)

### 迭代 3.

\(x^3 = [0 \ 3/8], \ \nabla f(x^3) = [-19/4 \ 0], \ f(x^3) = -9/16, \ I = \{2\}\)
\(d^3 = [0 \ 0].\)

因此，如上所述，我们以 \([0 \ 3/8]$ 作为最优解终止。注意，对于这个问题，两种方法碰巧产生了相同的迭代序列。

- d. 考虑在第 (c) 部分给出的矩形上最小化函数 \(f(x_1, x_2) = x_1 - 2x_2$ 的问题。因此，\(\nabla f(x) = [1 \ -2]$。令 \(x^k = [0 \ 1 - 1/k], k = 1, 2, ...\)。对于每个迭代 \(x^k$，第 (a) 部分中定义的方向寻找映射 \(D(x)\) 给出 \(D(x^k) = d^k = [-1 \ -1]$。因此，我们有 \(\{x^k, d^k\} \to (\bar{x}, \bar{d})\)，其中 \(\bar{x} = [0 \ 1]$ 且 \(\bar{d} = [-1 \ -1]$。然而，\(D(\bar{x}) = [-1 \ 0] \neq [-1 \ 1]$。这意味着 \(D(x)\) 在 \(\bar{x}\) 处不是闭的。

对于第 (b) 部分中描述的方向寻找映射 \(D(x)$，使用此相同示例我们得到

\(D(x^k) = d^k = \frac{1}{\sqrt{5}}[-1 \ 2], \{x^k, d^k\} \to (\bar{x}, \bar{d}), \text{ 其中 } \bar{x} = [0 \ 1]\)

且 \(\bar{d} = \frac{1}{\sqrt{5}}[-1 \ 2]$，但 \(D(\bar{x}) = [-1 \ 0] \neq \bar{d}$。因此，在这种情况下，方向寻找映射同样不是闭的。

- c. 例如，对于第 (b) 部分，参见示例 10.2.3 中给出的反例。

### 10.9

令 P 表示原问题，令 DF 表示给定的方向寻找问题。首先，注意 \(d = 0$ 且目标值等于零是问题 DF 的一个可行解，且问题 DF 的可行域是有界的，因为 \(\|d\|_\infty \le 1$。因此，问题 DF 具有一个非正最优目标值的最优解。此外，\(d\) 是 \(x$ 处的一个改进可行方向，当且仅当

\(\nabla f(x)^t d < 0 \text{ 且 } \nabla g_i(x)^t d \le 0, \forall i \in I,\) (1)

因为 \(\nabla f(x)^t d < 0 \Rightarrow f(x + \lambda d) < f(x), \forall 0 \le \lambda \le \delta, \text{ 对于某些 } \delta > 0, \text{ 由 } f \text{ 的可微性，且因为对于每个 } i \in I, \text{ 我们有}\)

\(\nabla g_i(x)^t d \le 0 \Rightarrow g_i(x + \lambda d) \le g_i(x), \forall \lambda \ge 0,\)

由 \(g\) 在 \(x$ 处的伪凹性。

因此，如果问题 DF（记为 \(v^*$）的最优目标值为零，则在 \(x$ 处不存在任何改进可行方向，因为否则，(1) 将有一个解，通过缩放 \(d$ 使得 \(\|d\|_\infty \le 1$，将得到 DF 的一个目标值为负的可行解，从而与 \(v^* = 0$ 矛盾。另一方面，如果 \(v^* < 0$，则问题 DF 的最优解 \(d^*$ 满足 (1) 并因此产生一个改进可行方向。

### 10.12

- a. 如果 \(\hat{x}$ 是问题 \(\min \{f(x) : g_i(x) \le 0, i = 1, ..., m\}$ 的一个 Fritz John 点，则存在一个向量 \((u_i, i \in I)$，其中 \(I = \{i : g_i(\hat{x}) = 0\}$，以及一个标量 \(u_0$，使得

\(\nabla f(\hat{x})u_0 + \sum_{i \in I} u_i \nabla g_i(\hat{x}) = 0\)
\(u_0 \ge 0, u_i \ge 0\)
\((u_0, u_i \text{ 对于 } i \in I) \neq (0, 0).\)

这意味着系统 \(A'y = 0, y \ge 0, y \neq 0$，其中 \(A'\) 的列为 \(\nabla f(\hat{x})$ 和 \(\nabla g_i(\hat{x}), i \in I$，有一个解（这里 \(y \equiv [u'_0, u'_i \text{ 对于 } i \in I]'$）。因此，根据 Gordan 定理，系统 \(Ad < 0$ 没有解。即，不存在（非零）向量 \(d$ 使得 \(\nabla f(\hat{x})'d < 0$ 且 \(\nabla g_i(\hat{x})'d < 0, i \in I$。这意味着在以下问题中：

受约束于           最小化 z

\(\nabla f(\hat{x})'d \le z\)
\(\nabla g_i(\hat{x})'d \le z \text{ 对于 } i \in I,\)
\(d_j \ge -1 \text{ 如果 } \frac{\partial f(\hat{x})}{\partial x_j} > 0\)
\(d_j \le 1 \text{ 如果 } \frac{\partial f(\hat{x})}{\partial x_j} < 0\)

的可行集中，没有一点使得 \(z < 0$。然而，\((\hat{z}, \hat{d}) = (0, 0)$ 是该问题的一个可行解，因此它必须是最优的。

类似的论证可以用来表明，如果 \((\hat{z}, \hat{d}) = (0, 0)$ 求解上述问题，则 \(\hat{x}$ 是问题 \(\min f(x) : g_i(x) \le 0, i = 1, ..., m$ 的一个 Fritz John 点，注意对 \(d_j$ 分量的限制仅用于在存在 \(d$ 使得 \(\nabla f(\hat{x})'d < 0$ 且 \(\nabla g_i(\hat{x})'d < 0, \forall i \in I$ 的情况下从下方界定目标值。

- b. 根据问题的表述，我们有 \(\hat{z} = \max\{\nabla f(\hat{x})'\hat{d}, \nabla g_i(\hat{x})'\hat{d} \text{ 对于 } i \in I\}$。由于 \(\hat{z} < 0$，我们必然有 \(\nabla f(\hat{x})'\hat{d} < 0$。因此，\(\hat{d}$ 是 \(\hat{x}$ 处 \(f(x)$ 的一个改进方向。此外，由于 \(\nabla g_i(\hat{x})'\hat{d} < 0, \forall i \in I$，存在 \(\hat{\lambda} > 0$ 使得

