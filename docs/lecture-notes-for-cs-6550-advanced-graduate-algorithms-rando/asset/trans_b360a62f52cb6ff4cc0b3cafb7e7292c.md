

## 无向图 G=(V,E)。记号：n=|V|，m=|E|。

## 割 (S, \bar{S})：

对于 S \subset V, \delta(S) = E(S, \bar{S}) = \{(v,w)\in E: v\in S, w\in \bar{S}\}

目标：找到一个使 |\delta(S)| 最小的割 (S, \bar{S})。

## 最小割问题

## 与之密切相关的最小 st-割问题：

给定 s, t \in V，找到满足 s\in S, t\in \bar{S} 且使 |\delta(S)| 最小的割 (S, \bar{S})。

可使用最大 st-流求解，耗时 O(nm \log(n^2/m))。通过运行 n-1 个最小 st-割问题（固定 s，其余各点）可得到最小割。可以在总时间内完成。

## 今日：Karger 算法 (93)

- 更简单
- 更快 (Karger&Stein 96)

## 基本操作：收缩边

多重图：顶点之间可能存在多条边

自环：对于 v \in V，边 (v,v)。

对于没有自环的多重图 G=(V,E)：

对于边 (v,w) \in E：

定义 G/e 为收缩 e=(v,w) 后得到的图 G。

- 1. 用新顶点 z 替换 v 和 w。
- 2. 将所有边 (v,y) 或 (w,y) 替换为 (z,y)。
- 3. 删除指向 z 的自环。

### 观察

令 G' = G/e，其中 e=(v,w) \in E。
对于 G 中的割 (S, \bar{S})，若 v,w \in S（或 v,w \in \bar{S}），
则 (S, \bar{S}) 也在 G' 中，
反之亦然。
对所有满足 v,w \in S 的 S \subset V，有 \delta_G(S) = \delta_{G/e}(S)。
（保留不跨越 e 的割。）

## 想法！收缩直至仅剩 2 个顶点。

最后剩下的 2 个顶点 v 和 w 对应原始图 G 中的一个割 (S, \bar{S})。

## 应收缩哪些边？

固定 G 中的一个割 (S, \bar{S})。

不希望选择 \delta(S) 中的边 e 进行收缩。

若 |\delta(S)| 为最小大小，则它很小。

因此从 E 中随机选择一条边。

## Karger 最小割算法：

令 G = (V, E) 为输入图。

重复直至 |V| = 2：

- 1. 从 E 中等概率随机选择一条边 e=(v,w)。
- 2. 令 G = G/e。

输出最终 2 个顶点对应的割。

### 引理：对于图 \( G=(V,E) \)，设 \( \delta(S) \) 为
最小割。

\( \Pr(\text{Karger 算法输出 } \delta(S)) \ge \frac{1}{\binom{n}{2}} \)

证明：对于 Karger 算法，设 \( e_1, e_2, e_3, ..., e_{n-3} \)
表示按顺序收缩的边。

\( \Pr(\text{算法输出 } \delta(S)) = \Pr(e_1, e_2, ..., e_{n-3} \notin \delta(S)) \)

令 \( k = |\delta(S)| \)。

\( \Pr(e_1 \notin \delta(S)) = 1 - \Pr(e_1 \in \delta(S)) = 1 - \frac{k}{m} \)

m 是多少？希望用 n 表示其下界。

对任意 \( v \in V \)，\( (v, V \setminus \{v\}) \) 是一个割。

其大小 \( \ge k \)，故 \( \deg(v) \ge k \)。

因此，\( m \ge kn/2 \)

且 \( \Pr(e_1 \notin \delta(S)) \ge 1 - \frac{k}{kn/2} = 1 - \frac{2}{n} \)。

若 \( e_i \notin \delta(S) \)，则在 \( G_i = G \setminus e_i \) 中，\( |\delta_{G_i}(S)| = k \)。\( G_i \) 中有多少条边？有 \( n-1 \) 个顶点。\( G_i \) 中的每个割都对应 \( G \) 中的一个割（但仅部分 \( G \) 中的割对应 \( G_i \) 中的割）。因此 \( G_i \) 中的最小割 \( \ge k \)

\( \Pr(e_2 \notin \delta(S) \mid e_1 \notin \delta(S)) \ge 1 - \frac{2k}{(n-1)k} = 1 - \frac{2}{n-1} \)

对于事件 \( \mathcal{E}, \mathcal{F} \)，
\( \Pr(\mathcal{E} \cap \mathcal{F}) = \Pr(\mathcal{E})\Pr(\mathcal{F} \mid \mathcal{E}) \)
\( = \Pr(\mathcal{E}) \frac{\Pr(\mathcal{F} \cap \mathcal{E})}{\Pr(\mathcal{E})} \)

\( \Pr(\text{算法输出 } \delta(S)) = \Pr(e_1, ..., e_{n-3} \notin \delta(S)) \)
\( = \Pr(e_1 \notin \delta(S)) \Pr(e_2 \notin \delta(S) \mid e_1 \notin \delta(S)) \)
\( \times ... \times \Pr(e_{n-3} \notin \delta(S) \mid e_1, ..., e_{n-4} \notin \delta(S)) \)
\( = \Pr(e_1 \notin \delta(S)) \prod_{j=1}^{n-3} \Pr(e_{j+1} \notin \delta(S) \mid e_1, ..., e_j \notin \delta(S)) \)

\( = \prod_{j=0}^{n-3} (1 - \frac{2}{n-j}) \)
\( = (1 - \frac{2}{n}) (1 - \frac{2}{n-1}) \times ... \times (1 - \frac{2}{3}) \)
\( = (\frac{n-2}{n}) (\frac{n-3}{n-1}) (\frac{n-4}{n-2}) \times ... \times (\frac{1}{3}) \)
\( = \frac{1}{n(n-1)} \)
\( = \frac{1}{\binom{n}{2}} \)

## 如何提高成功概率？

运行 \( l(\hat{\alpha}) \) 次，输出找到的最佳（最小）割。

\(\Pr(\text{所有 } l(\hat{\alpha}) \text{ 次运行均未找到最小割}) \le (1 - \frac{1}{\binom{n}{2}})^{l(\hat{\alpha})} \le e^{-l} \quad \Pr(\text{至少有 } 1 \text{ 次运行找到最小割}) \ge 1 - e^{-l}\)

## 运行时间：每次运行耗时 \( O(n^2) \)

为什么？采用邻接矩阵表示后，每次收缩耗时 \( O(n) \)。

\(\Rightarrow O(n^4 / \log n) \text{ 时间可使错误概率 } \le 1/\text{poly}(n)。\)

## 更快版本：[Karger-Stein]

初始收缩很可能是正确的，但后续收缩不太可能正确。因此末尾需要更多运行。

\(\Pr(\delta(S) \text{ 存活至 } \ell \text{ 个顶点})\)

\(\ge (\frac{n-2}{n})(\frac{n-3}{n-1}) \times \dots \times (\frac{\ell}{\ell+2})(\frac{\ell-1}{\ell+1})\)
\(= \frac{\ell(\ell-1)}{n(n-1)}\)
\(= \frac{\binom{\ell}{2}}{\binom{n}{2}}\)

当 \(\ell = \frac{n}{\sqrt{2}}\) 时，成功概率 \(= \frac{\binom{n/\sqrt{2}}{2}}{\binom{n}{2}}\)

\(= \frac{(\frac{n}{\sqrt{2}})(\frac{n}{\sqrt{2}}-1)}{(n)(n-1)} = 1/2\)

因此当剩下 \(\frac{n}{\sqrt{2}}\) 个顶点时进行“倍增”。

## 更好的算法：

从多重图 G 开始
若 G 至少有 6 个顶点。
执行两次并取两者中的最佳结果。

- 1. 运行 Karger 算法直至剩下 $\frac{n}{\sqrt{2}} + 1$ 个顶点
- 2. 对此剩余图递归。

## 运行时间：

$T(n) = 2T(\frac{n}{\sqrt{2}}) + O(n^2) = O(n^2 \log n)$

成功概率是多少？

我们以至少 1/2 的概率成功收缩至 \(\frac{n}{\sqrt{2}}\) 个顶点

令 P(n) 为 n 个顶点时的成功概率。

一次运行成功的概率 \(\ge \frac{1}{2} P(\frac{n}{\sqrt{2}})\)
两次运行均不成功的概率
\(\le (1 - \frac{1}{2} P(\frac{n}{\sqrt{2}}))^2\)
至少有一次运行成功：
\(P(n) \ge 1 - (1 - \frac{1}{2} P(\frac{n}{\sqrt{2}}))^2\)

解得 \(P(n) \ge \Omega(1/\log n)\)

因此若运行 \(2^{O(\log^2 n)}\) 次，则
成功概率 \(\ge 1 - \frac{1}{\text{poly}(n)}\)
\(\Rightarrow\) 总运行时间 \(O(n^2 \log^3 n)\)

## 推论：对于任意图 G=(V,E)

最小割的数量不超过 \binom{n}{2} 个。

- 对任意特定的最小割，可找到它
- 通过 Karger 原始算法，概率 \ge \frac{1}{\binom{n}{2}}
- 算法。
- 因此可找到所有最小割
- 在多项式时间内。

若未找到最小割的概率 \le \frac{1}{n^{10}}

则未找到所有最小割的概率 \le \frac{1}{n^8}

```
Pr(not finding one of the min-cuts)
= Pr(\bigwedge_{i=1}^{\binom{n}{2}} not finding i-th min-cut)
\le \sum_{i=1}^{\binom{n}{2}} Pr(not finding i-th min-cut)
\le \binom{n}{2} \frac{1}{n^{10}} \le \frac{1}{2n^8} \le \frac{1}{n^8}
```

## Karger 最小割算法讲义。

Eric Vigoda
乔治亚理工学院
最后更新于 7530 课程 - 随机算法，2010 年春季。

今日主题：Karger 最小割算法。

令 G = (V, E) 为无向图。设 n = |V|，m = |E|。

对于 S \subset V，集合 \delta(S) = \{(u, v) \in E : u \in S, v \in \overline{S}\} 是一个割，因为从 G 中移除它们会使 G 分成多个连通分量。

目标：找到大小最小的割。

与之密切相关的是最小 st-割问题。在此问题中，对于指定顶点 s 和 t，我们仅关注满足 s \in S, t \notin S 的割 \delta(S)。

传统上，最小割问题通过求解 n-1 个最小 st-割问题来解决。在最小 st-割问题中，输入为两个顶点 s 和 t，我们的目标是找到满足 s \in S 且 t \notin S 且使割 (S, \overline{S}) 大小（即 |\delta(S)|）最小的集合 S。最小 st-割的大小等于最大 st-流的值（由线性规划对偶性等价）。求解最大 st-流的最快算法运行时间为 O(nm log(n^2/m)) [1]。事实上，所有 n-1 次最大 st-流计算可以同时完成，时间复杂度相同 [2]。

Karger [3] 设计了一个简单而巧妙的算法来求解最小割问题（不带 st 条件），且无需任何最大流计算。Karger 和 Stein [3] 对 Karger 算法的改进也比上述使用最大 st-流计算的方法更快。我们将介绍 Karger 算法，随后介绍该改进。

算法中的基本操作是收缩边，如下定义。算法最初以简单图作为输入，随后需要考虑多重图。在多重图中，一对顶点之间可能存在多条边。我们的多重图中不存在形式为 (v, v) 的边；我们将这类边称为“自环”。

定义 1 设 G = (V, E) 为无自环的多重图。对于 e = \{u, v\} \in E，关于 e 的收缩，记作 G/e，由以下步骤形成：

- 1. 用新顶点 w 替换顶点 u 和 v。
- 2. 将所有边 (u, x) 或 (v, x) 替换为边 (w, x)。
- 3. 删除指向 w 的自环。G/e 是一个多重图。

关键观察是，如果收缩边 (u, v)，则保留那些 u 和 v 都在 S 中或都在 \overline{S} 中的割。

观察 2 设 e = (u, v) \in E。G 中不包含任何边 (u, v) 的割与 G/e 中的割之间存在一一对应关系。事实上，对于满足 u, v \in S 的 S \subset V，有 \delta_G(S) = \delta_{G/e}(S)（将 u 和 v 替换为 w）。

算法的想法是收缩 n-2 条边，然后剩下两个顶点。这两个顶点对应原始图的一个划分 (S, \overline{S})，以及两顶点图中剩余的边

1 基于 Tom Hayes 于 2003 年冬季学期在芝加哥大学最初准备的讲记。

