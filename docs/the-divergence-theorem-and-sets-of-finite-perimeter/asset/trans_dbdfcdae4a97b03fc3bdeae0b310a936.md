

对于所有充分大的 $k$。若 $s=0$，由 $\varepsilon$ 的任意性可知不等式 (1) 成立。若 $B_k$ 是正则的，则 $(*)$ 和等周不等式 (1.4.2) 蕴含

$$
\begin{aligned}
F(B_k) &\le [H_{s,v}(x)+\varepsilon]d(B_k)^{-1}\frac{1}{p(n)}|B_k| \\
&\le [H_{s,v}(x)+\varepsilon]\frac{\alpha(n)}{2^np(n)}d(B_k)^{n-1+s}.
\end{aligned}
$$

由于 $\varepsilon$ 是任意的，不等式 (2) 成立，其中 $\beta=\alpha(n)/[2^np(n)]$。最后，假设此外 $x \in \operatorname{int}_{+}E$ 且 $v$ 在 $x$ 处相对可微。令

$$
w: y \mapsto v(x)+[D_{E}v(x)](y-x): \mathbb{R}^n \rightarrow \mathbb{R}^n,
$$

则对于每个 $y \in \mathbb{R}^n$，有 $\operatorname{div} w(y)=\operatorname{div}_E v(x)$，且存在 $\eta>0$ 使得

$$
|v(y)-w(y)|<\varepsilon|y-x|
$$

对所有 $y \in E \cap U(x, \eta)$ 成立。由定理 6.5.4，

$$
\begin{aligned}
\left|F(B_k)-\operatorname{div}_E v(x)|B_k|\right| &= \left|\int_{\partial_*B_k}[v(y)-w(y)]\cdot \nu_{A,B}(y)\, d\mathscr{H}^{n-1}(y)\right| \\
&\le \varepsilon\int_{\partial_*B_k}|y-x|\, d\mathscr{H}^{n-1}(y) \\
&\le \varepsilon d(B_k)\mathbf{P}(B_k)\le \frac{\varepsilon}{p(n)}|B_k|
\end{aligned}
$$

对所有充分大的 $k$ 成立。等式 (3) 得证。

$\square$

### 引理 7.4.2

设 $A \in \mathbf{BV}(\mathbb{R}^n)$ 是一个紧致集，使得 $A=\mathrm{cl}_*A$，并设 $v \in \mathrm{Adm}_+(A;\mathbb{R}^n)$。定义 $f:A \rightarrow \mathbb{R}$ 为

$$
f(x):= \begin{cases} \operatorname{div}_Av(x) & \text{若 } x \in \operatorname{int}_*A \text{ 且 } v \text{ 在 } x \text{ 处相对可微}, \\ 0 & \text{其他情况.} \end{cases}
$$

对于每个 $\varepsilon>0$ 和每个 $\delta:A \rightarrow \mathbb{R}_+$，存在一个 $\delta$-细划分

$$
P = \{\{C_1, x_1\}, \dots, \{C_p, x_p\}\}
$$

使得对于 $i=1, \dots, p$，有 $C_i \in \mathbf{BV}(\mathbb{R}^n)$，$[P]=A$，且

$$
\left|\sum_{i=1}^{p}f(x_i)|C_i|-\int_{\partial_*A}v\cdot \nu_C\, d\mathscr{H}^{n-1}\right|<\varepsilon.
$$

**证明.** 回顾第 2.2 节，$[P]=\bigcup_{i=1}^pC_i$。根据注记 2.3.3，允许向量场 $|v|$ 是有界的且 $\mathscr{H}^{n-1}$ 可测的。设 $\mathbf{C}:=\{C \in \mathbf{BV}(\mathbb{R}^n): C \subset A\}$ 并定义

$$
F:C \mapsto \int_{\partial_*C}v\cdot \nu_C\, d\mathscr{H}^{n-1}: \mathbf{C} \rightarrow \mathbb{R}.
$$

根据注记 2.3.2，存在 $0 < s_k < 1$ 以及互不相交的（可能为空的）集合 $B_k \subset A$，使得 $v$ 在 $A \setminus \bigcup_{k=1}^{\infty} B_k$ 中逐点利普希茨，并且对于 $k = 1,2,\dots$，以下条件成立：

- (i*) 对于每个 $x \in B_k$，$\mathcal{H}^{n-1+s_k}(B_k) < \infty$ 且 $H_{s_k}v(x) < \infty$；
- (ii) 若 $\mathcal{H}^{n-1+s_k}(B_k) > 0$，则对于每个 $x \in B_k$，有 $H_{s_k}v(x)=0$。

我们对集合 $\text{int}_*A$ 和 $A - \text{int}_*A$ 分别论证。虽然 $\text{int}_*A$ 的证明类似于引理 2.3.6，但处理 $A - \text{int}_*A$ 需要新的技巧。

交集 $E_k = B_k \cap \text{int}_*A$，$k=1,2,\dots$，满足条件 $(\mathrm{i}^*)$ 和 (ii)。定理 7.2.3 表明 $\text{int}_*A - \bigcup_{k=1}^{\infty} E_k$ 是互不相交的集合 $E_0$ 和 $D$ 的并集，使得 $\mathcal{H}^{n}(E_0) = 0$ 且 $v$ 在 $D$ 中每个 $x$ 处相对可微。因此 $\operatorname{int}_*A$ 是互不相交的集合 $D, E_0, E_1, \ldots$ 的并集，我们令 $s_0 := 1$。族 $\{ (E_k, s_k) : k = 0,1,\ldots\}$ 是 $\{ (E_k, s_k) : \mathcal{H}^{n-1+s_k}(E_k) > 0\}$ 和 $\{ (E_k, s_k) : \mathcal{H}^{n-1+s_k}(E_k) = 0\}$ 的不相交并集。

我们将这些子族分别枚举为 $\{ (E_i^+, s_i^+) : i \geq 1 \}$ 和 $\{ (E_i^0, s_i^0) : i \geq 1 \}$。对于 $j \in \mathbb{N}$，令 $E_{i,j}^0 := \{ x \in E_i^0 : j-1 \leq H_{s_i^0}v(x) < j\}$ 并定义 $t_i^+ := n - 1 + s_i^+$ 和 $t_i^0 := n - 1 + s_i^0$。现在 $E = \text{int}_*A - D$ 是互不相交的集合 $E_i^+$ 和 $E_{i,j}^0$ 的并集。选取 $\varepsilon > 0$，并选择 $c > \|v\|_{L_{loc}(A,\mathbb{R}^{q})}$ 以及 $c_i > \mathcal{H}^{t_i^+}(E_i^+)$，$i=1,2,\ldots$。由引理 7.4.1，存在 $\beta = \beta(n) > 0$ 和 $\gamma : A \to \mathbb{R}_{+}$ 使得对于每个正则集 $C \in \mathbb{C}$，以下结论成立：

- (1) 若存在 $x \in D \cap C$ 使得 $d(C) < \gamma(x)$，则 $|F(x) \cap (C - F(C))| \leq \varepsilon |C|$；
- (2) 若存在 $x \in E_i^+ \cap C$ 使得 $d(C) < \gamma(x)$，则 $|F(C)| \leq \varepsilon 2^{-t_i^+ c_i^{-1}} d(C)^{t_i^+}$，
- (3) 若存在 $x \in E_{i,j}^0 \cap C$ 使得 $d(C) < \gamma(x)$，则 $|F(C)| \leq \beta j \, d(C)^{t_i^0}$。

通过使 $\gamma$ 变小，我们可以假设对于每个满足 $d(Q) < \gamma(x)$（其中某个 $x \in \text{int}_*A \cap Q$）的立方体 $Q$，交集 $A \cap Q$ 是正则的；参见引理 7.3.2。

将注意力转向集合 $A - \text{int}_*A$，令 $N := (A - \text{int}_*A) \cap \bigcup_{k=1}^{\infty} \{ B_k : s_k = 0 \text{ 且 } \mathcal{H}^{n-1}(B_k) = 0\}$ 以及 $M = (A - \text{int}_*A) - N$。显然 $\mathcal{H}^{n-1}(N) = 0$，且条件 (ii) 蕴含对于每个 $x \in M$，有 $H_0v(x) = 0$。由命题 6.6.6，存在 $\eta > 0$ 使得对于每个满足 $\mathbf{P}(S) \leq \eta$ 的集合 $S \in \mathcal{BV}(\mathbb{R}^n)$，有 $\mathbf{P}(A \cap S) \leq \varepsilon/c$。通过使 $c$ 变大，我们可确保 $\mathcal{H}^{n-1}(M) < c$。此外，根据引理 7.4.1，通过使 $\gamma$ 变小，我们可以假设对于每个满足 $d(C) < \gamma(x)$（其中某个 $x \in M \cap C$）的 $C \in \mathbb{C}$，都有 $|F(C)| \leq \varepsilon c^{-1}\mathbf{P}(C)$ (*)。

选取一个包含 $A$ 的二进图形 $T$，并定义 $\delta: T \to \mathbb{R}_{+}$ 为：若 $x \in A$ 则 $\delta(x) = \gamma(x)$，若 $x \in T-A$ 则 $\delta(x) = \text{dist}(x, A)$。命题 2.2.2 表明存在一个 $\delta$-细划分

$$
P = \{(Q_1, x_1), \dots, (Q_p, x_p)\}
$$

使得 $|P| = T$，且对于固定的 $\kappa = \kappa(n) > 0$，以下结论成立：

- (a) $\sum_{x_k \in N} d(Q_k)^{n-1} \leq (2\pi)^{-1}\eta$，
- (b) $\sum_{x_k \in M} d(Q_k)^{n-1} \leq \kappa\varepsilon$，
- (c) $\sum_{x_k \in B_i^+} d(Q_k)^i \leq \kappa\epsilon_i$，
- (d) $\sum_{x_k \in B_{i,j}^+} d(Q_k)^i \leq \varepsilon \cdot j^{-1}2^{-i-j}.$

若 $C_k := A \cap Q_k$，则 $R := \{(C_k, x_k): x_k \in A\}$ 是一个 $\delta$-细划分，使得 $|R| = A$ 且当 $x_k \in \text{int}_\Sigma A$ 时 $C_k$ 是正则的。我们区分四种情况。

情况 1. 若 $C = \bigcup_{x_k \in N} C_k$ 且 $Q = \bigcup_{x_k \in N} Q_k$，则 $C = A \cap Q$。由不等式 (a)，

$$
\mathbf{P}(Q) \leq \sum_{x_k \in N} \mathbf{P}(Q_k) = 2\pi \sum_{x_k \in N} d(Q_k)^{n-1} \leq \eta
$$

且由 $\eta$ 的选择可知 $\mathbf{P}(C) < \varepsilon/c$。由于 $\|v\|_{L_\infty(A, \mathbb{R}^n)} < c$，我们得到 $|F(C)| \leq c\mathbf{P}(C) \leq \varepsilon$。

情况 2. 由 (*)、推论 4.2.5 和不等式 (b)，

$$
\begin{aligned}
\sum_{x_k \in M} |F(C_k)| &\leq \varepsilon c^{-1} \sum_{x_k \in M} \mathbf{P}(C_k) \\
&\leq \varepsilon c^{-1} \sum_{x_k \in M} \left[2\pi\eta^{-1}(\partial_\ast A \cap \text{int} \, Q_k) + \mathbf{P}(Q_k)\right] \\
&\leq \varepsilon c^{-1}\mathbf{P}(A) + 2\pi\varepsilon c^{-1} \sum_{x_k \in M} d(Q_k)^{n-1} \leq \varepsilon\left[\mathbf{P}(A) + 2\pi\kappa\right].
\end{aligned}
$$

情况 3. 条件 (1) 导致

$$
\sum_{x_k \in D} \left|f(x_k)|C_k| - F(C_k)\right| \leq \varepsilon \sum_{x_k \in D} |C_k| \leq \varepsilon |A|.
$$

情况 4. 条件 (2) 和 (3) 以及不等式 (c) 和 (d) 蕴含

$$
\begin{aligned}
\sum_{x_k \in B} |F(C_k)| &\leq \sum_{i \geq 1} \left[\sum_{x_k \in B_i^+} |F(C_k)| + \sum_{j=1}^{\infty} \sum_{x_k \in B_{i,j}^0} |F(C_k)|\right] \\
&\leq \varepsilon \sum_{i=1}^{\infty} \left[2^{-i}\varepsilon_i^{-1}\sum_{x_k \in B_i^+} d(Q_k)^i + \beta \sum_{j=1}^{\infty} \sum_{x_k \in B_{i,j}^0} j \, d(C_k)^i\right] \\
&\leq \varepsilon \sum_{i=1}^{\infty} 2^{-i} + \varepsilon\beta \sum_{i,j=1}^{\infty} 2^{-i-j} = \varepsilon(\kappa + \beta).
\end{aligned}
$$

由于 $A$ 是集合 $N$，$M$，$D$ 和 $E$ 的不相交并，且对于每个 $x \in A - D$ 有 $f(x) = 0$，该引理通过将情况 1–4 中建立的不等式相加而得证。$\Box$

## 命题 7.4.3

设 $A \in \mathbf{BV} [\mathbb{R}^n]$，且设 $v: \mathrm{cl} _{* A} \rightarrow \mathbb{R}^n$ 是一个有界允许向量场。若 $\operatorname{div}_{\mathrm{cl} _{A}} v$ 属于 $L^{1}(A)$，则

![](img/36b4c32b0578ddea9d7da17b31ad6c87_176_0.png)

**证明.** 由于定理 4.4.2 蕴含 $\partial_{*} \operatorname{cl}_{* A} = \partial_{* A}$，假设 $A = \operatorname{cl}_{*} A$ 不会损失一般性。按引理 7.4.2 定义 $f: A \to \mathbb{R}$，并注意到由我们的假设，$f \in L^{1}(A)$ 且

![](img/36b4c32b0578ddea9d7da17b31ad6c87_176_1.png)

*情况 1.* 设 $A = \operatorname{cl}_{* A}$ 是一个紧致 BV 集。选取 $\varepsilon > 0$，并根据 Henstock 引理（引理 1.2.3）找到与 $f$ 和 $\varepsilon$ 相关的 $\delta: A \to \mathbb{R}_{+}$。若 $P := \left\{\left(B_{1}, x_{1} \right), \ldots, \left(B_{p}, x_{p} \right)\right\}$ 是使引理 7.4.2 成立的 $\delta$-细划分，则

![](img/36b4c32b0578ddea9d7da17b31ad6c87_176_2.png)

$\varepsilon$ 的任意性蕴含所需的等式。

*情况 2.* 设 $A = \operatorname{cl}_{*} A$ 是一个有界 BV 集。利用定理 7.1.5 找到一个紧致 BV 集序列 $\{A_{k}\}$，使得对于 $k = 1, 2, \ldots$，有 $A_{k} \subset A$ 且 $A_{k} = \operatorname{cl}_{*} A_{k}$，并且

![](img/36b4c32b0578ddea9d7da17b31ad6c87_176_3.png)

