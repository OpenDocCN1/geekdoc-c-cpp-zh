

考虑以下向量规划：

```
minimize \sum_{(i,j)\in E} (1 - v_i \cdot v_j)
subject to
v_{s_i} \cdot v_{t_i} = 0, \quad i = 1, ..., k,
v_j \cdot v_j = 1, \quad \forall j \in V,
v_j \in \Re^n, \quad \forall j \in V.
```

考虑需求图 H = (V, E')，其中 E' = {(s_i, t_i) : i = 1, ..., k}。设 \Delta 为需求图中顶点的最大度。假设向量规划松弛的最优值为 \epsilon|E|。考虑以下算法，该算法类似于第 6.5 节中用于对 3-可着色图进行着色的算法。我们绘制 t = \lceil \log_2(\Delta/\epsilon) \rceil 个随机向量 r_1, ..., r_t。这 t 个随机向量定义了 2^t 个不同的区域，向量 v_i 可以落入这些区域：对于每个不同的可能性（即对于所有 j = 1, ..., t，r_j \cdot v_i \ge 0 或 r_j \cdot v_i < 0），对应一个区域。从图中移除所有边 (i, j)，使得 v_i 和 v_j 落在不同的区域。如果对于任何 s_i-t_i 对，仍然存在一条 s_i-t_i 路径，则移除所有与 s_i 相关的边。我们现在分析此算法。

- (a) 证明该向量规划是无权最小多切问题的松弛。

- (b) 对于任何 (i, j) \in E，证明 i 和 j 落在不同区域的概率至多为 t \cdot \sqrt{1 - v_i \cdot v_j}。

- (c) 证明对于任何 i = 1, ..., k，我们最终移除所有与 i 相关的边的概率至多为 \Delta 2^{-t}。

- (d) 证明被移除的边的期望数量至多为 O(\sqrt{\epsilon \log(\Delta/\epsilon)}|E|)。

对于最后一项，使用 Jensen 不等式可能会有所帮助，该不等式指出，对于任何凸函数 f（即 f''(x) \ge 0）和任何正数 p_i，

```
f \left( \frac{\sum_i p_i x_i}{\sum_i p_i} \right) \le \frac{1}{\sum_i p_i} \sum_i p_i f(x_i).
```

事实 5.8 中给出的算术-几何平均不等式是 Jensen 不等式的一个特例，其中 f(x) = -log x 且所有 p_i = 1。

### 13.3

在本题中，我们考虑前一题中无权最小多切问题的另一种算法，使用与上述相同的向量规划松弛。与之前一样，假设向量规划松弛的最优值为 \epsilon|E|，且 \Delta 为需求图中顶点的最大度。我们设置阈值 \alpha = C\sqrt{ln(\Delta/\epsilon)}，其中 C 为某个常数。假设我们绘制一个随机向量 r。考虑集合 S(\alpha) = \{i \in V : v_i \cdot r \ge \alpha\}，以及 S'(\alpha) = S(\alpha) - \bigcup_{k=1}^t \{s_i, t_i : s_i, t_i \in S(\alpha)\}；也就是说，S'(\alpha) 是 S(\alpha) 中的所有元素，除了那些 s_i, t_i 对同时落在 S(\alpha) 中的情况。

以下不等式将有助于算法的分析。设 v_i 和 v_j 为单位向量，r 为随机向量。设 \alpha 为满足 \alpha > 1 且 \overline{\Phi}(\alpha) < 1/3 的量。则

```
Pr[v_i \cdot r \ge \alpha \text{ and } v_j \cdot r < \alpha] = O(\sqrt{v_i \cdot v_j} \overline{\Phi}(\alpha) \sqrt{\log(1/\overline{\Phi}(\alpha))}).
```

- (a) 给出一个随机算法，该算法通过反复绘制随机向量 r 并考虑上述定义的集合 S'(\alpha) 来工作。证明该算法返回的多切的期望大小至多为

$$
\sum_{(i,j) \in E} \frac{\Pr[(i,j) \in \delta(S'(\alpha))]}{\Pr[i \in S'(\alpha) \text{ or } j \in S'(\alpha)]}.
$$

- (b) 证明对于任何 $(i,j) \in E$，

$$
\frac{\Pr[(i,j) \in \delta(S'(\alpha))]}{\Pr[i \in S'(\alpha) \text{ or } j \in S'(\alpha)]} \le O(\sqrt{v_i \cdot v_j})\alpha + \epsilon.
$$

- (c) 证明该随机算法返回的多切在期望中包含 $O(\sqrt{\epsilon \log(\Delta/\epsilon)})|E|$ 条边。

## 章节注释

第 13.1 节中给出的二次规划近似算法被多次重新发现。据我们所知，它最早出现在 Nemirovski, Roos, 和 Terlaky [234] 的论文中，随后出现在 Megretski [224] 和 Charikar 与 Wirth [67] 的论文中。我们在此的介绍遵循 Charikar 和 Wirth 的表述。

第 13.2 节中对 3-可着色图进行着色的近似算法归功于 Karger, Motwani, 和 Sudan [182]，但我们所呈现的分析遵循 Arora, Chlamtac, 和 Charikar [15]。练习 13.1 归功于 Karger 等人。通过改进的算法和分析，Arora 等人能够用 $O(n^{0.211})$ 种颜色对 3-可着色图进行着色。

独特游戏猜想最初由 Khot [192] 在一篇论文中提出。自那时以来，它在算法和复杂性理论领域引发了大量研究，并被用来证明相当多结果的条件硬度；我们将在第 16 章中更多地讨论该猜想。此处给出的独特游戏问题近似算法归功于 Trevisan [282]，Gupta 和 Talwar [150] 对其进行了略微改进的分析。Charikar, Makarychev, 和 Makarychev [65] 给出了定理 13.14 中提到的改进结果。定理 13.15 的硬度结果归功于 Khot, Kindler, Mossel, 和 O'Donnell [193]，以及 Mossel, O'Donnell, 和 Oleszkiewicz [227] 的结果。

练习 13.2 和 13.3 归功于 Steurer 和 Vishnoi [272]。练习 13.3 中给出的界限来自 Chlamtac, Makarychev, 和 Makarychev [72, Lemma A.2]。

## 原始-对偶法的进一步应用

在本章中，我们介绍了第 7 章中引入的标准原始-对偶算法和分析的两个更为复杂的应用。我们重新审视了在第 4.4 节和第 5.7 节中讨论的奖金收集 Steiner 树问题，并为其给出了一个原始-对偶 2-近似算法。我们还重新审视了在第 7.2 节中介绍的无向图反馈顶点集问题，并为该问题也给出了一个原始-对偶 2-近似算法。在这种情况下，我们必须为该问题给出一个替代的整数规划公式，因为之前的公式存在积分差距，这意味着第 7.2 节中的 O(log n)-近似算法是使用该节公式所能达到的最佳结果（在常数因子范围内）。

### 14.1 奖金收集 Steiner 树问题

在本节中，我们重新审视了在第 4.4 节中介绍并在第 5.7 节中进一步讨论的奖金收集 Steiner 树问题。我们表明，可以使用原始-对偶算法为该问题提供一个 2-近似算法；这改进了先前给出的算法的性能保证，且原始-对偶算法不需要求解线性规划松弛。回顾，在本问题中，我们给定一个无向图 G = (V, E)，所有 e \in E 的边权重 c_e >= 0，一个选定的根顶点 r \in V，以及所有 i \in V 的罚金 \pi_i >= 0。目标是找到一棵包含根顶点 r 的树 T，以最小化 T 中边的权重加上不在 T 中的顶点的罚金；即，\sum_{e \in T} c_e + \sum_{i \in V - V(T)} \pi_i，其中 V(T) 是树中的顶点集合。

我们首先给出该问题的一个不同的整数规划公式。我们有决策变量 x_e \in \{0, 1\}，指示边 e \in E 是否是树的一部分。我们还对所有 X \subseteq V - r 有变量 z_X \in \{0, 1\}，其中 z_X = 1 表示 X 是树未覆盖的顶点集合，否则 z_X = 0。然后我们需要一个约束，强制对于任何子集 S \subseteq V，要么 S 是树未覆盖顶点集合的子集，要么 S 中的某些顶点被树覆盖。我们通过以下约束实现这一点：

```
\sum_{e \in \delta(S)} x_e + \sum_{X: X \supseteq S} z_X \ge 1,
```

因为如果对于某些 \( e \in \delta(S) \) 有 \( x_e = 1 \)，那么 \( S \) 中至少有一个顶点被树覆盖。设 \( \pi(X) = \sum_{i \in X} \pi_i \)。那么我们有以下整数规划公式：

minimize \(\sum_{e \in E} c_e x_e + \sum_{X \subseteq V - r} \pi(X) z_X\)
subject to \(\sum_{e \in \delta(S)} x_e + \sum_{X: X \supseteq S} z_X \ge 1, \quad \forall S \subseteq V - r,\)
\( x_e \in \{0, 1\}, \quad \forall e \in E,\)
\( z_X \in \{0, 1\}, \quad \forall X \subseteq V - r.\)

与第 7.3 节和第 7.4 节中的最短 s-t 路径问题和广义 Steiner 树问题的情况一样，可以通过最大流/最小割定理表明，在任何可行解中，都存在一棵将根 r 连接到每个不属于某些 z_X = 1 的集合 X 的顶点 i 的树。

如果我们将积分条件 \( x_e \in \{0, 1\} \) 和 \( z_X \in \{0, 1\} \) 替换为 \( x_e \ge 0 \) 和 \( z_X \ge 0 \)，并对该线性规划求对偶，我们得到以下结果：

maximize \(\sum_{S \subseteq V - r} y_S\)
subject to \(\sum_{S: e \in \delta(S)} y_S \le c_e, \quad \forall e \in E,\)
\(\sum_{S: S \subseteq X} y_S \le \pi(X), \quad \forall X \subseteq V - r,\)
\( y_S \ge 0, \quad \forall S \subseteq V - r.\)

请注意，对偶 LP 有两种类型的约束：一种与边相关，另一种与顶点集合相关。为了方便，我们引入一些关于集合约束的记号：

**定义 14.1：** 对于给定的顶点集合 X（其中 \( r \notin X \））和对偶可行解 y，我们称 \( p(X, y, \pi) = \pi(X) - \sum_{S: S \subseteq X} y_S \) 为集合 X 的剩余势能。

我们现在在算法 14.1 中给出我们的原始-对偶算法。与广义 Steiner 树算法的情况一样，我们维护一个可行的对偶解 y（最初全为零）和一个不可行的原始解 F（最初为空集）。我们将 F 的连通分量分为两类：活跃和非活跃。包含根的连通分量始终是非活跃的。任何其势能 \( p(C, y, \pi) \) 为零的分量 C 也是非活跃的。请注意，这对应于一个紧的对偶约束，其中 \( \sum_{S: S \subseteq C} y_S = \pi(C) \)，因此我们不能在不使对偶解变得不可行的情况下增加对偶变量 \( y_C \)。我们均匀地增加所有活跃分量相关的对偶变量，直到两种对偶约束中的一种变得紧。如果对于某个活跃集合 C 的某些 \( e \in \delta(C) 的边 e 相关的约束变得紧，我们将 e 添加到 F 并继续。如果对于某个集合 C 相关的约束变得紧（且其势能变为零），我们将 C 设为非活跃并继续。当 F 的所有连通分量都变为非活跃时，我们结束主循环。

与广义 Steiner 树算法一样，我们有一个最终的清理步骤，其中我们按添加到 F 的顺序的逆序考虑所有添加到 F 的边。我们首先让 F' 成为包含根顶点 r 的 F 的连通分量。然后我们按添加到 F 的顺序的逆序遍历 F' 的边。

