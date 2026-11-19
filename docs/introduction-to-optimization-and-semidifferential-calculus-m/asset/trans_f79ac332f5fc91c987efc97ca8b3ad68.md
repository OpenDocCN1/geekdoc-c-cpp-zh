

当 \( U \) 是 \( \mathbb{R}^n \) 的非空紧子集（即有界且闭集）时，任何关于下确界适当的函数 \( f \) 在 \( U \) 上都有有界下截集。

## 定理 5.3

设 \( U, \emptyset \neq U \subset \mathbb{R}^n \) 为闭集。

- (i) 若 \( f : U \to \mathbb{R} \cup \{+\infty\} \) 在 \( U \) 上为下半连续（lsc）且在 \( U \) 上有有界下截集，则

  \(\exists a \in U \text{ 使得 } f(a) = \inf_{x \in U} f(x) \in \mathbb{R}.\) (5.5)

- (ii) 若 \( f : U \to \mathbb{R} \cup \{-\infty\} \) 在 \( U \) 上为上半连续（usc）且在 \( U \) 上有有界上截集，则

  \(\exists b \in U \text{ 使得 } f(b) = \sup_{x \in U} f(x) \in \mathbb{R}.\) (5.6)

## 示例 5.2（距离函数）

设 \( U, \emptyset \neq U \subset \mathbb{R}^n \) 为闭集。给定 \( x \in \mathbb{R}^n \)，存在 \( \hat{x} \in U \) 使得

\( d_U(x) \stackrel{\text{def}}{=} \inf_{y \in U} \|x - y\| = \|x - \hat{x}\| \) (5.7)

且

\(\forall x_1, x_2 \in \mathbb{R}^n, \quad |d_U(x_2) - d_U(x_1)| \le \|x_2 - x_1\|.\) (5.8)

为证明此点，考虑下确界

\(\inf_{y \in U} f(y), \quad f(y) \stackrel{\text{def}}{=} \|y - x\|^2.\)

函数 \( f \) 是连续的，因此在 \( \mathbb{R}^n \) 上是下半连续的。对任意 \( y_0 \in U \) 和 \( k = \|y_0 - x\|^2 \)，下截集

\( F_k \stackrel{\text{def}}{=} \left\{ y \in U : \|y - x\|^2 \le \|y_0 - x\|^2 \right\} \)

非空，因为 \( y_0 \in F_k \)，且有界，因为

\(\forall y \in F_k, \quad \|y\| \le \|x\| + \|y - x\| \le \|x\| + \|y_0 - x\| \le \|x\| + \sqrt{k}.\)

\( f \) 在 \( U \) 上有有界下截集。由定理 5.3(i)，存在极小值点 \( \hat{x} \in U \)。对所有 \( y \in U \),

\(\begin{aligned} \|x_2 - y\| \le \|x_1 - y\| + \|x_2 - x_1\| \Rightarrow \inf_{y \in U} \|x_2 - y\| \le \inf_{y \in U} \|x_1 - y\| + \|x_2 - x_1\| \\ \Rightarrow \forall x_1, x_2 \in \mathbb{R}^n, \quad d_U(x_2) - d_U(x_1) \le \|x_2 - x_1\|. \end{aligned}\)

通过交换 \( x_1 \) 和 \( x_2 \) 的角色，得到 \( |d_U(x_2) - d_U(x_1)| \le \|x_2 - x_1\| \)。

## 示例 5.3（距离函数）

设 \( U, \emptyset \neq U \subset \mathbb{R}^n \)（不一定是闭集）且 \( x \in \mathbb{R}^n \)。如同前一示例，定义

\( d_U(x) \stackrel{\text{def}}{=} \inf_{y \in U} \|x - y\| \) (5.9)

由于 \( U \subset \overline{U} \)，则 \( d_U(x) \ge d_{\overline{U}}(x) \)。然而，由于函数 \( y \mapsto \|y - x\| \) 是连续的，它是上半连续的，并由定理 5.2，\( d_U(x) = d_{\overline{U}}(x) \)。

## 5.3 无穷处的增长性质

确保函数在无界 \( U \) 上有有界下截集的一个简单条件是：当 \( \|x\| \) 的范数趋于无穷大时，函数趋于 \( +\infty \)。

### 定义 5.2

设 \( U, \varnothing \neq U \subset \mathbb{R}^n \) 在 \( \mathbb{R}^n \) 中为无界。函数 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 在 \( U \) 中具有 *增长性质*，如果

\(\lim_{x \in U, \|x\| \to \infty} f(x) = +\infty.\)

### 定理 5.4

设 \( U, \varnothing \neq U \subset \mathbb{R}^n \) 为无界。若 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 在 \( U \) 中具有 *增长性质*，则它在 \( U \) 中有非空下截集。

证明。我们证明存在 \( k \in \mathbb{R} \) 使得下截集 \( F_k = \{x \in U : f(x) \le k\} \) 非空且有界。由定义，\( U = \cup_{k \in \mathbb{R}} F_k \)，且由于 \( U \neq \varnothing \)，存在 \( k \in \mathbb{R} \) 使得 \( F_k \neq \varnothing \)。由增长性质，

\(\exists R(k) > 0 \text{ 使得 } \forall x \in U \text{ 且 } \|x\| > R(k), \quad f(x) > k.\)

因此，

\(F_k = \{x \in U : f(x) \le k\} \subset \{x \in U : \|x\| \le R(k)\}\)

且 \( F_k \) 非空且有界。

考虑几个通用示例。

### 示例 5.4

函数 \( f(x) = |x| \) 和 \( f(x) = x^2 \) 在 \( \mathbb{R} \) 中具有增长性质。

### 示例 5.5

函数 \( f(x) = x - b \) 在 \( \mathbb{R} \) 中不具有增长性质。取正整数序列 \( x_n = -n \)，\( n \to \infty \)。

### 示例 5.6

函数 \( f(x) = \sin x + (1+x)^2 \) 在 \( \mathbb{R} \) 中具有增长性质。确实，

\( f(x) \ge -1 + (1+x)^2 = x^2 - 2x \to +\infty \)

当 \( |x| \to \infty \) 时。

### 示例 5.7

考虑函数

\( f(x_1, x_2) = (x_1 + x_2)^2. \)

\( f \) 在 \( \mathbb{R}^2 \) 中不具有增长性质：取序列 \( ((n, -n)) \)，\( n \ge 1 \),

\( f(n, -n) = (n - n)^2 = 0 \neq +\infty. \)

然而，\( f \) 在

\( U = \{(x_1, 0) : x_1 \in \mathbb{R}\} \)

中具有增长性质，因为

\( f(x) = x_1^2 \to +\infty \)

当 \( |x_1| \) 在 \( U \) 中趋于 \( +\infty \) 时。

## 定理 5.5

给定 \( a \in \mathbb{R}^n \)，函数 \( x \mapsto f(x) = \|x - a\|^p, p \ge 1 \)，在 \( \mathbb{R}^n \) 中具有增长性质。

### 证明

对所有 \( x \neq 0 \),

\( f(x) = \|x\|^p \left\| \frac{x}{\|x\|} - \frac{a}{\|x\|} \right\|^p. \)

当 \( \|x\| \to \infty \) 时，项

\( \left\| \frac{x}{\|x\|} - \frac{a}{\|x\|} \right\| \)

趋于 1，其 \( p \) 次幂也趋于 1。对 \( p \ge 1 \)，当 \( \|x\| \) 趋于 \( +\infty \) 时，\( \|x\|^p \to +\infty \)。\( f(x) \) 的极限是两个极限的乘积。

在下一个示例中，我们使用以下技术结果。回顾，若 \( A^T = A \)，则 \( n \times n \) 矩阵为对称矩阵，其中 \( A^T \) 表示矩阵 \( A \) 的转置。

### 定义 5.3

对称矩阵 \( A \) 是正定的（resp., 半正定的），如果

\( \forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x > 0 \text{ (resp., } \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0). \)

该性质将记作 \( A > 0 \) (resp., \( A \ge 0 \))。

### 引理 5.1

对称矩阵 \( A \) 是正定的，当且仅当

\( \exists \alpha > 0, \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge \alpha \|x\|^2. \)

若 \( A > 0 \)，则逆矩阵 \( A^{-1} \) 存在。

### 证明

(<=) 若存在 \( \alpha > 0 \) 使得对所有 \( x \in \mathbb{R}^n \) 有 \( (Ax) \cdot x \ge \alpha \|x\|^2 \)，则

\( \forall x \in \mathbb{R}^n, x \neq 0, (Ax) \cdot x \ge \alpha \|x\|^2 > 0 \)

且 \( A > 0 \)。

(=>) 反之，若 \( A > 0 \)，则

\( \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge 0. \)

假设不存在 \( \alpha > 0 \) 使得

\( \forall x \in \mathbb{R}^n, (Ax) \cdot x \ge \alpha \|x\|^2. \)

那么对每个整数 \( k > 0 \)，存在 \( x_k \) 使得

\( 0 \le Ax_k \cdot x_k < \frac{1}{k} \|x_k\|^2 \Rightarrow x_k \neq 0. \)

记号 \( A \) 既用于线性映射 \( A : \mathbb{R}^m \to \mathbb{R}^m \)，也用于其关联的 \( m \times n \) 矩阵。同样，记号 \( A^T \) 既用于线性映射 \( A^T : \mathbb{R}^m \to \mathbb{R}^n \)，也用于其关联的 \( n \times m \) 矩阵。

两边除以 \( \|x_k\|^2 \) 得

\[ 0 \le A \frac{x_k}{\|x_k\|} \cdot \frac{x_k}{\|x_k\|} < \frac{1}{k} \Rightarrow \lim_{k \to \infty} A \frac{x_k}{\|x_k\|} \cdot \frac{x_k}{\|x_k\|} = 0. \]

点 \( s_k = x_k / \|x_k\| \) 属于球面 \( S = \{x \in \mathbb{R}^n : \|x\| = 1\} \)，该球面在 \( \mathbb{R}^n \) 中是紧集。由 Bolzano-Weierstrass 定理（见第 1 章，定理 4.4），\(\{s_k\}\) 存在子序列 \(\{s_{k_l}\}\) 收敛到 \( S \) 上的一点 \( s \)：

\[ \exists s, \|s\| = 1 \text{ 使得 } 0 = \lim_{l \to \infty} A s_{k_l} \cdot s_{k_l} = A s \cdot s. \]

因此，

\[ \exists s \neq 0 \text{ 使得 } As \cdot s = 0 \Longrightarrow A \not> 0. \]

这与假设 \( A > 0 \) 矛盾，从而证明了结果。要证明 \( A \) 可逆，只需验证在 \( A > 0 \) 假设下，线性映射 \( A : \mathbb{R}^n \to \mathbb{R}^n \) 是单射，即 \( Ax = 0 \) 蕴含 \( x = 0 \)。由前一结果易见，

\[ Ax = 0 \Rightarrow 0 = Ax \cdot x \ge \alpha \|x\|^2 \Rightarrow x = 0. \quad \square \]

## 示例 5.8

设 \( A > 0 \) 为 \( n \times n \) 对称矩阵。与 \( A \) 和 \( b \in \mathbb{R}^n \) 关联如下实值函数：

\[ f(x) = \frac{1}{2}(Ax) \cdot x + b \cdot x, \quad x \in \mathbb{R}^n. \]

由引理 5.1 作用于 \( A \)，存在 \( \alpha > 0 \) 使得

\[ \forall x \in \mathbb{R}^n, \quad Ax \cdot x \ge \alpha \|x\|^2 \]

且

\[ f(x) = \frac{1}{2}(Ax) \cdot x + b \cdot x \quad \Longrightarrow \quad f(x) \ge \frac{1}{2}\alpha \|x\|^2 - \|b\| \|x\|. \]

函数 \( f \) 在 \( \mathbb{R}^n \) 中具有增长性质。由于 \( f \) 是多项式，它是连续的，且因为 \( U = \mathbb{R}^n \) 是闭集，存在极小值点。\(\square\)

## 5.4 极小值点集的一些性质

回顾，在定理 5.1 的证明中，关于函数 \( f \) 相对于 \( U \) 的下确界，极小值点集 \( \text{argmin } f(U) \) 由

\[ \text{argmin } f(U) = \bigcap_{k > m} F_k, \text{ 其中 } m = \inf f(U) \text{ 且 } F_k = \{x \in U : f(x) \le k\}. \]

给出。因此，\( \text{argmin } f(U) \) 的若干性质可从 \( F_k \) 的性质中得到。

若将向量 \( v \in \mathbb{R}^n \) 视为 \( n \times 1 \) 矩阵，则乘积 \( (Ax) \cdot x \) 可改写为三个矩阵的乘积 \( x^t Ax \)，而 \( b \cdot x \) 可写为两个矩阵的乘积 \( b^t x \)。

