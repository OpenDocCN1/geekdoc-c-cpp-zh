

确实，我们有

$$|y_{k+1}(t) - y_{\text{init}}| = \left| \int_{t_{\text{init}}}^{t} \left\{ (f(s, y_k(s)) - f(s, y_{\text{init}})) + f(s, y_{\text{init}}) \right\} \, \mathrm{d}s \right| \le \int_{t_{\text{init}}}^{t} L(s) (\mu(|y_k(s) - y_{\text{init}}|) + 1) \, \mathrm{d}s.$$

如果 $|y_k(t) - y_{\text{init}}| \le M$，对于给定的 $M > 0$，由于 $\mu$ 是递增的，则有

$$|y_{k+1}(t) - y_{\text{init}}| \le (\mu(M) + 1) \int_{t_{\text{init}}}^{T} L(s) \, \mathrm{d}s$$

对所有 $t_{\text{init}} \le t \le T$ 成立。现在我们引入 $T > 0$，使得

$$(\mu(M) + 1) \int_{t_{\text{init}}}^{T} L(s) \, \mathrm{d}s < M,$$

这是允许的，因为 $\lim_{T \to t_{\text{init}}} \int_{t_{\text{init}}}^{T} L(s) \, \mathrm{d}s = 0$。基于这一初步结果，我们注意到对于所有整数 $k, p$ 和 $t \in [t_{\text{init}}, T]$，

$$|y_{k+p}(t) - y_k(t)| \le \int_{t_{\text{init}}}^{t} L(s) \mu(|y_{k+p-1}(s) - y_{k-1}(s)|) \, \mathrm{d}s.$$

由于 $\mu$ 是单调的，我们可以说 $z_k(t) = \sup_p |y_{k+p}(t) - y_k(t)|$ 满足

$$0 \le z_k(t) \le \int_{t_{\text{init}}}^{t} L(s) \mu(z_{k-1}(s)) \, \mathrm{d}s.$$

将法图引理 [GOU 11, lemma 3.27] 应用于正函数序列 $\mu(2M) - \mu(z_k(t))$，我们可以推断 $Z(t) = \limsup_{k \to \infty} z_k(t)$ 满足

$$0 \le Z(t) \le \int_{t_{\text{init}}}^{t} L(s) \mu(Z(s)) \, \mathrm{d}s.$$

证明 [1.3] 解唯一性所用的相同推理在此适用，并使我们能够得出结论：$Z(t) = 0$ 在 $[t_{\text{init}}, T]$ 上。因此，$(y_k)_{k \in \mathbb{N}}$ 是完备空间 $C([t_{\text{init}}, T])$ 中的柯西序列。该序列在 $[t_{\text{init}}, T]$ 上具有一致收敛的极限 $y$。通过在 [1.6] 中令 $k \to \infty$，我们实际上表明 $y$ 满足 [1.3]。

## 1.1.2. 最大解的概念

重要的是要回顾，定理 1.1 仅确保 [1.1] 在初始时间 $t_{\text{init}}$ 邻域内定义的解的存在性。这是一个固有的局部结果。需要额外信息来证明解是全局定义的。关于状态变量的全局利普希茨连续函数 $f$ 的情况是 [1.1] 的解对所有时刻都定义的那些特殊情况之一。然而，在维度 $D=1$ 中，以下示例

\( y'(t) = y^2(t), \quad y(t_{\text{init}}) = y_{\text{init}} \)

表明解可以在有限时间内爆炸，即使第二成员 $f$ 是 $\mathbb{R} \times \Omega^D$ 上的 $C^1$ 类函数。在这种情况下，我们实际上有

\( y(t) = \frac{1}{1/y_{\text{init}} - (t - t_{\text{init}})} \)

因此它在 $T^* = t_{\text{init}} + 1/y_{\text{init}}$ 之后未定义。

因此，为 [1.1] 定义解需要确定包含 $t_{\text{init}}$ 的区间 $\mathscr{S}$ 以及在 $\mathscr{S}$ 上定义的函数 $y$（值在 $\Omega$ 中）。给定 [1.1] 的两个解 $(\tilde{\mathscr{S}}, \tilde{y})$ 和 $(\mathscr{S}, y)$，如果

\( \mathscr{S} \subset \tilde{\mathscr{S}} \quad \text{and} \quad \tilde{y}|_{\mathscr{S}} = y. \)

我们说 $(\tilde{\mathscr{S}}, \tilde{y})$ 是一个最大解，如果解 $(\tilde{\mathscr{S}}, \tilde{y})$ 只能由其自身扩展。

命题 1.1.-- 设 $f$ 满足定理 1.1 的假设。对于每个 $t_{\text{init}} \in I$ 和 $y_{\text{init}} \in \Omega$，存在 [1.1] 的唯一最大解 $(\tilde{\mathscr{S}}, \tilde{y})$，且 $\mathscr{S} \subset I$ 是 $\mathbb{R}$ 的一个开区间。

证明.-- [1.1] 的解集 $(\mathscr{S}, y)$ 至少包含 $\{(t_{\text{init}}, y_{\text{init}})\}$。让我们考虑两个解 $(\tilde{\mathscr{S}}, \tilde{y})$ 和 $(\mathscr{S}, y)$。特别是，$\tilde{\mathscr{S}}$ 和 $\mathscr{S}$ 是包含 $t_{\text{init}}$ 的两个区间。令 $\mathscr{J} = \tilde{\mathscr{S}} \cap \mathscr{S}$。那么，$\mathscr{J} \subset I \subset \mathbb{R}$ 也是至少包含 $t_{\text{init}}$ 的一个区间，并且我们有 $\tilde{y}(t_{\text{init}}) = y(t_{\text{init}})$。令 $\mathscr{W} = \{t \in \mathscr{J}, \tilde{y}(t) = y(t)\}$。根据定理 1.1，$\mathscr{W}$ 是包含 $t_{\text{init}}$ 的 $\mathbb{R}$ 的开集（存在微分方程的一个解，初始值为 $y(t) = \tilde{y}(t)$），它在开区间 $]t - \eta, t + \eta[$ 上唯一确定，其中 $\eta$ 取决于 $(t, y(t))$。由于 $y$ 和 $\tilde{y}$ 本身是这个问题的解，我们有对于每个 $s \in ]t - \eta, t + \eta[$，$y(s) = \tilde{y}(s)$...

3 对于 $y_{\text{init}} > 0$（分别 $y_{\text{init}} < 0$），该公式仅对 $t < T^*$（分别 $t > T^*$）有意义。

然而，$\mathscr{W}$ 也由函数 $\bar{y}$ 和 $y$ 的连续性在 $\mathscr{J}$ 中是闭集：如果 $(t_n)_{n \in \mathbb{N}}$ 是 $\mathscr{W}$ 元素的一个序列，趋于 $t \in \mathscr{J}$，则 $\bar{y}(t) = y(t)$ 且 $t \in \mathscr{W}$（我们也可以注意到，$\mathscr{W}$ 是连续函数 $y - \bar{y}$ 的闭集 $\{0\}$ 的原像）。由此，根据 $\mathbb{R}$ 连通集的刻画，$\mathscr{W} = \mathscr{J}$。我们定义 $\mathscr{Y}$ 为可以定义 [1.1] 解的所有区间的并集。对于 $t \in \mathscr{Y}$，存在 [1.1] 在 $s=t$ 邻域内定义的唯一解 $s \mapsto y(s)$；因此我们定义 $\bar{y}(t) = y(t)$。按构造，$(\mathscr{Y}, \bar{y})$ 是 [1.1] 的最大解。

我们引入集合

$\mathscr{A} = \{T > 0, \text{ such that there exists a solution } y_T \text{ of } [1.1] \text{ which satisfies } y_T(t_{\text{init}}) = y_{\text{init}} \text{ and is defined on } [t_{\text{init}}, t_{\text{init}} + T] \subset I \}.$

根据定理 1.1，$\mathscr{A}$ 非空。我们定义

$T^* = \sup \mathscr{A} = \sup \mathscr{W}.$

设 $T, T' \in \mathscr{A}$ 且 $T' < T^*$。根据与点 $(t_{\text{init}}, y_{\text{init}})$ 关联的微分方程解的唯一性，可知 $([t_{\text{init}}, t_{\text{init}} + T], y_T)$ 扩展了 $([t_{\text{init}}, t_{\text{init}} + T'], y_{T'})$；特别是，$\mathscr{A}$ 是一个区间。设 $t_{\text{init}} < t < t_{\text{init}} + T^*$。那么，存在 $T \in \mathscr{A}$，使得 $t < T + t_{\text{init}} < T^* + t_{\text{init}}$ 且 $y_T$ 是在 $[t_{\text{init}}, t_{\text{init}} + T]$ 上定义的 [1.1] 的唯一解。因此，我们得出结论：存在与 $(t_{\text{init}}, y_{\text{init}})$ 关联且在区间 $[t_{\text{init}}, t_{\text{init}} + T^*]$ 上定义的 [1.1] 的唯一解，该区间是 $[t_{\text{init}}, +\infty[ \cap I$ 的一个开集。最后，如果 $T^*$ 是 $\mathscr{A}$ 的一个有限元素，则 $(T^*, \bar{y}(T^*)) \in I \times \Omega$ 且定理 1.1 将解扩展到 $T^*$ 之外。我们得出结论：$\mathscr{A}$ 是一个开区间。

注释.-- 一个允许我们估计解的重要特殊情况是存在“静止点”。确实，如果对于每个 $t \in I$ 都有 $f(t, x_0) = 0$，那么常函数 $t \mapsto x_0$ 是 [1.1] 的一个解，其中 $y_{\text{init}} = x_0$ 是初始数据（对于任何初始时间 $t_{\text{init}}$）。唯一性意味着 [1.1] 的其他任何解都不能通过 $x_0$。

设 $(\mathscr{Y}, \bar{y})$ 为 [1.1] 的最大解。我们可以写 $\mathscr{A} = ]T_*, T^*[$。如果 $T^*$ 有限，我们称相关集合为右端

$\omega^* = \{b \in \Omega \text{ such that there exists a sequence } (t_n)_{n \in \mathbb{N}} \text{ satisfying } t_n \in I, \lim_{n \to \infty} t_n = T^* \text{ and } \lim_{n \to \infty} y(t_n) = b \}.$

然后我们将 $\mathscr{A}$ 与问题 [1.1] 的数据定义集 $I$ 进行比较。

