
参见 [29, 第 3.3.4 节, B]。令 \(\nu_n := v \cdot e_n\) 且 \(\nu_n := \nu_B \cdot e_n\)。注意到
\[
\nu_n \circ \phi_\pm = (\nu_B \circ \phi_\pm)\cdot e_n = \frac{\phi_\pm \cdot e_n}{r} = \pm \frac{g}{r}.
\]

若 \(U_k = \pi_n[U(0,1-2^{-k})]\)，则映射 \(\phi_\pm \mid U_k\) 是 Lipschitz 的，且 \(U = \bigcup_{k=1}^\infty U_k\)。因此，对每个 \(U_k\) 应用 [29, 第 3.3.4 节, B]，我们得到
\[
\int_{(\partial B)_\pm} \nu_n \nu_n\, d\mathcal{H}^{n-1} = \int_U ((\nu_n \nu_n)\circ \phi_\pm) J\, d\mathcal{E}^n = \pm \int_U \nu_n[u,\pm g(u)]\, du.
\]

现在，Fubini 定理和微积分基本定理蕴含
\[
\begin{aligned}
\int_B \nu_n \nu_n(x)\, dx
&= \int_U \left( \int_{-g(u)}^{g(u)} \frac{d}{dt}\nu_n(u,t)\, dt \right) du \\
&= \int_U \nu_n[u,g(u)]\, du - \int_U \nu_n[u,-g(u)]\, du \\
&= \int_{(\partial B)_+} \nu_n \nu_n\, d\mathcal{H}^{n-1}
 + \int_{(\partial B)_-} \nu_n \nu_n\, d\mathcal{H}^{n-1} \\
&= \int_{\partial B} \nu_n \nu_n\, d\mathcal{H}^{n-1},
\end{aligned}
\]

因为边界 \(\partial B\) 与 \((\partial B)_+ \cup (\partial B)_-\) 相差一个 \(\mathcal{H}^{n-1}\) 可忽略集。命题由对称性得出。\(\square\)

## 2.2. 二进划分

一个划分是有限（可能为空）的族
\[
P := \{(E_1,x_1),\ldots,(E_p,x_p)\}
\]
其中 \(\{E_1,\ldots,E_p\}\) 是 \(\mathbb{R}^n\) 的互不重叠子集族，使得对 \(i=1,\ldots,p\) 有 \(x_i \in E_i\)。\(P\) 的体是并集 \([P] := \bigcup_{i=1}^p E_i\)，若 \([P] \subset A\)，则称 \(P\) 是集合 \(A \subset \mathbb{R}^n\) 中的划分。给定集合 \(E \subset \mathbb{R}^n\) 和 \(\delta : E \to \mathbb{R}_+\)，若对 \(i=1,\ldots,p\) 有 \(x_i \in E\) 且 \(d(E_i) < \delta(x_i)\)，则称 \(P\) 是 \(\delta\)-精细的。当每个集合 \(E_i\) 都是二进立方体时，\(P\) 称为二进划分。

若二进立方体 \(A\) 和 \(B\) 重叠，则或者 \(A \subset B\)，或者 \(B \subset A\)。因此，每个二进立方体族 \(\mathcal{E}\) 都有一个互不重叠的子族 \(\mathcal{Q}\)，使得 \(\bigcup \mathcal{Q} = \bigcup \mathcal{E}\)。若 \(d(A)=d(B)\) 且 \(A \cap B \neq \emptyset\)，则称二进立方体 \(A\) 和 \(B\) 相邻。每个二进立方体都与 \(3^n\) 个二进立方体相邻，包括它自身。回顾对整数 \(k\)，所有 \(k\)-立方体构成的族记为 \(\mathcal{D}_k\)。

给定 \(\mathbb{R}^n\) 的子集族 \(\mathcal{E}\) 和 \(x \in \mathbb{R}^n\)，我们令
\[
\mathfrak{S}(x,\mathcal{E}) := \{E \in \mathcal{E} : x \in E\}.
\]

对每个 \(x \in \mathbb{R}^n\) 和每个 \(k \in \mathbb{Z}\)，集合 \(\mathfrak{S}(x,\mathcal{D}_k)\) 至多由 \(2^n\) 个 \(k\)-立方体组成，且 \(x\) 属于 \(\bigcup \mathfrak{S}(x,\mathcal{D}_k)\) 的内部。\(E \subset \mathbb{R}^n\) 的星覆盖是二进立方体族 \(\mathbf{Q}\)，使得对每个 \(x \in E\)，存在 \(k_x \in \mathbb{Z}\) 满足 \(\mathbf{St}(x, \mathbf{D}_{k_x}) \subset \mathbf{Q}\)；在这种情况下

![](img/36b4c32b0578ddea9d7da17b31ad6c87_37_0.png)

因此，紧集 \(K \subset \mathbb{R}^n\) 的星覆盖 \(\mathbf{Q}\) 具有有限互不重叠的子覆盖。

### 引理 2.2.1.

设 $\delta$ 是定义在集合 $E \subset \mathbb{R}^n$ 上的正函数，并设 $0 \leq \varepsilon \leq n$。给定 $\varepsilon > 0$，集合 $E$ 具有满足下列条件的星覆盖 $\mathbf{C}$：

- (1) 对每个 $C \in \mathbf{C}$，存在 $x_C \in C \cap E$，使得 $d(C)\langle x_C \rangle < \delta(x_C)$；
- (2) $\sum_{C \in \mathbf{C}} \mathrm{d}(C)^{\iota} \leq \kappa \left[ \mathfrak{H}^{\iota}(E) + \varepsilon \right]$，其中 $\kappa := \kappa(n) > 0$。

证明。为避免平凡情形，假设 $E \neq \emptyset$。记 $\mathbf{B}$ 为满足条件 (1) 的所有二进立方体 $C$ 构成的族。对 $k \in \mathbb{N}$ 和 $x \in \mathbb{R}^n$，令

![](img/36b4c32b0578ddea9d7da17b31ad6c87_37_1.png)

显然，$\{ B_k \}$ 是一个递增序列。此外，$E \subset \bigcup_{k=1}^{\infty} B_k$，因为

![](img/36b4c32b0578ddea9d7da17b31ad6c87_37_2.png)

断言。对每个 $k \in \mathbb{N}$，$\mathbb{R}^n - B_k = \text{int}( \mathbf{D}_{\geq k} - \mathbf{B} )$。特别地，每个 $B_k$ 是 Borel 集。

证明。若 $x \notin B_k$，则某个 $C_x \in \mathbf{St}(x, \mathbf{D}_{\geq k})$ 不属于 $\mathbf{B}$。因此 $x \in C_x$ 且 $C_x \in \mathbf{B}$。于是 $x \in \text{int}( \mathbf{D}_{\geq k} - \mathbf{B} )$。反之，若 $x \in \text{int}( \mathbf{D}_{\geq k} - \mathbf{B} )$，则对某个 $D_x \in \mathbf{D}_{\geq k} - \mathbf{B}$ 有 $x \in D_x$。因此 $\mathbf{St}(x, \mathbf{D}_{\geq k}) \not\subset \mathbf{B}$，这意味着 $x \notin B_k$。

若 $E_1 := E \cap B_1$，且对 $k = 2, 3, \dots$ 有 $E_k := E \cap ( B_k - B_{k-1} )$，则

![](img/36b4c32b0578ddea9d7da17b31ad6c87_37_3.png)

选取 $E_k \neq \emptyset$。由命题 1.4.4，存在 $E_k$ 的覆盖 $\mathbf{Q}_k \subset \mathbf{D}_{\geq k}$，使得对每个 $Q \in \mathbf{Q}_k$ 有 $E_k \cap Q \neq \emptyset$，且

现在 $\mathcal{C}_k \subset \mathcal{D}_{\ge k}$ 且 $E_k \subset B_k$。由于每个 $C \in \mathcal{C}_k$ 与 $E_k$ 相交，$B_k$ 的定义蕴含 $C \in \mathcal{B}$。因此 $\mathcal{C}_k \subset \mathcal{B}$，我们可以看到族 $\mathcal{E} := \bigcup_{k=1}^\infty \mathcal{C}_k$ 是 $E$ 的星覆盖且满足条件 (1)。令 $\kappa := 3^n \beta'$，我们得到
\[
\sum_{C \in \mathcal{E}} d(C)^t \le \sum_{k=1}^\infty \sum_{C \in \mathcal{C}_k} d(C)^t \le \kappa \sum_{k=1}^\infty [3^t \kappa(E_k) + \epsilon 2^{-k}] = \kappa [3^t \kappa(E) + \epsilon].
\]

### 命题 2.2.2.

设 $\mathcal{E}$ 是二进图形 $A$ 的互不相交子集族，且对每个 $E \in \mathcal{E}$ 选取实数 $0 \le t_E \le n$ 和 $\epsilon_E > 0$。给定 $\delta : A \to \mathbb{R}_+$，存在一个 $\delta$-精细的二进划分
\[
P := \{(C_1, x_1), \dots, (C_p, x_p)\}
\]
使得 $[P] = A$，且固定 $\kappa = \kappa(n) > 0$，不等式
\[
\sum_{x_i \in E} d(C_i)^t \le \sum_{C \in \mathcal{E}} d(C)^t \le \kappa [3^t \kappa(E) + \epsilon_E]
\]
对每个 $E \in \mathcal{E}$ 成立。

证明。存在 $k \in \mathbb{N}$，使得 $A$ 是 $k$-立方体的并。扩大 $\mathcal{E}$ 并减小 $\delta$，我们可以假设 $\bigcup \mathcal{E} = A$，且对每个 $x \in A$ 有 $\delta(x) < 2^{-k}\sqrt{n}$。根据引理 2.2.1，令 $\mathcal{C}_E$ 为与 $\delta_E := \delta | E$、$t_E$ 和 $\epsilon_E$ 相关联的 $E \in \mathcal{E}$ 的星覆盖。对每个 $C \in \mathcal{C}_E$，选取 $x_C \in E \cap C$，使得 $d(C) < \delta_E(x_C)$。由于 \(\mathfrak{E} := \bigcup_{E \in \mathcal{E}} \mathcal{C}_E\) 是紧集 $A$ 的星覆盖，在 \(\mathfrak{E}\) 中存在互不重叠的立方体 $C_1, \dots, C_p$，使得 $A \subset \bigcup_{i=1}^p C_i$。因此
\[
P := \{(C_i, x_{C_i}) : [C_i \cap A] > 0\}
\]
是一个 $\delta$-精细的二进划分，且 $A \subset [P]$。由于我们对 $\delta$ 的假设蕴含只要 $[C_i \cap A] > 0$ 就有 $C_i \subset A$，因此我们得到 $[P] = A$。由于 $\mathcal{E}$ 是不相交族，对每个 $E \in \mathcal{E}$ 有 $\{C_i : x_{C_i} \in E\} \subset \mathcal{C}_E$。因此，取与引理 2.2.1 相同的 $\kappa$，不等式
\[
\sum_{x_C \in E} d(C)^t \le \sum_{C \in \mathcal{E}} d(C)^t \le \kappa [3^t \kappa(E) + \epsilon_E]
\]
对每个 $E \in \mathcal{E}$ 成立。

### 注记 2.2.3.

引理 2.2.1 和命题 2.2.2 归功于 W.B. Jurkat [42, 第 4 节]。经典 Cousin 引理 [17] 或 [51, 引理 2.6.1]，以及 E.J. Howard [41, 引理 5] 得到的推广，都是命题 2.2.2 的直接推论。

## 2.3. 容许映射

**定义 2.3.1.** 设 $E \subset \mathbb{R}^n$ 为任意集合。若存在数 $0 \le s_k < 1$，以及互不相交、可能为空的集合 $E_k \subset E$，使得 $\phi$ 在 $E \setminus \bigcup_{k=1}^{\infty} E_k$ 中逐点 Lipschitz，且对 $k = 1, 2, \ldots,$ 下列条件成立，则称映射 $\phi : E \to \mathbb{R}^m$ 为*容许的*：

- (i) $E_k$ 是 $\mathcal{G}^{n-1+s_k}$ $\sigma$-有限的，且对每个 $x \in E_k$ 有 $\mathcal{H}_{s_k}\phi(x) < \infty$；
- (ii) $\mathcal{H}^{n-1+s_k}(E_k) > 0$ 蕴含对每个 $x \in E_k$ 有 $\mathcal{H}_{s_k}\phi(x) = 0$。

从集合 $E$ 到 $\mathbb{R}^m$ 的所有容许映射构成的族记为 $\mathrm{Adm}(E;\mathbb{R}^m)$，我们将 $\mathrm{Adm}(E)$ 写作 $\mathrm{Adm}(E;\mathbb{R})$ 的简写。

注意，在定义 2.3.1 中，对例外集 $E_k$ 没有施加*任何拓扑限制*。

**注记 2.3.2.** 若 $\mathcal{H}^{n-1+s_k}(E_k) = \infty$，则 $E_k = \bigcup_{j\in\mathbb{N}} E_{k,j}$，其中 $E_{k,j}$ 是满足 $\mathcal{H}^{n-1+s_k}(E_{k,j}) < \infty$ 的互不相交集合。因此，将每个满足 $\mathcal{H}^{n-1+s_k}(E_k) = \infty$ 的对 $(E_k, s_k)$ 用集合 $\{(E_{k,j}, s_k) : j \in \mathbb{N}\}$ 替换，定义 2.3.1 的条件 (i) 可以用下列条件替换：

- (i*) $\mathcal{H}^{n-1+s_k}(E_k) < \infty$，且对每个 $x \in E_k$ 有 $\mathcal{H}_{s_k}\phi(x) < \infty$。

这一观察将简化以后的论证。

**注记 2.3.3.** 设 $E \subset \mathbb{R}^n$ 且 $\phi \in \mathrm{Adm}(E;\mathbb{R}^m)$。则对所有 $x \in E$ 有 $\mathcal{H}_0\phi(x) < \infty$，且对所有 $x \in E \setminus T$ 有 $\mathcal{H}_0\phi(x) = 0$，其中 $T \subset E$ 是 $\mathcal{H}^{n-1}$ 可忽略的。因此 $\phi$ 在 $E$ 中局部有界，且在 $E-T$ 中连续。于是，若 $E$ 是 $\mathcal{H}^{n-1}$ 可测的，则 $\phi$ 也是；若 $E$ 是紧的，则 $\phi$ 是有界的。由于每个集合 $E_k$ 是可忽略的，Stepanoff 定理蕴含 $\phi$ 在几乎所有 $x \in \mathrm{int}\,E$ 处可微。对每个 $B \subset A$，限制 $\phi|_B$ 属于 $\mathrm{Adm}(B;\mathbb{R}^m)$。

**注记 2.3.4.** 一个常见的映射 $\phi : E \to \mathbb{R}^m$ 在 $E$ 中局部有界，在 $\mathcal{H}^{n-1}$ 可忽略集 $T \subset E$ 外连续，且在 $\mathcal{H}^{n-1}$ $\sigma$-有限集 $S \subset E$ 外逐点 Lipschitz [53, 定理 2.9]。令 $s_k := 0$（$k = 1, 2, \ldots,$），
$$E_1 := T, \quad E_2 := S - T, \quad \text{and} \quad E_k = \emptyset$$
对 $k = 3, 4, \ldots,$ 成立，我们看到 $\phi$ 是容许的。由于局部有界和逐点 Lipschitz 是由 Hölder 常数所表示的尺度中的极端点，考虑容许映射是自然的。

**命题 2.3.5.** 设 $E \subset \mathbb{R}^n$。在逐点加法和乘法下，$\mathrm{Adm}(E)$ 是交换环，且 $\mathrm{Adm}(A;\mathbb{R}^m)$ 是 $\mathrm{Adm}(E)$ 上的模。
