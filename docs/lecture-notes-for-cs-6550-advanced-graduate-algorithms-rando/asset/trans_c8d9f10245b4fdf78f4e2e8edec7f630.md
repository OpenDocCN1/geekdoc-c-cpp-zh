

证明。令 \( H(w) = N(w) \setminus L(w) = \{z \in N(w) : d(z) > d(w)\} \)。

\(\begin{aligned} \Pr[w \notin S' \mid w \in S] &= \Pr[H(w) \cap S \neq \emptyset \mid w \in S] \\ \le \sum_{z \in H(w)} \Pr[z \in S \mid w \in S] \\ \le \sum_{z \in H(w)} \frac{\Pr[z \in S, w \in S]}{\Pr[w \in S]} \\ = \sum_{z \in H(w)} \frac{\Pr[z \in S]\Pr[w \in S]}{\Pr[w \in S]} \quad \text{使用双向独立} \\ = \sum_{z \in H(w)} \Pr[z \in S] \\ = \sum_{z \in H(w)} \frac{1}{2d(z)} \\ \le \sum_{z \in H(w)} \frac{1}{2d(v)} \\ \le \frac{1}{2}. \end{aligned}\)

根据引理 [3] 和 [4]，我们得到以下结果：GOOD 顶点很可能被删除。

## 引理 5. 如果 \( v \) 是 GOOD 顶点，则 \( \Pr[v \in N(S')] \ge \alpha \)

证明。令 \( V_G \) 表示 GOOD 顶点集合。我们有

\(\begin{aligned} \Pr[v \in N(S') \mid v \in V_G] \\ = \Pr[N(v) \cap S' \neq \emptyset \mid v \in V_G] \\ = \Pr[N(v) \cap S' \neq \emptyset \mid N(v) \cap S \neq \emptyset, v \in V_G] \Pr[N(v) \cap S \neq \emptyset \mid v \in V_G] \\ \ge \Pr[w \in S' \mid w \in N(v) \cap S, v \in V_G] \Pr[N(v) \cap S \neq \emptyset \mid v \in V_G] \\ \ge (1/2)(2\alpha) \quad \text{根据引理 [4] 和 [3]} \\ = \alpha. \end{aligned}\)

由于 \( N(S') \) 中的顶点被删除，引理 [5] 的直接推论如下。

## 推论 6. 如果 \( v \) 是 GOOD 顶点，则 \( v \) 被删除的概率至少为 \( \alpha \)。

最后，从推论 [6] 我们可以轻松证明引理 [2]，这是 RNC 算法分析中剩余的主要任务。

引理 2 的证明。设 \( e = (u, v) \)，且至少一个端点是 GOOD 顶点，因此假设 \( v \) 是 GOOD 顶点。因此，根据引理 5 我们有：

\( \text{Pr} \left[ e = (u, v) \in E_{j-1} \setminus E_j \right] \ge \text{Pr} \left[ v \text{被删除} \right] \ge \alpha. \)

## 3 去随机化 MIS

我们使用完全独立性的唯一步骤是在引理 6 中，用于对 GOOD 顶点被选中的概率进行下界估计。我们使用的论点基本如下：

**引理 7.** 设 \( X_i, 1 \le i \le n, \) 为 \( \{0, 1\} \) 随机变量，且 \( p_i := \text{Pr} \left[ X_i = 1 \right] \)。如果 \( X_i \) 是完全独立的，则

\( \text{Pr} \left[ \sum_{i=1}^n X_i > 0 \right] \ge 1 - \prod_{i=1}^n (1 - p_i) \)

如果变量是双向独立的，则对应的界如下：

**引理 8.** 设 \( X_i, 1 \le i \le n, \) 为 \( \{0, 1\} \) 随机变量，且 \( p_i := \text{Pr} \left[ X_i = 1 \right] \)。如果 \( X_i \) 是双向独立的，则

\( \text{Pr} \left[ \sum_{i=1}^n X_i > 0 \right] \ge \frac{1}{2} \min \left\{ \frac{1}{2} \sum_{i=1}^n p_i \right\} \)

_证明._ 假设 \( \sum_{i=1}^n p_i \le 1 \)。则我们有以下结论，（条件 \( \sum_i p_i \le 1 \) 仅在最后的代数运算中用到）

\(\begin{aligned} \text{Pr} \left[ \sum_{i=1}^n X_i > 0 \right] &\ge \text{Pr} \left[ \sum_{i=1}^n X_i = 1 \right] \\ &\ge \sum_i \text{Pr} \left[ X_i = 1 \right] - \frac{1}{2} \sum_{i \neq j} \text{Pr} \left[ X_i = 1, X_j = 1 \right] \\ &= \sum_i p_i - \frac{1}{2} \sum_{i \neq j} p_i p_j \\ &\ge \sum_i p_i - \frac{1}{2} \left( \sum_i p_i \right)^2 \\ &= \sum_i p_i \left( 1 - \frac{1}{2} \sum_i p_i \right) \\ &\ge \frac{1}{2} \sum_i p_i \quad \text{当 } \sum_i p_i \le 1. \end{aligned}\)

这证明了当 \(\sum_i p_i \le 1\) 时的引理。

如果 \(\sum_i p_i > 1\)，则我们将求和索引限制在集合 \(S \subseteq [n] = \{1, \dots, n\}\) 上，使得 \(1/2 \le \sum_{i \in S} p_i \le 1\)。注意，如果 \(\sum_i p_i > 1\)，则总存在一个子集 \(S \subseteq [n]\) 使得 \(1/2 \le \sum_{i \in S} p_i \le 1\)，因为要么存在一个索引 \(j\) 使得 \(1/2 \le p_j \le 1\)，此时我们可以选取 \(S = \{j\}\)，要么对所有 \(i\) 都有 \(p_i < 1/2\)，此时容易看出存在这样的子集 \(S\)。给定这个 \(S\)，根据上面的证明，我们有：

\(\text{Pr} \left[ \sum_{i=1}^n X_i > 0 \right] \ge \text{Pr} \left[ \sum_{i \in S} X_i = 1 \right] \ge \frac{1}{2} \sum_{i \in S} p_i \ge 1/4,\)

因为 \(\sum_{i \in S} p_i \ge 1/2\)，这证明了在这种情况下的引理结论。\(\square\)

在引理 3 的证明中使用引理 8，我们得到 \(2\alpha\) 被 \(1/12\) 取代。因此，使用早前讲座中描述的双向随机变量构造，我们现在可以对算法进行去随机化，得到一个运行时间为 \(O(mn \log n)\) 的确定性算法（这在渐近意义上几乎与串行算法一样好）。该方法的优点是它可以轻松并行化，从而得到一个 \(NC^2\) 算法（使用 \(O(m)\) 个处理器）。

## 4 历史与开放问题

\(k\)-wise 独立性去随机化方法在 [2, 11, 14] 中被提出。最大独立集问题（MIS）最早由 Karp 和 Wigderson [3] 证明属于 NC。他们表明 MIS 属于 \(NC^4\)。随后，Alon 等人 [1] 和 Luby [4] 对其结果进行了改进和简化。本笔记中描述的算法和证明源自 Luby [4]。

MIS 是否属于 \(NC^1\) 仍然是一个开放问题。

## 参考文献

- [1] N Alon, L. Babai, A. Itai, 最大独立集问题的快速简单随机并行算法，Journal of Algorithms, 7:567-583, 1986.
- [2] B. Chor, O. Goldreich, 关于两点采样的能力，Journal of Complexity, 5:96-106, 1989.
- [3] R.M. Karp, A. Wigderson, 最大独立集问题的快速并行算法，第 16 届 ACM 计算理论研讨会 (STOC) 论文集，266-272, 1984.
- [4] M. Luby, 最大独立集问题的简单并行算法，第 17 届 ACM 计算理论研讨会 (STOC) 论文集，1-10, 1985.
- [5] R. Motwani 和 P. Raghavan, *随机算法*, Cambridge University Press, New York, 1995.

免责声明：这些笔记未经过通常用于正式出版物的审查。

## 8.1 最大可满足性 (MAX-SAT)

### 8.1.1 问题描述

设 \(x_1, x_2, \cdots, x_n \in \{\text{TRUE}, \text{FALSE}\}\) 为布尔随机变量，\(f\) 为子句范式（CNF）的布尔公式，即它被分解为子句 \(f = C_1 \wedge C_2 \wedge \cdots \wedge C_m\)，其中每个子句是独立文字的 OR 析取。（或者简单地说，它写作“‘与的或’。”）

**示例 8.1** _以下布尔公式采用 CNF 编写：_

```
\(f = C_1 \wedge C_2 = (x_1 \vee \overline{x_2} \vee x_3) \wedge (\overline{x_1} \vee x_2 \vee x_4 \vee \overline{x_5})\)
```

我们希望找到一个布尔变量赋值，使得尽可能多的子句 \(C_1, \cdots, C_m\) 得到满足。

### 8.1.2 随机赋值

考虑变量的随机赋值，使得对每个 \(i \in \{1, 2, \cdots, n\}\)，\(\text{Pr}[X_i = \text{TRUE}] = \text{Pr}[X_i = \text{FALSE}] = 1/2$，且相互独立。定义 \(Y_1, Y_2, \cdots, Y_m \in \{0, 1\}\)，使得

```
\(Y_i = \left\{ \begin{array}{ll} 1, & \text{if } C_i = \text{TRUE} \\ 0, & \text{otherwise} \end{array} \right.\)
```

\(Y_i = 0\) 当且仅当 \(C_i\) 中的每个布尔变量都有“错误”赋值。例如，在示例 8.1 中 \(Y_1 = 0 \Longleftrightarrow (X_1, X_2, X_3) = (\text{FALSE}, \text{TRUE}, \text{FALSE})\)。因此，对于由 \(k\) 个文字组成的任何子句 \(C_i\)，不满足的概率为 \(\text{Pr}[Y_i = 0] = \text{Pr}[C_i = \text{FALSE}] = (1/2)^k\)。则 \(\text{Pr}[Y_i = 1] = 1 - 2^{-k}\)。

**引理 8.2** _设 f 为某个 CNF 布尔公式，m 为子句数，k 为任意子句中的最小文字数。则存在某个赋值，使得至少 m(1 - 2^-k) 个子句得到满足。_

**证明:** _设 \(Y = \sum Y_i\) 表示满足的子句数。设 \(k_i\) 表示子句 \(C_i\) 中的文字数。则 \(\mathbb{E}[Y] = \sum \mathbb{E}[Y_i] = \sum \text{Pr}[Y_i = 1] = \sum (1 - 2^{-k}) \ge m(1 - 2^{-k})\)。_

由于每个子句至少有 1 个文字，即 \(k \ge 1\)，我们有 \(m(1 - 2^{-k}) \ge m/2\)，这给出了以下推论。

**推论 8.3** _设 f 为某个 CNF 布尔公式，m 为子句数。则存在某个赋值，使得至少 m/2 个子句得到满足。_

