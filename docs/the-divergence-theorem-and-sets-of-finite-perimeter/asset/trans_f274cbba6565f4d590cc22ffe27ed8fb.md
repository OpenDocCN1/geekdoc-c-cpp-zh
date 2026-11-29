
那么 $\operatorname{int}_* E \cap \Pi$ 包含于 $\pi(\partial_* E \cap H)$，至多相差一个 $\mathcal{L}^{n-1}$ 可忽略集。由于 $\operatorname{Lip}\pi=1$，我们得到
\[
\mathcal{L}^{n-1}(\operatorname{int}_* E \cap \Pi) \le \mathcal{L}^{n-1}[\pi(\partial_* E \cap H)] \le \mathcal{H}^{n-1}(\partial_* E \cap H).
\]
引理由对称性可得。$\square$

若集合 $C \subset \mathbb{R}^n$ 是有限集 $S \subset \mathbb{R}^n$ 的凸包且 $\operatorname{int} C \ne \emptyset$，则称 $C$ 为*多胞形*。每个多胞形都是紧集。

**命题 4.6.10。** 设 $E \in \mathcal{P}(\mathbb{R}^n)$。若 $C$ 是多胞形，则
\[
\mathbf{P}(E \cap C) \le \mathbf{P}(E).
\]

证明。存在 $(v_j,t_j)$ 属于 $S^{n-1}\times\mathbb{R}$，使得 $C=\bigcap_{j=1}^k H_{v_j,t_j}$。为简化记号，令 $H_j^+:=H_{v_j,t_j}^+$。由推论 4.2.5 和引理 4.6.9，
\[
\begin{aligned}
\mathbf{P}(E\cap H_1^+) &\le \mathcal{H}^{n-1}(\partial_* E\cap H_1^+)+\mathcal{H}^{n-1}(\operatorname{int}_* E\cap \partial H_1^+) \\
&\quad +\mathcal{H}^{n-1}(\partial_* E\cap H_1^+)+\mathcal{H}^{n-1}(\partial_* E\cap H_1^-) \\
&\quad +\mathcal{H}^{n-1}(\partial_* E\cap \partial H_1^+)=\mathbf{P}(E).
\end{aligned}
\]

由归纳法完成证明，因为
\[
\mathbf{P}[(E\cap H_1^+)\cap H_2^+] \le \mathbf{P}(E\cap H_1^+) \le \mathbf{P}(E). \quad \square
\]

当多胞形被任意凸集替换时，命题 4.6.10 仍然成立（见下面的命题 6.6.4）。

**命题 4.6.11。** 设 $E\in\mathcal{P}(\mathbb{R}^n)$。若 $\{C_k\}$ 是立方体序列且 $\lim d(C_k)=\infty$，则 $\lim \mathbf{P}(E-C_k)=0$。

证明。不妨设 $C_k\subset \operatorname{int} C_{k+1}$ 对 $k=1,2,\ldots$ 成立。事实上，$\{C_k\}$ 的每个子列都包含一个满足该假设的子列。由推论 4.2.5，
\[
\partial_*(E-C_k)\subset (\partial_* E-C_k)\cup(\operatorname{int}_* E\cap \partial C_k)\cup(\partial_* E\cap \partial C_k).
\]

由于 $\mathcal{H}^{n-1}(\partial_* E)<\infty$ 且 $\{\partial_* E-C_k\}$ 是交集为空的递减序列，$\lim \mathcal{H}^{n-1}(\partial_* E-C_k)=0$。由于 $\partial C_k$ 是互不相交的集合，
\[
\sum_{k=1}^\infty \mathcal{H}^{n-1}(\partial_* E\cap \partial C_k)\le \mathcal{H}^{n-1}(\partial_* E)<\infty
\]
且 $\lim \mathcal{H}^{n-1}(\partial_* E\cap \partial C_k)=0$。

若 $C_k=\prod_{i=1}^n [a_{k,i},b_{k,i}]$，则
\[
\operatorname{int}_* E\cap \partial C_k\subset \bigcup_{i=1}^n\left[(\operatorname{int}_* E\cap \Pi_{\varepsilon_{k,i},a_{k,i}})\cup(\operatorname{int}_* E\cap \Pi_{\varepsilon_{k,i},b_{k,i}})\right]
\]
且对 $i = 1,...,n$，$\lim b_{k,i} = -\lim a_{k,i} = \infty$。由于 $\{H_{\varepsilon,b_{k,i}}\}$ 是交集为空的递减序列，引理 4.6.9 蕴含

\[
\lim \mathcal{L}^{n-1}(\operatorname{int}_A \cap H_{\varepsilon,b_{k,i}}) \le \lim \mathcal{H}^{n-1}(\partial_A E \cap H_{\varepsilon,b_{k,i}}) = 0
\]
对 $i = 1,...,n$ 成立。命题由对称性可得。$\square$

集合 $E = \mathbb{R}^n$ 和立方体 $C = [-k,k]^n$，$k = 1,2,...$，表明在命题 4.6.11 中，假设 $E \in \mathcal{P}(\mathbb{R}^n)$ 不能替换为更弱的假设 $\mathcal{P}(E) < \infty$。

## 4.7. 利普同胚

我们证明有限周长集的利普同胚像仍是有限周长集。该证明并不平凡，依赖于拓扑论证。

**命题 4.7.1。** 设 $B \subset \mathbb{R}^n$ 为闭球，且 $\psi : B \to \mathbb{R}^n$ 为同胚。则 $\operatorname{int} \psi(B) = \psi(\operatorname{int} B)$。

证明。由 Jordan-Brouwer 分离定理 [69, 第 4 章，第 7 节，定理 15]，开集 $\mathbb{R}^n - \psi(\partial B)$ 有两个连通分支 $I$ 和 $E$，使得 $\partial I = \partial E = \psi(\partial B)$。由 Brouwer 区域不变性定理 [定理 16，同上]，连通集 $O = \psi(\operatorname{int} B)$ 是开的。由于 $O$ 连通且与 $\psi(\partial B)$ 不相交，集合 $O$ 包含于 $\mathbb{R}^n - \psi(\partial B)$ 的某个连通分支中，设为 $O \subset I$。假设存在 $z \in I \cap \partial O$，并找到 $\operatorname{int} B$ 中的序列 $\{x_i\}$，使得 $\lim \psi(x_i) = z$。取子列，可设 $\{x_i\}$ 收敛于 $x \in B$。则 $z = \psi(x)$，这是不可能的，因为 $z \notin O \cup \psi(\partial B)$。因此 $I \cap \partial O = \emptyset$，且 $O$ 同时是 $I$ 的相对开子集和相对闭子集。由于 $O \ne \emptyset$，我们推出 $O = I$。命题得证，因为 $\psi(B) = O \cup \psi(\partial B)$ 且 $\partial O = \psi(\partial B)$。$\square$

本节中，对 $r > 0$ 我们采用记号

\[
B_r = B(0,r) \quad \text{和} \quad U_r = U(0,r).
\]

**命题 4.7.2。** 设 $B \subset \mathbb{R}^n$ 为闭球，且 $\psi : B \to \mathbb{R}^n$ 为同胚。若 $K \subset \psi(\operatorname{int} B)$ 是紧集，且 $\phi : B \to \mathbb{R}^n$ 是连续映射，满足

\[
\sup_{x\in B} |\psi(x) - \phi(x)| < \operatorname{dist}[K, \psi(\partial B)],
\]
则 $K \subset \phi(\operatorname{int} B)$。

证明。若 $K$ 和 $\phi$ 如命题中所述，取 $0 < \delta < \operatorname{dist}[K, \psi(\partial B)]$，使得对每个 $x \in B$ 有 $|\psi(x) - \phi(x)| \le \delta$。给定 $y \in K$，我们证明存在 $x \in \operatorname{int} B$ 使得 $y = \phi(x)$。利用平移，可设 $y = 0$。命题 4.7.1 蕴含 $B_\delta \subset \psi(\operatorname{int} B)$。令 $\gamma := \phi \circ [\psi^{-1} \mid B_\delta]$，并注意

\[
|x - \gamma(x)| = |\psi[\psi^{-1}(x)] - \phi[\psi^{-1}(x)]| \le \delta
\]
对每个 $x \in B_\delta$ 成立。因此 $\theta : x \mapsto x - \gamma(x)$ 将 $B_\delta$ 映入自身。由 Brouwer 不动点定理 [69, 第 4 章，第 7 节，定理 5]，存在 $z \in B_\delta$ 使得 $\theta(z) = z$。因此 $y = 0 = \gamma(z) = \phi[\psi^{-1}(z)]$ 且 $\psi^{-1}(z) \in \operatorname{int} B$。$\square$

以下结果由 Z. Buczolich [11] 得到。然而，我们的证明遵循 [35, A.2.4 节] 中给出的证明。若 $A \subset \mathbb{R}^n$，则利普同胚 $\phi : A \to \mathbb{R}^n$ 具有到 $\operatorname{cl} A$ 的唯一连续延拓。该延拓仍是利普同胚，仍记为 $\phi$。

**定理 4.7.3。** 设 $C \subset \mathbb{R}^n$，$x \in \operatorname{cl} C$，且 $\phi : C \to \mathbb{R}^n$ 为利普同胚。若 $\Theta(C, x) = 0$，则 $\Theta[\phi(C), \phi(x)] = 0$。若 $C$ 可测且 $\Theta(C, x) = 1$，则 $\Theta[\phi(C), \phi(x)] = 1$；特别地，

\[
\partial_x \phi(C) = \phi(\partial_x C).
\]

**证明。** 若 $D = \phi(C)$，则 $\operatorname{cl} D = \phi(\operatorname{cl} C)$，且存在 $a, b \in \mathbb{R}_+$，使得

\[
a|u - v| \le |\phi(u) - \phi(v)| \le b|u - v|
\]
对所有 $u, v \in \operatorname{cl} C$ 成立。取 $x \in \operatorname{cl} C$，并令 $y = \phi(x)$。注意

\[
D \cap B(y, r) \subset \phi[C \cap B(x, r/a)]
\]
对每个 $r > 0$ 成立。因此 $\Theta(C, x) = 0$ 蕴含 $\Theta(D, y) = 0$，因为

\[
\limsup_{r \to 0} \frac{|D \cap B(y,r)|}{|B(y,r)|} \le \left(\frac{b}{a}\right)^n \limsup_{r \to 0} \frac{|C \cap B(x, r/a)|}{|B(x, r/a)|} = 0.
\]

证明的其余部分更为困难。利用平移，设 $x = y = 0$ 且 $\Theta(C, 0) = 1$。由命题 1.5.2，利普同胚 $\phi : \operatorname{cl} D \to \operatorname{cl} D$ 具有 Lipschitz 延拓 $\tilde{\phi} : \mathbb{R}^n \to \mathbb{R}^n$。将 $b$ 增大，不等式 $|\tilde{\phi}(u) - \tilde{\phi}(v)| \le b|u - v|$ 仍对所有 $u, v \in \mathbb{R}^n$ 成立。对 $r > 0$，定义

\[
\psi_r : x \mapsto r^{-1}\tilde{\phi}(rx) : \mathbb{R}^n \to \mathbb{R}^n,
\]
$C_r = r^{-1}C$，且 $D_r = r^{-1}D$。显然 $\psi_r(0) = 0$，$\psi_r(C_r) = D_r$，且

\[
a|u - v| \le |\psi_r(u) - \psi_r(v)| \quad \text{对所有 } u, v \in \operatorname{cl} C_r,
\]
\[
|\psi_r(u) - \psi_r(v)| \le b|u - v| \quad \text{对所有 } u, v \in \mathbb{R}^n. \qquad (*)
\]

**断言。** 若 $0 < c < a$，则 $\mathbb{R}_+$ 中每个收敛于零的序列 $\{r_k\}$ 都有一个子列 $\{s_k\}$，使得对 $k = 1, 2, \ldots$ 有 $B_c \subset \psi_{s_k}(B_1)$。

**证明。** 由 $\Theta(C, 0) = 1$ 和 $|C \cap B_r|/|B_r| = |C_r \cap B_1|/|B_1|$，我们得到

\[
\lim_{r \to 0} \frac{|C_r \cap B_1|}{|B_1|} = 1.
\]

$\mathbb{R}_+$ 中收敛于零的序列 $\{r_k\}$ 有一个子列 $\{s_k\}$，使得

$$
\frac{|C_{s_k} \cap B_1|}{|B_1|} > 1 - 2^{-k} \tag{**}
$$
对 $k = 1,2,\ldots$ 成立。由 $(**)$，Ascoli 定理 [61, 第 9 章，第 8 节] 表明 $\{\psi_{s_k}\}$ 有一个子列，仍记为 $\{\psi_{s_k}\}$，在 $B_1$ 上一致收敛到映射 $\psi : B_1 \to \mathbb{R}^n$，且满足

$$
\psi(0)=0 \quad \text{且} \quad |\psi(u)-\psi(v)| \le b|u-v| \tag{\dagger}
$$
对所有 $u,v \in B_1$ 成立。令 $E_j := \bigcap_{k=j}^{\infty} (C_{s_k} \cap B_1)$ 且 $E := \bigcup_{j=1}^{\infty} E_j$，由 $(*)$ 我们推出只要 $u,v \in E_j$ 且 $k \ge j$，就有 $a|u-v| \le |\psi_{s_k}(u)-\psi_{s_k}(v)|$。由于 $\{E_j\}$ 是递增序列，

$$
a|u-v| \le |\psi(u)-\psi(v)| \tag{\dagger\dagger}
$$
对所有 $u,v \in E$ 成立。注意

$$
B_1 - E = \bigcap_{j=1}^{\infty} (B_1 - E_j) = \bigcap_{j=1}^{\infty} \bigcup_{k=j}^{\infty} (B_1 - C_{s_k}).
$$

$C$ 的可测性和 $(**)$ 蕴含 $|B_1 - C_{s_k}| \le 2^{-k}|B_1|$，于是

$$
|B_1 - E| \le |B_1 - E_j| \le 2^{-j+1}|B_1|
$$
对 $j = 1,2,\ldots$ 成立。因此 $|B_1 - E| = 0$；特别地，$E$ 是 $B_1$ 的稠密子集。不等式 $(\dagger)$ 和 $(\dagger\dagger)$ 连同 $\psi$ 的连续性表明 $\psi : B_1 \to \mathbb{R}^n$ 是利普同胚。由命题 4.7.1，集合 $\psi(U_1)$ 是开的且 $\partial\psi(U_1) = \psi(\partial U_1)$。由于 $0 \in \psi(U_1)$ 且对每个 $z \in \partial B_1$ 有 $a = |a| \ge 0 \ge |\psi(z) - 0|$，我们看出 $B_c \subset U_a \subset \psi(U_1)$。由于 $\lim \psi_{s_k} = \psi$ 在 $B_1$ 上一致成立，取子列，仍记为 $\{\psi_{s_k}\}$，我们得到

$$
\sup_{z\in B_1} |\psi_{s_k}(z)-\psi(z)| < \operatorname{dist}(B_c, \psi(\partial B_1))
$$
对 $k = 1,2,\ldots$ 成立。断言由命题 4.7.2 得出。

回到主证明，选取 $0 < c < a$ 以及 $\mathbb{R}_+$ 中收敛于零的序列 $\{r_k\}$。根据断言，找到 $\{r_k\}$ 的子列 $\{s_k\}$。由于 $B_c$ 包含于每个 $\psi_{s_k}(B_1) = s_k^{-1} \tilde{\phi}(s_k B_1)$，存在包含关系

$$
B_{cs_k} \subset \tilde{\phi}(B_{s_k}) \subset \tilde{\phi}(B_{s_k}-C) \cup \tilde{\phi}(C) = \tilde{\phi}(B_{s_k}-C) \cup D.
$$

因此 $B_{cs_k} \subset \tilde{\phi}(B_{s_k}-C) \cup (D \cap B_{cs_k})$，从而

$$
1 \le \frac{|\tilde{\phi}(B_{s_k}-C)|}{|B_{cs_k}|} + \frac{|D \cap B_{cs_k}|}{|B_{cs_k}|}
$$
