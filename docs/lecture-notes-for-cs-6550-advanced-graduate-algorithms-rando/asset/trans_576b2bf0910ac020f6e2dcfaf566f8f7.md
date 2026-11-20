

[PS19] Ami Paz 和 Gregory Schwartzman. 半流模型中最大权匹配的 (2+ε)-近似算法. *ACM 算法期刊*, 15(2):18:1–18:15, 2019. 初版见 *第28届年度ACM-SIAM离散算法研讨会论文集*, 页 2153–2161, 2017.

[Raz92] Alexander Razborov. 关于不相交性的分布式复杂性. *理论计算机科学*, 106(2):385–390, 1992. 初版见 *第17届自动机、语言与编程国际研讨会论文集*, 页 249–253, 1990.

[RY20] Anup Rao 和 Amir Yehudayoff. *通信复杂性：及其应用*. Cambridge University Press, 2020.

[Sr.78] Robert H. Morris Sr. 在小寄存器中计算大量事件. *ACM 通讯*, 21(10):840–842, 1978.

[Zel08] Mariano Zelke. 半流模型中的加权匹配. 见 *第25届计算机科学理论方面国际研讨会论文集*, 页 669–680, 2008.

免责声明：这些笔记未经过通常用于正式出版物的审查。

## 7.1 算法的去随机化

想法：提出一个以常数概率工作且**仅**使用成对独立随机变量的随机算法。然后我们可以遍历这些成对独立随机变量的所有可能选择，以找到一个保证成功的确定性选择。

## 7.2 最大独立集算法

### 7.2.1 顺序算法

**定义 7.1** _对于图 G = (V, E)，独立集（IS）是顶点集合 S_ \(\subset V\) _，使得_ \(\forall(v, u) \in E, v \notin S \text{ or } u \notin S\) _。_

**定义 7.2** _图 G = (V, E) 的最大独立集（MIS）S 是不包含于任何其他独立集中的集合。换句话说，它满足:_ \(\forall v \in V, v \in S \text{ or } N(v) \cap S \neq \emptyset\) _(N(v) 是 v 在 G 中的邻域)._

考虑以下顺序算法，可能需要 _O_(_n_) 轮：

```
Algorithm 1: Sequential Algorithm for Maximal Independent Set
input :
A graph G = (V, E)
output :
A maximal independent set I
1 Initialization: I = \(\emptyset\), V' = V;
2 while V' \(\neq \emptyset\) do
3   Choose any v \(\in V'\);
4   Set I \(\leftarrow I \cup \{v\}\);
5   Set V' \(\leftarrow V' \setminus (\{v\} \cup N(v))\)
6 Output I;
```

### 7.2.2 并行算法

[Luby '85] 在 CREW PRAM 模型（并发读 & 独占写）下，具有 _O_(log_n_) 轮和 poly(_n_) 个进程的 MIS 并行算法。

目标：与其在每一轮向 _I_ 添加单个顶点，不如将 _G'_ 的一个独立集 _S_ 添加到 _I_。如果 \(S \cup N(S)\) 是 _G'_ 的常数比例，那么我们只需要 _O_(log_n_) 轮。

如何找到 S？每个顶点 \( v \in G' \) 以概率 \( p(v) \) 独立地（或成对独立地）将自身加入 S。为了确保 S 是独立集：对于所有边 \( (v, w) \in E \)，如果 v 和 w 都在 S 中，则从 S 中移除度数较低的顶点。这一想法产生了以下算法：

```
**Algorithm 2: Parallel Algorithm for Maximal Independent Set**
**input :** A graph \( G = (V, E) \)
**output :** A maximal independent set I
1 Initialization: \( I = \emptyset, G' = G, V' = V \);
2 while \( V' \neq \emptyset \) do
  3 Set \( S = \emptyset \);
  4 for each \( v \in V' \) do
  5 Add v to S with probability \(\frac{1}{2d_{G'}(v)}\), where \(d_{G'}(v)\) is the degree of v in \(G'\);
  6 for each edge \( (v, w) \in G' \) do
    7 if \( v \in S, w \in S \) then
    8 Drop the lower degree vertex in \(\{v, w\}\) (If tie, pick a random one);
  9 Let \( S' \) be the remaining vertices;
  10 \( I \leftarrow I \cup S', V' \leftarrow V' \setminus (\{S'\} \cup N(S')), G' = \) induced subgraph on \( V' \);
11 Output I;
```

### **Lemma 7.3** 设 \( G_j = (V_j, E_j) \) 为第 \( j \) 轮后的图，且 \( G_0 = G \)。则 \( \mathbb{E}[|E_{j+1}| \, | \, E_j] < |E_j|(1 - \frac{1}{24}) \)。

### **Corollary 7.4** 当 \( l = O(\log n) \) 时，\( G_l = \emptyset \)。

### **证明：** [推论 7.4 的证明]

```
\(\mathbb{E}[|E_j|] \le |E_0|(1 - \frac{1}{12})^j\)
\(\le m \exp(-\frac{j}{12})\)
\(\le 1 \quad \text{for } j > 12 \log m\)
(7.1)
```

而且，

```
\(\text{Pr}(E_j \neq \emptyset) = \text{Pr}(E_j \ge 1)\)
\(\le \mathbb{E}[|E_j|]\)
\(\le \frac{1}{4} \quad \text{for } j > 48 \log m\)
(7.2)
```

因此，以至少 3/4 的概率，我们有 \( O(\log n) \) 轮。（这是 MIS 的一个 RNC 算法。）\(\blacksquare\)

### **证明：** [引理 7.3 的证明]

对于 \( v \in V_j \)，定义 \( H(v) = \{w \in N_{G_j}(v) : d_{G_j}(w) > d_{G_j}(v) \} \) 和 \( L(v) = \{w \in N_{G_j}(v) : d_{G_j}(w) \le d_{G_j}(v) \} \)，其中 \( N_{G_j}(v) \) 表示 v 在诱导子图 \( G' \) 中的邻域。

我们说，对于任何 \( v \in V(G') \)，如果 \( |H(v)| \ge \frac{2}{3}d_{G'}(v) \)，则 \( v \) 是 BAD；如果 \( |L(v)| > \frac{1}{3}d_{G'}(v) \)，则 \( v \) 是 GOOD。

此外，我们说边 \( (v, w) \in E_j \) 是 BAD 如果 \( v \) 和 \( w \) 都是 BAD，否则为 GOOD。

要证明 \( \text{Pr}(w \text{ 被删除 } | w \text{ 是 GOOD}) \ge \frac{1}{12} \)，只需证明以下两个索赔（注意，\( w \) 被删除当且仅当 \( w \in S \cup N(S) \））：

### 索赔 1 设 \( E_G \) 为 GOOD 边。则 \( |E_G| \ge \frac{|E|}{2} \)。

### 索赔 2 \( \text{Pr}(\text{边 } e \text{ 被删除 } | e \text{ 是 GOOD}) \ge \frac{1}{12} \)。

有了这两个索赔，

```
\(\mathbb{E}[|E_{j+1}| \mid E_j] = \sum_{e \in E_j} (1 - \text{Pr(e gets deleted)})\)
\(\le |E_j| - \frac{1}{12}|E_G|\)
\(\le |E_j|(1 - \frac{1}{12})\)
(7.3)
```

### **证明：** [索赔 1 的证明]

设 \( E_B \) 为 \( G_j \) 的 BAD 边。我们将定义一个映射 \( f : E_B \rightarrow \binom{E_j}{2} \)，使得对于所有 \( e_1 \neq e_2 \in E_B \)，\( f(e_1) \cap f(e_2) = \emptyset \)。因此，每个 \( e \in E_B \) 在 \( E_j \) 中都有一个不同的边对，因此 \( |E_B| \le \frac{|E_j|}{2} \)，这证明了该索赔。

映射 \( f \) 通过以下过程定义：

对于每条 \( (v, w) \in E_j \)，将其从度数较低的端点指向度数较高的端点（如果相同，则任意选择）。

假设 \( (v, w) \in E_B \) 被定向为 \( v \rightarrow w \)。所以 \( d_{G'}(v) \le d_{G'}(w) \)。由于 \( (v, w) \in E_B \)，\( v \) 和 \( w \) 都是 bad。

由于 \( v \) 是 BAD，至少 \( \frac{2}{3} \) 的邻居的度数 \( \ge d_{G'}(v) \)，且与 \( v \) 关联的边中最多 \( \frac{1}{3} \)。因此，从 \( v \) 出发的出边数量至少是进入 \( v \) 的入边数量的 2 倍。

因此，对于每个指向 \( v \) 的 BAD 边 \( e \)，都存在一对从 \( v \) 出发的出边，我们可以唯一地分配给 \( e \)。

### **证明：** [索赔 2 的证明]

我们将证明：

- (1): \( \text{Pr}(w \in S' | w \in S) \ge \frac{1}{2} \)。

- (2): \( \text{Pr}(N(v) \cap S \neq \emptyset | v \text{ 是 GOOD}) \ge \frac{1}{6} \)

(1) 的证明：

```
\Pr(w \in S' | w \in S) = \Pr(H(w) \cap S \neq \emptyset | w \in S)
\le \sum_{z \in H(w)} \Pr(z \in S | w \in S) \quad (\text{Union Bound})
= \sum_{z \in H(w)} \frac{\Pr(z \in S, w \in S)}{\Pr(w \in S)}
= \sum_{z \in H(w)} \Pr(z \in S) \quad (\text{Pairwise Independence})
= \sum_{z \in H(w)} \frac{1}{2d_G(z)}
\le \sum_{z \in H(w)} \frac{1}{2d_{G'}(w)}
\le \frac{1}{2}
\tag{7.4}
```

(2) 的证明：

```
\Pr(N(v) \cap S \neq \emptyset | v \text{ is GOOD}) = 1 - \Pr(N(v) \cap S = \emptyset | v \text{ is GOOD})
= 1 - \prod_{z \in N(v)} \Pr(z \notin S | v \text{ is GOOD}) \quad (\text{Mutual Independence})
= 1 - \prod_{z \in N(v)} (1 - \frac{1}{2d_{G'}(z)})
\ge 1 - \prod_{z \in L(v)} (1 - \frac{1}{2d_{G'}(z)})
\ge 1 - \prod_{z \in L(v)} (1 - \frac{1}{2d_{G'}(v)})
\ge 1 - \exp\left(-\frac{|L(v)|}{2d_{G'}(v)}\right)
\ge 1 - \exp(-\frac{1}{6})
\ge \frac{1}{6}
\tag{7.5}
```

有了 (1) 和 (2)，我们有：

```
\Pr(v \in N_{G'}(S') | v \text{ is GOOD})
= \Pr(N_{G'}(v) \cap S' \neq \emptyset | N(v) \cap S \neq \emptyset, v \text{ is GOOD}) \Pr(N(v) \cap S \neq \emptyset | v \text{ is GOOD})
= \Pr(N_{G'}(v) \cap S' \neq \emptyset | N(v) \cap S \neq \emptyset, v \text{ is GOOD}) \Pr(N(v) \cap S \neq \emptyset | v \text{ is GOOD})
\ge \frac{1}{2} \cdot \frac{1}{6}
= \frac{1}{12}
\tag{7.6}
```

由于当 e = (v, w) 至少有一个端点是 GOOD 时它就是 GOOD，我们已证明了索赔 2。■

