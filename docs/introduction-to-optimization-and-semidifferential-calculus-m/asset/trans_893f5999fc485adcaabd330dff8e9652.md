

### 定义

\[
G(t, \alpha) \stackrel{\text{def}}{=} (t, y(t, \alpha)). \quad (2.4)
\]

它是将 $\mathbb{R} \times \mathbb{R}^m$ 映射到自身的一个变换，使得

\[
G(0,0) = (0,0)
\]

其雅可比矩阵为

\[
G'(0,0) = \begin{bmatrix} 1 & 0 & \cdots & 0 \\ 0 & & & \\ \vdots & & Dg(x_0)Dg(x_0)^\top & \\ 0 & & & \end{bmatrix}.
\]

根据前面的考察，$G'(0,0)$ 是可逆的（因此是满秩的），且线性变换 $DG(0,0)$ 也是可逆的（因此是满射的）。所以，定理 1.1 的应用条件得到满足：

\[
\exists N = ]-\epsilon, \epsilon[, \epsilon > 0, \text{以及一个球 } V = B_r(0), r > 0
\]

使得 $G$ 有一个逆映射

\[
G^{-1} : G(N \times V) \to N \times V
\]

属于 $C^{(1)}$ 类，并且

\[
\forall (t, \alpha) \in N \times V, \quad G^{-1}(G(t, \alpha)) = (t, \alpha).
\]

由于

\[
G(0,0) = (0,0),
\]

则 $G(N \times V)$ 是 $(0,0)$ 的一个邻域。因此，对于所有满足 $|t| < \epsilon$ 的 $t$，

\[
\exists x(t) \in V \text{ 使得 } (t, \alpha(t)) = G^{-1}(t, 0) \text{ 且 } \alpha(0) = 0. \quad (2.5)
\]

由于 $G^{-1}$ 属于 $C^{(1)}$ 类，我们得出函数 $\alpha$ 从 $N$ 到 $\mathbb{R}^m$ 属于 $C^{(1)}$ 类。

### 定义

\[
x(t) \stackrel{\text{def}}{=} x_0 + Dg(x_0)^\top \alpha(t) + th \Rightarrow x(0) = x_0
\]

并注意 $x$ 从 $N$ 到 $\mathbb{R}^n$ 属于 $C^{(1)}$ 类。此外，

\[
x'(t) = Dg(x_0)^\top \alpha'(t) + h \Rightarrow x'(0) = Dg(x_0)^\top \alpha'(0) + h.
\]

我们还由 (2.5) 和 (2.4) 得到

\[
0 = y(t, \alpha(t)) = g(x(t)) - g(x_0) - t Dg(x_0)h
\]

这得出恒等式 (2.1)。此外，

\[
0 = \frac{d}{dt} y(t, \alpha(t)) = Dg(x(t))x'(t) - Dg(x_0)h = Dg(x(t))[Dg(x_0)^\top \alpha'(t) + h] - Dg(x_0)h = Dg(x(t))Dg(x_0)^\top \alpha'(t) + [Dg(x(t)) - Dg(x_0)]h.
\]

令 $t$ 趋于 0，我们得到

\[
0 = Dg(x_0)Dg(x_0)^\top \alpha'(0) \Rightarrow \alpha'(0) = 0 \Rightarrow x'(0) = h.
\]

## 附录 B. 习题答案

### 1 第 2 章习题

### 习题 10.1

设 \( f, g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为在点 \( a \in \mathbb{R}^n \) 处下半连续（lsc）的两个函数。证明以下函数在 \( a \) 处下半连续：

(i) \( (f+g)(x) \stackrel{\text{def}}{=} f(x) + g(x) \) 以及 (ii) \( \forall \alpha \ge 0, (\alpha f)(x) \stackrel{\text{def}}{=} \alpha f(x) \).

答. (i) 要证明

\[
\forall h \in \mathbb{R} \text{ 使得 } h < (f+g)(a) = f(a) + g(a)
\]

存在 \( a \) 的一个邻域 \( V(a) \) 使得

\[
\forall x \in V(a), \quad h < (f+g)(x) = f(x) + g(x).
\]

考虑几种情况。

若 \( f(a) < +\infty \) 且 \( g(a) < +\infty \)，由于 \( f(a) + g(a) > h \)，取

\[
h_1 = f(a) - \frac{f(a) + g(a) - h}{2} < f(a)
\]

\[
h_2 = g(a) - \frac{f(a) + g(a) - h}{2} < g(a)
\]

使得 \( h_1 + h_2 = h \)。根据 \( f \) 和 \( g \) 在 \( a \) 处下半连续的假设，

\[
\exists V_1(a) \text{ 是 } a \text{ 的邻域，使得 } \forall x \in V_1(a), f(x) > h_1
\]

\[
\exists V_2(a) \text{ 是 } a \text{ 的邻域，使得 } \forall x \in V_2(a), g(x) > h_2.
\]

但 \( V(a) = V_1(a) \cap V_2(a) \) 也是 \( a \) 的一个邻域，并且

\[
\forall x \in V(a), \quad (f+g)(x) = f(x) + g(x) > h_1 + h_2 = h.
\]

这表明 \( (f+g) \) 在 \( a \) 处下半连续。

若 \( f(a) = +\infty \) 或 \( g(a) = +\infty \)。假设 \( f(a) = +\infty \)。由于 \( g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \)，存在 \( h_1 \) 使得 \( h_1 < g(a) \)，并且由于 \( g \) 在 \( a \) 处下半连续，存在 \( V_g(a) \) 使得 \( \forall x \in V_g(a), h_1 < g(x) \)。

由于 \( h - h_1 \in \mathbb{R} \)，我们得到 \( h - h_1 < +\infty = f(a) \)。由于 \( f \) 在 \( a \) 处下半连续，存在 \( V_f(a) \) 使得 \( \forall x \in V_f(a), h - h_1 < f(x) \)。

因此，对于所有 \( x \in V_g(a) \cap V_f(a) \),

\[
h = (h - h_1) + h_1 < f(x) + g(x)
\]

且 \( f + g \) 在 \( a \) 处下半连续。

(ii) 若 \( h = 0 \)，按约定，\( (\alpha f)(x) = \alpha f(x) = 0 \) 对所有 \( x \in \mathbb{R}^n \) 成立。对于每个满足 \( h < \alpha f(a) = 0 \) 的 \( h \in \mathbb{R} \)，集合 \( V = \{x : h < \alpha f(x) = 0\} = \mathbb{R}^n \) 是 \( a \) 的一个邻域，且 \( \alpha f \) 在 \( a \) 处显然下半连续。对于 \( \alpha > 0 \)，令 \( h \in \mathbb{R} \) 使得 \( h < (\alpha f)(a) = \alpha f(a) \)。

那么 \( f(a) > h/\alpha \)。由于 \( f \) 在 \( a \) 处下半连续，存在 \( a \) 的一个邻域 \( V(a) \) 使得 \( \forall x \in V(a), h/\alpha < f(x) \Rightarrow \forall x \in V(a), h < \alpha f(x) = (\alpha f)(x) \)。

因此 \( \alpha f \) 在 \( a \) 处下半连续。

### 习题 10.2

给定 \( f : \mathbb{R}^n \to \mathbb{R} \)，证明 \( f \) 在 \( a \) 处连续当且仅当 \( f \) 在 \( a \) 处下半连续且上半连续。

答. (\(\Rightarrow\)) 根据 \( f : \mathbb{R}^n \to \mathbb{R} \) 的假设，我们有 \( f(a) \in \mathbb{R} \)。我们首先证明 \( f \) 在 \( a \) 处下半连续。令 \( h \) 使得 \( h < f(a) \)。取

\[
\varepsilon \stackrel{\text{def}}{=} \frac{f(a) - h}{2} > 0.
\]

根据连续性，存在 \( \delta > 0 \) 使得对于所有 \( x \)，若 \( \|x - a\| < \delta \)，则有 \( |f(x) - f(a)| < \varepsilon \)

\[
\Rightarrow f(a) - \varepsilon < f(x) \Rightarrow f(x) > f(a) - \varepsilon = \frac{f(a) + h}{2} > h.
\]

接下来，我们证明 \( f \) 在 \( a \) 处上半连续。对于所有满足 \( k > f(a) \) 的 \( k \)，取

\[
\varepsilon \stackrel{\text{def}}{=} \frac{k - f(a)}{2} > 0.
\]

根据连续性，存在 \( \delta > 0 \) 使得对于所有 \( x \)，若 \( \|x - a\| < \delta \)，则有 \( |f(x) - f(a)| < \varepsilon \)

\[
\Rightarrow f(x) < f(a) + \varepsilon \Rightarrow f(x) < f(a) + \varepsilon = \frac{f(a) + k}{2} < k.
\]

(\(\Leftarrow\)) 对于 \( \epsilon > 0 \)，取 \( h = f(a) - \epsilon < f(a) \) 和 \( k = f(a) + \epsilon > f(a) \)。那么，由于 \( f \) 在 \( a \) 处下半连续且上半连续，

\[
\exists V_1(a) \text{ 是 } a \text{ 的邻域，使得 } \forall x \in V_1(a), f(x) > f(a) - \epsilon
\]

\[
\exists V_2(a) \text{ 是 } a \text{ 的邻域，使得 } \forall x \in V_2(a), f(x) < f(a) + \epsilon.
\]

因此，\( V(a) = V_1(a) \cap V_2(a) \) 是 \( a \) 的一个邻域，并且

\[
\forall x \in \overline{V_1(a) \cap V_2(a)}, \, -\epsilon < f(x) - f(a) < \epsilon \implies |f(x) - f(a)| < \epsilon,
\]

这证明了 \( f \) 在 \( a \) 处的连续性。

### 习题 10.3

设 \( f : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 和 \( g : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为在 \( a \) 处下半连续的两个函数。证明函数

\[
(f \wedge g)(x) \stackrel{\text{def}}{=} \inf \{f(x), g(x)\}
\]

在 \( a \) 处下半连续。

答. 取 \( h \in \mathbb{R} \) 使得

\[
h < (f \wedge g)(a) = \inf \{f(a), g(a)\}.
\]

则 \( h < f(a) \) 且 \( h < g(a) \)。由于 \( f \) 在 \( a \) 处下半连续且 \( g \) 在 \( a \) 处下半连续，

\[
\exists V_1, \text{ 是 } a \text{ 的一个邻域，使得 } \forall x \in V_1, h < f(x)
\]

\[
\exists V_2, \text{ 是 } a \text{ 的一个邻域，使得 } \forall x \in V_2, h < g(x)
\]

并且我们得到

\[
\forall x \in V = V_1 \cap V_2, \, (f \wedge g)(x) = \inf \{f(x), g(x)\} > h.
\]

由于 \( V = V_1 \cap V_2 \) 是 \( a \) 的一个邻域，\( (f \wedge g) \) 在 \( a \) 处下半连续。

### 习题 10.4

设 \( \{f_\alpha\}_{\alpha \in A}, f_\alpha : \mathbb{R}^n \to \mathbb{R} \cup \{+\infty\} \) 为一个函数族，其中索引集 \( A \) 可能是无限的。其上包络定义为

\[
f(x) \stackrel{\text{def}}{=} \sup_{\alpha \in A} f_\alpha(x), x \in \mathbb{R}^n.
\]

如果对于每个 \( \alpha \in A \)，\( f_\alpha \) 在 \( x_0 \in \mathbb{R}^n \) 处下半连续，证明 \( f \) 在 \( x_0 \) 处下半连续。

答. 对于每个满足

\[
h < f(x_0) = \sup_{\alpha \in A} f_\alpha(x_0),
\]

的 \( h \in \mathbb{R} \)，根据上确界的定义，存在 \( \alpha_1 \in A \) 使得

\[
h < f_{\alpha_1}(x_0) \le f(x_0).
\]

但 \( f_{\alpha_1} \) 在 \( x_0 \) 处下半连续，并且存在 \( x_0 \) 的一个邻域 \( V \) 使得

\[
\forall x \in V, \ h < f_{\alpha_1}(x) \le \sup_{\alpha \in A} f_\alpha(x) = f(x) \Rightarrow f \text{ 在 } x_0 \text{ 处下半连续}.
\]

### 习题 10.5

考虑以下函数：

\[
f(x) \stackrel{\text{def}}{=} \begin{cases} 0, & \text{如果 } x \text{ 是有理数} \\ 1, & \text{如果 } x \text{ 是无理数.} \end{cases}
\]

证明 \( f \) 在每个有理数点处下半连续且不是上半连续；证明 \( f \) 在每个无理数点处上半连续且不是下半连续。

答：

设 \( \mathbb{Q} \) 为 \( \mathbb{R} \) 中的有理数集。

- (i) 在每个 \( a \in \mathbb{Q} \) 处，\( f(a) = 0 \)。令 \( h < f(a) = 0 \)。对于所有 \( y \in \mathbb{R} \)，\( f(y) \ge 0 > h \)，我们可以取 \( V(a) = \mathbb{R} \) 作为 \( a \) 的一个邻域。因此 \( f \) 在 \( \mathbb{Q} \) 的每个点处下半连续。由于无理数在 \( \mathbb{R} \) 中稠密，对于每个 \( \delta > 0 \)，\( B_\delta(a) \cap (\mathbb{R} \setminus \mathbb{Q}) \neq \varnothing \)，因此对于 \( b \in B_\delta(a) \cap (\mathbb{R} \setminus \mathbb{Q}) \)，我们有 \( |f(b) - f(a)| = 1 \)，其中 \( B_\delta(a) = ]a - \delta, a + \delta[ \)。因此，函数 \( f \) 在 \( a \) 处不连续，且由于 \( f \) 下半连续，它不是上半连续。

- (ii) 在每个 \( a \in \mathbb{R} \setminus \mathbb{Q} \) 处，\( f(a) = 1 \)。令 \( k > f(a) = 1 \)。在每个 \( y \in \mathbb{R} \) 处，\( f(y) \le 1 < k \)，我们可以取 \( V(a) = \mathbb{R} \) 作为 \( a \) 的一个邻域。因此 \( f \) 在 \( \mathbb{R} \setminus \mathbb{Q} \) 的每个点处上半连续。由于有理数在 \( \mathbb{R} \) 中稠密，对于所有 \( \delta > 0 \)，\( B_\delta(a) \cap \mathbb{Q} \neq \varnothing \)，因此对于 \( b \in B_\delta(a) \cap \mathbb{Q} \)，我们有 \( |f(b) - f(a)| = 1 \)，其中 \( B_\delta(a) = ]a - \delta, a + \delta[ \)。因此，函数 \( f \) 在 \( a \) 处不连续，且由于 \( f \) 上半连续，它不是下半连续。

### 习题 10.6

考虑一个下半连续函数 \( f : \mathbb{R}^n \to \mathbb{R} \)。在以下每种情况下，证明或给出反例。

- (i) 函数 \( f(x)^2 \) 在 \( \mathbb{R}^n \) 上是否下半连续？

- (ii) 函数 \( e^{f(x)} \) 在 \( \mathbb{R}^n \) 上是否下半连续？

- (iii) 函数 \( e^{-f(x)} \) 在 \( \mathbb{R}^n \) 上是否上半连续？

- (iv) 函数（这里 \( n = 1 \)）

\[
F(x) \stackrel{\text{def}}{=} \begin{cases} f(x), & \text{如果 } x \ge 0 \\ 0, & \text{如果 } x < 0 \end{cases}
\]

在 \( \mathbb{R} \) 上是否下半连续？

