

免责声明：这些笔记未经过通常保留给正式出版物的审查。

## 16.1 算法式洛瓦斯局部引理

### 定义 16.1
令 $\{x_1, x_2, ..., x_m\}$ 为一组互相独立的随机变量的有限集合。令 $\{\mathcal{B}_1, \mathcal{B}_2, ..., \mathcal{B}_n\}$ 为由这些变量确定的一组事件的有限集合。对于事件 $\mathcal{B}_i$，

$$\text{vbl}(\mathcal{B}_i) := \{x_j : \mathcal{B}_i \text{ depends on } x_j\}$$
$$\displaystyle D_i := \{ \mathcal{B}_j : \mathcal{B}_j \in \{\mathcal{B}_1, \mathcal{B}_2, \dots, \mathcal{B}_n\} \setminus \{\mathcal{B}_i\} \ \text{and} \ \text{vbl}(\mathcal{B}_i) \cap \text{vbl}(\mathcal{B}_j) \neq \emptyset \}$$
$$\displaystyle D_i^+ := D_i \cup \{ \mathcal{B}_i \}$$

如果 $\mathcal{B}_i$ 发生，我们说 $\mathcal{B}_i$ 被违反。

我们将分析以下 Moser-Tardos 算法。

```
Algorithm 1: Moser-Tardos Algorithm
1 for $x_j \in \{x_1, x_2, ..., x_m\}$ do
2     Choose $x_j$ from $\{0,1\}$ uniformly at random;
3 while $\exists \mathcal{B}_i \in \{\mathcal{B}_1, \mathcal{B}_2, ..., \mathcal{B}_n\}$ is violated do
4     Pick an arbitrary violated event $\mathcal{B}_i$;
5     for $x_j \in \text{vbl}(\mathcal{B}_i)$ do
6         Choose $x_j$ randomly from $\{0,1\}$ ;
```

我们的目标是证明与 Moser-Tardos 算法相关的以下算法式洛瓦斯局部引理。

### 定理 16.2
令 $\{\mathcal{B}_1, \mathcal{B}_2, \dots, \mathcal{B}_n\}$ 为一组事件的有限集合。如果存在 $\{\beta_1, \beta_2, \dots, \beta_n\} \in [0, 1)$，使得，

$$\text{Pr}(\mathcal{B}_i) \le \beta_i \prod_{j \in D_i} (1 - \beta_j) \quad \forall i$$

Moser-Tardos 算法在期望时间内终止，时间最多为 $\sum_{i=1}^n \frac{\beta_i}{1 - \beta_i}$。

## 16.2 见证树

### 定义 16.3
Moser-Tardos 算法的一次执行是一个序列 $E := E(1), E(2), \dots, E(T)$，其中 $E(t)$ 是算法在第 $t$ 步重新采样的被违反事件 $\mathcal{B}_i$。（执行可能是有限的，如果算法终止，或者无限长。）为方便起见，令 $D^+(E(t))$ 表示 $D_i^+$。

### 定义 16.4
对于树 $T$，令 $V(T)$ 表示其顶点集合。对于 $v \in V(T)$，令 $d(v)$ 表示 $v$ 的深度（$v$ 到树 $T$ 根 $r$ 的距离）。例如，$d(r) = 0$，其子节点深度为 1。给定执行 $E$，我们现在为 $E$ 的每个步骤 $t$ 定义一个见证树 $T(t)$，如下所示。

```
Algorithm 2: Witness Tree
1 Label the root of tree $T(t)$ with event $E(t)$;
2 for $t' \leftarrow t - 1$ to 1 do
3   if $\exists$ a vertex in the current tree with label $E(i)$ such that $E(t') \in D^+(E(i))$ then
4     Choose among all such vertices the one which has the maximum depth, and break ties arbitrarily;
5     Add $E(t')$ as a child of the vertex;
6   else
7     Do not add a vertex for $E(t')$ to tree $T(t)$;
```

### 声明 16.5
在见证树中，任何顶点的所有子节点的标签都互不相同且独立。此外，在每个深度上，事件 $\mathcal{B}_i$ 最多出现一次，且所有标签都是独立的。

证明：在添加 $\mathcal{B}_i$ 时，如果它已经在深度 $d$ 出现，则我们可以将 $\mathcal{B}_i$ 添加为深度 $d$ 的顶点或更高深度顶点的子节点。因此，任何顶点的所有子节点的标签都互不相同，且事件 $\mathcal{B}_i$ 在每个深度上最多出现一次。

如果在深度 $d$ 上存在事件 $\mathcal{B}_j$ 且 $\mathcal{B}_j$ 与 $\mathcal{B}_i$ 相关，则我们可以将 $\mathcal{B}_i$ 添加为深度 $d$ 的顶点或更高深度顶点的子节点。因此，任何顶点的所有子节点的标签都是独立的，且每个层级上的所有标签都是独立的。

如果存在某个 $t$ 使得 $T = T(t)$，则我们说见证树 $T$ 出现在 $E$ 中。

### 引理 16.6
令 $T$ 为一个见证树，$E$ 为算法的一次随机执行。则

\(\text{Pr}(T \text{ appears in } E) \le \prod_{v \in V(T)} \text{Pr}(\mathcal{B}_v)\)

其中 $\mathcal{B}_v$ 表示标记节点 $v \in V(T)$ 的事件。

证明：固定一个见证树 $T$。

为 $T$ 定义一个求值。按逆 BFS 顺序，访问 $v \in V(T)$ 并重新采样其变量 $\text{vbl}(\mathcal{B}_v)$（与之前的重新采样独立）。

我们说 $T$ 被违反，如果对于所有 $v \in V(T)$，事件 $\mathcal{B}_v$ 被 $\mathcal{B}_v$ 的重新采样所违反。显然，

\(\text{Pr}(T \text{ was violated}) = \prod_{v \in V(T)} \text{Pr}(\mathcal{B}_v)\)

对于每个变量 $x_j$，想象一个独立随机重新采样的无限列表。然后，当 $x_j$ 需要重新采样时，它取该序列中的下一个值，因此如果在两个过程中给定变量被采样的次数相同，Moser-Tardos 算法和求值都会为该变量取相同的值。

对于顶点 \( v \in V(T) \)，考虑 $T$ 求值中 $\text{vbl}(\mathcal{B}_v)$ 的重新采样。考虑 $x_j \in \text{vbl}(\mathcal{B}_v)$。根据前面的声明，$x_j$ 不会在 $T$ 的同一层级上再次出现。因此，通过逆 BFS 顺序，在 $v$ 处的重新采样之前 $x_j$ 被采样的次数等于深度大于 $\text{depth}(v)$ 且依赖于变量 $x_j$ 的顶点数量，令 $n_{j,v}$ 表示这个数量。

然后考虑 Moser-Tardos 算法执行 $E$ 中 $\mathcal{B}_v$ 的重新采样。在 $\mathcal{B}_v$ 的重新采样之前，$x_j$ 被重新采样的次数是 $n_{j,v} + 1$，因为 $x_j$ 用于初始设置被采样，然后在树中所有其他对应于深度大于 $\text{depth}(v)$ 的顶点的时间点被采样。

因此，我们在 $T$ 的求值和执行 $E$ 之间定义一个耦合：对于变量 $(x_1, x_2, \dots, x_m)$ 的随机选择，先用于树 $T$ 的求值，然后用于 Moser-Tardos 算法，其设置紧接在重新采样 $\mathcal{B}_v$ 之前，这样树 $T$ 求值中 $x_j$ 的第一次重新采样就给出了 $E$ 中 $x_j$ 的初始设置。

这样一来，如果 $\mathcal{B}_v$ 在 $T$ 中被违反，那么在 $E$ 中，在相应的时间点，事件 $\mathcal{B}_v$ 将在此之前被违反，因为否则算法不会选择 $\mathcal{B}_v$ 进行重新采样。

因此，
\(\text{Pr}(T \text{ appears in } E) \le \text{Pr}(T \text{ was violated}) = \prod_{v \in V(T)} \text{Pr}(\mathcal{B}_v)\)

## 16.3 算法式洛瓦斯局部引理的证明

### 定义 16.7
对于事件 $\mathcal{B}_i$，令 $N_i$ 表示 $\mathcal{B}_i$ 在原始算法 $E$ 中出现的次数。因此，$N_i$ 是执行 $E$ 中根为 $\mathcal{B}_i$ 的树的数量。

考虑以下加尔顿-沃森过程来随机构建一棵树 $T$：

```
Algorithm 3: Galton-Watson Process
1 Fix the root to be \(\mathcal{B}_i\);
2 for \(\mathcal{B}_j \in D^+\) do
3   Add \(\mathcal{B}_j\) as a child of \(\mathcal{B}_i\) with probability \(\beta_j\);
4   Leave out \(\mathcal{B}_j\) with probability \(1 - \beta_j\);
5 Repeat if \(\mathcal{B}_j\) is added
```

固定一棵根为 $\mathcal{B}_i$ 的树，并令 $P_T = \text{Pr}(\text{Galton-Watson process produces } T)$。我们有以下引理：

### 引理 16.8

\( P_T = \frac{\beta_i}{1 - \beta_i} \prod_{v \in V(T)} \beta'_v \)

其中

\( \beta'_v = \beta_v \prod_{j \in D_v} (1 - \beta_j) \)

证明：对于 $v \in V(T)$，令 $w_v$ 表示 $\mathcal{B}_v$ 在 $T$ 中不是 $v$ 子节点的依赖项，即，$w_v = D_v^+ \setminus N_T^-(v)$，其中 $N_T^-(v)$ 表示 $v$ 在 $T$ 中的子节点。则

$$
P_T = \frac{1}{\beta_v} \prod_{v \in V(T)} \beta_v \prod_{j \in w_v} (1 - \beta_j)
= \frac{1 - \beta_t}{\beta_t} \prod_{v \in V(T)} \frac{\beta_v}{1 - \beta_v} \prod_{j \in D_v^+} (1 - \beta_j)
= \frac{1 - \beta_t}{\beta_t} \prod_{v \in V(T)} \beta_v \prod_{j \in D_v} (1 - \beta_j)
= \frac{1 - \beta_t}{\beta_t} \prod_{v \in V(T)} \beta'_v
$$

现在，我们有条件来界定 $\mathbb{E}[N_t]$。

### 引理 16.9

$$
\mathbb{E}[N_t] = \sum_T \text{Pr}(T \text{ appears in } E)
\le \sum_T \prod_{v \in V(T)} \text{Pr}(\mathcal{B}_v)
\le \sum_T \prod_{v \in V(T)} \beta_v \prod_{j \in D_v} (1 - \beta_j)
\le \sum_T \prod_{v \in V(T)} \beta'_v
= \frac{\beta_t}{1 - \beta_t} \sum_T P_T
= \frac{\beta_t}{1 - \beta_t}
$$
因为加尔顿-沃森过程产生 1 棵树。

请注意，算法的运行时间与 $\sum_{i=1}^n N_i$ 成正比。由于 $\mathbb{E}[N_i] \le \frac{\beta_i}{1 - \beta_i}$，我们已经证明了洛瓦斯局部引理的算法版本。

## 参考文献

- [1] Robin A. Moser 和 Gábor Tardos. 一般洛瓦斯局部引理的构造性证明. *计算研究存储库（CoRR）*, abs/0903.0544, 2009.

- [2] Paul Erdős 和 László Lovász. 3-色超图及一些相关问题的问题与结果. *无限与有限集*, 10(2):609–627, 1975.

