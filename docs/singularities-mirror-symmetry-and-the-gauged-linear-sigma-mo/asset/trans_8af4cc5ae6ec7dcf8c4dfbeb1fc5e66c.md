

作为对该定义是否合理的快速检查，我们进行一个维数计算。 refined Euler 类 \( e(E, \beta) \) 位于 \( A_k(\overline{\mathfrak{M}}_{g,n}(\mathbb{P}^r, d)) \) 中，其中

\( k = \dim(\overline{\mathfrak{M}}_{g,n}(\mathbb{P}^r, d)) - \text{rank}(A) - \text{rank}(B) \)
\( = \dim(\mathfrak{Bun}_{g,n,d}) + \chi(V_s) \)
\( = 4g - 4 + n + (r+1)(1-g+d) \)
\( = (1-g)(r-3) + n + (r+1)d \)
\( =: \text{vir dim}(\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)). \)

这是 \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) 的期望维数 [14, Section 7.1.4]。更精确地说，存在 \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) 的一个开放子堆栈 \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)^\circ \)，它参数化映射 \( f: C \to \mathbb{P}^r \) 的等价类，使得 \( C \) 光滑且 \( H^1(C, f^*(\mathcal{O}_{\mathbb{P}^r}(1))) = 0 \)。在这个开放集上，\( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)^\circ \) 是光滑的，维数为 \( (1-g)(r-3) + n + (r+1)d \)。

命题 2.14. 定义 2.13 的虚基本类与 Behrend 和 Fantechi 在 [1, 3] 中定义的 \( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) 的 Gromov-Witten 理论虚基本类一致。

证明. 考虑态射

\( \phi: \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \to \mathfrak{M}_{g,n} \)

到前稳定曲线的堆栈，它忘记到 \( \mathbb{P}^r \) 的映射（但不稳定化曲线）。按照 [1, 3]，\( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \) 上的虚基本类可以通过使用相对完备阻碍理论 \( (\mathbb{R}\pi_* f^* T \mathbb{P}^r)^\vee \) 来定义（详情见 [1] 的介绍）。

该命题的关键是以下事实，该事实在 [3] 第 6 节开头有所描述。每当存在纤维积方阵：

\( Z \xrightarrow{i} X \)
\( \downarrow 0 \quad \quad \downarrow s \)
\( X \xrightarrow{0} E \)

就存在由复形

\( s|_Z(E)^\vee \to i^*\Omega_X, \)

给出的完备阻碍理论 \( F^\bullet \)，连同到余切复形 \( L_Z^\bullet \) 的自然映射（详情见 [3, Section 6]）。在这个特殊情况下，Behrend-Fantechi 的虚基本类 \( [Z, F^\bullet] \) 正是定义 1.4 中的 refined Euler 类 \( e(E, s) \)。更一般地，考虑在基堆栈 \( S \) 上图 (2.3) 的相对版本。假设 \( X \) 和 \( S \) 是光滑 Deligne-Mumford 堆栈。那么复形

\( s|_Z(E)^\vee \to i^*\Omega_{X/S}, \)

为 \( Z \) over \( X/S \) 定义了相对完备阻碍理论 \( F_S^\bullet \)。在这种情况下，虚基本类 \( [Z, F_S^\bullet] \) 同样是 refined Euler 类 \( e(E, s) \)。

另一方面，如第 2.1 节和第 2.2 节所述，图 (2.3) 的一个特例由以下给出：

\( \overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d) \xrightarrow{i} U \)
\( \downarrow 0 \quad \quad \downarrow \beta \)
\( U \xrightarrow{0} E. \)

通过态射 \(\nu: U \to \mathfrak{M}_{g,n}\)，它忘记 \(\mathcal{A}\) 的截面和线丛 \(\mathcal{L}\)，图 (2.4) 相对于 \(\mathfrak{M}_{g,n}\)。

根据上述讨论，定义 2.13 中的类等于类 \([\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d), F_{\mathfrak{M}_{g,n}^\bullet}]\)，

对于相对完备阻碍理论

(2.5) \(F_{\mathfrak{M}_{g,n}^\bullet} = \tau^* B^\vee \to \Omega_{U/\mathfrak{M}_{g,n}}.\)

在将相对完备阻碍理论 \(F_{\mathfrak{M}_{g,n}^\bullet}\) 与 \(([\mathbb{R}\pi_* f^* T \mathbb{P}^r])^\vee\) 识别后，该命题将成立。

考虑在 \(\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d)\) 上的普适曲线 \(\mathcal{C}\) 上的以下交换图，这里将其视为消失轨迹 \(Z(\beta) \subset U\)：

(2.6)
\(\begin{array}{ccccc}
\mathcal{O}_\mathcal{C} & \longrightarrow & \mathcal{V} & \longrightarrow & f^*(T\mathbb{P}^{r-1}) \\
\downarrow & & \downarrow & & \downarrow \\
\mathcal{O}_\mathcal{C} & \longrightarrow & \mathcal{A} & \longrightarrow & \mathcal{A}' \\
\downarrow & & \downarrow & & \downarrow \\
0 & \longrightarrow & \mathcal{B} & \longrightarrow & \mathcal{B}.
\end{array}\)

这里 \(f: \mathcal{C} \to \mathbb{P}^{r-1}\) 是到 \(\mathbb{P}^{r-1}\) 的普适映射，第一行是通过拉回欧拉序列得到的，

\(0 \to \mathcal{O}_{\mathbb{P}^{r-1}} \to \mathcal{O}_{\mathbb{P}^{r-1}}(1)^{\oplus r} \to T \mathbb{P}^{r-1} \to 0,\)

来自 \(\mathbb{P}^{r-1}\)。向量丛 \(\mathcal{V}\)、\(\mathcal{A}\) 和 \(\mathcal{B}\) 都是从 \(\mathfrak{Bun}_{g,n}^{r,d}\) 上的普适曲线上的相应向量丛拉回的。滥用记号，我们将用相同的字母表示它们。截面 \(\mathcal{O}_C \to \mathcal{A}\) 由标准截面定义，向量丛 \(\mathcal{A}'\) 是此映射的余核。注意所有行和列都是短正合序列。

对于给定点 \(\{C, \mathcal{L}|_C \to C, s \in \Gamma(C, \mathcal{A}|_C)\} \in U\)，相对切丛 \(T_\mathcal{V}\) 由线丛 \(\mathcal{L}|_C\) 的变形以及截面 \(s \in \Gamma(C, \mathcal{A}|_C)\) 的变形组成。前一空间由 \(R^1 \pi_*(C, \mathcal{O}_C)\) 给出，后一空间是 \(H^0(C, \mathcal{A}|_C)/\mathbb{C}\)，其中对 \(\mathbb{C}\) 的商考虑到如果两个截面仅相差一个缩放因子，则它们给出 \(U\) 的等价点。

丛 \(T_\mathcal{V}\) 可以通过将上述图的中间行下推来全局描述：

\(\mathcal{O}_U \to \tau^* A \to \mathcal{A}' \to R^1 \pi_*(\mathcal{O}_C),\)

其中 \(A' := \pi_*(\mathcal{A}')\)。这产生短正合序列

\(0 \to \text{cok}(\mathcal{O}_U \to \tau^* A) \to \mathcal{A}' \to R^1 \pi_*(\mathcal{O}_C) \to 0\)

截面 \(s\) 至缩放的变形由 \(\text{cok}(\mathcal{O}_U \to \tau^* A)\) 精确描述，我们观察到 \(T_s = A'\)。

回到 (2.5)，\(F_{\mathfrak{M}_{g,n}^\bullet}\) 现在可以表示为 \(B^\vee \to A'^\vee\)，其中映射是 \(\mathcal{A}' \to \mathcal{B}\) 的下推的对偶。因为 (2.6) 的最后一列是正合的，\(F_{\mathfrak{M}_{g,n}^\bullet}\) 等于 \(([\mathbb{R}\pi_* f^* T \mathbb{P}^r])^\vee\)，因此 \([\overline{\mathscr{M}}_{g,n}(\mathbb{P}^r, d), F_{\mathfrak{M}_{g,n}^\bullet}]\) 正是证明第一段中的虚类。

## 3. 向超曲面的稳态映射

令 \( w = w(x_0, ..., x_r) \) 为次数 \( k \) 的齐次多项式。我们假设 \( w \) 在 \( \mathbb{C}^{r+1} \) 的原点处定义一个孤立奇点，或等价地，超曲面 \( X_w = Z(w) \subset \mathbb{P}^r \) 是光滑的。在本节中，我们扩展上一节的思想，在 \( \overline{\mathcal{M}}_{g,n}(X_w, d) \) 上构造一个虚类。

与向 \( \overline{X}_w \) 的稳态映射的模空间相关的是向 \( \mathbb{P}^r \) 带 \( p \)-场的映射空间，其优势在于如第 2.1 节一样，它是向量丛截面空间。该模空间及其各种推广已出现在 [5, 13, 16] 中。

定义 3.1. [5] 给定 \( k \in \mathbb{Z}_{>0} \)，定义向 \( \mathbb{P}^r \) 带次数 \( k \) 的 \( p \)-场的稳态映射空间为位于 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \) 上的模空间，它参数化来自属 \( g \) 曲线 \( C \) 的次数 \( d \) 稳态映射 \( f: C \to \mathbb{P}^r \) 的族，连同一个截面

(3.1)
\[
p \in \Gamma(C, f^*(\mathcal{O}_{\mathbb{P}^r}(-k) \otimes \omega_C)).
\]

该模堆栈记作 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \)。

堆栈 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \) 很容易看出是一个 Deligne-Mumford 堆栈，因为 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \) 是。我们也可以将该堆栈视为表示族

\[
(\pi: C \to S, \mathcal{L} \to C, (s, p) \in \Gamma(C, \mathcal{L}^{br+1} \oplus \mathcal{L}^{\otimes -k} \otimes \omega_\pi))
\]

其中：

- (1) \(\pi\) 是属 \( g \) 前稳定曲线的平坦族；
- (2) \(\mathcal{L}\) 是 \( C \) 上的线丛，在每个纤维 \( C_s \) 上次数为 \( d \)；
- (3) 截面 \( s \in \Gamma(C, \mathcal{L}^{br+1}) \) 无处消失；
- (4) 线丛 \( \omega_{\pi/\log} \otimes \mathcal{L}^{\otimes 3} \) 是丰富的。

通过与命题 2.12 相同的推理，我们看到 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \) 是（一个开放子集的）在 \( \mathfrak{Bun}^0_{g,n,d} \) 上的截面空间。

### 3.1. 通过分辨率的平滑嵌入

我们可以重复上一节的论证，将 \( \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \) 实现为在光滑 Deligne-Mumford 堆栈上定义的向量丛截面的零点轨迹。让

\[
\begin{array}{c}
\mathcal{L} \\
\downarrow \\
\mathcal{C} \\
\downarrow \\
\pi \\
\downarrow \\
S
\end{array}
\]

成为前稳定曲线的族，连同在 \(\mathcal{C}\) 上的次数 \( d \) 线丛，通过映射 \( S \to \mathfrak{Bun}^0_{g,n,d} \) 从 \(\mathfrak{Bun}^0_{g,n,d}\) 拉回。定义纤维积

(3.2)
\[
\begin{aligned}
\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S &:= S \times_{\mathfrak{Bun}^0_{g,n,d}} \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d) \\
\overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)_S^p &:= S \times_{\mathfrak{Bun}^0_{g,n,d}} \overline{\mathcal{M}}_{g,n}(\mathbb{P}^r, d)^p \\
\overline{\mathcal{M}}_{g,n}(X_w, d)_S &:= S \times_{\mathfrak{Bun}^0_{g,n,d}} \overline{\mathcal{M}}_{g,n}(X_w, d).
\end{aligned}
\]

