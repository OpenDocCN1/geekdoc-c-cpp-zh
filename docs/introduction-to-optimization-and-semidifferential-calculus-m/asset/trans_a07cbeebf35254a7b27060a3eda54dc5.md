

定理 3.7. 设 \( f : \mathbb{R}^n \to \mathbb{R} \). 若 \( d_H f(x;0) \) 在 \( x \) 处存在，则 \( f \) 在 \( x \) 处连续。此外，对于任意 \( \alpha \in (0, 1) \) 和任意 \( \epsilon > 0 \)，\(\exists \delta > 0 \) 使得 \(\forall y \in B_\delta(x)\)，\(\frac{|f(y) - f(x)|}{\|y - x\|^\alpha} < \epsilon\).

推论 1. 若 \( f : \mathbb{R}^n \to \mathbb{R} \) 在 \( x \) 处 Fréchet 可微，则 \( f \) 在 \( x \) 处连续。

证明. 若 \( d_H f(x;0) \) 存在，则 \( d_H f(x;0) = df(x;0) = 0 \). 对于所有满足 \( y \neq x \) 的 \( y \)，\(\frac{|f(y) - f(x)|}{\|y - x\|^\alpha} = \left| \frac{f\left( x + \|y - x\|^\alpha \frac{y - x}{\|y - x\|^\alpha} \right) - f(x)}{\|y - x\|^\alpha} - 0 \right|\).

由于 \( d_H f(x;0) = 0 \)，当 \( y \to x \) 时，\( t = \|y - x\|^\alpha \to 0 \) 且 \( w = \frac{y - x}{\|y - x\|^\alpha} = \|y - x\|^{1-\alpha} \frac{y - x}{\|y - x\|} \to 0 \)（当 \( y \to x \) 时）\(\Rightarrow \lim_{y \to x} \frac{f\left( x + \|y - x\|^\alpha \frac{y - x}{\|y - x\|^\alpha} \right) - f(x)}{\|y - x\|^\alpha} - d_H f(x;0) = 0 \).

因此，对于所有 \( \epsilon > 0 \)，存在 \( \delta > 0 \) 使得 \(\forall y \in B_\delta(x)\)，\(\frac{|f(y) - f(x)|}{\|y - x\|^\alpha} = \left| \frac{f\left( x + \|y - x\|^\alpha \frac{y - x}{\|y - x\|^\alpha} \right) - f(x)}{\|y - x\|^\alpha} - 0 \right| < \epsilon \).

特别地，这得出了 \( f \) 在 \( x \) 处的连续性。

将定理 3.7 与定理 3.5 进行比较很有趣，定理 3.5 说如果 \( f \) 在 \( x \) 处利普希茨\(^{30}\)，则 \( d_H f(x;0) \) 存在。

## 3.7 多元函数的均值定理

定理 3.8. 设 \( f : \mathbb{R}^n \to \mathbb{R} \)，\( x \in \mathbb{R}^n \)，且 \( v \in \mathbb{R}^n \). 若函数 \( t \mapsto g(t) \stackrel{\text{def}}{=} f(x+tv) \) 在 \( [0, 1] \) 上连续且在 \( ]0, 1[ \) 上可微，则 \(\exists \alpha \in ]0, 1[\) 使得 \( f(x+v) = f(x) + df(x + \alpha v; v) \).

证明. 只需注意到对于 \( t \in ]0, 1[ \)，\( g'(t) = df(x + tv; v) \).

确实，根据 \( g'(t) \) 在点 \( 0 = t < 1 \) 处的定义：对于足够小的 \( |s| \)，\(\frac{g(t+s) - g(t)}{s} = \frac{f(x + (t+s)v) - f(x + tv)}{s} = \frac{f((x + tv) + sv) - f(x + tv)}{s} \to df(x + tv; v)\) 当 \( s \to 0 \).

为完成证明，只需对 \( g(t) = f(x+tv) \) 应用均值定理（定理 2.4）：存在 \( \alpha \in ]0, 1[\) 使得 \( g(1) = g(0) + g'(\alpha) \).

\(^{30}\)这对应于 \( \alpha = 1 \).

以下推论（推论 1 和 2）及备注 3.7 摘自 W. RUDIN [1].

### 推论 1. 若 $f$ 在凸开集 $U \subset \mathbb{R}^n$ 上 Gateaux 可微，且

\(\exists c \ge 0 \text{ 使得 } \forall x \in U, \quad \|\nabla f(x)\| \le c,\) (3.52)

则 $f$ 在 $U$ 上是利普希茨的，

\(|f(y) - f(x)| \le c\|y - x\|, \quad \forall x, y \in U,\) (3.53)

且 $f$ 在 $U$ 上 Fréchet 可微。

证明. 根据均值定理（定理 2.4），取 $v = y - x$，存在 $\alpha = \alpha(y) \in ]0, 1[$ 使得

\(f(y) - f(x) = df(x + \alpha(y - x); y - x) = \nabla f(x + \alpha(y - x)) \cdot (y - x).\)

由柯西不等式，

\(|f(y) - f(x)| \le \|\nabla f(x + \alpha(y - x))\| \|y - x\| \le c\|y - x\|.\)

由于 $f$ 是 Gateaux 可微且利普希茨的，则根据定理 3.5 它是 Hadamard 半可微，且根据定理 3.1 它是 Fréchet 可微。

### 推论 2. 设 $f : \mathbb{R}^n \to \mathbb{R}$ 在 $\mathbb{R}^n$ 的连通开非空子集 $U$ 上 Gateaux 可微。若

\(\forall x \in U, \quad \nabla f(x) = 0,\) (3.54)

则 $f(x)$ 在 $U$ 上为常数。

证明. 由于 $U \neq \varnothing$，选取一点 $x_0 \in U$ 并定义 $U_1 = \{x \in U : f(x) = f(x_0)\}$. 按定义，$U_1 \neq \varnothing$. 令 $x \in U_1$. 由于 $U$ 是开集，存在 $r > 0$ 使得 $B_r(x) \subset U$. 对开凸集 $B_r(x)$ 取 $c = 0$ 应用推论 1，得到

\(\forall y \in B_r(x), \quad f(y) = f(x) = f(x_0).\)

故 $B_r(x) \subset U_1$. 这表明 $U_1$ 是 $\mathbb{R}^n$ 的一个开子集. 考虑关于 $U$ 的补集

\(U \backslash U_1 \stackrel{\text{def}}{=} \{x \in U : f(x) \neq f(x_0)\}.\)

对于每一点 $x_1 \in U \backslash U_1$，存在 $r > 0$ 使得 $B_r(x_1) \subset U$，且按同样的论证，对所有 $x \in B_r(x_1)$ 有 $f(x) = f(x_1) \neq f(x_0)$. 故 $B_r(x_1) \subset U \backslash U_1$ 且 $U \backslash U_1$ 是开集.

若 $U \backslash U_1 \neq \varnothing$，则 $U$ 是两个不相交开集 $U_1$ 和 $U \backslash U_1$ 的并集. 但这不可能，因为 $U$ 是连通的. 因此，$U \backslash U_1 = \varnothing$ 且 $U = U_1$.

### 备注 3.7.

H. WHITNEY [1] 给出了一个凸集 $U \subset \mathbb{R}^2$ 和一个可微函数 $f$ 的例子，使得对所有 $(x, y) \in U$ 有 $\nabla f(x, y) = 0$，但 $f(x, y)$ 在 $U$ 上不是常数。该集没有内点。

推论 1 似乎与例子 3.8 相矛盾，该例子中函数 \(f(x, y)\) 在点 \((0, 0)\) 处 Gateaux 可微，但在该点不连续。确实，函数 \(f(x, y)\) 不仅在 \((0, 0)\) 处 Gateaux 可微，而且在 \(\mathbb{R}^2\) 的每一点都 Gateaux 可微。然而，函数及其梯度在 \((0, 0)\) 周围的任何开球 \(B_\delta(0, 0)\)，\(\delta > 0\) 内都不是有界的。很容易验证，对于 \((x, y) \neq (0, 0)\)，

\(\frac{\partial f}{\partial y} = - \frac{2x^6(y-x^2)}{[(y-x^2)^2+x^8]^2}, \quad \frac{\partial f}{\partial x} = 2x^5 \frac{(y-x^2)(3y-x^2)-x^8}{[(y-x^2)^2+x^8]^2}.\)

取 \(y = x^2, x \neq 0\)，

\(\frac{\partial f}{\partial y}(x, x^2) = 0, \quad \frac{\partial f}{\partial x}(x, x^2) = - \frac{2}{x^3}\)

且当 \(x\) 趋近于 \(0\) 时，\(\nabla f(x, x^2)\) 不是有界的。

## 3.8 \(C^0\) 类和 \(C^1\) 类函数

当 \(f\) 在 \(x\) 处 Gateaux（resp. Fréchet）可微时，我们已经看到梯度可以用 \(f\) 在 \(x\) 处的偏导数表示。一般来说，逆命题不成立，因为所有方向上的方向导数存在不足以得到 Gateaux（和 Fréchet）可微性。然而，当对偏导数施加适当的连续性条件时，函数变为 Fréchet 可微，且梯度完全由偏导数确定。证明的主要结构借鉴自 W. RUDIN [1].

**定义 3.12.** 设 \(f : \mathbb{R}^n \to \mathbb{R}\)，\(U \subset \mathbb{R}^n\) 为开集，且 \(\{e_i\}_{i=1}^n\) 为 \(\mathbb{R}^n\) 的标准正交基。

- (i) 若 \(f\) 在 \(U\) 上连续，则称 \(f\) 在 \(U\) 上为 \(C^0\) 类。

- (ii) 若偏导数 \(\partial_i f(x)\)，\(1 \le i \le n\)，存在且在 \(U\) 上连续，则称 \(f\) 在 \(U\) 上为 \(C^{(1)}\) 类。

上述定义推广到向量值函数。

**定理 3.9.** 设 \(f : \mathbb{R}^n \to \mathbb{R}\) 且 \(\{e_i\}_{i=1}^n\) 为 \(\mathbb{R}^n\) 的标准正交基。

- (i) 若 \(f\) 在 \(x\) 的一个邻域上有偏导数 \(\partial_i f\)，\(i = 1, ..., n\)，且在 \(x\) 处连续，则 \(f\) 在 \(x\) 处 Fréchet 可微（因而也连续）且
  \(\forall v \in \mathbb{R}^n, \quad L(x)v = \sum_{i=1}^n df(x; e_i) v_i, \quad \nabla f(x) = \sum_{i=1}^n df(x; e_i) e_i.\)

- (ii) 若 \(f\) 在 \(\mathbb{R}^n\) 的开子集 \(U\) 上有偏导数 \(\partial_i f\)，\(i = 1, ..., n\)，且在 \(U\) 上连续，则 \(f\) 在 \(U\) 上 Fréchet 可微（因而也在 \(U\) 上连续）且对所有 \(y \in U\)，
  \(\forall v \in \mathbb{R}^n, \quad L(y)v = \sum_{i=1}^n \partial_i f(y) e_i \cdot v, \quad \nabla f(y) = \sum_{i=1}^n \partial_i f(y) e_i.\)

且映射
\[
y \mapsto \nabla f(y) : U \to \mathbb{R}^n \text{ 且 } (y, w) \mapsto df(y; w) : U \times \mathbb{R}^n \to \mathbb{R} \quad (3.55)
\]
是连续的。

### 推论 1. 若 $f$ 在开集 $U$ 上为 \(C^{(1)}\) 类，则 $f$ 在 $U$ 上 Fréchet 可微，因而也在 $U$ 上为 \(C^{(0)}\) 类。此外，\(\nabla f\) 在 $U$ 上为 \(C^{(0)}\) 类。

**定理 3.9 的证明.** (i) 只需证明 $f$ 在 $x$ 处 Fréchet 可微。连续性由定理 3.7 得出，其他性质来自 Gateaux 和 Fréchet 微分定义之后的评论。为证明 $f$ Fréchet 可微，我们证明 $f$ 是 Hadamard 半可微且 $d_H f(x; v)$ 关于 $v$ 线性，并应用定理 3.1。

$\mathbb{R}^n$ 的任意元素 $v = (v_1, ..., v_n)$ 可写为

\[
v = \sum_{i=1}^n v_i e_i.
\]

对于 $x$ 邻域 $V(x)$ 中的每个 $y$，定义线性映射

\[
v \mapsto L(y)v \stackrel{\text{def}}{=} \sum_{i=1}^n \partial_i f(y) v_i : \mathbb{R}^n \to \mathbb{R}.
\]

固定 $v \in \mathbb{R}^n$ 并考虑数列 $w_k \to v$ 和 $t_k \searrow 0$. 存在 $N$ 使得

\[
\forall k > N, \quad x + t_k w_k \in V(x).
\]

定义以下点：

\[
x_k^0 \stackrel{\text{def}}{=} x, \quad x_k^i \stackrel{\text{def}}{=} x_k^{i-1} + t_k(w_k)_i e_i, \quad 1 \le i \le n.
\]

我们想证明差商减去 $L(x)v$，

\[
q_k \stackrel{\text{def}}{=} \frac{f(x + t_k w_k) - f(x)}{t_k} - L(x)v,
\]

当 $k$ 趋于无穷大时趋于 0。该差可改写为

\[
q_k = \sum_{i=1}^n \frac{f(x_k^i) - f(x_k^{i-1})}{t_k} - \partial_i f(x) v_i.
\]

由于 $f$ 在 $V(x)$ 的每一点沿方向 $e_i$ 可微，函数 $g_i(\alpha) = f(x^{i-1} + \alpha t_k(w_k)_i e_i)$ 在 $[0, 1]$ 上连续且在 \(]0, 1[\) 上可微。根据均值定理（定理 3.8），

\[
\exists \alpha_k^i \in ]0, 1[, \quad f(x_k^i) - f(x_k^{i-1}) = df(x_k^{i-1} + \alpha_k^i t_k(w_k)_i e_i; t_k(w_k)_i e_i) = t_k(w_k)_i \partial_i f(x_k^{i-1} + \alpha_k^i t_k(w_k)_i e_i)
\]

