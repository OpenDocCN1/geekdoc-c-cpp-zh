

## 11.3 可生存网络设计与迭代取整

在本节中，我们转向第 7.4 节中介绍的广义 Steiner 树问题的一个推广问题。这个问题被称为 *可生存网络设计问题*。在这个问题中，输入为一个无向图 \(G = (V, E)\)，所有 \(e \in E\) 的成本 \(c_e \ge 0\)，以及所有顶点对 \(i, j \in V\)（其中 \(i \neq j\)）的连接性要求 \(r_{ij}\)。连接性要求是非负整数。目标是找到一个最小成本的边集 \(F \subseteq E\)，使得对于所有 \(i \neq j\) 的顶点对 \(i, j\)，在 \((V, F)\) 中至少存在 \(r_{ij}\) 条连接 \(i\) 和 \(j\) 的边不相交路径。广义 Steiner 树问题是可生存网络设计问题的一个特例，其中所有 \(r_{ij} \in \{0, 1\}\)。

可生存网络设计问题源于电信行业。我们希望设计低成本且能够承受边故障的网络。在 \(r_{ij}=1\) 边故障的情况下，顶点 \(i\) 和 \(j\) 在得到的边集中仍然会保持连接。我们可能希望某些顶点对具有高度连接性，而其他顶点对的连接性要求为 1，如果在故障情况下它们保持连接并不那么关键的话。

该问题可以由以下整数规划建模：

```
minimize \(\sum_{e \in E} c_e x_e\)
subject to \(\sum_{e \in \delta(S)} x_e \ge \max_{i \in S, j \notin S} r_{ij}, \quad \forall S \subseteq V,\)
\(x_e \in \{0, 1\}, \quad \forall e \in E.\)
```

考虑任意一对 \(i \neq j\) 的顶点 \(i, j\)，以及一组边 \(F\)。根据最大流/最小割定理，在 \((V, F)\) 中至少存在 \(r_{ij}\) 条连接 \(i\) 和 \(j\) 的边不相交路径，当且仅当每个将 \(i\) 和 \(j\) 分开的割 \(S\) 至少包含 \(F\) 中的 \(r_{ij}\) 条边；即，\(|\delta(S) \cap F| \ge r_{ij}\)。因此，一组边 \(F\) 是可行的，当且仅当对于所有 \(S \subseteq V\)，都有 \(|\delta(S) \cap F| \ge \max_{i \in S, j \notin S} r_{ij}\)，这正是整数规划所施加的约束。

请注意，这一洞察可以用于在多项式时间内求解以下线性规划松弛：

```
minimize \(\sum_{e \in E} c_e x_e\)
subject to \(\sum_{e \in \delta(S)} x_e \ge \max_{i \in S, j \notin S} r_{ij}, \quad \forall S \subseteq V,\)
\(0 \le x_e \le 1, \quad \forall e \in E.\)
```

我们使用第 4.3 节中介绍的椭球法，配合以下分离甲板。给定一个解 \(x\)，我们首先检查所有边 \(e \in E\) 是否满足 \(0 \le x_e \le 1\)。然后，我们为每对顶点 \(i, j\)（其中 \(i \neq j\)）创建一个最大流实例，每条边的容量设为 \(x_e\)。如果对于每对 \(i, j \in V\)，从 \(i\) 到 \(j\) 可发送的最大流至少为 \(r_{ij}\)，则根据上述论证，我们知道所有约束都已满足。如果对于某些 \(i, j\)，最大流小于 \(r_{ij}\)，则必存在某个割 \(S\)（其中 \(i \in S, j \notin S\)），使得 \(\sum_{e \in \delta(S)} x_e < r_{ij}\)，从而给出一个被违反的约束。

考虑上面线性规划的更一般形式将会很有用。我们将考虑以下线性规划，其中顶点集上的函数 \(f\) 满足所有 \(S \subseteq V\) 的 \(f(S)\) 为整数：

\(\text{minimize} \sum_{e \in E} c_e x_e\)
\(\text{subject to} \sum_{e \in \delta(S)} x_e \ge f(S), \quad \forall S \subseteq V,\)
\(0 \le x_e \le 1 \quad \forall e \in E.\) (11.17)

显然，可生存网络设计问题的线性规划松弛对应于 \(f(S) = \max_{i \in S, j \notin S} r_{ij}\) 的情况。

我们将考虑 *弱超模函数* \(f\)。

### 定义 11.19：函数 \(f : 2^V \to \mathbb{Z}\) 是弱超模的，如果 \(f(\emptyset) = f(V) = 0\)，并且对于每对集合 \(A, B \subseteq V\)，以下两个陈述中至少有一个成立：

\(f(A) + f(B) \le f(A \cap B) + f(A \cup B),\) (11.18)
\(f(A) + f(B) \le f(A - B) + f(B - A).\) (11.19)

我们用于可生存网络设计问题的函数 \(f\) 属于这一类。

### 引理 11.20：函数 \(f(S) = \max_{i \in S, j \notin S} r_{ij}\) 是弱超模的。

证明。显然 \(f(\emptyset) = f(V) = 0\)。我们观察到，对于任何 \(S \subseteq V\)，都有 \(f(S) = f(V - S)\)。另外，对于任何不相交的 \(A, B\)，有 \(f(A \cup B) \le \max\{f(A), f(B)\}\)：选择 \(i \in A \cup B\) 和 \(j \notin A \cup B\)，使其达到定义 \(f(A \cup B)\) 的最大值 \(\max_{i \in A \cup B, j \notin A \cup B} r_{ij}\)。那么要么 \(i \in A\) 且 \(j \notin A\)，要么 \(i \in B\) 且 \(j \notin B\)，因此 \(\max\{f(A), f(B)\} \ge r_{ij} = f(A \cup B)\)。我们接着观察到 \(f\) 满足以下四个不等式：

\(f(A) \le \max(f(A - B), f(A \cap B));\)
\(f(A) = f(V - A) \le \max(f(B - A), f(V - (A \cup B))) = \max(f(B - A), f(A \cup B));\)
\(f(B) \le \max(f(B - A), f(A \cap B));\)
\(f(B) = f(V - B) \le \max(f(A - B), f(V - (A \cup B))) = \max(f(A - B), f(A \cup B)).\)

然后将涉及 \(f(A - B)\)、\(f(B - A)\)、\(f(A \cup B)\) 和 \(f(A \cap B)\) 最小值的两个不等式相加，即可得到所需结果；例如，如果 \(f(A - B)\) 达到这四个值中的最小值，则我们将第一个和最后一个不等式相加，这将蕴含 \(f(A) + f(B) \le f(A \cup B) + f(A \cap B)\)。\(\square\)

我们现在陈述一个引人注目的定理，该定理将使我们能够为可生存网络设计问题获得一个 2-近似算法。我们将首先展示该定理如何给出近似算法，然后转向定理的证明。

### 定理 11.21：对于线性规划 (11.17) 的任何基本可行解 \(x\)，其中 \(f\) 是弱超模函数，存在某条边 \(e \in E\) 使得 \(x_e \ge 1/2\)。

根据该定理，我们对可生存网络设计问题的近似算法有了一个相当简单的想法：我们求解线性规划松弛，找出所有 LP 值至少为 1/2 的边，并将它们纳入解中。我们将这些变量的值固定为 1，重新求解线性规划，并重复该过程，直到得到问题的可行解。直观地说，我们总是将变量向上取整，因子最多为

```
$F \leftarrow \emptyset$
$i \leftarrow 1$
while $F$ is not a feasible solution do
  Solve LP (11.17) on edge set $E - F$ with function $f_i$, where
  $f_i(S) = f(S) - |\delta(S) \cap F|$, to obtain basic optimal solution $x$
  $F_i \leftarrow \{e \in E - F : x_e \ge 1/2\}$
  $F \leftarrow F \cup F_i\)
  $i \leftarrow i + 1\)
return \(F\)
```

### 算法 11.4：可生存网络设计问题的确定性取整算法。

2，这将导致性能保证为 2。有许多细节需要处理，但这就是主要思想。

我们在算法 11.4 中更正式地陈述了该算法。我们令 \(F\) 为解中的边集；\(F\) 初始为空。在算法的第 \(i\) 次迭代中，我们在边集 \(E - F\) 上求解线性规划 (11.17)，使用函数 \(f_i\)，其中 \(f_i(S) = f(S) - |\delta(S) \cap F|\)。给定该线性规划的基本最优解后，我们设置 \(F_i = \{e \in E - F : x_e \ge 1/2\}\)，并将 \(F_i\) 加入 \(F\)。因为我们迭代地将 LP 解向上取整以创建最终可行解，这种技术被称为 *迭代取整*。

为了证明算法有效，我们必须表明每个函数 \(f_i\) 仍然是弱超模的，以便定理 11.21 适用；这将意味着在每次迭代中 \(F_i \neq \emptyset\)，因此在算法终止前最多有 \(|E|\) 次迭代。我们还需要表明在每次迭代中可以求解线性规划。我们从以下引理开始，该引理在证明 \(f_i\) 是弱超模时将很有用。

### 引理 11.22：对所有 \(e \in E\) 任取 \(z_e \ge 0\)，并对任何 \(E' \subseteq E\) 令 \(z(E') = \sum_{e \in E'} z_e\)。那么对于任何子集 \(A, B \subseteq V\)，

\(z(\delta(A)) + z(\delta(B)) \ge z(\delta(A \cup B)) + z(\delta(A \cap B))\)

和

\(z(\delta(A)) + z(\delta(B)) \ge z(\delta(A - B)) + z(\delta(B - A))\).

证明。证明是一个简单的计数论证；要证明每个不等式，我们表明右侧求和中包含的边在左侧出现的次数至少相同。参见图 11.4 以示说明。例如，任何两个端点分别在 \(A - B\) 和 \(V - (A \cup B)\) 中的边出现在 \(\delta(A \cup B)\)、\(\delta(A - B)\) 和 \(\delta(A)\) 中，但不出现在 \(\delta(A \cap B)\)、\(\delta(B - A)\) 或 \(\delta(B)\) 中。因此，它在第一个不等式的右侧和左侧各出现一次，在第二个不等式的右侧和左侧各出现一次。我们只需检查边的两个不同端点可能所在的四个不同位置的所有可能情况即可。我们注意到，任何两个端点分别在 \(A - B\) 和 \(B - A\) 中的边在第一个不等式的左侧出现两次，但在右侧完全不出现；同样，任何两个端点分别在 \(A \cap B\) 和 \(V - (A \cup B)\) 中的边在第二个不等式的左侧出现两次，但在右侧不出现；因此不等式可以是严格的。

### 引理 11.23：对于任何 \(F \subseteq E\)，如果 \(f\) 是弱超模的，则函数 \(f_i(S) = f(S) - |\delta(S) \cap F|\) 是弱超模的。

