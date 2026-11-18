

邻接。图 $G$ 的一个独立支配集是 $G$ 中既是支配集又是独立集的集合。独立支配问题对于一般图 [10]、可比图 [7]、二分图 [14, 7]、对偶和弦图 [1]、和弦二分图 [12] 等是 NP-完全的。Beyer 等人 [3] 在树上提出了一种线性时间算法。Farber [8] 在和弦图、强和弦图、分割图和区间图上给出了一些多项式时间算法。在 [9] 中，Farber 和 Keil 还在排列图和共图上给出了两种多项式时间算法。

假设每个顶点 \(v \in V\) 和每条边 \(e \in E\) 都关联一个实数代价，分别记为 \(c(v)\) 和 \(c(e)\)。独立支配集 \(D\) 的代价定义为

\[
c(D) = \sum_{x \in D} c(x) + \sum_{x \notin D} \min\{c(x,y), \text{for } y \in D \text{ and } \{x,y\} \in E\}
\]

加权独立支配问题是寻找一个独立支配集 \(D\)，使得 \(c(D)\) 最小。图 \(G\) 中独立支配集的最小代价，记为 \(\gamma_1(G)\)，即 \(G\) 的加权独立支配数。注意，独立支配问题只是加权独立支配问题的一个特例，其中每个顶点 \(v\) 的 \(c(v) = 1\)，每条边 \(e\) 的 \(c(e) = 0\)。Chang [6] 证明了，当所有 \(e \in E\) 的 \(c(e) = 0\) 时，加权独立支配问题即使限制在和弦图上也是 NP-完全的。

本文关注串并图的加权独立支配数。本文的其余部分组织如下。在第 2 节中，我们介绍串并图及其分析树的定义。在第 3 节中，提出了一种求解串并图加权独立支配数的线性算法。最后，在第 4 节中给出结论性意见。

## 2. 串并图

在图论中，串并图是具有两个称为端点的特殊顶点的图，通过递归地应用两种简单的组合操作构造而成。它们可以用于建模串联和并联电路。

- (1) 边 \((x, y)\) 是一个端点为 \(x\) 和 \(y\) 的串并图。
- (2) 假设 \(G_1(V_1, E_1)\)（端点为 \(x\) 和 \(y\)）和 \(G_2(V_2, E_2)\)（端点为 \(z\) 和 \(w\)）是两个串并图。则，
  - (a) 串联连接 \(G_1 (+) G_2\)：取 \(V = V_1 \cup V_2\) 和 \(E = E_1 \cup E_2\)，然后将 \(y\) 和 \(z\) 合并为一个超节点。（参见图 1(a) 作为示例）。
  - (b) \(G_1\) 和 \(G_2\) 的并联连接：取 \(V = V_1 \cup V_2\) 和 \(E = E_1 \cup E_2\)，然后合并 \(x\) 和 \(z\)，并合并 \(y\) 和 \(w\)（参见图 1(b) 作为示例）。

![](img/207b1156b3e1975e9436d1783250becc_111_0.png)

Fig. 1. 两个串并图 \(G_1\) 和 \(G_2\) 的串联连接和并联连接示意图。

在过去十年中，串并图的许多性质已被研究，例如支配集 [11]、独立支配和全支配 [13]、配对支配 [2]、加权完美支配 [4]。在 [11] 中，Kikuno 等人提出了一种线性时间算法，用于识别图 \(G\) 是否为串并图。

设 \(G = (V, E)\) 是一个端点为 \(x\) 和 \(y\) 的串并图。\(G\) 的分析树 \(T\) 可按以下规则构造：

- (1) \(T\) 是一棵二叉树，其中有 \(|E|\) 个叶顶点，每个内部顶点恰好有两个子节点。
- (2) \(T\) 的顶点标记如下：
  - (a) \(T\) 的根标记为 \((x, y)\)。
  - (b) 对于每条边 \((x, y) \in E\)，\(T\) 中恰好存在一个标记为 \((x, y)\) 的叶顶点。
  - (c) 对于 \(T\) 中每个标记为 \((x, y)\) 的内部顶点 \(t\)，\(t\) 的左子树和右子树的根分别标记为 \((x, y)\) 和 \((x, y)\)，或 \((x, z)\) 和 \((z, y)\)，其中 \(z \in V\)。

图 2 显示了串并图 \(G\) 的一棵分析树 \(T\)。存在某些类型的图，其分析树不能唯一确定。实际上，我们不需要分析树的唯一性。更多细节，请参阅 [11]。

### 定理 1. [11] 串并图 \(G\) 的分析树可以在线性时间内构造。

## 3. 串并图中的加权独立支配数

在本节中，我们通过使用动态规划策略，提出了一种求解串并图加权独立支配数的线性算法。设端点为 \(a\) 和 \(b\) 的串并图 \(G'\) 的 \((\alpha, \beta)\)-独立支配集，其中 \(\alpha, \beta \in \{1, 01, 00\}\)，是 \(G'\) 的一个独立支配集 \(D\)，使得

\[
\begin{cases} 
G' & \text{if } \alpha \neq 00 \text{ and } \beta \neq 00, \\ 
G' - \{a\} & \text{if } \alpha = 00 \text{ and } \beta \neq 00, \\ 
G' - \{b\} & \text{if } \alpha \neq 00 \text{ and } \beta = 00, \\ 
G' - \{a, b\} & \text{if } \alpha = 00 \text{ and } \beta = 00, 
\end{cases}
\]

such that

\[
\begin{cases} 
a \in D & \text{if } \alpha = 1 \\ 
a \notin D \text{ and } N(a) \cap D \neq \emptyset & \text{if } \alpha = 01 \\ 
N[a] \cap D = \emptyset & \text{if } \alpha = 00 
\end{cases}
\]

and

\[
\begin{cases} 
b \in D & \text{if } \beta = 1 \\ 
b \notin D \text{ and } N(b) \cap D \neq \emptyset & \text{if } \beta = 01 \\ 
N[b] \cap D = \emptyset & \text{if } \beta = 00. 
\end{cases}
\]

端点为 \(a\) 和 \(b\) 的串并图 \(G'\) 的 \((\alpha, \beta)\)-独立支配集的最小权重记为 \(\delta(G', a^\alpha, b^\beta)\)。设

\[
\ell(u) = \min\{c(u, v), \text{for } v \in N(u) \text{ and } v \in D\}
\]

when \(u \notin D\) and \(N(u) \cap D \neq \emptyset\), where \(u \in \{a, b\}\).

### 提议 1. 设 \(G'\) 是一个只有一条边 \((x, y)\) 的图。则

\[
\delta(G', x^1, y^{01}) = c(x) + c(x, y),
\]
\[
\delta(G', x^{01}, y^1) = c(x, y) + c(y),
\]
\[
\delta(G', x^{00}, y^{00}) = 0,
\]
\[
\delta(G', x^1, y^1) = c(x) + c(y),
\]
\[
\delta(G', x^1, y^{00}) = c(x),
\]
\[
\delta(G', x^{00}, y^1) = c(y),
\]

\(\ell(x) = c(x, y)\) when \(x \notin D\) and \(y \in D\), and \(\ell(y) = c(x, y)\) when \(y \notin D\) and \(x \in D\).

设 \(G_1\) 和 \(G_2\) 是分别端点为 \(x\) 和 \(y\)、以及 \(z\) 和 \(w\) 的两个串并图。则，以下引理成立。

### 引理 1. 对于 \(\alpha, \beta \in \{1, 01, 00\}\),

\[
\delta(G_1 \oplus G_2, x^\alpha, w^\beta) = \min \left\{ \begin{aligned} 
&\delta(G_1, x^\alpha, y^1) + \delta(G_2, z^1, w^\beta) - c(y), \\ 
&\delta(G_1, x^\alpha, y^{00}) + \delta(G_2, z^{01}, w^\beta), \\ 
&\delta(G_1, x^\alpha, y^{01}) + \delta(G_2, z^{00}, w^\beta), \\ 
&\delta(G_1, x^\alpha, y^{01}) + \delta(G_2, z^{01}, w^\beta) - M(y, z) 
\end{aligned} \right\}.
\]

where \(M(u, v) = \max\{\ell(u), \ell(v)\}\).

Proof. 设 \(D\) 是 \(G_1 \oplus G_2\) 中一个最小的 \((\alpha, \beta)\)-独立支配集，则要么 \(y = z \in D\)，要么 \(y = z \notin D\)。设 \(D_1 = G_1 \cap D\) 和 \(D_2 = G_2 \cap D\)。假设 \(y = z \notin D\)，则 \(D_1\) 是 \(G_1\) 中的一个 \((\alpha, 00)\)-独立支配集或一个 \((\alpha, 01)\)-独立支配集。如果 \(D_1\) 是一个 \((\alpha, 00)\)-独立支配集，则按定义，顶点 \(y (= z)\) 被 \(D_2\) 中的一个顶点支配。这意味着 \(D_2\) 是一个 \((01, \beta)\)-独立支配集，且 \(\delta(G_1 \oplus G_2, x^\alpha, w^\beta) = \delta(G_1, x^\alpha, y^{00}) + \delta(G_2, z^{01}, w^\beta)\)。如果 \(D_1\) 是一个 \((\alpha, 01)\)-独立支配集，则 \(D_2\) 是一个 \((00, \beta)\)-独立支配集或一个 \((01, \beta)\)-独立支配集。因此，在前一种情况下，\(\delta(G_1 \oplus G_2, x^\alpha, w^\beta) = \delta(G_1, x^\alpha, y^{01}) + \delta(G_2, z^{00}, w^\beta)\)；在后一种情况下，\(\delta(G_1 \oplus G_2, x^\alpha, w^\beta) = \delta(G_1, x^\alpha, y^{01}) + \delta(G_2, z^{01}, w^\beta) - \max\{\ell(y), \ell(z)\}\)。注意，在后一种情况下，由于顶点 \(y (= z)\) 被 \(D\) 中一个具有最小边距离的顶点 \(k\) 支配，我们去除较大的那个值。

假设 \(y (= z) \in D\)，则 \(y \in D_1\) 且 \(z \in D_2\)。因此，\(\delta(G_1 \oplus G_2, x^\alpha, w^\beta) = \delta(G_1, x^\alpha, y^1) + \delta(G_2, z^1, w^\beta) - c(y)\)。在此公式中，我们扣除了 \(c(y) (= c(z))\) 的重复计算。证明完毕。\(\square\)

