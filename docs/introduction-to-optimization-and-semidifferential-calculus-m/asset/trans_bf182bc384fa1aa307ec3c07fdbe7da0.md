
由于 \( z \in (C^*)^* \) 且 \( (x_0 - z) \in C^* \),

\( (x_0 - z) \cdot z \ge 0 \Rightarrow \|x_0 - z\|^2 \le 0 \Rightarrow z = x_0 \in C. \) (5.18)

因此，\( (C^*)^* \subset C \)，这完成了 (i) 第一部分的证明。

最后，由定理 5.4 中 (5.10) 的最后一个恒等式，\( (\mathbb{R}^+ \text{co } U)^* = U^* \)，并且由于 \( \overline{\mathbb{R}^+ \text{co } U} \) 是 \( \mathbb{R}^n \) 中的一个闭凸锥，\( (U^*)^* = ((\overline{\mathbb{R}^+ \text{co } U})^*)^* = \overline{\mathbb{R}^+ \text{co } U} \)。

(ii) 这是 (i) 的推论，因为 \( (U_1^*)^* \supset U_1, (U_2^*)^* = U_2 \)，并且

\( U_1 \subset U_2 \Rightarrow U_2^* \subset U_1^* \Rightarrow U_1 \subset (U_1^*)^* \subset (U_2^*)^* = U_2 \Rightarrow U_1 \subset U_2. \) (5.19)

根据定理 5.4(i)。

作为对偶锥之前定理的一个应用，考虑由一个线性等式或不等式约束指定的集合 \( U \)。

### 定理 5.6。

- (i) 如果 \( S \) 是 \( \mathbb{R}^n \) 的一个线性子空间，则 \( S^* = S^\perp \)，其中

\( S^\perp = \{h \in \mathbb{R}^n : h \cdot x = 0, \forall x \in S\}.\) (5.20)

- (ii) 给定 \( a \in \mathbb{R}^n \)，考虑 \( \mathbb{R}^n \) 中的凸锥

\( U_1 = \{x \in \mathbb{R}^n : a \cdot x = 0\}, U_2 = \{x \in \mathbb{R}^n : a \cdot x \ge 0\}, U_3 = \{x \in \mathbb{R}^n : a \cdot x > 0\}.\) (5.21)

对偶锥由以下给出

\( U_1^* = \{\lambda a : \lambda \in \mathbb{R}\}, U_2^* = \{\lambda a : \lambda \ge 0\}, U_3^* = \begin{cases} U_2^*, & \text{if } a \neq 0 \\ \mathbb{R}^n, & \text{if } a = 0 \end{cases} \) (5.22)

（根据定义，它们是 \( \mathbb{R}^n \) 中的闭凸锥）。

证明。(i) 按 \( S^* \) 的定义，\( S^\perp \subset S^* \)。对所有 \( h \in S^* \),

\( h \cdot x \ge 0, \quad \forall x \in S. \)

由于 \( S \) 是线性子空间，\( -x \in S \) 且

\( -(h \cdot x) = h \cdot (-x) \ge 0, \quad \forall x \in S. \)

通过结合这两个不等式，我们得到

\( h \cdot x = 0, \quad \forall x \in S \quad \Rightarrow \quad h \in S^\perp \quad \Rightarrow \quad S^\perp = S^*. \)

(ii) 对于 \( U_1 \)，根据 (i) 我们有 \( U_1^* = U_1^\perp \)，因为 \( U_1 \) 是线性子空间。引入线性映射 \( x \mapsto Ax = a \cdot x : \mathbb{R}^n \to \mathbb{R} \)。注意 \( U_1 = \text{Ker } A \)，并且根据定理 5.2，

\( U_1^\perp = [\text{Ker } A]^\perp = \text{Im } A^\top. \)

这里，转置映射 \( A^\top : \mathbb{R} \to \mathbb{R}^n \) 很容易表征：

\(\forall x \in \mathbb{R}^n, \forall \lambda \in \mathbb{R}, \quad A^\top \lambda \cdot x = \lambda A x = \lambda(a \cdot x) = (\lambda a) \cdot x \Rightarrow A^\top \lambda = \lambda a \Rightarrow \text{Im } A^\top = \{ \lambda a : \lambda \in \mathbb{R} \}.\)

对于 \( U_2 \)，观察到 \( U_1 \subset U_2 \) 并且根据定理 5.4(i)，\( U_2^* \subset U_1^* = \{ \lambda a : \lambda \in \mathbb{R} \} \)。如果 \( a = 0 \)，则 \( U_2^* = \{0\} \)。如果 \( a \neq 0 \)，则对所有 \( h \in U_2^* \)，存在 \( \lambda \in \mathbb{R} \) 使得 \( h = \lambda a \) 且

\(h \cdot x = (\lambda a) \cdot x = \lambda(a \cdot x) \ge 0, \quad \forall x \in U_2.\)

特别是，由于 \( 0 \neq a \in U_2 \)，取 \( x = a \)，我们有 \( \lambda \|a\|^2 \ge 0 \)，因此 \( \lambda \ge 0 \)。反之，如果 \( h = \lambda a \) 对于 \( \lambda \ge 0 \)

\(\forall x \text{ such that } a \cdot x \ge 0\)

并且我们有

\((\lambda a) \cdot x = \lambda(a \cdot x) \ge 0 \Rightarrow \lambda a \in U_2^*.\)

对于 \( U_3 \)，我们有两种情况：

\(a = 0 \Rightarrow U_3 = \varnothing \Rightarrow U_3^* = \mathbb{R}^n\)

或

\(a \neq 0 \Rightarrow \overline{U_3} = U_2 \Rightarrow U_3^* = (\overline{U_3})^* = U_2^*.\)

因此，结果根据定理 5.4(ii) 得出。

## 6 对于任意集合 U 的必要最优性条件

### 6.1 必要最优性条件

我们现在转向对任意集合 \( U \) 中局部最小化点 \( x \in U \) 的表征，该集合将在点 \( x \) 处由布利冈锥 \( T_U(x) \) 近似。我们分两步进行：首先考虑阿达马尔半可微目标函数，然后考虑一般函数。

### 6.1.1 阿达马尔半可微目标函数

现在看到布利冈锥 \( T_U(x) \) 与目标函数 \( f \) 的阿达马尔半微分 \( d_H f(x; v) \) 在 \( f \) 在 \( U \) 上的局部最小化点 \( x \) 的上下文中具有自然的互补性，这非常引人注目。

**定理 6.1.** 设 \(\varnothing \neq U \subset \mathbb{R}^n, f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{且 } x \in U \cap \text{dom } f \text{ 是 } f \text{ 关于 } U \text{ 的一个局部最小化点}.\)

- (i) 如果 \( f \) 在 \( x \) 处是阿达马尔半可微的，则

\(\forall h \in T_U(x), \quad d_H f(x; h) \ge 0 \quad (6.1)\)

或者，等价地，

\(T_U(x) \subset C_f(x) \stackrel{\text{def}}{=} \{ h \in \mathbb{R}^n : \underline{d}_H f(x; h) \ge 0 \}. \quad (6.2)\)

- (ii) 如果 \( f \) 在 \( x \) 处是弗雷歇（阿达马尔）可微的，则

\(\forall h \in T_U(x), \quad \nabla f(x) \cdot h \ge 0,\)

或者，等价地，

\(T_U(x) \subset C_f(x) = \{h \in \mathbb{R}^n : \nabla f(x) \cdot h \ge 0\}.\)

如果 \( x \in \text{int } U \)，则 \( T_U(x) = \mathbb{R}^n \) 且条件 (6.4) 简化为

\(\nabla f(x) = 0.\)

锥 \( T_U(x) \) 可以被 \( C_U(x) \)、\( T_U^b(x) \) 或 \( D_U(x) \) 替代。一般来说，它们会产生较弱的必要最优性条件。

**注释 6.1.** 由于 \( T_U(x) \)、\( C_U(x) \)、\( T_U^b(x) \) 和 \( D_U(x) \) 是 \( \mathbb{R}^n \) 中的锥，集合 \( C_f(x) \) 也是 \( \mathbb{R}^n \) 中的一个锥。我们将在 6.2 节和第 5 章中看到如何使用对偶锥的概念来获得拉格朗日乘数定理和卡鲁什-库恩-塔克定理，以及同时等式和不等式约束的混合情况。

**定理 6.1 的证明.** (i) 设 \( h \in T_U(x) \)。根据定义 4.1，存在序列 \(\{t_n > 0\}\)，当 \( n \to \infty \) 时 \( t_n \searrow 0 \)，以及 \(\{x_n\} \subset U\)，使得

\(\lim_{n \to \infty} \frac{x_n - x}{t_n} = h.\)

由于 \( x \) 是 \( f \) 在 \( U \) 上的局部最小化点，存在 \( x \) 的一个邻域，因此存在半径 \( \eta > 0 \) 的球 \( B_\eta(x) \)，使得

\(\forall y \in U \cap B_\eta(x), \quad f(y) \ge f(x).\)

由于 \( x_n \) 收敛到 \( x \)，存在 \( N > 0 \) 使得

\(\forall n \ge N, \quad x_n \in U \cap B_\eta(x) \quad \Rightarrow \quad \forall n \ge N, \quad f(x_n) \ge f(x).\)

但是

\(\frac{f(x + t_n \frac{x_n - x}{t_n}) - f(x)}{t_n} = \frac{f(x_n) - f(x)}{t_n} \ge 0\)

并且由于 \( (x_n - x)/t_n \to h \) 当 \( t_n \searrow 0 \) 且 \( d_H f(x; h) \) 存在，我们得到

\(d_H f(x; h) = \lim_{n \to \infty} \frac{f(x + t_n \frac{x_n - x}{t_n}) - f(x)}{t_n} \ge 0.\)

- (ii) 根据第 3 章定理 3.1 的等价性，弗雷歇可微函数是阿达马尔可微的。

最后，考虑到 \( C_U(x) \subset T_U^b(x) \subset T_U(x) \) 且 \( D_U(x) \subset C_U^b(x) \subset T_U(x) \)（参见 4.3 节），锥 \( T_U(x) \) 可以在定理 6.1 中被 \( C_U(x) \)、\( T_U^b(x) \) 或 \( D_U(x) \) 替代，以产生较弱的必要最优性条件。

### 6.1.2 一般目标函数

**定理 6.2.** 设 \(\emptyset \neq U \subset \mathbb{R}^n, f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{且 } x \in U \cap \text{dom } f \text{ 是 } f \text{ 关于 } U \text{ 的一个局部最小化点}.\)

- (i) 如果 \( x \) 不是 \( U \) 的孤立点，则

\(\forall h \in T_U(x), \quad \overline{d}_H f(x; h) \ge 0 \tag{6.6}\)

或者，等价地，

\(T_U(x) \subset C_f(x) \stackrel{\text{def}}{=} \{h \in \mathbb{R}^n : \overline{d}_H f(x; h) \ge 0\}. \tag{6.7}\)

- (ii) 如果 \( f \) 在 \( x \in \text{int } (\text{dom } f) \) 处是利普希茨的，则

\(\forall h \in T_U(x), \quad \overline{d}_C f(x; h) \ge \overline{d}_H f(x; h) \ge 0. \tag{6.8}\)

- (iii) 如果 \( f \) 是半凸的且 \( x \in \text{int } (\text{dom } f) \)，则

\(\forall h \in T_U(x), \quad \overline{d}_C f(x; h) = d_H f(x; h) \ge 0. \tag{6.9}\)

锥 \( T_U(x) \) 可以被 \( C_U(x) \)、\( T_U^0(x) \) 或 \( D_U(x) \) 替代。一般来说，它们会产生较弱的必要最优性条件。

**注释 6.2.** 一般来说，对于 \( x \in U \cap \text{dom } f \) 和 \( y \in U \),

\(\overline{d}_H f(x; y - x) \le \underline{d} f(x; y - x) \le \overline{d} f(x; y - x) \le \overline{d}_H f(x; y - x).\)

当 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\}, \text{dom } f \neq \emptyset \) 是凸函数时，有两种情况。如果 \( x \in \text{int } (\text{dom } f) \)，我们从定理 6.2 的部分 (ii) 得到，

\(\underline{d} f(x; y - x) = \overline{d}_H f(x; y - x) = \overline{d}_H f(x; y - x) \ge 0.\)

因此，根据定理 3.5 的蕴含 (ii) \(\Rightarrow\) (i)，我们的必要最优性条件也是充分的。然而，对于所有 \( x \in \partial(\text{dom } f) \cap \text{dom } f \)，我们有

\(\overline{d}_H f(x; y - x) = +\infty > 0,\)

因此，定理 6.2 部分 (i) 的条件由 \( U \cap \partial(\text{dom } f) \cap \text{dom } f \) 的所有点验证，但它们不一定都是最小化点。部分 (i) 的条件确实是必要的，但不总是充分的。其背后的解释是，通过使用点 \( x \) 处 \( U \) 的局部近似 \( T_U(x) \)，无法要求与半微分一样多。有必要从 \(\overline{d}_H f(x; y - x)\) 到 \(\overline{d}_H f(x; y - x)\)，如定理证明所示。

**定理 6.2 的证明.** (i) 注意，如果 \( x \) 是 \( U \) 的孤立点，则 \( T_U(x) \) 将是 \(\{0\}\)。设 \( h \in T_U(x) \)。根据定义 4.1，存在序列 \(\{t_n > 0\}, t_n \searrow 0\) 当 \( n \to \infty \)，以及 \(\{x_n\} \subset U\)，使得

\(\lim_{n \to \infty} \frac{x_n - x}{t_n} = h.\)
