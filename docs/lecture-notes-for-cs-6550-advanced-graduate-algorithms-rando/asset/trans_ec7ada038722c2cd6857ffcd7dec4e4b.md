

- 如果 e 未出生，则什么都不会发生。
- 如果 f 出生，则分配给 u 的任何电荷都会转移到槽 (e, u)，v 的情况类似。

显然，这种重新分配继续维持 [CS1]。更重要的是，当分配给某个槽 (f, u) 的电荷转移到槽 (e, u) 时，必然是 e 杀死了 f，这意味着 wt(e) >= wt(f)，从而维持了 [CS2]。

流过程中创建的总电荷为 wt(M*)。请注意，分配有电荷的槽必须与一个已出生的边相关联，因此该边位于某个杀戮树中。每条边恰好有两个槽。对于被杀死的边（即 T(S) 中的边），其两个槽中一个槽的电荷会转移到与其杀手相关联的槽。因此，根据不变式 [CS2]，与 e 相关联的槽分配的总电荷最多为 (1 + alpha)wt(e)（如果 e 在 T(S) 中）或最多为 2(1 + alpha)wt(e)（如果 e 在 S 中）。该主张成立。

使用上述两个主张，

wt(M*) <= (1 + alpha)(wt(T(S)) + 2wt(S))
<= (1 + alpha)(wt(S)/alpha + 2wt(S))
= (1/alpha + 3 + 2alpha)wt(S).

由于 S 是算法 25 输出的匹配，定理 15.3.1 已证明，其中 c_a = alpha^-1 + 3 + 2alpha。

alpha 的最佳选择（可最小化表达式 (15.1)）为 1/sqrt(2)。这给出了近似因子的上界 c_a = 3 + 2sqrt(2)。

上述 MWM 算法及其分析是对 Feigenbaum 等人 [FKM+05] 和 McGregor [McG05] 思想的全新阐述。自那些早期著作发表以来，关于 MWM 的进一步算法源源不断 [Zel08, ELMS11, CS14]，不断改进近似因子，最终 culminated in Paz 和 Schwartzman 的算法 [PS19]，该算法实现了 (2 + epsilon)-近似。还有关于多流半流式算法的研究 [AG13]，其中可以实现 (1 + epsilon)-近似。

## 练习

15-1 我们将算法 25 称为 alpha-改进算法。正如我们的分析所示，设置 alpha = 1/sqrt(2) 可使我们得到 MWM 的一流 (3 + 2sqrt(2))-近似。

假设现在给定 epsilon > 0，并且我们以 alpha = epsilon/3 的设置运行 alpha-改进算法的额外遍（第一遍仍使用 alpha = 1/sqrt(2)），并将第 i 遍的输出作为第 (i + 1) 遍的初始 M。令 M_i 表示第 i 遍的输出。在第 (i + 1) 遍之后，当满足以下条件时我们停止：

wt(M_{i+1}) / wt(M_i) <= 1 + alpha^3 / (1 + 2alpha + alpha^2 - alpha^3)，其中 alpha = epsilon/3。

证明该多遍算法进行 O(epsilon^-3) 遍，并输出 MWM 的 (2 + epsilon)-近似。

## 第 16 单元

### 图草图

第 14 单元中的图算法使用了特别简单的逻辑：每条边要么被保留，要么被丢弃，具体取决于某个易于检查的标准。这种简单性的代价是无法处理边删除。在本单元中，我们在 turnstile 流设置中考虑图问题，因此一个标记可以插入或删除一条边，或者更一般地，增加或减少其重数。

能够处理此类流的算法利用了在第 5 单元中提出的基本观察：线性草图自然支持 turnstile 更新。这些算法的巧妙之处在于构建正确的线性草图。此类算法最初由 Ahn、Guha 和 McGregor 在有影响力的论文 [AGM12] 中开发，其底层草图技术现被称为 "AGM 草图"。该草图随后使我们能够仅使用半流式空间，在 turnstile 图流中解决 CONNECTEDNESS 和 BIPARTITENESS（以及许多其他问题）。

#### 16.1 边界边的价值

我们针对 CONNECTEDNESS 和 BIPARTITENESS 的算法将基于从给定顶点集合的*边界*中*采样边*这一原语。稍后，我们将介绍一种流友好的数据结构——即一种线性草图——来实现这一原语。

**定义 16.1.1.** 设 $G = (V, E)$ 为一个图。对于每个 $S \subseteq V$，$S$ 的*边界*定义为
$$
\partial S := \{ e \in E : |e \cap S| = 1 \},
$$

即，恰好有一个端点在 $S$ 中的边的集合。如果 $G'$ 是多重图，我们基于由 $G'$ 中重数非零的边组成的底层简单图来定义边界。

在平凡情况 $S = \emptyset$ 和 $S = V$ 中，我们有 $\partial S = \emptyset$。如果 $\emptyset \neq S \neq V$，我们称 $S$ 为顶点的*非平凡*子集。以下是关于此类子集的一个简单引理，你可以自行证明。

**引理 16.1.2.** 设 $S$ 为 $G$ 的顶点的非平凡子集。那么 $\partial S \neq \emptyset$ 当且仅当 $S$ 是 $G$ 的*一些，但不是全部*连通分量的并。特别是，如果 $G$ 是连通的，则 $\partial S \neq \emptyset$。

现在，假设我们以某种方式处理了 turnstile 图流，生成了一个可查询边界边的数据结构 $\mathscr{B}$。具体来说，当用参数 $S$ 查询 $\mathscr{B}$ 时，它要么返回 $\partial S$ 中的某条边（可能是根据某个分布的随机边），要么声明 $\partial S = \emptyset$。我们将称 $\mathscr{B}$ 为 $G$ 的*边界采样器*。让我们看看如何使用 $\mathscr{B}$ 来解决我们的图问题。

#### 16.1.1 使用边界边测试连通性

为了了解为什么寻找边界边有用，让我们考虑一个连通的输入图 $G = (V, E)$。

假设我们将 V 划分为 $k \ge 2$ 个非空子集 $C_1, \dots, C_k$，我们称这些子集为簇。引理 16.1.2 表明，这些簇中的每一个都必须具有非空边界。假设我们逐个用参数 $C_1, \dots, C_k$ 查询 $\mathscr{B}$，并收集返回的边 $e_1, \dots, e_k$。这些边必然是簇间边，我们可以使用这些边来合并彼此连接的簇。如果每个 $C_i$ 诱导的子图一开始就碰巧是连通的，那么在合并之后，我们再次得到连通簇的划分。

从单例簇的划分开始——这显然是连通簇的划分——并迭代上述边界查询和合并过程，我们最终会将所有内容合并为一个单一簇。此时，我们已经确信 $G$ 确实是连通的。事实上，我们可以说得更多：通过查询 $\mathscr{B}$ 获得的边足以连接 $G$ 中的所有顶点，因此包含 $G$ 的一棵生成树。

我们在算法 26 中将上述直觉形式化，该算法在给定边界采样器 $\mathscr{B}$ 的访问权限的情况下，计算一般（可能不连通）图的生成森林。请注意，这不是一个流式算法！它应在图流被处理并创建 $\mathscr{B}$ 之后调用。像往常一样，输入图的顶点集被假设为 $[n]$。

```
Algorithm 26 Compute edges of spanning forest using boundary sampler
function SPANNINGFOREST(vertex set V, boundary sampler B)
   F <- empty
   C <- {{v} : v in V}  // initial partition into singletons
   repeat
     query B(C) for each C in C and collect returned edges in H  // B(C) yields an arbitrary edge in ∂C
     F <- spanning forest of graph (V, F U H)
     C <- {V(T) : T is a connected component of (V, F)}  // new partition after merging clusters
   until H = empty  // stop when no new boundary edges found
   return F
```

考虑算法 26 如何处理连通的输入图 $G$。令 $F_i$ 和 $C_i$ 表示第 4 行循环第 $i$ 次迭代开始时 $F$ 和 $C$ 的值。令 $H_i$ 表示第 $i$ 次迭代中收集的集合 $H$。令 $k_i = |C_i|$。等价地，$k_i$ 是森林 $(V, F_i)$ 的连通分量数。那么，$k_{i+1}$ 正好是将每个簇视为“超顶点”的图 $(C_i, H_i)$ 的连通分量数。如果 $k_i > 1$，根据引理 16.1.2，这个 $k_i$ 顶点图没有孤立顶点，因此 $k_{i+1} \le k_i / 2$。（确切说明在什么情况下会出现 $k_{i+1} = k_i / 2$ 是有启发性的。）

由于 $k_i = n$，可知 $k_i$ 在第 4 行循环中最多经过 $\lceil \log n \rceil$ 次迭代后达到 1。此外，当 $k_i$ 变为 1 时，图 $(V, F_i)$ 变为连通，因此 $F_i$ 是 $G$ 的一棵生成树。

最后，考虑算法 26 如何处理一般输入图 $G$，其连通分量为 $G_1, \dots, G_t$。将上述论证分别应用于每个分量，我们看到该算法在 $O(\max_{i \in [t]} \log |V(G_i)|) = O(\log n)$ 次迭代后终止，并返回 $G$ 的生成森林。

#### 16.1.2 测试二分性

一个巧妙的想法现在使我们也能解决 BIPARTITENESS。关键观察是该问题归约为 CONNECTEDNESS。

图 $G = (V, E)$ 的二分双重覆盖定义为图 $(V \times \{1, 2\}, E')$，其中 $E' = \{ \{(u,1), (v,2)\} : \{u,v\} \in E \}$。

重要的是要注意 $|E'| = 2|E|$，因为每个 $\{u,v\} \in E$ 实际上既产生 $\{ \{(u,1), (v,2)\} \}$ 也产生 $\{ \{(v,1), (u,2)\} \}$。更简洁地说，双重覆盖是张量积 $G \times K_2$。一个示例见图 16.1。

以下是关于此构造 $G \times K_2$ 我们需要的重要引理。我们跳过证明，这是初等图论的一个很好的练习。

**引理 16.1.3.** 连通图 $G$ 是二分图当且仅当 $G \times K_2$ 不连通。更一般地，对于具有 $k$ 个连通分量的图 $G$：

