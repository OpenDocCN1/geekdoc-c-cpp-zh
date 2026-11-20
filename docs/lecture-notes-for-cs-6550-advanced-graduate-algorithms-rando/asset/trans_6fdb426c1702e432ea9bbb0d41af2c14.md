

## 超立方体上的随机游走

\(\Omega = \{0,1\}^n\)

- 从 \(X_t \in \Omega\)，
  1. 选择 \(i \in \{1, ..., n\}\) \& \(b \in \{0, 1\}\)
  2. 对所有 \(j \neq i\)，\(X_{t+1}(j) = X_t(j)\)
  3. 设置 \(X_{t+1}(i) = b\)。

对于 \(I, F \in \Omega\)，规范路径 \(\gamma_{IF}\)：

- 对于 \(i = 1 \to n\)：
  - 将 \(I(i) \to F(i)\) 更改

考虑转换 \(T = X \to X'\)，它翻转第 \(i\) 位。

设置 \(E = (F(i), ..., F(i), I(i+1), ..., I(n))\)
设置 \(E = (I(i), ..., I(i), F(i+1), ..., F(n))\)

声明：\(E: cp(T) \to \Omega\) 且 E 是单射（可逆）

其中 \(cp(T) = \{(I,F): \gamma_{IF} \ni T\}\)。

## 声明的证明：

注意，转换 T 在前 i-1 位上与 F 一致，在最后 i+1...n 位上与 I 一致。

因此，从 E \& T 可以推断出 F 的所有位和 I 的所有位。

(可以使用 X \(\to\) X' 转换来获取 I(i) \& F(i))

因此，E 是单射且显然 E \(\in\) R。

因此，\(|cp(T)| \le |\Omega|\)，所以 \(\rho = O(i)\)。

这意味着 \(\rho \ge \dots \Omega(1/n)\)。

最后，\(T_{\text{mix}} = O(m^2 n) = O(n^3)\) 因为 \(T_{\min} = 2^n\)（... 在此问题中）

注意，使用耦合我们得到了混合时间的 \(O(n \log n)\) 界限。

## 今日：给定图 $G=(V,E)$，从 $\mathcal{M}(G)$ 中均匀随机采样，其中 $\mathcal{M}(G)$ = G 的所有匹配。

## 匹配上的马尔可夫链：

从 $X_t \in \Omega$，

- 1. 选择 $e=(v,w) \in_R E$。
- 2. 如果 $e \in X_t$，则 $X' = X_t \setminus e$。
- 3. 如果 $v$ \& $w$ 在 $X_t$ 中未匹配，则 $X' = X_t \cup e$。
- 4. 如果 $v$ 未匹配 \& $w$ 已匹配，设 $(w,z) \in X_t$，则 $X' = X_t \cup e \setminus (w,z)$。
- 5. 以概率 $1/2$ 设置 $X_{t+1} = X'$，否则 $X_{t+1} = X_t$。

Ergodic & Symmetric：平稳分布是 $\pi = \text{Uniform}(\mathcal{M}(G))$。

注意，步骤 4 不是必需的。（可以通过 2+3 实现）。

如果每个 $M \in \mathcal{M}(G)$ 都有一个权重 $w(M) > 0$，并且我们想要 $\pi(M) = \frac{w(M)}{Z}$，其中 $Z = \sum_M w(M)$

将 (5) 更改为：

以概率 $\min\{1, \frac{w(X')}{w(X_t)}\}$ 设置 $X_{t+1} = X'$

这是 Metropolis 过滤器，可以轻松验证对于这个 $\pi(m)P(m, m') = \pi(m')P(m', m)$

例如，如果边有权重 $\chi(e) > 0$ 并且我们可以分配 $w(m) = \chi(m) = \Pi_{e \in m} \chi(e)$。

## 如何证明快速混合，即 $T_{\text{mix}} = \text{Poly}(n)$？

## 规范路径：

对于每对 $I, F \in \Omega$，在马尔可夫链 $(\Omega, P)$ 的图中定义一条路径 $\gamma_{IF}$。

对于转换 $T = M \to M'$，设

拥塞 $\rho(T) = \frac{|cp(T)|}{|\Omega|}$

其中 $cp(T) = \{(I,F): T \in \gamma_{IF}\} = \text{通过 } T \text{ 的规范路径集合}$。

然后，设 $\rho = \max_T \rho(T)$。

因为 $\Phi(M, M') = \Theta(\frac{1}{m})$，其中 $m = |E|$

那么导通率 $\Phi = \Omega(\frac{1}{n\rho})$

& $T_{\text{mix}} = O(m^2 \rho^2 \log(\frac{1}{\Phi_{\min}}))$

## 规范路径 $\gamma_{IF}$ 是什么？

首先，对顶点 $V=\{v_1, ..., v_n\}$ 排序。

对于 $I, F \in \mathcal{J}$，观察 $I \oplus F$。

$I \oplus F$ 中的每个分量是交替循环、交替路径或增广路径。

可以通过转换段“unwind”每个这样的分量：

可能移除 $I$ 的一条边，然后是一系列滑动（步骤 4），最后是一次添加（可能）。

因此，按每个分量中最小索引顶点对分量排序，然后按顺序 unwind。

Fix \(T = M \to M'\)。

有多少对 \((I,F)\) 满足 \(T \in \gamma_{IF}\)？

定义一个映射 \(\mathcal{N}: cp(T) \to D \times E\)，它是单射（可唯一反演），因此 \(|cp(T)| \le |D| \cdot m\) 且 \(\rho = O(m)\)。

假设 \(M' = M \cup \{e\} \setminus \{e'\}\) 因此设 \(\hat{M} = \dots = M \cup e = M \cup e'\)。

设 \(N = (I \cap F) \cup (I \oplus F \setminus \hat{M})\) 为 \(T\) 在 \(I \oplus F\) 上的公共边差分。

从 \(N\) 加上 \(T = M \to M'\)（& 可能在当前循环上移除的第一条边）我们可以唯一确定 \(I\) 和 \(F\)。

设 \(P\) = 完美匹配集合

我们可以从 \(u = \text{Uniform}(P)\) 采样吗？

合适的马尔可夫链？

需要在 \(P\) 上连通。

不确定如何做到。

设 \(N\) = 准完美匹配

有 2 个空洞 = 未匹配顶点

设 \(Z = P \cup N\)。

我们可以设计一个在 \(Z\) 上 ergodic 的链吗。

是的，与之前相同的链，限制在 \(Z$（而不是 \(\mathcal{M}(G)\)）。

## 我们可以证明快速混合吗？

## 规范路径有效吗？

对于 \(I \in P, F \in P\)，路径 \(\gamma_{IF}$ 保持在 \(Z$ 中，因为任何时候 \(\le 2$ 个空洞。

对于 \(I \in N, F \in P$，可以先 unwind 增广路径，然后 unwind 交替循环，这条路径保持在 \(Z$ 中。

类似地，对于 \(I \in P, F \in N\)。

## 那么 \(I \in N\) & \(F \in N\) 呢？

选择一个随机 \(P \in P$，然后走 \(I \to P$ 再 \(P \to F$。

## 这会增加多少拥塞？

对于 \(A \in N, B \in P$，预期增加是

\[
\frac{|N|}{|P|} < \text{其他端点的选择} < \text{B 的选择}。
\]

所以我们需要 \(\alpha = \frac{|N|}{|P|} \le \text{Poly}(n)\)。

因此，如果 \(\alpha = \frac{|N|}{|P|} \le \text{Poly}(n)\)，那么混合时间是 \(\text{Poly}(n)\)。

最佳平稳分布是 \(\mu = \text{Uniform}(N \cup P)$，我们感兴趣的是 \(P$。以概率 \(\frac{1}{\alpha}$，从 \(\mu$ 中取样；如果它在 \(P$ 中，则它是 \(\text{Uniform}(P)$。

假设对于 \(v$ 有 \(\deg(v) > \frac{n}{5}$。那么 \(\alpha = O(n^2)$ 因此我们可以在 \(\text{poly}(n)$ 时间内为稠密图生成随机完美匹配。

## 一般二分图？

对应于 0-1 矩阵 \(A$ 的永式：

\[
\operatorname{Per}(A) = \sum_{\sigma \in S_n} \prod_{i=1}^n A_{i\sigma(i)}
\]

\(\{1,\dots,n\}$ 的排列

根据其空洞模式为每个 \(M \in Z = P \cup N$ 匹配分配一个权重。

设 \(V = L \cup R$，\(|L| = |R| = n$。

对于 \(y \in L, z \in R$ 设 \(w(y,z) = \frac{|P|}{|N(y,z)|}\)

其中 \(N(y,z) = \#$ 具有 \(y$ \& \(z$ 作为未匹配顶点的准完美匹配数量。

对于 \(M \in N(y,z)$，设 \(w(m) = w(y,z) = 1/|N(y,z)|$。对于 \(M \in P$，设 \(w(m) = 1$。

注意，\(w(N(y,z)) = \sum_{M \in N(y,z)} w(y,z) = 1$ 且 \(w(P) = |P|$。

因此，如果平稳分布与 \(w(\cdot)$ 成正比，则 \(\pi(P) = |P|/n$。

结果表明，使用这些权重，\(T_{\text{mix}} = \text{poly}(n)$。

（为什么？需要 \(w(I)w(P) \le w(T)w(P)$）

考虑 \(M \in P$。那么，\(T = M \to M'$，其中 \(M \in N(y,z)$ \& \(N \in N(a,b)$，其中 \((a,z) \in E, (b,y) \in E$，

因此，可以证明 \(w(y,z)w(a,b) \le 1$ 当

## 但是如何获得这些权重？

假设我们有权重 \(\hat{w}$，其中：

\[
\frac{w(y,z)}{2} \le \hat{w}(y,z) \le 2w(y,z)
\]

运行关于 \(\hat{w}$ 的马尔可夫链以得到 \(\hat{\pi}$。

注意，\(\hat{\pi}(N(y,z)) = |N(y,z)| \hat{w}(y,z)$ 且 \(\hat{\pi}(P) = |P|$。

因此，

\[
\frac{\hat{\pi}(N(y,z))}{\hat{\pi}(P)} = \frac{|N(y,z)|}{|P|} \hat{w}(y,z) = \hat{w}(y,z) \frac{\hat{w}(y,z)}{w(y,z)}
\]

因此，

\[
w(y,z) = \hat{w}(y,z) \frac{\hat{\pi}(P)}{\hat{\pi}(N(y,z))}
\]

所以粗略权重 \(\hat{w}$ 可以提升为近似权重 \(w$。

因为可以使用来自 \(\hat{\pi}$ 的样本来估计这个比率。

对于输入图 \(G=(L \cup R, E)$

分配活动 \(\chi(y,z)=\begin{cases} 1 & \text{如果 } (y,z) \in E \\ \chi_i & \text{否则} \end{cases}\)

从 \(\chi_0=1$ 开始，这样它就是 \(K_{n,n}$。

缓慢从 \(\chi_0=1 > \chi_1 > \dots > \chi_N \approx \tau \approx 0$ 过渡

这样最终图 \(\chi_N \approx G$

设置 \(\chi_i = \chi_{i-1} e^{-1/2n}$

这样对于匹配 \(M$，\(\chi_i(M) \ge \frac{\chi_{i-1}(M)}{2}$

那么 \(N=O(n^2 \log n)\)

- 这是 \(w$ 的 2-近似：
- 我们可以使用样本
- 从 \(\pi_{\chi_i, w_{i-1}}$ 获得 \(w_i$ 的良好近似。

n 维中的凸体 \(K \subseteq \mathbb{R}^n$。

通过一个 oracle（成员资格）给定 \(K$：

对于 \(x \in \mathbb{R}^n$，oracle 指出 \(x \in K$ 或 \(x \notin K$。

设 \(B_n = B_n(0,1)$ 表示 n 维原点处的单位球。

假设 \(B_n \subseteq K \subseteq D B_n$，给定 \(D > 1$，

所以 \(D$ 是“直径”。

按 oracle 调用次数衡量运行时间，并假设无限精度，因为使用实数。

采样问题：从 \(K$ 中生成一个均匀随机点 \(x$。

计数问题：计算 \(\operatorname{vol}(K)$。

这个 \(\uparrow$ 是 #P-hard [Dyer-Frieze '88]，

因此不能指望在多项式时间内精确计算

所以目标是 FPRAS。

第一个 FPRAS 由 [Dyer, Frieze, Kannan '91] 提出。

最新的是 [Lovász, Vempala '03]，它给出了 \(O^*(n^4)$ 时间（即 oracle 调用次数）用于体积估计。

