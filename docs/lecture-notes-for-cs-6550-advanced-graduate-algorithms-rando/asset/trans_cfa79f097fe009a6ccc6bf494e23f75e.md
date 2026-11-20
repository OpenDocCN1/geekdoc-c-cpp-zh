

因此，
\( E[\# \text{ 的满足子句数}] = E[W] \quad (\text{W 的定义}) \)
\( = \sum_{j=1}^m \Pr(C_j \text{ 被满足}) \)
\( \ge \sum_j p_{k_j} \frac{\hat{z}^*_j}{z^*_j} \quad (\text{由引理}) \)
\( \ge (1 - \frac{1}{e}) \sum_j \hat{z}^*_j \quad (\text{由上述观察 } p_k \ge 1 - 1/e) \)
\( \ge (1 - \frac{1}{e}) \sum_j z^*_j \quad (\text{因为 ILP} \le \text{LP 最优值 opt. } \sum z^*_j \le \sum \hat{z}^*_j) \)
\( \ge (1 - \frac{1}{e}) \left( \max \text{ 的满足子句数} \right) \)

所以我们满足 \(\ge (1 - \frac{1}{e})\) 的
\(\xi\) 的最大满足子句数的比例
\(\Rightarrow (1 - \frac{1}{e})\)-近似算法定理。

## 引理证明

修正 Cj。考虑 Cj 并忽略其他子句，因此可以将 Cj 中的所有变量视为正形式

设 Cj = (x1 v x2 ... v xk)

LP 约束为：

\hat{y}_1^* + \hat{y}_2^* + ... + \hat{y}_k^* \ge \hat{z}_j^*

Pr(Cj 不满足)

= Pr(所有 yi 设为 0)

= \prod_{i=1}^k (1 - \hat{y}_i^*)

AM-GM = 算术-几何平均不等式：

AM = \frac{1}{k} \sum_{i=1}^k w_i \ge \left(\prod_{i=1}^k w_i\right)^{1/k} = GM

令 w_i = 1 - \hat{y}_i^*

则，

\prod_{i=1}^k (1 - \hat{y}_i^*) \le \left[\frac{1}{k} \sum_{i=1}^k (1 - \hat{y}_i^*)\right]^k = \left[1 - \frac{\sum \hat{y}_i^*}{k}\right]^k

所以我们有：

Pr(C_j \text{ 被满足})
= 1 - \prod_{i=1}^k (1 - \hat{y}_i^*)
\ge 1 - (1 - \frac{\sum \hat{y}_i^*}{k})^k
\ge 1 - (1 - \frac{\sum \hat{z}_i^*}{k})^k \text{ 因为 } \hat{y}_1^* + \dots + \hat{y}_k^* \ge \sum \hat{z}_i^*

令 f(x) = 1 - (1 - \frac{x}{k})^k

f''(x) < 0
所以 f(x) 是凹函数

![](img/d08f1a80fbb331dd1e331a465c5a9238_258_0.png)

因此要证明 f(x) \ge p_k x \text{ 对所有 } x \in [0, 1]

我们只需检查 x=0 & x=1：

x=0: f(x) = 1 - (1 - \frac{0}{k})^k = 0 = p_k x \checkmark
x=1: f(x) = 1 - (1 - \frac{1}{k})^k = p_k x \checkmark

最后我们有：

Pr(C_j 被满足)
= 1 - \prod_{i=1}^k (1 - \hat{y}_i^*)
\geqslant 1 - (1 - \frac{\sum \hat{y}_i^*}{k})^k \quad \text{由 AM-GM 不等式}
\geqslant \beta_k \sum \hat{y}_i^* \quad \text{因为 } f(\alpha) \geqslant \beta_k \alpha
其中 \beta_k = 1 - (1 - \frac{1}{k})^k.

我们现在有 2 个算法：

简单算法在大小为 \(k\) 的子句上达到 \((1-2^{-k})\)-近似

& LP 得到 \(\beta_k = 1 - (1 - \frac{1}{k})^k\)

| k | 简单 | LP | 最大 | 平均 |
|---|---|---|---|---|
| 1 | 1/2 | 1 | 1 | 3/4 |
| 2 | 3/4 | 3/4 | 3/4 | 3/4 |
| 3 | 7/8 | \(1-(\frac{2}{3})^3 \approx .704\) | 7/8 | >3/4 |
| \(k \ge 4\) | | | \(1-2^{-k}\) | |

## 两种算法的最佳组合

运行两种算法 - 简单算法和 LP

让 \(x^1_1, ..., x^n_1\) & \(x^1_2, ..., x^n_2\) 成为两个解

输出较好的一个。

让 $m_1$ = 简单算法期望满足的子句数 & $m_2$ = LP 期望满足的子句数

$m^*$ = 最优满足子句数。

### 定理: $\max \{m_1, m_2\} \ge \frac{3}{4} m^*$

因此这是一个 $\frac{3}{4}$ - 近似算法。

### 证明:

$\max \{m_1, m_2\} \ge \text{avg}(m_1, m_2) = \frac{m_1+m_2}{2}$

所以只需证明: $\frac{m_1+m_2}{2} \ge \frac{3}{4}$

$m_1 = \sum_k \sum_{j \in S_k} (1-2^{-k}) \ge \sum_k \sum_{j \in S_k} (1-2^{-k}) \ge \sum_j^*$

因为 $\sum_j^* = 1$

$S_k$ = 大小为 $k$ 的子句

$m_2 \ge \sum_k \sum_{j \in S_k} (1 - (1 - \frac{1}{k})^k) \ge \sum_j^*$

那么, $\frac{m_1+m_2}{2} \ge \sum_k \sum_{j \in S_k} \frac{(1-2^{-k}) + (1 - (1-\frac{1}{k})^k)}{2} \ge \sum_j^* \ge \sum_k \sum_{j \in S_k} \frac{3}{4} \frac{3}{4} \frac{3}{4}$
$\ge \frac{3}{4} \text{ 对所有 } k \ge 1 \Rightarrow \dots$

免责声明: 这些笔记未经过通常用于正式出版物的审查。

## 11.1 Max-Cut 问题

给定带权图 $G = (V,E)$，边权 $w(e) > 0$ 对 $e \in E$，找到一个切 $(S, \bar{S})$ 以最大化 $\sum_{(v,y) \in E, v \in S, y \in \bar{S}} w(v,y)$

### 11.1.1 简单 $\frac{1}{2}$-近似算法

对于 $v \in V$，以概率 $\frac{1}{2}$ 将 $v$ 分配给 $S$，以概率 $\frac{1}{2}$ 将 $y$ 分配给 $\bar{S}$

用 $Y : V \to \{0, 1\}$ 表示此切，因此，

$Y(v) = \begin{cases} +1 & \text{概率为 } \frac{1}{2} \ 0 & \text{概率为 } \frac{1}{2} \end{cases}$

$\mathbb{E}[\text{切权}] = \mathbb{E} [ \sum_{(v,z) \in E} w(v,z) \Pr(Y(v) \neq Y(z)) ] = \sum_{(v,z) \in E} w(v,z) * \frac{1}{2} = \frac{W}{2}$ 其中 $W = \sum_{(v,z) \in E} w(v,z) = \text{所有边的总权重}$

因此，切的期望权重 $\ge \frac{1}{2}$ 的最优值。正如我们在上一课中看到的，我们可以通过条件期望法 [MR] 去随机化。我们将在下一节中展示我们可以做得比这更好。

### 11.1.2 Max-Cut 作为整数线性规划 (ILP) 问题

对于每个顶点 $v$，创建变量 $y_v \in \{0, 1\}$。

对于每条边 $(u, v)$，创建变量 $z_{uv} \in \{0, 1\}$ ($z_{uv} = 1$ 当且仅当 $y_u \neq y_v$)

约束:

$y_u + y_v \ge z_{uv}$ (11.1)
$2 - (y_u + y_v) \ge z_{uv}$ (11.2)
如果 $y_u = y_v = 0$，则 (11.1) $\implies z_{uv} = 0$ (11.3)
如果 $y_u = y_v = 1$，则 (11.2) $\implies z_{uv} = 0$ (11.4)
如果 $y_u \neq y_v$，则 $z_{uv} \in \{0, 1\}$，但我们将最大化它 (11.5)

目标函数: max \(\sum_{(u,v) \in E} w(u, v) z_{uv}\) 满足 \(\forall (u, v) \in E\)
\(y_u + y_v \ge z_{uv}\)
\(2 - (y_u + y_v) \ge z_{uv}\)
\(z_{uv} \in \{0, 1\}\)

考虑 LP 松弛，将 \(y \in \{0, 1\}\) 替换为 \(0 \le y_v \le 1\)，将 \(z_{uv} \in \{0, 1\}\) 替换为 \(0 \le z_{uv} \le 1\)。然而，这个 LP 对 ILP 是一个差的估计。

设 \(y_v = \frac{1}{2}, \forall v \in V\)。让我们定义一个新的目标函数 \(W\)。这等同于在简单随机算法中进行随机舍入。由于这行不通，让我们尝试另一种方法。而不是 \(Y : V \to \{0, 1\}\)，使用 \(Y : V \to \{-1, 1\}\)。那么，
\(Y(u) \neq Y(v) \iff Y(u)Y(v) = -1\)
\(\frac{1 - Y(u)Y(v)}{2} = \begin{cases} 1 & \text{如果 } Y(u) \neq Y(v) \\ 0 & \text{如果 } Y(u) = Y(v) \end{cases}\)

现在我们可以将 Max-Cut 问题写成具有以下目标函数的整数二次规划 (IQP):
\(\max \sum_{(i,j) \in E} w(i,j)(\frac{1 - v_i v_j}{2})\) 满足 \(\forall i \in V, v_i^2 = 1 \& v_i \in \mathbb{R}\)

尽管 IQP 是 NP-hard 的，我们可以将其松弛，使每个 \(v_i\) 是 \(\mathbb{R}^n\) 中的单位向量，而不是 1 维。因此，\(v_i v_j\) 变为点积 \(v_i \cdot v_j\)。

### 定理 11.1 对于 \(a, b \in \mathbb{R}^n, a \cdot b = \sum_{i=1}^n a_i b_i = ||a|| ||b|| \cos \theta\)
在我们的定义中，\(||a|| = ||b|| = 1\)，所以 \(a \cdot b = \cos \theta\)。这个定义产生一个半定规划 (SDP)，可以在多项式时间内求解。

## 11.2 半定规划

目标函数: max \(\sum_{(u,v) \in E} w(u, v) \frac{1 - y_u \cdot y_v}{2}\) 满足 \(\forall v \in V, y_v \cdot y_v = 1, y_v \in \mathbb{R}^n\)

因为 IQP 中的任何解都对应 SDP 中的一个可行点，所以 SDP 的解至少和 IQP 的解一样好。存在可以在多项式时间内找到 SDP 解的算法，因此我们可以取这个问题的一个解，并将其“舍入”到我们 IQP 中的一个可行点。我们通过在 \(\mathbb{R}^n\) 中选择一个经过原点的随机超平面 \(H\) 来执行此舍入。我们将 SDP 中超平面一侧的向量对应的 IQP 变量赋值为 1，将超平面另一侧的向量对应的 IQP 变量赋值为 -1。

我们知道我们希望超平面经过原点，因此我们通过简单选择一个随机单位向量 \(r \in \mathbb{R}^n\) 作为其法向量来选择随机超平面。现在对于我们的每个向量 \(y_i\)，我们可以将 IQP 中对应的变量设置为 \(\text{sgn}(r \cdot y_i)\)。这是因为如果 \(\text{sgn}(r \cdot y_i) > 0\)，则 \(y_i\) 和 \(r\) 落在超平面的同一侧，如果 \(\text{sgn}(r \cdot y_i) < 0\)，它们落在超平面的两侧。现在，想象将这两个向量 \(y_u\) 和 \(y_v\) 投影到 2-D 空间。这看起来像是从原点发出、夹角为 \(\theta\) 的两个向量。如果我们将 \(H\) 投影到 2-D，它将看起来像一条经过原点的直线。这条直线以概率 \(\frac{\theta}{\pi}\) 将 \(y_u\) 和 \(y_v\) 分开，这意味着边 \((u, v)\) 跨越切割的概率为

