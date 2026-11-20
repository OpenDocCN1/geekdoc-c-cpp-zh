

## 记号

'Bad' 事件 $B_1, \dots, B_n$.

对每个 $i$，令 $D_i \subseteq \{B_1, \dots, B_n\} \setminus \{B_i\}$ 表示 $B_i$ 的依赖项；并令 $D_i^+ = D_i \cup \{B_i\}$。

令 $x_1, \dots, x_m$ 为底层随机变量。

对于事件 $B_i$，令 $\mathrm{vbl}(B_i) = \{x_j : B_i \text{ 依赖于 } x_j\}$。

如果 $B_i$ 发生，我们说 $B_i$ 被违反。

## LLL

如果存在 $x_1, \dots, x_n \in [0, 1)$ 使得对所有 $i$，
$$Pr(B_i) \le x_i \prod_{j \in D_i} (1 - x_j)$$
则
$$Pr\left(\bigcap \bar{B_i}\right) = Pr\left(\bigwedge_{i=1}^n \bar{B_i}\right) > 0.$$

## 算法版本

此外，我们可以在期望时间 $\le \sum_{i=1}^n x_i/(1-x_i)$ 内找到一个不违反任何 $B_i$ 的 $\{x_1, \dots, x_n\}$ 设置。

## 算法如下

- 1. 为 $x_1, \dots, x_n$ 选择一个初始赋值。
- 2. 如果某个 $B_i$ 被违反（如果多个 $B_i$ 被违反，任选一个），则重新采样 $\mathrm{vbl}(B_i)$。重复

令算法的执行表示为
$$E := E(1), \dots, E(T)$$
其中 $E(t)$ 是时间 $t$ 时被重新采样的事件 $B_i$。

我们将定义与 $E$ 对应的一组见证树。

对于树 $T$，令 $V(T)$ 表示其顶点，对于 $v \in V(T)$，令 $\mathrm{Depth}(v) = Q(v) = v$ 的深度 = $v$ 到 $T$ 根的距离，其中 $Q(r) = 0$ 且其子节点深度为 1，等等。

对每个 $t' \in \{1, \dots, T\}$：

按如下方式创建见证树 $T(t')$：

- 将事件 $E(t')$ 作为根

对 $t = t' - 1$ 递减至 $1$：

- 将 $E(t)$ 添加为当前树中深度最大且与 $E(t)$ 相交的节点 $E(j)$ 的子节点
- 如果不存在这样的 $E(j)$，则省略 $E(t)$

注意，在见证树中：

- 所有子节点的标签互不相同，且
- 每个事件 $B_i$ 在每个深度最多出现一次。

为什么？如果添加 $B_i$ 且它已经在深度 $d$ 出现，则可以将 $B_i$ 添加为该深度 $d$ 节点（或更高深度节点）的子节点。

### 引理 0：固定一个见证树 $T$。

$$Pr(T \text{ 出现在 } E) = \prod_{v \in V(T)} Pr(B_v)$$

其中 $B_v$ 是节点 $v$ 对应的事件。

### 证明：

固定一个见证树 $T$。

按深度从高到低对顶点 $V(T)$ 进行排序，即先处理最高深度的叶子，然后自底向上处理树。

考虑以下算法：

按顺序遍历 $V(T)$。

对于顶点 $v$，重新采样 $\mathrm{vbl}(B_v)$。

如果对于所有 $v \in V(T)$，$B_v$ 的重新采样都违反了该事件 $B_v$，则称 $T$ 被违反。

注意，$Pr(T \text{ 被违反}) = \prod_{v \in V(T)} Pr(B_v)$，因为每个 $B_v$ 仅依赖于 $\mathrm{vbl}(B_v)$，并且这些在此时被重新采样。

现在回到原始算法和执行 $E$。

对于每个变量 $x_{ij}$，想象一个无限的 $x_{ij}$ 重新采样列表。

对于顶点 $v \in V(T)$，考虑在 $T$ 上的算法中对 $\mathrm{vbl}(B_v)$ 的重新采样。

考虑 $x_{ij} \in \mathrm{vbl}(B_v)$。

注意，$x_{ij}$ 不会在 $T$ 的同一层级上再次出现。

因此，令 $n_{jv}$ 为由于发生深度 $> \mathrm{depth}(v)$ 的事件 $B_e$ 而导致的 $x_{ij}$ 重新采样次数。

注意，在 $E$ 的算法中，$x_{ij}$ 在 $B_v$ 之前恰好被重新采样 $n_{jv} + 1$ 次（+1 是为了 $x_{ij}$ 的初始设置）。

使用树算法确定变量 $x_1, \dots, x_m$ 的随机选择，然后也用于该算法（与 -1 一起），以便树中 $x_j$ 的第一次重新采样给出 $E$ 中 $x_j$ 的初始设置。

这样一来，如果 $B_v$ 在 $T$ 中被违反，那么在 $E$ 中对应的时间 $t$ 时，事件 $B_v$ 将在此时间之前被违反。

因此，$Pr(T \text{ 出现在 } E) \le Pr(T \text{ 被违反})$。

并且由于 $Pr(T \text{ 出现在 } E) = \prod_v Pr(B_v)$，这证明了引理。

对于事件 $B_i$，令 $N_i$ 为 $B_i$ 在原始算法 $E$ 中被重新采样的次数。

注意，算法的运行时间与 $\sum_{i=1}^n N_i$ 成正比。

并且，$N_i :=$ 执行 $E$ 中根为 $B_i$ 的树的数量。

为了证明主定理，我们需要证明：

### 引理 1：

$$E[N_i] \le \frac{x_i}{1-x_i}$$

考虑以下加尔顿-沃森树（这是一个随机树）：

将根固定为 $B_i$。

对于节点 $B_j$：

对每个 $B_k \in D_j^+$：

- 以概率 $x_k$ 将 $B_k$ 添加为 $B_j$ 的子节点
- 并以概率 $1-x_k$ 省略

如果添加了 $B_k$，则重复。

固定一个根为 $B_i$ 的树 $T$。

令 $\mathbb{P}_T := \Pr(\text{G-W 过程产生 } T)$。

### 引理 2：

$$\mathbb{P}_T = \frac{1-x_i}{x_i} \prod_{v \in V(T)} x'_v$$

其中 $x'_i = x_i \prod_{j \in D_i} (1-x_j)$。

### 引理 2 的证明：

对于 $v \in V(T)$，令 $W_v = D_{B_v}^+ \setminus N_{B_v}^-(v)$

因为根是固定的 = $B_v$ 在 $T$ 中不是 $v$ 子节点的依赖项。

那么，
$$\mathbb{P}_T = \frac{1}{x_i} \prod_{v \in V(T)} x_v \prod_{u \in W_v} (1-x_u) \leftarrow \text{不以概率 } 1-x_u \text{ 包含 } B_v \text{ 必须以概率 } x_v \text{ 添加 } B_v$$

$$= \frac{1-x_i}{x_i} \prod_{v \in V(T)} \frac{x_v}{1-x_v} \prod_{u \in D_v^+} (1-x_u)$$
$$= \frac{1-x_i}{x_i} \prod_{v \in V(T)} x_v \prod_{u \in D_v} (1-x_u)$$
$$= \frac{1-x_i}{x_i} \prod_{v \in V(T)} x'_v$$

现在我们可以通过界定 $E[N_i]$ 来证明引理 1。

### 引理 1 的证明：

$$E[N_i] = \sum_{\tau} Pr(\tau \text{ 出现在 } E)$$
$$\le \sum_{\tau} \prod_{v \in V(\tau)} Pr(B_v) \quad (\text{由引理 0})$$
$$\le \sum_{\tau} \prod_{v} x_v' \quad (\text{由 LLL 的假设})$$
$$= \frac{x_i}{1-x_i} \sum_{\tau} Pr_{\tau} \quad (\text{由引理 2})$$
$$\le \frac{x_i}{1-x_i} \quad \text{因为 } \sum_{\tau} Pr_{\tau} = 1 \text{ 因为 G-W 过程产生 1 棵树。}$$

这证明了 LLL 的算法版本。

## 一般 Lovász 局部引理的构造性证明

Robin A. Moser*
理论计算机科学研究所
计算机科学系
ETH Zürich, 8092 Zürich, Switzerland
robin.moser@inf.ethz.ch

Gábor Tardos†
计算机科学学院
西蒙弗雷泽大学
Burnaby, BC, Canada
和
雷尼研究所
Budapest, Hungary
tardos@cs.sfu.ca

2009 年 5 月

## 摘要

Lovász 局部引理 [17] 是一种强大的工具，用于非构造性地证明满足一组规定标准的组合对象的存在。在他的突破性论文 [Be91] 中，Beck 展示了在某些更严格的条件下可以给出一个构造性变体。随后，在若干出版物 [Al69, MR98, CS00, Mos06, ST06, Mos08] 中展示了他程序的简化及其限制的放宽。在 [Mos09] 中，提出了一种在可忽略限制下工作的构造性证明，用有界出现可满足性问题来表述。在本文中，我们重新表述并改进了这些发现，以便直接应用于几乎所有已知的一般局部引理应用。

关键词和短语。Lovász 局部引理，构造性证明，并行化。

## 1 引言

令 $\mathcal{A}$ 为概率空间中一组相互独立的事件的有限集合。这些事件都不发生的概率恰好为 $\prod_{A \in \mathcal{A}}(1 - \Pr[A])$。特别是，只要 $\mathcal{A}$ 中没有事件概率为 1，这个概率就是正的。László Lovász 著名的局部引理 [Lov75] 允许事件之间有有限的依赖，但仍然得出结论：如果各个事件的概率有界，则以正概率没有任何事件发生。以下是该引理的一个非常一般的形式。

### 定理 1.1。

[17] 令 $\mathcal{A}$ 为概率空间中事件的有限集合。对于 $A \in \mathcal{A}$，令 $\Gamma(A)$ 为 $\mathcal{A}$ 的一个子集，满足 $A$ 与事件集合 $A \setminus (\{A\} \cup \Gamma(A))$ 独立。如果存在实数赋值 $x : A \rightarrow (0, 1)$ 使得

$$\forall A \in \mathcal{A} : \Pr[A] \le x(A) \prod_{B \in \Gamma(A)} (1 - x(B)),$$

则避免 $\mathcal{A}$ 中所有事件的概率至少为 $\prod_{A \in \mathcal{A}}(1 - x(A))$，特别是它是正的。

*研究得到 SNF 资助 200021-118001/1
†得到 NSERC 资助 329527，以及 OTKA 资助 T-046234、AT-048826 和 NK-62321 的支持

