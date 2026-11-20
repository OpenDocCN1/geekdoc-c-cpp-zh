

## 流模型

流 \( S = \{s_1, ..., s_m\} \) 对于巨大的 \( m \)。

其中每个 \( s_i \in \{0, 1, ..., n-1\} \)

令 \( f = (f_1, ..., f_n) \)，其中

\( f_i = |\{j : s_j = i\}| = \text{频率 } \# \text{ 值 } i \text{ 在 } S \text{ 中出现的次数。} \)

令 \( Q = F_0 = |\{i : f_i > 0\}| = \# \text{ 在 } S \text{ 中不同值的数量。} \)

## 目标：使用 \( O(\log n) \) 空间找到 \( Q \)。

力求 \( Q \) 的 \( (\epsilon, \delta)\)-近似：

输出 \( \hat{Q} \)，使得 \( \Pr(Q(1-\epsilon) \le \hat{Q} \le (1+\epsilon)Q) \ge 1-\delta \)

单次遍历

空间 \( \text{Poly}(\log n, \frac{1}{\epsilon}, \log(\frac{1}{\delta})) \)

## AMS 算法：

(不同算法。上一节课但同一篇论文)

- 1. 选择一个随机哈希函数 h: [n] -> [n]
  {0,...,n-1} -> {0,1,...,n-1}
  它是两两独立的
  (如果 n 不是质数，选择质数 P 使得 n <= P <= 2n)
  并将 n 视为 P
- 2. 设置 z = 0
- 3. 遍历流，在第 k 个元素时：
  如果 Zeros(h(k)) > z
  则 z = Zeros(h(k))
- 4. 输出 (2^(z + 1/2))

## 算法直觉：

$h(k)$ 是均匀随机比特串，因此 zeros($h(k)$)=l 的概率是最后 l 位全为 0 的概率，即 $2^{-l}$。
因此，zeros($h(k)$)=log Q 的概率是 $2^{-\log Q} = \frac{1}{Q}$。
所以，如果有 Q 个不同的项目，则期望这 Q 个中有 1 个具有 zeros($h(k)$)=(log Q)。
并且当 l >> log Q 时，zeros($h(k)$) >> log Q 不太可能。
因此，max zeros($h(k)$) 是 log Q 的良好近似。

## 分析：

对于 $k \in \{0, ..., n-1\}$，以及整数 $l \ge 0$，
令 \( X_{l,k} = \begin{cases} 1 & \text{如果 zeros}(h(k)) \ge l \\ 0 & \text{否则} \end{cases} \)
并令 \( Y_l = \sum_{k: f_k > 0} X_{l,k} \)

令 t 为算法结束时 z 的最终值。

$t \ge \ell \iff Y_\ell > 0$

$t = \max \{ \ell : Y_\ell > 0 \} = \max \{ \ell : \exists k, f_k > 0, \text{zeros}(h(k)) \ge \ell \}$

这等同于：

$t < \ell \iff Y_\ell = 0.$

$t \le \ell - 1$

注意，h(k) 是均匀的，即，对于所有 j in {0...n-1}，Pr(h(k)=j) = 1/n

因此，$E[X_{\ell, k}] = Pr(\# \text{zeros}(h(k)) \ge \ell)$

$= Pr(\text{h(k) 的最后 } \ell \text{ 位全为 } 0)$

$= 1/2^\ell\)

\( Var(Y_\ell) = \sum_{k: f_k > 0} Var(X_{\ell, k}) \quad \text{因为 } X_{\ell, k} \text{ 和 } X_{\ell, k'} \text{ 是两两独立的。} \\
\le \sum_{k: f_k > 0} E[X_{\ell, k}^2] \\
= \sum_{k: f_k > 0} E[X_{\ell, k}] \\
= \frac{Q}{2^\ell} \)

根据马可夫不等式。\\
\( Pr(Y_\ell > 0) = Pr(Y_\ell \ge 1) \\
\le \frac{E[Y_\ell]}{1} = \frac{Q}{2^\ell} \)

根据车比雪夫不等式（可以应用，因为是两两独立的）。\\
\( Pr(Y_\ell = 0) \le Pr(|Y_\ell - E[Y_\ell]| \ge \frac{Q}{2^\ell}) \\
\le \frac{Var(Y_\ell)}{(Q/2^\ell)^2} \le \frac{Q/2^\ell}{(Q/2^\ell)^2} = \frac{2^\ell}{Q} \)

我们的目标是输出 Q。
让我们力求 \(\hat{Q}\) 使得 \(\frac{\hat{Q}}{3} \le Q \le 3\hat{Q}\)
所以 \(\hat{Q}\) 是 Q 的 3-近似。

令 a 为最小整数，使得 \(2^{a+\frac{1}{2}} \ge 3Q\)。
我们想要证明，t（z 的最终值）不太可能
大到等于 a。

\(Pr(\hat{Q} \ge 3Q) = Pr(t \ge a)\)
\(= Pr(Y_a > 0)\)
\(\le \frac{Q}{2^a} = \frac{\sqrt{2}}{3} < \frac{1}{2}\)

注意，\(2^{a+\frac{1}{2}} \ge 3Q\)
\(\frac{Q}{2^a} \le \frac{\sqrt{2}}{3}\)

因此，\(Pr(\hat{Q} < 3Q) > .51\)

另一方面，我们想要 $\hat{Q} \geqslant \frac{Q}{3}$

令 b 为最大整数，使得 $2^{b+\frac{1}{2}} \leqslant \frac{Q}{3}$

$\Pr(\hat{Q} \leqslant \frac{Q}{3}) = \Pr(t \leqslant b)$
$= \Pr(Y_{b+1} = 0)$
$\leqslant \frac{2^{b+1}}{Q} = (\frac{2^{b+\frac{1}{2}}}{Q})\sqrt{2} \leqslant \frac{\sqrt{2}}{3} < .48$

因此，$\Pr(\frac{\hat{Q}}{3} < Q < 3\hat{Q}) \geqslant .04$

因为 $\Pr(\hat{Q} \leqslant \frac{Q}{3} \text{ 或 } \hat{Q} \geqslant 3Q) \leqslant 2 \times .48 = .96$

如何将此概率提升到 $\geqslant 1 - \delta$？

进行 \( k = O(\log(1/\delta)) \) 次试验，得到输出 \( D_1, ..., D_k \)，输出 \( D = \text{Median}(D_1, ..., D_k) \)

令 \( Z_i = \begin{cases} 1 & \text{如果 } D_i < 3\delta \\ 0 & \text{否则} \end{cases} \)

如果 \( D \) 是 \( \ge 3\delta \)。那么 \( \ge \frac{k}{2} \) 次试验超过 \( \ge 3\delta \)。

令 \( Z = \sum_{i=1}^k Z_i \)

\( E[Z] \ge .52k \)

\( Pr(D \ge 3\delta) \le Pr(Z < \frac{k}{2}) = Pr(Z \le .52k - .02k) \le Pr(Z \le (1-.02)E[Z]) \le e^{-(.02)^2 .52 / 3} \le \delta/2 \)

对于 \( k = c \log(1/\delta) \)，其中 c 为足够大的常数。

这给出了一个 $(3, \delta)$-近似。
每个哈希函数使用 $O(\log n)$ 位，$\mathbb{Z}$ 使用 $O(\log \log n)$ 位
\(\Rightarrow\) 总共 $O(\log(1/\delta)\log n)$ 位。

### 下一节课：所有 $\epsilon > 0$ 的 $(\epsilon, \delta)$-近似。

## 关于生成最大独立集的并行算法讲义

Eric Vigoda
乔治亚理工学院
最后更新于 7530 - 随机算法，2010年春季。

在本讲中，我们介绍了一种生成最大独立集的随机并行算法。然后，我们展示如何使用两两独立性对该算法进行去随机化。对于具有 n 个顶点的输入图，我们的目标是设计一个在 log n 的多项式时间内工作并使用 n 的多项式处理器的算法。有关并行计算模型（特别是 CREW PRAM 模型）及其相关复杂度类 NC 和 RNC 的背景，请参见 Motwani 和 Raghavan [5] 的第 12.1 章。

这里我们介绍了 Luby [5] 的算法和证明，有关此问题的更多历史请参见第 4 节。我们的目标是介绍一个构建 n 个顶点的输入图的最大独立集的并行算法，在 log n 的多项式时间内工作并使用 n 的多项式处理器。

### 1 最大独立集

对于图 G = (V, E)，独立集是 S ⊂ V 的一个集合，它不包含 G 的任何边，即，对于所有 (u, v) ∈ E，要么 u ∉ S 要么 v ∉ S。独立集 S 是最大独立集，如果对于所有 v ∈ V，要么 v ∈ S 要么 N(v) ∩ S ≠ ∅，其中 N(v) 表示 v 的邻居。

找到最大独立集很容易。例如，以下算法有效：

- 1. I = ∅, V' = V.
- 2. While (V' ≠ ∅) do
  (a) 选择任意 v ∈ V'。
  (b) 设置 I = I ∪ v。
  (c) 设置 V' = V' \ (v ∪ N(v))。
- 3. 输出 I。

我们的重点是使用并行算法寻找独立集。其思想是，在每一轮中，我们找到一个独立集 S。然后，我们将 S 添加到当前的独立集 I 中，并从当前图 V' 中移除 S ∪ N(S)。如果 S ∪ N(S) 是 |V'| 的常数分数，那么我们只需要 O(log |V|) 轮。相反，我们将确保通过从图中移除 S ∪ N(S)，我们移除了常数分数的边。

为了并行选择 $S$，每个顶点 $v$ 以精心选择的概率 $p(v)$ 独立地将自身添加到 $S$。我们希望避免将相邻顶点添加到 $S$。因此，我们将优先添加低度顶点。但是，如果对于某条边 $(u, v)$，两个端点都被添加到 $S$，那么我们保留度较高的顶点。

以下是算法：

### 算法

**问题**：给定一个图，找到最大独立集。

- 1. $I = \emptyset, V' = V$ 和 $G' = G$。
- 2. While $(V' \neq \emptyset)$ do:
  (a) 通过独立地以概率 $1/(2d_{G'}(v))$ 选择每个顶点 $v$ 来选择 $S \subset V'$ 的随机顶点集，其中 $d_{G'}(v)$ 是 $v$ 在图 $G'$ 中的度。
  (b) 对于每条边 $(u, v) \in E(G')$，如果两个端点都在 S 中，则从 S 中移除度较低的顶点（平局任意打破）。称这个新集合为 $S'$。
  (c) $I = I \cup S'$。令 $V' = V' \setminus (S' \cup N_{G'}(S'))$。最后，令 $G'$ 为 $V'$ 上的诱导子图。
- 3. 输出 I

### 图 1：算法

**正确性**：我们看到，在每个阶段中，添加的集合 $S'$ 是一个独立集。此外，由于在每个阶段我们移除 $S' \cup N(S')$，集合 $I$ 保持为独立集。还要注意，在特定阶段从 $G'$ 中移除的所有顶点要么是 $I$ 中的顶点，要么是 $I$ 中某个顶点的邻居。因此，该算法始终输出一个最大独立集。我们还注意到，它可以在 CREW PRAM 上轻松并行化。

### 2 期望运行时间

在本节中，我们对算法的期望运行时间进行界定，并在下一节中对其进行去随机化。令 $G_j = (V_j, E_j)$ 表示阶段 $j$ 后的图 $G'$。

