# 非线性规划：理论与算法 [解答手册]
















解答手册编制人：
Hanif D. Sherali
Joanna M. Leneno

致谢：本作品部分得到国家科学基金会在编号 CMMI-0969169 的资助下支持。

## 1.1

下图中，$x_{min}$ 和 $x_{max}$ 分别表示部分 (a) 和部分 (b) 的最优解。

![](img/2ce420a32f8b3962c0be959feb5a63d9_8_0.png)

## 1.2

a. 在存储限制条件下，需最小化每时间单位（天）的总成本，由此得到以下模型：

Minimize $f(Q_1, Q_2) = k_1 \frac{d_1}{Q_1} + h_1 \frac{Q_1}{2} + k_2 \frac{d_2}{Q_2} + h_2 \frac{Q_2}{2} + c_1 d_1 + c_2 d_2$
subject to
$s_1 Q_1 + s_2 Q_2 \le S$
$Q_1 > 0, Q_2 > 0$.

请注意，目标函数中的最后两项是常数，因此在求解本问题时可以忽略。

b. 设 $S_j$ 表示产品 $j$（每个周期内）的损失销售量，$j = 1, 2$。在此情况下，我们用 $F(Q_1, Q_2, S_1, S_2)$ 替换部分 (a) 中的目标函数，其中 $F(Q_1, Q_2, S_1, S_2) = F_1(Q_1, S_1) + F_2(Q_2, S_2)$，并且

$F_j(Q_j, S_j) = \frac{d_j}{Q_j + S_j} (k_j + c_j Q_j + \ell_j S_j - P Q_j) + h_j \frac{Q_j^2}{2(Q_j + S_j)}, j = 1, 2.$

这是因为周期时间为 \(\frac{Q_j + S_j}{d_j}\)，因此在 $T$ 天内，周期数为 \(\frac{T d_j}{Q_j + S_j}\)。此外，每个周期内，固定设置成本为 \(k_j\)，可变生产成本为 \(c_j Q_j\)，损失销售成本为 \(\ell_j S_j\)，利润（负成本）为 \(P Q_j\)，库存持有成本为 \(\frac{h_j}{2} Q_j (\frac{Q_j}{d_j})\)。由此得出上述每日总成本函数。

## 1.4

符号：

- \(x_j\): 第 \(j\) 期的生产量，$j=1, ..., n$
- \(d_j\): 第 \(j\) 期的需求量，$j=1, ..., n$
- \(I_j$: 第 \(j\) 期期末库存，$j=0, 1, ..., n$。

生产调度问题如下：

Minimize \(\sum_{j=1}^n [f(x_j) + c I_{j-1}]\)
subject to
\(x_j - d_j + I_{j-1} = I_j\) for \(j=1, ..., n\)
\(I_j \le K\) for \(j=1, ..., n-1\)
\(I_n = 0\)
\(x_j \ge 0, I_j \ge 0\) for \(j=1, ..., n-1\).

## 1.6

设 \(X\) 表示可行投资组合的集合。任务是找到一个 \(x^* \in X\)，使得不存在 \(\bar{x} \in X\) 满足 \(\bar{c}^t \bar{x} \ge c^t x^*\) 且 \(\bar{x}^t V \bar{x} \le x^{*t} V x^*\)，并且至少有一个不等式为严格不等式。寻找有效投资组合的一种方法是求解：
Maximize \(\{\mu_1 c^t x - \mu_2 x^t V x : x \in X\}\)
针对不同的 \((\mu_1, \mu_2) > 0\) 值，且满足 \(\mu_1 + \mu_2 = 1\)。

## 1.10

设 \(x\) 和 \(p\) 分别表示需求量和生产量，并设 \(Z\) 表示标准正态随机变量。那么我们需要 \(p\) 满足 \(P(p < x - S) \le 0.01\)，由于正态随机变量的连续性，这等价于 \(P(x \ge p + S) \le 0.01\)。因此，\(p\) 必须满足

P(Z \ge \frac{p+5-150}{7}) \le 0.01，

其中 $Z$ 是标准正态随机变量。根据标准正态分布表，我们有 $P(Z \ge 2.3267) = 0.01$。因此，我们希望 $\frac{p-145}{7} \ge 2.3267$，即机会约束等价于 $p \ge 161.2869$。

## 1.13

我们需要找到一个正数 $K$ 以最小化预期总成本。

预期总成本为 $\alpha(1-p)P(\bar{x} \le K | \mu = \mu_2) + \beta p P(\bar{x} > K | \mu = \mu_1)$。因此，数学规划问题可表述如下：

Minimize $\alpha(1-p) \int_0^K f(\bar{x} | \mu_2) d\bar{x} + \beta p \int_K^\infty f(\bar{x} | \mu_1) d\bar{x}$
subject to $K \ge 0$.

如果已知条件分布函数 $F(\bar{x} | \mu_2)$ 和 $F(\bar{x} | \mu_1)$，则目标函数仅为 $\alpha(1-p)F(K | \mu_2) + \beta p(1 - F(K | \mu_1))$。





# 第2章：
# 凸集

## 2.1
令 \( x \in conv(S_1 \cap S_2) \)。则存在 \( \lambda \in [0,1] \) 和 \( x_1, x_2 \in S_1 \cap S_2 \)，使得 \( x = \lambda x_1 + (1 - \lambda)x_2 \)。由于 \( x_1 \) 和 \( x_2 \) 均在 \( S_1 \) 中，故 \( x \) 必在 \( conv(S_1) \) 中。同理，\( x \) 必在 \( conv(S_2) \) 中。因此，\( x \in conv(S_1) \cap conv(S_2) \)。（或者，由于 \( S_1 \subseteq conv(S_1) \) 且 \( S_2 \subseteq conv(S_2) \)，可得 \( S_1 \cap S_2 \subseteq conv(S_1) \cap conv(S_2) \)，即 \( conv[S_1 \cap S_2] \subseteq conv(S_1) \cap conv(S_2) \)。）

下面给出一个 \( conv(S_1 \cap S_2) \neq conv(S_1) \cap conv(S_2) \) 的示例：

![](img/2ce420a32f8b3962c0be959feb5a63d9_11_0.png)

在此例中，\( conv(S_1 \cap S_2) = \emptyset \)，而 \( conv(S_1) \cap conv(S_2) = S_1 \)。

## 2.2
设 \( S \) 的一般形式为 \( S = \{x : Ax \le b\} \)，其中约束可能包含界限限制。由于 \( S \) 是多面体，按定义它是有界的。为证明其凸性，设 \( y \) 和 \( z \) 为 \( S \) 中的任意两点，并令 \( x = \lambda y + (1 - \lambda)z \)，其中 \( 0 \le \lambda \le 1 \)。则有 \( Ay \le b \) 且 \( Az \le b \)，这意味着 \( Ax = \lambda Ay + (1 - \lambda)Az \le \lambda b + (1 - \lambda)b = b \)，即 \( x \in S \)。故 \( S \) 是凸集。

最后，为证明 \( S \) 是闭集，考虑任意序列 \( \{x_n\} \to x \)，其中 \( x_n \in S \) 对所有 \( n \) 成立。则有 \( Ax_n \le b \) 对所有 \( n \) 成立，或当 \( n \to \infty \) 时取极限，可得 \( Ax \le b \)，即 \( x \in S \)。因此 \( S \) 是闭集。

## 2.3
考虑下图所示的闭集 \( S \) 及其 \( conv(S) \)，其中 \( conv(S) \) 不是闭集：

![](img/2ce420a32f8b3962c0be959feb5a63d9_12_0.png)

![](img/2ce420a32f8b3962c0be959feb5a63d9_12_1.png)

现在，假设 \( S \subseteq \mathbb{R}^p \) 是闭集。为此，考虑任意序列 \( \{x_n\} \to x \)，其中 \( x_n \in conv(S) \) 对所有 \( n \) 成立。我们必须证明 \( x \in conv(S) \)。由于 \( x_n \in conv(S) \)，按定义（使用定理 2.1.6），我们可以写出 \( x_n = \sum_{r=1}^{p+1} \lambda_r^r x_n^r \)，其中 \( x_n^r \in S \) 对 \( r=1, ..., p+1, \forall n \) 成立，且 \( \sum_{r=1}^{p+1} \lambda_n^r = 1 \) 对所有 \( n \) 成立，并满足 \( \lambda_n^r \ge 0 \) 对所有 \( r, n \) 成立。由于 \( \lambda_{n_r}^r \) 的值以及 \( x_n^r \) 点都属于紧集，因此存在一个子序列 \( K \)，使得 \( \{\lambda_{n_r}^r\}_K \to \hat{\lambda}_r \) 对所有 \( r=1, ..., p+1 \) 成立，且 \( \{x_n^r\} \to x^r \) 对所有 \( r=1, ..., p+1 \) 成立。由上可知，当 \( n \to \infty, n \in K \) 时取极限，得 \( x = \sum_{r=1}^{p+1} \hat{\lambda}_r x^r \)，其中 \( \sum_{r=1}^{p+1} \hat{\lambda}_r = 1 \)，\( \hat{\lambda}_r \ge 0 \) 对所有 \( r=1, ..., p+1 \) 成立，且 \( x^r \in S \) 对所有 \( r=1, ..., p+1 \) 成立（因为 \( S \) 是闭集）。因此，按定义 \( x \in conv(S) \)，故 \( conv(S) \) 是闭集。\(\square\)

- a. 设 \( y^1 \) 和 \( y^2 \) 属于 \( AS \)。因此，\( y^1 = Ax^1 \) 对某些 \( x^1 \in S \) 成立，且 \( y^2 = Ax^2 \) 对某些 \( x^2 \in S \) 成立。考虑 \( y = \lambda y^1 + (1-\lambda)y^2 \)，对任意 \( 0 \le \lambda \le 1 \)。则 \( y = A[\lambda x^1 + (1-\lambda)x^2] \)。因此，令 \( x \equiv \lambda x^1 + (1-\lambda)x^2 \)，由于 \( S \) 是凸集，有 \( x \in S \)，且 \( y = Ax \)。故 \( y \in AS \)，即 \( AS \) 是凸集。

- b. 若 \( \alpha = 0 \)，则 \( \alpha S = \{0\} \)，为凸集。因此，假设 \( \alpha \neq 0 \)。设 \( \alpha x^1 \) 和 \( \alpha x^2 \in \alpha S \)，其中 \( x^1 \in S \) 且 \( x^2 \in S \)。考虑 \( \alpha x = \lambda \alpha x^1 + (1-\lambda)\alpha x^2 \)，对任意 \( 0 \le \lambda \le 1 \)。则 \( \alpha x = \alpha[\lambda x^1 + (1-\lambda)x^2] \)。由于 \( \alpha \neq 0 \)，有 \( x = \lambda x^1 + (1-\lambda)x^2 \)，即 \( x \in S \)（因为 \( S \) 是凸集）。故对任意 \( 0 \le \lambda \le 1 \)，有 \( \alpha x \in \alpha S \)，因此 \( \alpha S \) 是凸集。

- \( S_1 + S_2 = \{(x_1, x_2) : 0 \le x_1 \le 1, 2 \le x_2 \le 3\} \)。

$S_1 - S_2 = \{(x_1, x_2) : -1 \le x_1 \le 0, -2 \le x_2 \le -1\}.$

### 2.1.2
设 $S = S_1 + S_2$。考虑任意 $y, z \in S$ 和任意 $\lambda \in (0, 1)$，使得 $y = y_1 + y_2$ 且 $z = z_1 + z_2$，其中 $\{y_1, z_1\} \subseteq S_1$ 且 $\{y_2, z_2\} \subseteq S_2$。则 $\lambda y + (1 - \lambda)z = \lambda y_1 + \lambda y_2 + (1 - \lambda)z_1 + (1 - \lambda)z_2$。由于集合 $S_1$ 和 $S_2$ 均为凸集，有 $\lambda y_i + (1 - \lambda)z_i \in S_i$，$i = 1, 2$。因此，$\lambda y + (1 - \lambda)z$ 仍然是一个来自 $S_1$ 的向量与一个来自 $S_2$ 的向量之和，故属于 $S$。因此 $S$ 是凸集。

考虑以下示例，其中 $S_1$ 和 $S_2$ 均为闭集且凸。

![](img/2ce420a32f8b3962c0be959feb5a63d9_13_0.png)

设 $x_n = y_n + z_n$，对图中所示的序列 $\{y_n\}$ 和 $\{z_n\}$，其中 $\{y_n\} \subseteq S_1$ 且 $\{z_n\} \subseteq S_2$。则 $\{x_n\} \to 0$，其中 $x_n \in S$ 对所有 $n$ 成立，但 $0 \notin S$。因此 $S$ 不是闭集。

接下来，我们证明若 $S_1$ 是紧集且 $S_2$ 是闭集，则 $S$ 是闭集。考虑来自 $S$ 的收敛序列 $\{x_n\}$，并令 $x$ 表示其极限。按定义，$x_n = y_n + z_n$，其中对每个 $n$，$y_n \in S_1$ 且 $z_n \in S_2$。由于 $\{y_n\}$ 是来自紧集的点序列，它必有界，因此存在收敛子序列。为简化记号且不失一般性，假设序列 $\{y_n\}$ 本身收敛，并令 $y$ 表示其极限。故 $y \in S_1$。这一结果结合序列 $\{x_n\}$ 的收敛性，意味着 $\{z_n\}$ 收敛于某个 $z$。由于 $S_2$ 是闭集，$\{z_n\}$ 的极限 $z$ 必属于 $S_2$。因此，$x = y + z$，其中 $y \in S_1$ 且 $z \in S_2$，故 $x \in S$。证明完成。\(\square\)

## 2.15

- a. 首先，我们证明 $conv(S) \subseteq \hat{S}$。为此，先证明 $S_1$ 和 $S_2$ 均属于 $\hat{S}$。考虑 $S_1$ 的情况（$S_2$ 的情况类似）。若 $x \in S_1$，则 $A_1 x \le b_1$，因此 $x \in \hat{S}$，其中 $y=x, z=0, \lambda_1=1$，且 $\lambda_2=0$。故 $S_1 \cup S_2 \subseteq \hat{S}$，且由于 $\hat{S}$ 是凸集，有 $conv(S_1 \cup S_2) \subseteq \hat{S}$。

  接下来，我们证明 $\hat{S} \subseteq conv(S)$。设 $x \in \hat{S}$。则存在向量 $y$ 和 $z$，使得 $x=y+z$，且 $A_1 y \le b_1 \lambda_1, A_2 z \le b_2 \lambda_2$ 对某些 $(\lambda_1, \lambda_2) \ge 0$ 成立，且满足 $\lambda_1 + \lambda_2 = 1$。若 $\lambda_1 = 0$ 或 $\lambda_2 = 0$，则分别易得 $y=0$ 或 $z=0$（由 $S_1$ 和 $S_2$ 的有界性），此时分别有 $x=z \in S_2$ 或 $x=y \in S_1$，从而 $x \in S$，故 $x \in conv(S)$。若 $\lambda_1 > 0$ 且 $\lambda_2 > 0$，则 $x = \lambda_1 y_1 + \lambda_2 z_2$，其中 $y_1 = \frac{1}{\lambda_1} y$ 且 $z_2 = \frac{1}{\lambda_2} z$。在此情况下，易验证 $y_1 \in S_1$ 且 $z_2 \in S_2$，这意味着向量 $y_1$ 和 $z_2$ 均属于 $S$。因此，$x$ 是 $S$ 中点的凸组合，故 $x \in conv(S)$。证明完成 \(\square\)

- b. 现在，假设 $S_1$ 和 $S_2$ 不一定有界。如上所述，可得 $conv(S) \subseteq \hat{S}$，且由于 $\hat{S}$ 是闭集，有 $clconv(S) \subseteq \hat{S}$。为完成证明，我们需要证明 $\hat{S} \subseteq clconv(S)$。设 $x \in \hat{S}$，其中 $x=y+z$，且 $A_1 y \le b_1 \lambda_1, A_2 z \le b_2 \lambda_2$ 对某些 $(\lambda_1, \lambda_2) \ge 0$ 成立，且满足 $\lambda_1 + \lambda_2 = 1$。若 $(\lambda_1, \lambda_2) > 0$，则如上所述有 $x \in conv(S)$，故 $x \in clconv(S)$。因此，假设 $\lambda_1 = 0$，则 $\lambda_2 = 1$（$\lambda_1 = 1$ 且 $\lambda_2 = 0$ 的情况类似）。故有 $A_1 y \le 0$ 且 $A_2 z \le b_2$，这意味着 $y$ 是 $S_1$ 的衰退方向且 $z \in S_2$（若 $S_1$ 有界，则 $y=0$，进而 $x=z \in S_2$ 得出 $x \in clconv(S)$）。设 \(\bar{y} \in S_1\) 并考虑序列

```
$x_n = \bar{\lambda}_n [\bar{y} + \frac{1}{\bar{\lambda}_n} y] + (1 - \bar{\lambda}_n) z, \text{ where } 0 < \bar{\lambda}_n \le 1 \text{ for all } n.$
```



注意，\(\vec{x} + \frac{1}{\lambda_n} y \in S_1, z \in S_2\)，因此 \(x_n \in conv(S), \forall n\)。此外，令 \(\{z_n\} \to 0^+\)，则可得 \(\{x_n\} \to y + z \equiv x\)，故按定义 \(x \in clconv(S)\)。证明完毕。\(\square\)

## 2.21

### a.
\(S\) 的极点由两个定义约束的交点确定，求解 \(x_1\) 和 \(x_2\) 关于 \(x_3\) 的表达式可得

\(x_1 = -1 \pm \frac{\sqrt{5 - 2x_3}}{2}, x_2 = \frac{3 - x_3 \mp \sqrt{5 - 2x_3}}{2}, \text{ where } x_3 \le \frac{5}{2}.\)

为刻画 \(S\) 的极射线，首先注意，对于任何固定的 \(x_3\)，\(S\) 都是有界的。因此，任何极射线都必须满足 \(d_3 \neq 0\)。此外，\(x_2\) 在 \(S\) 上的最大值容易验证为有界。因此，我们可以令 \(d_3 = -1\)。再者，若 \(\bar{x} \equiv (0,0,0)\) 且 \(d = (d_1, d_2, -1)\)，则 \(\bar{x} + \lambda d \in S, \forall \lambda > 0\) 意味着

\(d_1 + 2d_2 \le 1 \quad (1)\)

且 \(4\lambda d_2 \ge \lambda^2 d_1^2\)，即 \(4d_2 \ge \lambda^2 d_1^2, \forall \lambda > 0\)。故若 \(d_1 \neq 0\)，则将有 \(d_2 \to \infty\)，因此（对于有界的方向分量）必须有 \(d_1 = 0\) 且 \(d_2 \ge 0\)。综合 (1)，对于极射线，我们可以取 \(d_2 = 0\) 或 \(d_2 = 1/2\)，从而得到 \((0,0,-1)\) 和 \((0, \frac{1}{2}, -1)\) 作为 \(S\) 的极射线。

### b.
由于 \(S\) 是 \(R^3\) 中的多面体，其极点由三个线性无关的定义超平面的交点确定的可行解给出，其中一个必须是等式限制 \(x_1 + x_2 = 1\)。在剩余四个定义约束中选取两个的六种可能选择中，有四种选择（易于验证）定义了极点，从而得到 \((0, 1, \frac{1}{2}), (1, 0, \frac{3}{2}), (0,1,0)\) 和 \((1,0,0)\) 作为 \(S\) 的四个极点。\(S\) 的极射线由 \(D \equiv \{(d_1, d_2, d_3) : d_1 + d_2 + 2d_3 \le 0, d_1 + d_2 = 0, d_1 + d_2 + d_3 = 1, d \ge 0\}\) 的极点给出，而 \(D\) 为空。因此，\(S\) 没有极射线（即，\(S\) 是有界的）。

### c.
从 \(S\) 的图像中容易看出，\(S\) 的极点由 \((0, 0)\) 以及圆周边界 \(x_1^2 + x_2^2 = 2\) 上介于点 \((-\sqrt{2/5}, 2\sqrt{2/5})\) 和 \((\sqrt{2/5}, 2\sqrt{2/5})\) 之间的所有点组成，包括两个端点。此外，由于 \(S\) 是有界的，它没有极射线。

## 2.24
通过作图（或检查成对的线性无关活跃约束），可知 \(S\) 的极点由 \((0, 0)\)、\((3, 0)\) 和 \((0, 2)\) 给出。此外，\(S\) 的极射线由 \(D = \{(d_1, d_2) : -d_1 + 2d_2 \le 0, d_1 - 3d_2 \le 0, d_1 + d_2 = 1, d \ge 0\}\) 的极点给出，这些极点容易得到为 \((\frac{2}{3}, \frac{1}{3})\) 和 \((\frac{3}{4}, \frac{1}{4})\)。现在，令
$$ \begin{bmatrix} 4 \ 1 \end{bmatrix} = \begin{bmatrix} \bar{x}_1 \ \bar{x}_2 \end{bmatrix} + \lambda \begin{bmatrix} 3/4 \ 1/4 \end{bmatrix}, \text{ where } \begin{bmatrix} \bar{x}_1 \ \bar{x}_2 \end{bmatrix} = \mu \begin{bmatrix} 3 \ 0 \end{bmatrix} + (1-\mu) \begin{bmatrix} 0 \ 2 \end{bmatrix}, $$
其中 \((\mu, \lambda) > 0\)。求解得 \(\mu = 7/9\) 和 \(\lambda = 20/9\)，从而得到
$$ \begin{bmatrix} 4 \ 1 \end{bmatrix} = \frac{7}{9} \begin{bmatrix} 3 \ 0 \end{bmatrix} + \frac{2}{9} \begin{bmatrix} 0 \ 2 \end{bmatrix} + \frac{20}{9} \begin{bmatrix} 3/4 \ 1/4 \end{bmatrix}. $$

## 2.31
线性代数中的以下结果在此证明中非常有用：
(*) 具有一行全为 1 的 \((m+1) \times (m+1)\) 矩阵 \(G\) 可逆，当且仅当 \(G\) 的其余 \(m\) 行线性无关。换句话说，若 \(G = \begin{bmatrix} B & a \\ e' & 1 \end{bmatrix}\)，其中 \(B\) 是 \(m \times m\) 矩阵，\(a\) 是 \(m \times 1\) 向量，且 \(e\) 是 \(m \times 1\) 全 1 向量，则 \(G\) 可逆，当且仅当 \(B\) 可逆。此外，若 \(G\) 可逆，则
$$ G^{-1} = \begin{bmatrix} M & g \\ h' & f \end{bmatrix}, \text{ where } M = B^{-1}(I + \frac{1}{\alpha} ae'B^{-1}), g = -\frac{1}{\alpha} B^{-1}a, h' = -\frac{1}{\alpha} e'B^{-1}, \text{ and } f = \frac{1}{\alpha}, \text{ and where } \alpha = 1 - e'B^{-1}a. $$
根据定理 2.6.4，\(n\) 维向量 \(d\) 是 \(D\) 的极点，当且仅当矩阵 \(\begin{bmatrix} A & e' \end{bmatrix}\) 可分解为 \([B_D \ N_D]\)，使得 \(d = [d_B \ d_N]\)，其中 \(d_N = 0\) 且 \(d_B = B_D^{-1}b \ge 0\)，其中 \(b_D = \begin{bmatrix} 0 \\ 1 \end{bmatrix}\)。根据上述性质 (*)，矩阵 \(\begin{bmatrix} A & e' \end{bmatrix}\) 可分解为 \([B_D \ N_D]\)，其中 \(B_D\) 是非奇异矩阵，当且仅当 \(A\) 可分解为 \([B \ N]\)，其中 \(B\) 是 \(m \times m\) 可逆矩阵。因此，矩阵 \(B_D\) 必然形式为 \(\begin{bmatrix} B & a_j \\ e' & 1 \end{bmatrix}\)，其中 \(B\) 是 \(A\) 的 \(m \times m\) 可逆子矩阵。应用上述关于 \(G\) 逆的公式，可得

$d_B = B_D^{-1} b_D = \frac{1}{\alpha} \begin{bmatrix} -B^{-1} a_j \\ 1 \end{bmatrix}$

其中 \(\alpha = 1 - e' B^{-1} a_j\)。注意，\(d_B \ge 0\) 当且仅当 \(\alpha > 0\) 且 \(B^{-1} a_j \le 0\)。此结果结合定理 2.6.6，得出结论：\(d\) 是 \(D\) 的极点，当且仅当 \(d\) 是 \(S\) 的极射线。

因此，为刻画 \(D\) 的极点，我们可以考察 \(\begin{bmatrix} A \\ e' \end{bmatrix}\) 的基，其数量受从 \(n\) 列中选取 \((m+1)\) 列的方式数限制，即，

\(\binom{n}{m + 1} = \frac{n!}{(m + 1)!(n - m - 1)!}\)

其数量比定理 2.6.6 的推论中的数量少一个因子 \(\frac{1}{(m + 1)}\)。

## 2.42
问题 P：最小化 \(\{c'x : Ax = b, x \ge 0\}\)。

（齐次）问题 D：最大化 \(\{b'y : A'y \le 0\}\)。问题 P 无可行解，当且仅当系统 \(Ax = b, x \ge 0\) 不相容。也就是说，根据 Farkas 定理（定理 2.4.5），此情况发生当且仅当系统 \(A'y \le 0, b'y > 0\) 有解，即当且仅当对偶问题的齐次版本无界。

## 2.45
考虑下列一对原始与对偶线性规划，其中 \(e\) 是 \(\mathbb{R}^m\) 中的全 1 向量：

| | P | D |
|---|---|---|
| | Max $c'p$ | Min $0'x$ |
| 受限于 | $A'p = 0$ | $Ax \ge e$ |
| | $p \ge 0$ | $x$ 自由 |

则，系统 2 有解 \(\Leftrightarrow P\) 无界。（取系统 2 的任意可行解，将其乘以一个标量 \(\lambda\)，并令 \(\lambda \to \infty\)）\(\Leftrightarrow D\) 无可行解（因为 \(P\) 是齐次的）\(\Leftrightarrow \exists\) \(Ax > 0\) 的解 \(\Leftrightarrow \exists\) \(Ax < 0\) 的解。\(\square\)

## 2.47
考虑系统 \(A'y = c, y \ge 0\)：

\(2y_1 + 2y_2 = -3\)
\(y_1 + 2y_2 = 1\)
\(-3y_1 = -2\)
\((y_1, y_2) \ge 0\)。

第一个方程与 \((y_1, y_2) \ge 0\) 冲突。因此，该系统无解。根据 Farkas 定理，我们得出系统 \(Ax \le 0, c'x > 0\) 有解。\(\square\)

## 2.49
(\(\Rightarrow\)) 我们证明，若系统 2 有解，则系统 1 不相容。假设系统 2 相容，并令 \(y_0\) 为其解。若系统 1 有解，设为 \(x_0\)，则必有 \(x_0'A'y_0 = 0\)。然而，由于 \(x_0'A' = c'\)，此结果导出 \(c'y_0 = 0\)，从而与 \(c'y_0 = 1\) 矛盾。因此，系统 1 必不相容。

(\(\Leftarrow\)) 在此部分，我们证明，若系统 2 无解，则系统 1 有解。假设系统 2 无解，并令 \(S = \{(\tau_1, z_0) : \tau_1 = -A'y, z_0 = c'y, y \in \mathbb{R}^m\}\)。则 \(S\) 是非空凸集，且 \((\tau_1, z_0) = (0, 1) \notin S\)。因此，存在非零向量 \((p_1, p_0)\) 和实数 \(\alpha\)，使得对任意 \((\tau_1, z_0) \in S\) 都有 \(p_1'\tau_1 + p_0 z_0 \le \alpha < p_1'0 + p_0\)。根据 \(S\) 的定义，这意味着对任意 \(y \in \mathbb{R}^m\) 都有 \(-p_1'A'y + p_0 c'y \le \alpha < p_0\)。特别是，当 \(y = 0\) 时，得 \(0 \le \alpha < p_0\)。接下来，注意到由于 \(\alpha\) 非负且 \((-p_1'A' + p_0c')y \le \alpha\) 对任意 \(y \in \mathbb{R}^m\) 成立，则必有 \(-p_1'A' + p_0c' = 0\)（否则可轻易选取 \(y\) 使该不等式被违反）。我们已证明存在向量 \((p_1, p_0)\)，其中 \(p_0 > 0\)，使得 \(Ap_1 - p_0c = 0\)。令 \(x = \frac{1}{p_0}p_1\)，则可得 \(x\) 求解系统 \(Ax - c = 0\)。这表明系统 1 有解。\(\square\)





## 2.50

考虑下面的一对原始和对偶线性规划，其中 $e$ 是 $\mathbb{R}^P$ 中的全一向量：

P: Max $e^T u$
subject to $A^T u + B^T v = 0$
$u \ge 0, v$ 无约束。

D: Min $0^T x$
subject to $Ax \ge e$
$Bx = 0$
$x$ 无约束。

因此，系统 2 有解 $\Leftrightarrow \mathcal{P}$ 无界（取系统 2 的任意解并将其与标量 $\lambda$ 相乘，然后取 $\lambda \rightarrow \infty$）$\Leftrightarrow \mathcal{D}$ 无可行解（因为 $\mathcal{P}$ 是齐次的）$\Leftrightarrow$ 不存在 $Ax > 0, Bx = 0$ 的解 $\Leftrightarrow$ 系统 1 无解。

## 2.51

对每个 $i \in \{1, ..., m\}$，考虑以下两个系统：

**系统 I：** $Ax \ge 0$ 且 $A_i x > 0$

**系统 II：** $A^T y = 0, y \ge 0$，且 $y_i > 0$，

其中 $A_i$ 是 $A$ 的第 $i$ 行。相应地，考虑以下一对原始和对偶线性规划：

P: Max $e_i^T y$
subject to $A^T y = 0$
$y \ge 0$

D: Min $0^T x$
subject to $Ax \ge e_i$
$x$ 无约束。

其中 $e_i$ 是第 $i$ 个单位向量。那么，我们有系统 II 有解 $\Leftrightarrow P$ 无界 $\Leftrightarrow D$ 无可行解 $\Leftrightarrow$ 系统 I 无解。因此，对于每个 $i \in \{1, ..., m\}$，两个系统中恰好一个有解。令 $I_1 = \{i \in \{1, ..., m\} : \text{系统 I 有解；记为 } x^i\}$，并令 $I_2 = \{i \in \{1, ..., m\} : \text{系统 II 有解；记为 } y^i\}$。注意 $I_1 \cup I_2 = \{1, ..., m\}$ 且 $I_1 \cap I_2 = \varnothing$。相应地，令 $\overline{x} = \sum_{i \in I_1} x^i$ 和 $\overline{y} = \sum_{i \in I_2} y^i$，其中若 $I_1 = \varnothing$ 则 $\overline{x} = 0$，若 $I_2 = \varnothing$ 则 $\overline{y} = 0$。则容易验证 $\overline{x}$ 和 $\overline{y}$ 分别满足系统 1 和系统 2，且 $A\overline{x} + \overline{y} = \sum_{i \in I_1} Ax^i + \sum_{i \in I_2} y^i > 0$，因为对所有 $i \in I_1$ 有 $Ax^i \ge 0$，且对所有 $i \in I_2$ 有 $y^i > 0$，而且，对于该系统的每一行 $i$，若 $i \in I_1$ 则有 $A_i x^i > 0$，若 $i \in I_2$ 则有 $y^i > 0$。

## 2.52

令 $f(x) = e^{-\bar{x}_1} - \bar{x}_2$。则 $S_1 = \{x : f(x) \le 0\}$。此外，$f$ 的黑森矩阵由 $\begin{bmatrix} e^{-\bar{x}_1} & 0 \\ 0 & 0 \end{bmatrix}$ 给出，它是半正定的，因此 $f$ 是凸函数。因此，$S$ 是凸集，因为它是凸函数的下水平集。同样，容易验证 $S_2$ 是凸集。

此外，若 $\bar{x} \in S_1 \cap S_2$，则有 $-e^{-\bar{x}_1} \ge \bar{x}_2 \ge e^{-\bar{x}_1}$ 或 $2e^{-\bar{x}_1} \le 0$，这仅在 $\bar{x} \to \infty$ 的极限下成立。因此，$S_1 \cap S_2 = \emptyset$。一个分离超平面由 $x_2 = 0$ 给出，其中 $S_1 \subseteq \{x : x_2 \ge 0\}$ 和 $S_2 \subseteq \{x : x_2 \le 0\}$，但不存在强分离超平面（因为从上面可知，$S_1$ 和 $S_2$ 都包含 $x_2 \to 0$ 的点）。

## 2.53

令 $f(x) = x_1^2 + x_2^2 - 4$。令 $X = \{\bar{x} : \bar{x}_1^2 + \bar{x}_2^2 = 4\}$。那么，对于任何 $\bar{x} \in X$，$f(x)$ 的一阶近似由以下给出：

$f_{FO}(x) = f(\bar{x}) + (x - \bar{x})^T \nabla f(\bar{x}) = (x - \bar{x})^T \begin{bmatrix} 2\bar{x}_1 \\ 2\bar{x}_2 \end{bmatrix} = (2\bar{x}_1)x_1 + (2\bar{x}_2)x_2 - 8$。

因此，$S$ 由无限个半空间的交集描述，如下：

$(2\bar{x}_1)x_1 + (2\bar{x}_2)x_2 \le 8, \forall \bar{x} \in X$，

这表示用 $S$ 在所有边界点处的一阶近似来替代定义 $S$ 的约束。

## 2.57

关于存在性和唯一性的证明，见例如 Gilbert Strang 所著的 *线性代数及其应用*（Harcourt Brace Jovanovich, Inc., 1988）。

若 $L = \{(x_1, x_2, x_3) : 2x_1 + x_2 - x_3 = 0\}$，则 $L$ 是 $A = [2 \ 1 \ -1]$ 的零空间，其正交补由 $\lambda \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix}$ 给出，其中 $\lambda \in \mathbb{R}$ 任意。因此，$\mathbf{x}_1$ 和 $\mathbf{x}_2$ 分别是 $\mathbf{x}$ 在 $L$ 和 $L^\perp$ 上的正交投影。若 $\mathbf{x} = (1 \ 2 \ 3)$，则 $\begin{bmatrix} 1 \\ 2 \\ 3 \end{bmatrix} = \mathbf{x}_1 + \mathbf{x}_2$，其中 $\mathbf{x}_2 = \lambda \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix}$。

因此，$\begin{bmatrix} 1 & 2 & 3 \end{bmatrix} \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix} = \lambda \begin{bmatrix} 2 & 1 & -1 \end{bmatrix} \begin{bmatrix} 2 \\ 1 \\ -1 \end{bmatrix} \Rightarrow \lambda = \frac{1}{6}$。故 $\mathbf{x}_1 = \frac{1}{6}(4 \ 11 \ 19)$ 且 $\mathbf{x}_2 = \frac{1}{6}(2 \ 1 \ -1)$。

- 3.1
  - a. [ -4 -4; -4 0 ] 是不定的。因此，f(x) 既不是凸的也不是凹的。
  - b. H(x) = e^{-(x_1 + 3x_2)} [ x_1 - 2, 3(x_1 - 1); 3(x_1 - 1), 9x_1 ]。矩阵 H(x) 的定性取决于 x_1。因此，f(x) 既不是凸的也不是凹的（在 R^2 上）。
  - c. H = [ -2 4; -4 -6 ] 是不定的，因为行列式为负。因此，f(x) 既不是凸的也不是凹的。
  - d. H = [ 4 2 -5; 2 2 0; -5 0 4 ] 是不定的。因此，f(x) 既不是凸的也不是凹的。
  - e. H = [ -4 8 3; 8 -6 4; 3 4 -4 ] 是不定的。因此，f(x) 既不是凸的也不是凹的。

## 3.2

$f^*(x) = abx^b - e^2 - ax^b [abx^b - (b - 1)]$。因此，若 $b = 1$，则 $f$ 在 $\{x : x > 0\}$ 上是凸的。若 $b > 1$，则当 $abx^b \ge (b - 1)$ 时 $f$ 是凸的，即 $x \ge [(b - 1) / ab]^{(1/b)}$。

## 3.3

$f(x) = 10 - 3(x_2 - x_1^2)^2$，其黑森矩阵为 $H(x) = 6 \begin{bmatrix} -6x_1^2 + 2x_2 & 2x_1 \\ 2x_1 & -1 \end{bmatrix}$。因此，$f$ 处处不是凸的，且要使 $f$ 凹，需要 $-6x_1^2 + 2x_2 \le 0$ 和 $6x_1^2 - 2x_2 - 4x_1^2 \ge 0$，即 $3x_1^2 \ge x_2$ 和 $x_1^2 \ge x_2$，也就是 $x_1^2 \ge x_2$。因此，若 $S = \{(x_1, x_2) : -1 \le x_1 \le 1, -1 \le x_2 \le 1\}$，则 $f(x)$ 在 $S$ 上既不是凸的也不是凹的。

若 $S$ 是凸集且 $S \subseteq \{(x_1, x_2) : x_1^2 \ge x_2\}$，则对所有 $x \in S$，$H(x)$ 是负半定的。因此，$f(x)$ 在 $S$ 上是凹的。

## 3.4

$f(x) = x^2(x^2 - 1)$，$f'(x) = 4x^3 - 2x$，且当 $x^2 \ge 1/6$ 时 $f''(x) = 12x^2 - 2 \ge 0$。因此，$f$ 在 $S_1 = \{x : x \ge 1/\sqrt{6}\}$ 和 $S_2 = \{x : x \le -1/\sqrt{6}\}$ 上是凸的。此外，由于当 $x > 1/\sqrt{6}$ 或 $x < -1/\sqrt{6}$ 时 $f''(x) > 0$，因此 $f$ 对所有 $x \in S_1$ 以及所有 $x \in S_2$ 都严格位于切平面之上，故 $f$ 在 $S_1$ 和 $S_2$ 上是严格凸的。对于 $x$ 的所有其余值，$f(x)$ 是严格凹的。

## 3.9

考虑任意 $x_1, x_2 \in R^n$，并对任意 $0 \le \lambda \le 1$ 令 $x_\lambda = \lambda x_1 + (1-\lambda)x_2$。则
$f(x_\lambda) = \max \{f_r(x_\lambda), ..., f_k(x_\lambda)\} = f_r(x_\lambda)$ 对某个 $r \in \{1, ..., k\}$ 成立，因此由 $f_r$ 的凸性可得 $f(x_\lambda) \le \lambda f_r(x_1) + (1-\lambda) f_r(x_2)$，即 $f(x_\lambda) \le \lambda f(x_1) + (1-\lambda)f(x_2)$，因为 $f(x_1) \ge f_r(x_1)$ 且 $f(x_2) \ge f_r(x_2)$。因此 $f$ 是凸的。

若 $f_1, ..., f_k$ 是凹函数，则 $-f_1, ..., -f_k$ 是凸函数 $\Rightarrow \max\{-f_1(x), ..., -f_k(x)\}$ 是凸的，即 $-\min\{f_1(x), ..., f_k(x)\}$ 是凸的，也就是 $f(x) \equiv \min\{f_1(x), ..., f_k(x)\}$ 是凹的。

## 3.10

令 $x_1, x_2 \in R^n$，$\lambda \in [0, 1]$，并令 $x_\lambda = \lambda x_1 + (1-\lambda)x_2$。要建立 $f()$ 的凸性，需要证明 $f(x_\lambda) \le \lambda f(x_1) + (1-\lambda)f(x_2)$。
注意，
$f(x_\lambda) = g[h(x_\lambda)] \le g[\lambda h(x_1) + (1-\lambda)h(x_2)]$
$\le \lambda g[h(x_1)] + (1-\lambda)g[h(x_2)]$
$= \lambda f(x_1) + (1-\lambda)f(x_2)$。
在此推导中，第一个不等式源于 $h$ 是凸的且 $g$ 是非递减的，第二个不等式源于 $g$ 的凸性。证明完成。

## 3.11

令 $x_1, x_2 \in S$，$\lambda \in [0, 1]$，并令 $x_\lambda = \lambda x_1 + (1-\lambda)x_2$。要建立 $f$ 在 $S$ 上的凸性，需要证明 $f(x_\lambda) - \lambda f(x_1) - (1-\lambda)f(x_2) \le 0$。为记号方便，令



$D(x) = g(x_1)g(x_2) - \lambda g(x_1)g(x_2) - (1-\lambda)g(x_1)g(x_2)$。在假设对所有 $x \in S$ 均有 $g(x) > 0$ 的前提下，我们的任务归结为证明对于任何 $x_1, x_2 \in S$ 和任何 $\lambda \in [0,1]$，均有 $D(x) \le 0$。利用 $g(x)$ 的凹性，我们有 $D(x) \le g(x_1)g(x_2) - \lambda[g(x_1) + (1-\lambda)g(x_2)]g(x_2) - (1-\lambda)[g(x_1) + (1-\lambda)g(x_2)]g(x_1)$。

对不等式右边的项进行重排后，我们得到
\( D(x) \le -\lambda(1-\lambda)[g(x_1)^2 + g(x_2)^2] + 2\lambda(1-\lambda)g(x_1)g(x_2) \)
\( = -\lambda(1-\lambda)[g(x_1)^2 + g(x_2)^2 - 2g(x_1)g(x_2)] \)
\( = -\lambda(1-\lambda)[g(x_1) - g(x_2)]^2 \)。

因此，对于任何 \( x_1, x_2 \in S \) 和任何 \( \lambda \in [0,1] \)，均有 \( D(x) \le 0 \)，从而 \( f(x) \) 是凸函数。

对称地，如果 \( g \) 是凸的，\( S = \{x : g(x) < 0\} \)，则由上可知，\( \frac{1}{-g} \) 在 \( S \) 上是凸的，因此 \( f(x) = 1/g(x) \) 在 \( S \) 上是凹的。\(\square\)

## 3.16
设 \( x_1, x_2 \) 为 \( R^n \) 中的任意两个向量，并令 \( \lambda \in [0,1] \)。那么，根据 \( h(\cdot) \) 的定义，我们得到 \( h(\lambda x_1 + (1-\lambda)x_2) = \lambda(Ax_1 + b) + (1-\lambda)(Ax_2 + b) \)。因此，\( f(\lambda x_1 + (1-\lambda)x_2) = g[h(\lambda x_1 + (1-\lambda)x_2)] \le \lambda g[h(x_1)] + (1-\lambda)g[h(x_2)] \le \lambda g[h(x_1)] + (1-\lambda)g[h(x_2)] = \lambda f(x_1) + (1-\lambda)f(x_2) \)，其中上述不等式源于 \( g \) 的凸性。故 \( f(x) \) 是凸的。\(\square\)

通过多元微积分，我们得到 \( \nabla f(x) = A^T \nabla g[h(x)] \)，且 \( H_f(x) = A^T H_g[h(x)]A \)。

## 3.18
假设 \( f(x) \) 是凸的。考虑任意 \( x, y \in R^n \)，并令 \( \lambda \in (0,1) \)。则
\( f(x+y) = f\left[\lambda\left(\frac{x}{\lambda}\right) + (1-\lambda)\left(\frac{y}{1-\lambda}\right)\right] \le \lambda f\left(\frac{x}{\lambda}\right) + (1-\lambda)f\left(\frac{y}{1-\lambda}\right) = f(x) + f(y),
因此 f 是次可加的。

反之，设 $f$ 为次可加规范函数。令 $x, y \in R^n$ 且 $\lambda \in [0, 1]$。则
$f(\lambda x + (1 - \lambda)y) \le f(\lambda x) + f((1 - \lambda)y) = \lambda f(x) + (1 - \lambda) f(y)$，
因此 $f$ 是凸的。

## 3.21
参见习题 6.4 的解答。

## 3.22
- a. 参见习题 6.4 的解答。
- b. 如果 $y_1 \le y_2$，则 $\{x : g(x) \le y_1, x \in S\} \subseteq \{x : g(x) \le y_2, x \in S\}$，因此 $\phi(y_1) \ge \phi(y_2)$。

## 3.26
首先假设 $\overline{x} = 0$。注意此时 $f(\overline{x}) = 0$，且对 $R^n$ 中的任意向量 $\xi$，均有 $\xi^T \overline{x} = 0$。
(\(\Rightarrow\)) 如果 $\xi$ 是 $f(x) = \|x\|$ 在 $x = 0$ 处的次梯度，则根据定义，对所有 $x \in R^n$ 均有 $\|x\| \ge \xi^T x$。因此，特别地，当 $x = \xi$ 时，我们得到 $\|\xi\| \ge \|\xi\|^2$，从而得出 $\|\xi\| \le 1$。

(\(\Leftarrow\)) 假设 $\|\xi\| \le 1$。根据柯西-施瓦茨不等式，我们得到
\(\xi^T x \le \|\xi\| \|x\| \le \|x\|\)，因此 $\xi$ 是 $f(x) = \|x\|$ 在 $x = 0$ 处的次梯度。
这完成了 $\overline{x} = 0$ 情况下的证明。现在，考虑 $\overline{x} \ne 0$。

(\(\Rightarrow\)) 假设 $\xi$ 是 $f(x) = \|x\|$ 在 $\overline{x}$ 处的次梯度。则根据定义，我们有

\(\|x\| - \|\overline{x}\| \ge \xi^T (x - \overline{x}) \text{ 对所有 } x \in R^n \text{ 成立。}\) (1)

特别地，上述不等式对 $x = \lambda \overline{x}$（其中 $\lambda > 0$）和 $x = \xi$ 成立。如果 $x = 0$，则 $\xi^T \xi \ge \|\xi\|$。此外，利用柯西-施瓦茨不等式，我们得到

\(\|\overline{x}\| \le \xi^T \overline{x} \le \|\xi\| \|\overline{x}\|.\) (2)

如果 $x = \lambda \overline{x}$，$\lambda > 0$，则 $\|x\| = \lambda \|\overline{x}\|$，且方程 (1) 得出
\((\lambda - 1)\|\overline{x}\| \ge (\lambda - 1)\xi^T \overline{x}\)。如果 $\lambda > 1$，则 $\|\xi\| \ge \xi^T \overline{x}$，而如果 $\lambda < 1$，则
\(\|\bar{x}\| \le \xi^T \bar{x}\)。因此，无论哪种情况，如果 \(\xi\) 是 \(\bar{x}\) 处的次梯度，则它必须满足方程。

\(\xi^T \bar{x} = \|\bar{x}\|.\)

最后，如果 \(x = \xi\)，则方程 (1) 得出 \(\|\xi\| - \|\bar{x}\| \ge \xi^T \xi - \xi^T \bar{x}\)。然而，根据 (2)，我们有 \(\xi^T \bar{x} = \|\bar{x}\|\)。因此，\(\|\xi\|(1 - \|\bar{x}\|) \ge 0\)。这得出

\(1 - \|\bar{x}\| \ge 0\)

综合 (2) - (4)，我们得出结论：如果 \(\xi\) 是 \(f(x) = \|x\|\) 在 $\bar{x} \neq 0$ 处的次梯度，则 $\xi^T \bar{x} = \|\bar{x}\|$ 且 $\|\xi\| = 1$。

(\(\Leftarrow\)) 考虑向量 \(\bar{\xi} \in R^n\)，使得 \(\|\bar{\xi}\| = 1\) 且 \(\bar{\xi}^T \bar{x} = \|\bar{x}\|\)，其中 \(\bar{x} \neq 0\)。那么，对于任意 \(x\)，我们有 \(f(x) - f(\bar{x}) - \bar{\xi}^T(x - \bar{x}) = \|x\| - \|\bar{x}\| - \bar{\xi}^T(x - \bar{x}) = \|x\| - \bar{\xi}^T x \ge \|x\|(1 - \|\bar{\xi}\|) = 0\)，其中我们使用了柯西-施瓦茨不等式（\(\bar{\xi}^T x \le \|\bar{\xi}\| \|x\|\)）来推导最后一个不等式。因此，\(\bar{\xi}\) 是 \(f(x) = \|x\|\) 在 \(\bar{x} \neq 0\) 处的次梯度。这完成了证明。\(\square\)

为了推导 \(f(x)\) 在 \(\bar{x} \neq 0\) 处的梯度，注意 \(\|\xi\| = 1\) 且 \(\xi^T \bar{x} = \|\bar{x}\|\) 当且仅当 \(\xi = \frac{1}{\|\bar{x}\|} \bar{x}\)。因此 \(\nabla f(\bar{x}) = \frac{1}{\|\bar{x}\|} \bar{x}\)。

## 3.27
由于 \(f_1\) 和 \(f_2\) 是凸且可微的，我们有

\(f_1(x) \ge f_1(\bar{x}) + (x - \bar{x})^T \nabla f_1(\bar{x}), \quad \forall x.\)
\(f_2(x) \ge f_2(\bar{x}) + (x - \bar{x})^T \nabla f_2(\bar{x}), \quad \forall x.\)

因此，\(f(x) = \max\{f_1(x), f_2(x)\}\) 且 \(f(\bar{x}) = f_1(\bar{x}) = f_2(\bar{x})\) 得出

\(f(x) \ge f(\bar{x}) + (x - \bar{x})^T \nabla f_1(\bar{x}), \quad \forall x\)
\(f(x) \ge f(\bar{x}) + (x - \bar{x})^T \nabla f_2(\bar{x}), \quad \forall x.\)

将 (1) 和 (2) 分别乘以 \(\lambda\) 和 \((1 - \lambda)\)，其中 \(0 \le \lambda \le 1$，求和可得：

$f(x) \ge f(\bar{x}) + (x - \bar{x})^T[\lambda \nabla f_1(\bar{x}) + (1 - \lambda) \nabla f_2(\bar{x})], \quad \forall x, \Rightarrow \xi = \lambda \nabla f_1(\bar{x}) + (1 - \lambda) \nabla f_2(\bar{x}), \quad 0 \le \lambda \le 1, \text{ 是 } f \text{ 在 } \bar{x} \text{ 处的一个次梯度。}$

$(\Rightarrow) \text{ 设 } \xi \text{ 是 } f \text{ 在 } \bar{x} \text{ 处的一个次梯度。则，我们有，}$

$f(x) \ge f(\bar{x}) + (x - \bar{x})^T \xi, \quad \forall x. \quad (3)$

但 $f(x) = \max\{f_1(x), f_2(x)\} =$

$\max\{f_1(\bar{x}) + (x - \bar{x})^T \nabla f_1(\bar{x}) + o_1(x \to \bar{x}), f_2(\bar{x}) + (x - \bar{x})^T \nabla f_2(\bar{x}) + o_2(x \to \bar{x}), \quad (4)$

其中 $o_1(x \to \bar{x})$ 和 $o_2(x \to \bar{x})$ 是当 $x \to \bar{x}$ 时趋于零的函数。由于 $f_1(\bar{x}) = f_2(\bar{x}) = f(\bar{x})$，将 (3) 和 (4) 结合起来得到

$\max\{(x - \bar{x})^T[\nabla f_1(\bar{x}) - \xi] + o_1(x \to \bar{x}), (x - \bar{x})^T[\nabla f_2(\bar{x}) - \xi] + o_2(x \to \bar{x})) \ge 0, \quad \forall x. \quad (5)$

现在，反之，假设 $\xi \notin conv\{\nabla f_1(\bar{x}), \nabla f_2(\bar{x})\}$。那么，存在一个严格分离超平面 $\alpha x = \beta$，使得 $\|\alpha\| = 1$ 且 $\alpha' \xi > \beta$ 以及 $\{\alpha' \nabla f_1(\bar{x}) < \beta, \alpha' \nabla f_2(\bar{x}) < \beta\}$，即，

$\alpha'[\xi - \nabla f_1(\bar{x})] > 0 \text{ 且 } \alpha'[\xi - \nabla f_2(\bar{x})] > 0. \quad (6)$

在 (5) 中令 $(x - \bar{x}) = \varepsilon \alpha$，当 $\varepsilon \to 0^+$，两边除以 $\varepsilon > 0$ 得到：

$\max\{\alpha'[\nabla f_1(\bar{x}) - \xi] + o_1(\varepsilon \to 0), \alpha'[\nabla f_2(\bar{x}) - \xi] + o_2(\varepsilon \to 0)\} \ge 0, \quad \forall \varepsilon > 0. \quad (7)$

但根据 (6)，(7) 中两个极大项的第一项均为负，而第二项 $\to 0$。因此我们得到矛盾。故 $\xi \in conv\{\nabla f_1(\bar{x}), \nabla f_2(\bar{x})\}$，即，它具有给定形式。





同样，如果 \( f(x) = \max\{f_1(x),...,f_m(x)\}\)，其中 \( f_1,...,f_m \) 是可微凸函数，且 \( \bar{x} \) 满足 \( f(\bar{x}) = f_i(\bar{x}), \forall i \in I \subseteq \{1,...,m\} \)，则 \( \xi \) 是 \( f \) 在 \( \bar{x} \) 处的次梯度，当且仅当 \( \xi \in conv\{\nabla f_i(\bar{x}), i \in I\} \)。对于可微凹函数的最小值，也有类似结果。

- 3.28 a. 参见定理 6.3.1 及其证明。（或者，由于 \( \Theta \) 是若干仿射函数的最小值，每个仿射函数对应 X 的一个极点，因此 \( \Theta \) 是分段线性且凹的。）
- b. 参见定理 6.3.7。特别是，对于给定向量 \( \bar{u} \)，令 \( X(\bar{u}) = \{x_1,...,x_k\} \) 表示集合 X 中所有极点的集合，这些极点是问题 \( \{\xi'x + \bar{u}'(Ax - b) : x \in X\} \) 的最小化问题的最优解。那么 \( \bar{\xi}(\bar{u}) \) 是 \( \theta(u) \) 在 \( \bar{u} \) 处的次梯度，当且仅当 \( \bar{\xi}(\bar{u}) \) 属于 \( Ax_1 - b, ..., Ax_k - b \) 的凸包，其中 \( x_i \in X(\bar{u}) \)，\( i = 1,...,k \)。也就是说，\( \bar{\xi}(\bar{u}) \) 是 \( \theta(u) \) 在 \( \bar{u} \) 处的次梯度，当且仅当 \( \bar{\xi}(\bar{u}) = A \sum_{i=1}^k \lambda_i x_i - b \)，其中 \( \lambda_1, ..., \lambda_k \) 为某些非负数，且 \( \sum_{i=1}^k \lambda_i = 1 \)。

## 3.31

令 \( \mathbf{P}_1 : \min\{f(x) : x \in S\} \) 和 \( \mathbf{P}_2 : \min\{f_s(x) : x \in S\} \)，并令 \( S_1 = \{x^* \in S : f(x^*) \le f(x), \forall x \in S\} \) 和 \( S_2 = \{x^* \in S : f_s(x^*) \le f_s(x), \forall x \in S\} \)。考虑任意 \( x^* \in S_1 \)。因此，\( x^* \) 求解问题 \( \mathbf{P}_1 \)。定义 \( h(x) = f^*, \forall x \in S \)。因此，常数函数 \( h \) 是 \( f \) 在 \( S \) 上的凸低估函数，所以根据 \( f_s \) 的定义，我们有

\( f_s(x) \ge h(x) = f^*, \forall x \in S. \) (1)

但是，由于 \( f_s(x) \le f(x), \forall x \in S \)，故 \( f_s(x^*) \le f(x^*) \)。结合 (1)，由此得到 \( f_s(x^*) = f(x^*) \) 且 \( x^* \) 求解问题 \( \mathbf{P}_2 \)（因为 (1) 断言 \( f(x^*) \) 是问题 \( \mathbf{P}_2 \) 的一个下界）。因此，\( x^* \in S_2 \)。由此，我们已证明问题 \( \mathbf{P}_1 \) 和 \( \mathbf{P}_2 \) 的最优值相等，且 \( S_1 \subseteq S_2 \)。\( \square \)

## 3.37

$\nabla f(\mathbf{x}) = \begin{bmatrix} 4x_1 e^{2x_1^2 - x_2^2} \\ -2x_2 e^{2x_1^2 - x_2^2} \end{bmatrix}, \nabla f(\begin{bmatrix} 1 \\ 1 \end{bmatrix}) = \begin{bmatrix} 4e - 3 \\ -2e + 5 \end{bmatrix}$
$H(X) = 2e^{2x_1^2 - x_2^2} \begin{bmatrix} 8x_1^2 + 2 & -4x_1 x_2 \\ -4x_1 x_2 & 2x_2^2 - 1 \end{bmatrix}, H(\begin{bmatrix} 1 \\ 1 \end{bmatrix}) = 2e \begin{bmatrix} 10 & -4 \\ -4 & 1 \end{bmatrix},$
其中 $f(\begin{bmatrix} 1 \\ 1 \end{bmatrix}) = e + 2$。

因此，$f(\begin{bmatrix} 1 \\ 1 \end{bmatrix})$ 的线性（一阶）近似由下式给出

$f_1(x) \equiv (e + 2) + (x_1 - 1)(4e - 3) + (x_2 - 1)(-2e + 5)$，

而 $f(\begin{bmatrix} 1 \\ 1 \end{bmatrix})$ 的二阶近似由下式给出

$f_2(x) \equiv (e + 2) + (x_1 - 1)(4e - 3) + (x_2 - 1)(-2e + 5) + e[10(x_1 - 1)^2 - 8(x_1 - 1)(x_2 - 1) + (x_2 - 1)^2]$。

$f_1$ 既是凸的也是凹的（因为它是仿射函数）。$f_2$ 的黑塞矩阵由 $H(\begin{bmatrix} 1 \\ 1 \end{bmatrix})$ 给出，该矩阵是不定的，因此 $f_2$ 既不是凸的也不是凹的。

## 3.39

函数 $f(x) = x'Ax$ 可以表示为更方便的形式 $f(x) = \frac{1}{2}x'(A + A')x$，其中 $(A + A')$ 是对称的。因此，$f(x)$ 的黑塞矩阵为 $H = A + A'$。通过超对角化过程，我们可以轻易验证 $H = \begin{bmatrix} 4 & 3 & 4 \\ 3 & 6 & 3 \\ 4 & 3 & 2\theta \end{bmatrix}$。$H$ 是半正定的，当且仅当 $\theta \ge 2$，且当 $\theta > 2$ 时为正定。因此，如果 $\theta > 2$，则 $f(x)$ 是严格凸的。为了考察 $\theta = 2$ 的情况，考虑以下三点：$x_1 = (1, 0, 0)$、$x_2 = (0, 0, 1)$ 和 $\bar{x} = \frac{1}{2}x_1 + \frac{1}{2}x_2$。通过直接代入，我们得到 $f(x_1) = f(x_2) = 2$，且 $f(\bar{x}) = 2$。这表明当 $\theta = 2$ 时，$f(x)$ 不是严格凸的（尽管它仍然是凸的）。

## 3.40

\( f(x) = x^3 \Rightarrow f'(x) = 3x^2 \) 且 \( f''(x) = 6x \ge 0, \forall x \in S \)。因此，\( f \) 在 \( S \) 上是凸的。此外，\( f''(x) > 0, \forall x \in \text{int}(S) \)，所以 \( f \) 在 \( \text{int}(S) \) 上是严格凸的。要证明 \( f \) 在 \( S \) 上是严格凸的，注意 \( f''(x) = 0 \) 仅当 \( x = 0 \in S \)，因此根据定理 3.3.8 之后给出的论证，\( f \) 在 \( S \) 上的上图在任意点 \( \overline{x} \) 处的任何支持超平面必须仅在 \( [\overline{x}, f(\overline{x})] \) 处与其相接，否则这将与 \( f \) 在 \( \text{int}(S) \) 上的严格凸性矛盾。注意，在 \( \overline{x} = 0 \) 处阶数大于或等于 2 的第一个非零导数是 \( f'''(\overline{x}) = 6 \)，但由于 \( \overline{x} = 0 \in \partial(S) \)，定理 3.3.9 不适用于此处。确实，这表明 \( f(x) = x^3 \) 在 \( R \) 上既不是凸的也不是凹的。但在此情况下，定理 3.3.9 适用（并成立）于 \( \text{int}(S) \)。

## 3.41

矩阵 \( H \) 是对称的，因此它是可对角化的。即，存在正交 \( n \times n \) 矩阵 \( Q \) 和对角 \( n \times n \) 矩阵 \( D \)，使得 \( H = QDQ' \)。矩阵 \( Q \) 的列向量只是矩阵 \( H \) 的归一化特征向量，矩阵 \( D \) 的对角元素是 \( H \) 的特征值。根据 \( H \) 的半正定性，我们有 \( \text{diag}\{D\} \ge 0 \)，因此存在 \( D \) 的平方根矩阵 \( D^{1/2} \)（即 \( D = D^{1/2}D^{1/2} \)）。

如果 \( x = 0 \)，则显然 \( Hx = 0 \)。假设对于某个 \( x \neq 0 \) 有 \( x'Hx = 0 \)。下面我们将证明此时 \( Hx \) 必然为 0。为记号方便，令 \( z = D^{1/2}Q'x \)。那么以下等式与 \( x'Hx = 0 \) 等价：

\(\begin{aligned} x'QD^{1/2}D^{1/2}Q'x &= 0 \\ \Leftrightarrow z'z &= 0, \text{ 即 } \|z\|^2 = 0 \\ \Leftrightarrow z &= 0. \end{aligned}\)

对最后一个等式左乘 \( QD^{1/2} \)，得到 \( QD^{1/2}z = 0 \)，根据 \( z \) 的定义，这给出 \( QDQ'x = 0 \)。因此 \( Hx = 0 \)，证明完成。\(\square\)

## 3.45

考虑问题

**P:** 最小化 \( (x_1 - 4)^2 + (x_2 - 6)^2 \)
受约束于 \( x_2 \ge x_1^2 \)
\( x_2 \le 4 \)。

注意，问题 P 的可行区域（记为 X）是凸的。因此，\(\bar{x} \in X\) 为问题 P 的最优解的必要条件是

\(\nabla f(\bar{x})^t (x - \bar{x}) \ge 0, \forall x \in X,\) (1)

因为如果存在 \(\hat{x} \in X\) 使得 \(\nabla f(\bar{x})^t (\hat{x} - \bar{x}) < 0\)，则 \(d \equiv (\hat{x} - \bar{x})\) 将是一个改进方向（因为 f 可微）且可行方向（因为 X 是凸集）。

对于 \(\bar{x} = (2, 4)^t\)，我们有 \(\nabla f(\bar{x}) = \begin{bmatrix} 2(2-4) \\ 2(4-6) \end{bmatrix} = \begin{bmatrix} -4 \\ -4 \end{bmatrix}\)。

因此，

\(\nabla f(\bar{x})^t (x - \bar{x}) = [-4, -4] = \begin{bmatrix} x_1 - 2 \\ x_2 - 4 \end{bmatrix} = -4x_1 - 4x_2 + 24.\) (2)

但是，\(x_1^2 \le x_2 \le 4, \forall x \in X \Rightarrow x_2 \le 4\) 且 \(-2 \le x_1 \le 2\)，所以 \(-4x_1 \ge -8\) 且 \(-4x_2 \ge -16\)。因此，由 (2) 得 \(\nabla f(\bar{x})^t (x - \bar{x}) \ge 0\)。

此外，观察问题 P 的目标函数（记为 f(x)）是（严格）凸的，因为其黑塞矩阵为 \(\begin{bmatrix} 2 & 0 \\ 0 & 2 \end{bmatrix}\)，该矩阵是正定的。因此，根据定理 3.4.3 的推论 2，(1) 也是 P 最优性的充分条件，所以 \(\bar{x} = (2, 4)^t\)（唯一地）求解问题 P。

## 3.48

假设 \(\lambda_1\) 和 \(\lambda_2\) 在区间 \((0, \delta)\) 内，且 \(\lambda_2 > \lambda_1\)。我们需要证明 \(f(x + \lambda_2 d) \ge f(x + \lambda_1 d)\)。

令 \(\alpha = \lambda_1 / \lambda_2\)。注意 \(\alpha \in (0, 1)\)，且 \(x + \lambda_1 d = \alpha(x + \lambda_2 d) + (1 - \alpha)x\)。因此，根据 f 的凸性，我们得到 \(f(x + \lambda_1 d) \le \alpha f(x + \lambda_2 d) + (1 - \alpha)f(x)\)，由于假设对任意 \(\lambda \in (0, \delta)\) 有 \(f(x) \le f(x + \lambda d)\)，这推出 \(f(x + \lambda_1 d) \le f(x + \lambda_2 d)\)。





当 \( f \) 为严格凸函数时，我们可以简单地将上述弱不等式替换为严格不等式，从而得出 \( f(x + \lambda d) \) 在区间 \( (0, \delta) \) 上是严格递增的。

## 3.51
(\(\Rightarrow\)) 如果向量 \( d \) 是 \( f \) 在 \( \bar{x} \) 处的下降方向，则对所有 \( \lambda \in (0, \delta) \) 都有 \( f(\bar{x} + \lambda d) - f(\bar{x}) < 0 \)。而且，由于 \( f \) 是可微凸函数，我们有 \( f(\bar{x} + \lambda d) - f(\bar{x}) \ge \lambda \nabla f(\bar{x})'d \)。因此，\( \nabla f(\bar{x})'d < 0 \)。

(\(\Leftarrow\)) 参见定理 4.1.2 的证明。\(\square\)

**注意：** 如果函数 \( f(x) \) 不是凸函数，那么 \( d \) 是 \( f(x) \) 在 \( \bar{x} \) 处的下降方向并不意味着 \( \nabla f(\bar{x})'d < 0 \) 总是成立。例如，若 \( f(x) = x^3 \)，则 \( d = -1 \) 是 \( f \) 在 \( \bar{x} = 0 \) 处的下降方向，但 \( f'(\bar{x})d = 0 \)。

## 3.54
(\(\Rightarrow\)) 如果 \( \bar{x} \) 是最优解，则必须有 \( f'(\bar{x}; d) \ge 0, \forall d \in D \)，因为对任意 \( d \in D \)，\( f'(\bar{x}; d) < 0 \) 意味着根据练习 3.5.1 存在可改进的可行解。

(\(\Leftarrow\)) 假设 \( f'(\bar{x}; d) \ge 0, \forall d \in D \)，但反之，\( \bar{x} \) 不是最优解，即存在 \( \hat{x} \in S \) 使得 \( f(\hat{x}) < f(\bar{x}) \)。考虑 \( d = (\hat{x} - \bar{x}) \)。由于 \( S \) 是凸集，则 \( d \in D \)。此外，\( f(\bar{x} + \lambda d) = f(\lambda \hat{x} + (1 - \lambda)\bar{x}) \le \lambda f(\hat{x}) + (1 - \lambda)f(\bar{x}) < f(\bar{x}), \forall 0 < \lambda \le 1 \)。因此，\( d \) 是一个可行的下降方向，根据练习 3.51，\( f'(\bar{x}; d) < 0 \)，这产生了矛盾。

定理 3.4.3 同样处理不可微凸函数。

若 \( S = R^n \)，则 \( \bar{x} \) 是最优解 \(\Leftrightarrow \nabla f(\bar{x})'d \ge 0, \forall d \in R^n \Leftrightarrow \nabla f(\bar{x}) = 0 \)（否则，取 \( d = -\nabla f(\bar{x}) \) 即可得到矛盾）。

## 3.56
设 \( x_1, x_2 \in R^n \)。不失一般性，假设 \( h(x_1) \ge h(x_2) \)。由于函数 \( g \) 是非递减的，上述假设意味着 \( g[h(x_1)] \ge g[h(x_2)] \)，或者说 \( f(x_1) \ge f(x_2) \)。根据 \( h \) 的准凸性，对任意 \( \alpha \in [0, 1] \) 都有 \( h(\alpha x_1 + (1 - \alpha)x_2) \le h(x_1) \)。由于函数 \( g \) 是非递减的，因此 \( f(\alpha x_1 + (1 - \alpha)x_2) = g[h(\alpha x_1 + (1 - \alpha)x_2)] \le g[h(x_1)] = f(x_1) \)。这表明 \( f(x) \) 是准凸函数。\(\square\)

## 3.61
设 \( \alpha \) 为任意实数，并令 \( S = \{x : f(x) \le \alpha\} \)。此外，设 \( x_1 \) 和 \( x_2 \) 为 \( S \) 中的任意两个元素。根据定理 3.5.2，我们需要证明 \( S \) 是凸集，即对任意 \( \lambda \in [0, 1] \) 都有 \( f(\lambda x_1 + (1 - \lambda)x_2) \le \alpha \)。根据 \( f(x) \) 的定义，我们有

\( f(\lambda x_1 + (1 - \lambda)x_2) = \frac{g(\lambda x_1 + (1 - \lambda)x_2)}{h(\lambda x_1 + (1 - \lambda)x_2)} \le \frac{\lambda g(x_1) + (1 - \lambda)g(x_2)}{\lambda h(x_1) + (1 - \lambda)h(x_2)}, \quad (1) \)

其中不等式源自对函数 \( g \) 和 \( h \) 所假设的性质。此外，由于 \( f(x_1) \le \alpha \) 且 \( f(x_2) \le \alpha \)，我们得到

\( \lambda g(x_1) \le \lambda \alpha h(x_1) \text{ 且 } (1 - \lambda)g(x_2) \le (1 - \lambda)\alpha h(x_2). \)

将这两个不等式相加，得到 \( \lambda g(x_1) + (1 - \lambda)g(x_2) \le \alpha[\lambda h(x_1) + (1 - \lambda)h(x_2)] \)。由于假设 \( h \) 是正值函数，上述不等式得到

\( \frac{\lambda g(x_1) + (1 - \lambda)g(x_2)}{\lambda h(x_1) + (1 - \lambda)h(x_2)} \le \alpha, \)

或者根据 (1)，\( f(\lambda x_1 + (1 - \lambda)x_2) \le \alpha \)。因此，\( S \) 是凸集，进而 \( f(x) \) 是准凸函数。\(\square\)

**替代证明：** 对任意 \( \alpha \in R \)，令 \( S_\alpha = \{x \in S : g(x)/h(x) \le \alpha\} \)。我们需要证明 \( S_\alpha \) 是凸集。若 \( \alpha < 0 \)，则 \( S_\alpha = \emptyset \)，因为对所有 \( x \in S \) 都有 \( g(x) \ge 0 \) 且 \( h(x) \ge 0 \)，因此 \( S_\alpha \) 是凸集。若 \( \alpha \ge 0 \)，则 \( S_\alpha = \{x \in S : g(x) - \alpha h(x) \le 0\} \) 是凸集，因为 \( g(x) - \alpha h(x) \) 是凸函数，而 \( S_\alpha \) 是该函数的下水平集。\(\square\)

## 3.62
我们需要证明：如果 \( g(x) \) 是 \( S \) 上的非正值凸函数，且 \( h(x) \) 是 \( S \) 上的正值凸函数，则 \( f(x) = g(x)/h(x) \) 是 \( S \) 上的准凸函数。为此，我们证明：对任意 \( x_1, x_2 \in S \)，若 \( f(x_1) \ge f(x_2) \)，则 \( f(x_\lambda) \le f(x_1) \)，其中 \( x_\lambda = \lambda x_1 + (1 - \lambda)x_2 \)，且 \( \lambda \in [0, 1] \)。根据 \( f \) 的定义以及对所有 \( x \in S \) 均有 \( h(x) > 0 \) 的假设，只需证明 \( g(x_2)h(x_1) - g(x_1)h(x_2) \le 0 \)。为此，观察到：

\( g(x_2)h(x_1) \le [\lambda g(x_1) + (1-\lambda)g(x_2)]h(x_1) \)，因为 \( g(x) \) 在 \( S \) 上是凸函数且 \( h(x) > 0 \)；
\( g(x_1)h(x_2) \ge g(x_1)[\lambda h(x_1) + (1-\lambda)h(x_2)] \)，因为 \( h(x) \) 在 \( S \) 上是凸函数且 \( g(x) \le 0 \)；
\( g(x_2)h(x_1) - g(x_1)h(x_2) \le 0 \)，因为 \( f(x_1) \ge f(x_2) \) 且 \( h(x) > 0 \) 在 \( S \) 上。

从上述不等式我们得到

\( g(x_2)h(x_1) - g(x_1)h(x_2) \)
\(\le [\lambda g(x_1) + (1-\lambda)g(x_2)]h(x_1) - g(x_1)[\lambda h(x_1) + (1-\lambda)h(x_2)]\)
\(= (1-\lambda)[g(x_2)h(x_1) - g(x_1)h(x_2)] \le 0,\)

这意味着 \( f(x_\lambda) = \max\{f(x_1), f(x_2)\} = f(x_1) \)。\(\square\)

**注意：** 另请参见练习 3.61 的替代证明技巧，以获得此结果的类似更简单的证明。

## 3.63
根据假设，\( h(x) \neq 0 \)，因此函数 \( f(x) \) 可改写为 \( f(x) = g(x)/p(x) \)，其中 \( p(x) = 1/h(x) \)。此外，由于 \( h(x) \) 是凹函数且为正值函数，我们得出 \( p(x) \) 在 \( S \) 上是凸函数且为正值函数（参见练习 3.11）。因此，练习 3.62 给出的结果适用。证明完毕。\(\square\)

## 3.64
我们来证明：如果 \( g(x) \) 和 \( h(x) \) 是可微的，则练习 3.61 中定义的函数是拟凸函数。（练习 3.62 和 3.63 的情况类似。）为此，我们证明：对任意 \( x_1, x_2 \in S \)，若 \( \nabla f(x_1)^t(x_2 - x_1) \ge 0 \)，则 \( f(x_2) \ge f(x_1) \)。根据 \( h(x) > 0 \) 的假设，可知 \( \nabla f(x_1)^t(x_2 - x_1) \ge 0 \) 当且仅当 \( [h(x_1)\nabla g(x_1) - g(x_1)\nabla h(x_1)]^t(x_2 - x_1) \ge 0 \)。此外，注意到 \( \nabla g(x_1)^t(x_2 - x_1) \le g(x_2) - g(x_1) \)，因为 \( g(x) \) 是 \( S \) 上的可微凸函数，且 \( \nabla h(x_1)^t(x_2 - x_1) \ge h(x_2) - h(x_1) \)，因为 \( h(x) \) 是 \( S \) 上的可微凹函数。将后一不等式乘以 \( -g(x_1) \le 0 \)，将前一不等式乘以 \( h(x_1) > 0 \)，并将所得不等式相加，我们得到（重排项后）：

\( [h(x_1)\nabla g(x_1) - g(x_1)\nabla h(x_1)]^t(x_2 - x_1) \le h(x_1)[g(x_2) - g(x_1)]h(x_2). \)

根据我们的假设，左边表达式非负，因此 \( h(x_1)g(x_2) - g(x_1)h(x_2) \ge 0 \)，这意味着 \( f(x_2) \ge f(x_1) \)。证明完毕。\(\square\)

## 3.65
为记号方便，令 \( g(x) = c_1'x + \alpha_1 \)，并令 \( h(x) = c_2'x + \alpha_2 \)。

为了证明在集合 \( S = \{x : h(x) > 0\} \) 上 \( f(x) = \frac{g(x)}{h(x)} \) 的拟凸性，我们需要证明：对任意 \( x_1, x_2 \in S \)，若 \( \nabla f(x_1)'(x_2 - x_1) \ge 0 \)，则 \( f(x_2) \ge f(x_1) \)。

假设对某些 \( x_1, x_2 \in S \) 有 \( \nabla f(x_1)'(x_2 - x_1) \ge 0 \)。根据 \( f \) 的定义，我们有 \( \nabla f(x) = \frac{1}{[h(x)]^2}[h(x)c_1 - g(x)c_2] \)。因此，我们的假设得到 \( [h(x_1)c_1 - g(x_1)c_2]'(x_2 - x_1) \ge 0 \)。此外，通过加上 \( \alpha_1 h(x_1) + \alpha_2 g(x_1) \) 我们得到 \( g(x_1)h(x_1) - h(x_1)g(x_1) \ge 0 \)。最后，将此不等式两边除以 \( h(x_1)h(x_2) (> 0) \)，我们得到 \( f(x_2) \ge f(x_1) \)，这完成了 \( f(x) \) 拟凸性的证明。\( f(x) \) 在 \( S \) 上的拟凸性可以以类似方式证明。因此，\( f \) 是拟线性函数。\(\square\)





## 4.1

\( f(x) = xe^{-2x} \). Then \( f'(x) = -2xe^{-2x} + e^{-2x} = 0 \) implies that \( e^{-2x}(1 - 2x) = 0 \Rightarrow x = \bar{x} = 1/2 \). Also, \( f''(x) = 4e^{-2x}(x - 1) \). Hence, at \( \bar{x} = 1/2 \), we have that \( f''(\bar{x}) < 0 \), and so \( \bar{x} = 1/2 \) is a strict local max for \( f \). This is also a global max and there does not exist a local/global min since from \( f'' \), the function is concave for \( x \le 1 \) with \( f(x) \to -\infty \) as \( x \to -\infty \), and \( f \) is convex and monotone decreasing for \( x \ge 1 \) with \( f(x) \to 0 \) as \( x \to \infty \).

## 4.4

Let \( f(x) = 2x_1^2 - x_1x_2 + x_2^2 - 3x_1 + e^{2x_1+x_2} \).

### a.

The first-order necessary condition is \( \nabla f(x) = 0 \), that is:

\( \begin{bmatrix} 4x_1 - x_2 - 3 + 2e^{2x_1+x_2} \\ -x_1 + 2x_2 + e^{2x_1+x_2} \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}. \)

The Hessian \( H(x) \) of \( f(x) \) is

\( H(x) = \begin{bmatrix} 4 + 4e^{2x_1+x_2} & 2e^{2x_1+x_2} - 1 \\ 2e^{2x_1+x_2} - 1 & 2 + 4e^{2x_1+x_2} \end{bmatrix} \), and as can be easily verified, \( H(x) \) is a positive definite matrix for all \( x \). Therefore, the first-order necessary condition is sufficient in this case.

### b.

\( \bar{x} = (0,0) \) is not an optimal solution. \( \nabla f(\bar{x}) = [-1 \ 1]^t \), and any direction \( d = (d_1, d_2) \) such that \( -d_1 + d_2 < 0 \) (e.g., \( d = (1,0) \)) is a descent direction of \( f(x) \) at \( \bar{x} \).

### c.

Consider \( d = (1,0) \). Then \( f(\bar{x} + \lambda d) = 2\lambda^2 - 3\lambda + e^{2\lambda} \). The minimum value of \( f(\bar{x} + \lambda d) \) over the interval \( [0, \infty) \) is 0.94 and is attained at \( \lambda^* = 0.1175 \).

### d.

If the last term is dropped, \( f(x) = 2x_1^2 - x_1x_2 + x_2^2 - 3x_1 \). Then the first-order necessary condition yields a unique solution \( \bar{x}_1 = 6/7 \) and \( \bar{x}_2 = 3/7 \). Again, the Hessian of \( f(x) \) is positive definite for all \( x \), and so the foregoing values of \( x_1 \) and \( x_2 \) are optimal. The minimum value of \( f(x) \) is given by -63/49.

## 4.5

The KKT system is given by:

\( 4x_1^3 + 24x_1 - x_2 - u_1 - 2u_2 - u_3 = 1 \)
\( 4x_2^3 + 12x_2 - x_1 - u_1 + u_2 - u_4 = 1 \)
\( x_1 + x_2 \ge 6 \)
\( 2x_1 - x_2 \ge 3 \)
\( u_1(6 - x_1 - x_2) = 0, u_2(3 - 2x_1 + x_2) = 0 \)
\( u_3x_1 = 0, u_4x_2 = 0 \)
\( x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ for } i = 1, 2, 3, 4. \)

If \( \bar{x} = (3, 3) \), then denoting the Lagrange multipliers by \( \bar{u} \), we have that \( \bar{u}_3 + \bar{u}_4 = 0 \). Consequently, the first two equations give \( \bar{u}_1 = 152 \) and \( \bar{u}_2 = 12 \). Thus, all the KKT conditions are satisfied at \( \bar{x} = (3, 3) \). The Hessian of the objective function is positive definite, and so the problem involves minimizing a strictly convex function over a convex set. Thus, \( \bar{x} = (3, 3) \) is the unique global optimum.

## 4.6

### a.

In general, the problem seeks a vector \( y \) in the column space of \( A \) (i.e., \( y = Ax \)) that is the closest to the given vector \( b \). If \( b \) is in the column space of \( A \), then we need to find a solution of the system \( Ax = b \). If in addition to this, the rank of \( A \) is \( n \), then \( x \) is unique. If \( b \) is not in the column space of \( A \), then a vector in the column space of \( A \) that is the closest to \( b \) is the projection of the vector \( b \) onto the column space of \( A \). In this case, the problem seeks a solution to the system \( Ax = y \), where \( y \) is the projection vector of \( b \) onto the column space of \( A \). In answers to Parts (b), (c), and (d) below it is assumed that \( b \) is not in the column space of \( A \), since otherwise the problem trivially reduces to “find a solution to the system \( Ax = b \).”

### b.

Assume that \( \| \cdot \|_2 \) is used, and let \( f(x) \) denote the objective function for this optimization problem. Then, \( f(x) = b^Tb - 2x^TA^Tb + x^TA^TAx \), and the first-order necessary condition is \( A^TAx = A^Tb \). The Hessian matrix of \( f(x) \) is \( A^TA \), which is positive semidefinite. Therefore, \( f(x) \) is a convex function. By Theorem 4.3.8 it then follows that the necessary condition is also sufficient for optimality.

### c.

The number of optimal solutions is exactly the same as the number of solutions to the system \( A^TAx = A^Tb \).

### d.

If the rank of \( A \) is \( n \), then \( A^TA \) is positive definite and thus invertible. In this case, \( x = (A^TA)^{-1}A^Tb \) is the unique solution. If the rank of \( A \) is less than \( n \), then the system \( A^TAx = A^Tb \) has infinitely many solutions. In this case, additional criteria can be used to select an appropriate optimal solution as needed. (For details see *Linear Algebra and Its Applications* by Gilbert Strang, Harcourt Brace Jovanovich, Publishers, San Diego, 1988, Third Edition.)

### e.

The rank of \( A \) is 3, therefore, a unique solution exists. \( (A^TA) = \begin{bmatrix} 5 & -2 & 1 \\ -2 & 6 & 4 \\ 1 & 4 & 5 \end{bmatrix} \), and \( A^Tb = [4 \ 12 \ 12]^t \). The unique solution is \( x^* = [2 \ \frac{20}{7} \ \frac{-2}{7}]^t \).

## 4.7

### a.

The KKT system for the given problem is:

\( 2x_1 + 2u_1x_1 + u_2 - u_3 = 9/2 \)
\( 2x_2 - u_1 + u_2 - u_4 = 4 \)
\( x_1^2 - x_2 \le 0 \)
\( x_1 + x_2 \le 6 \)
\( u_1(x_1^2 - x_2) = 0, u_2(6 - x_1 - x_2) = 0, x_1u_3 = 0, x_2u_4 = 0 \)
\( x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ for } i = 1, 2, 3, 4. \)

At \( \bar{x} = (3/2, 9/4)^t \), denoting the Lagrange multipliers by \( \bar{u} \), we necessarily have \( \bar{u}_2 = \bar{u}_3 = \bar{u}_4 = 0 \), which yields a unique value for \( u_1 \) namely, \( \bar{u}_1 = 1/2 \). The above values for \( x_1, x_2 \), and \( u_i \) for \( i = 1, 2, 3, 4 \) satisfy the KKT system, and therefore \( \bar{x} \) is a KKT point.

### b.

Graphical illustration: From the graph, it follows that at \( \bar{x} \), the gradient of \( f(x) \) is a negative multiple of the gradient of \( g_1(x) = x_1^2 - x_2 \), where \( g_1(x) \le 0 \) is the only active constraint at \( \bar{x} \).

![](img/2ce420a32f8b3962c0be959feb5a63d9_39_0.png)

### c.

It can be easily verified that the objective function is strictly convex, and that the active constraint function is also convex (in fact, the entire feasible region is convex in this case). Hence, \( \bar{x} \) is the unique (global) optimal solution to this problem.

## 4.8

### a.

The objective function \( f(x_1, x_2) = \frac{x_1 + 3x_2 + 3}{2x_1 + x_2 + 6} \) is pseudoconvex over the feasible region (see the proof of Lemma 11.4.1). The constraint functions are linear, and are therefore quasiconvex and quasiconcave. Therefore, by Theorem 4.3.8, if \( \bar{x} \) is a KKT point for this problem, then \( \bar{x} \) is a global optimal solution.

### b.

First note that \( f(0,0) = f(6,0) = 1/2 \), and moreover, \( f(\lambda(0,0) + (1-\lambda)(6,0)) = 1/2 \) for any \( \lambda \in [0,1] \). Since \( (0, 0) \) and \( (6, 0) \) are feasible solutions, and the feasible region is a polyhedral set, any convex combination of \( (0, 0) \) and \( (6, 0) \) is also a feasible solution. It is thus sufficient to verify that one of these two points is a KKT point. Consider \( (6, 0) \). The KKT system for this problem is as follows:

\( \frac{-5x_2}{(2x_1 + x_2 + 6)^2} + 2u_1 - u_2 - u_3 = 0 \)
\( \frac{5x_1 + 15}{(2x_1 + x_2 + 6)^2} + u_1 + 2u_2 - u_4 = 0 \)
\( 2x_1 + x_2 \le 12 \)
\( -x_1 - 2x_2 \le 4 \)
\( x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ for } i = 1, 2, 3, 4 \)
\( u_1(2x_1 + x_2 - 12) = 0, u_2(-x_1 - 2x_2 - 4) = 0, u_3 x_1 = 0, u_4 x_2 = 0 \)

Substituting \( (6, 0) \) for \( (x_1, x_2) \) into this KKT system yields the following unique values for the Lagrangian multipliers: \( u_1 = u_2 = u_3 = 0 \), and \( u_4 = 5/6 \). Since \( u_i \ge 0, \forall i = 1, 2, 3, 4 \), we conclude that \( (6, 0) \) is indeed a KKT point, and therefore, by Part (a), it solves the given problem. Hence, by the above argument, any point on the line segment joining \( (0, 0) \) and \( (6, 0) \) is an optimal solution.

## 4.9

Note that \( c \neq 0 \), as given.

### a.

Let \( f(d) = -c'd \), and \( g(d) = d'd - 1 \). The KKT system for the given problem is as follows:

\( -c + 2du = 0 \)
\( d'd \le 1 \)
\( u(d'd - 1) = 0 \)
\( u \ge 0. \)

\( d = \bar{d} \equiv c/\|c\| \) and \( u = \bar{u} \equiv \|c\|/2 \) yields a solution to this system. Hence, \( \bar{d} \) is a KKT point. Moreover, \( \bar{d} \) is an optimal solution, because it is a KKT point and sufficiency conditions for optimality are met since \( f(d) \) is a linear function, hence it is pseudoconvex, and \( g(d) \) is a convex function, hence it is quasiconvex. Furthermore, \( \bar{d} \) is the unique global optimal solution since the KKT system provides necessary and sufficient conditions for optimality in this case, and \( \bar{d} = c/\|c\|, \bar{u} = \|c\|/2 \) is its unique solution. To support this statement, notice that if \( u > 0 \), then \( d'd = 1 \), which together with the first equation results in \( d = c/\|c\| \) and \( u = \|c\|/2 \). If \( u = 0 \), then the first equation is inconsistent regardless of \( d \) since \( c \neq 0 \).





b. 可微函数 \( f(x) \) 在 \( \bar{x} \) 处的最陡上升方向可以作为以下问题的最优解 \( \bar{d} \) 来找到：

Maximize \(\langle \nabla f(\bar{x})^T d : d^T d \le 1 \rangle\),

这与第(a)部分中考虑的问题（其中 \( c = \nabla f(\bar{x}) \）相同。因此，如果 \( \nabla f(\bar{x}) \neq 0 \)，则最陡上升方向由 \( \bar{d} = \nabla f(\bar{x}) / \|\nabla f(\bar{x})\| \) 给出。

## 4.10

### a.

为了确定可行解 \( \bar{x} \) 是否为 KKT 点，需要检查以下方程组是否存在可行解：

\(\nabla f(\bar{x}) + \sum_{i \in I} \nabla g_i(\bar{x}) u_i = 0, u_i \ge 0 \text{ for } i \in I,\)

其中 \( I \) 是在 \( \bar{x} \) 处处于活跃状态的约束的索引集合。

令 \( c = -\nabla f(\bar{x}) \)，并令 \( A^t = [\nabla g_i(\bar{x}), i \in I] \)。则 KKT 方程组可改写为：

\( A^t u = c, u \ge 0. \) (1)

因此，\( \bar{x} \) 是 KKT 点当且仅当方程组 (1) 有解。注意，方程组 (1) 是线性的，它有解当且仅当以下问题的最优目标值为零：

Minimize \( c^T y \) subject to \( A^t u \pm y = c \quad u \ge 0, y \ge 0,\)

其中 \( c \) 是全一列向量，\( y \) 是人工变量向量，且 \( \pm y \) 表示 \( y \) 的分量与 \( c \) 的相应分量具有相同的符号。这个问题是寻找 \( A^t u = c \) 非负解的第一阶段线性规划问题。

### b.

在存在等式约束 \( h_i(x) = 0, i = 1, ..., \ell \) 的情况下，KKT 方程组由以下给出：

\(\nabla f(\bar{x}) + \sum_{i \in I} \nabla g_i(\bar{x}) u_i + \sum_{i=1}^{\ell} \nabla h_i(\bar{x}) v_i = 0, u_i \ge 0 \text{ for } i \in I,\)

其中 \( I \) 是在 \( \bar{x} \) 处处于活跃状态的不等式约束的索引集合。令 \( A' \) 如第(a)部分所定义，并令 \( B' = [\nabla h_i(\bar{x}), i = 1, ..., \ell] \) 为 \( \bar{x} \) 处等式约束的 \( n \times \ell \) 雅可比矩阵。则相应的第一阶段问题如下：

Minimize \( e' y \)
subject to \( A'u + B'v \pm y = c \)
\( u \ge 0, y \ge 0 \).

### c.

在本例中，我们有 \( \bar{x} = (1, 2, 5)' \)，\( c = -\nabla f(\bar{x}) = -(8, 3, 23)' \)。此外，\( I = \{1, 3\} \)，因此，

\( A' = [\nabla g_{I_1}(\bar{x}) \nabla g_{I_3}(\bar{x})] = \begin{bmatrix} 2 & -1 \\ 4 & -1 \\ -1 & 0 \end{bmatrix} \)。因此，\( \bar{x} = (1, 2, 5)' \) 是 KKT 点当且仅当以下问题的最优目标值为零：

Minimize \( y_1 + y_2 + y_3 \)
subject to
\( -2u_1 + u_3 + y_1 = 8 \)
\( -4u_1 + u_3 + y_2 = 3 \)
\( + y_3 = 23 \)
\( u_1 \ge 0, u_3 \ge 0, y_i \ge 0 \text{ for } i = 1, 2, 3 \).

然而，该问题的最优解由 \( \bar{u}_1 = 2.5, \bar{u}_3 = 13, \bar{v}_1 = \bar{v}_2 = 0, \bar{v}_3 = 20.5 \) 给出，且最优目标值为正（20.5），因此我们得出结论：\( \bar{x} = (1, 2, 5)' \) 不是 KKT 点。

## 4.12

令 \( y_j = \frac{a_j}{b} x_j \) 和 \( d_j = \frac{c_j a_j}{b} \) 对 \( j = 1, ..., n \)。则给定的优化问题等价于以下以更方便形式重写的问题：

Minimize \( \sum_{j=1}^n \left| \frac{d_j}{y_j} \right| \)

subject to 
$$ \sum_{j=1}^n y_j = 1 $$ 
$$ y_j \ge 0 \text{ for } j=1,...,n. $$

上述问题的 KKT 方程组如下：

$$\frac{-d_j}{y_j^2} + v - u_j = 0 \text{ for } j=1,..., n$$

$$u_j y_j = 0, u_j \ge 0, \text{ and } y_j \ge 0 \text{ for } j=1,..., n.$$

显然，对于每个 \( j=1,...,n \)，\( y_j \) 必须取正值，因此

$$u_j = 0, \forall j=1,...,n. \text{ KKT 方程组因此给出 } y_j = \frac{\sqrt{d_j}}{\sqrt{v}}, \forall j,$$

求和并利用 \( \sum_{j=1}^n y_j = 1 \) 得到 \( v = \left[ \sum_{j=1}^n \sqrt{d_j} \right]^2\)。因此

$$(\overline{y}, \overline{v}, \overline{u}) \text{ 由 } \overline{y}_j = \frac{\sqrt{d_j}}{\sum_{j=1}^n \sqrt{d_j}}, \forall j=1,...,n, \overline{v} = \left[ \sum_{j=1}^n \sqrt{d_j} \right]^2, \text{ 和}$$

$$\overline{u}_j = 0, \forall j=1,...,n, \text{ 给出，是上述 KKT 方程组的（唯一）解。}$$

因此，原问题的唯一 KKT 点由以下给出

$$\overline{x}_j = \frac{b \sqrt{a_j c_j}}{a_j \sum_{j=1}^n \sqrt{a_j c_j}}, \forall j=1,...,n.$$

## 4.15

考虑问题

Minimize $\sum_{j=1}^n x_j$

subject to $\prod_{j=1}^n x_j = b,$ 
$$x_j \ge 0, \forall j=1,...,n,$$

其中 \( b \) 是正常数。由于可行性要求 \( x_j > 0, \forall j=1,...,n \)，唯一的活跃约束是等式限制，并且由于线性无关约束资格，KKT 条件是最优性的必要条件。因此，该问题的 KKT 方程组如下：

$$
1 + v \prod_{i \neq j}^n x_i = 0 \text{ for } j=1,...,n
$$
$$
\prod_{j=1}^n x_j = b.
$$

将第 \( j \) 个方程两边乘以 \( x_j \)（对 \( j=1,...,n \)），并注意到 \( \prod_{j=1}^n x_j = b \)，我们得到

$$
x_j + vb = 0 \text{ for } j=1,..., n.
$$

因此，\( \sum_{j=1}^n x_j + nbv = 0 \)，这给出了拉格朗日乘数 \( v \) 的唯一值 \( v = -\sum_{j=1}^n x_j / nb \)。将 \( v \) 的这个表达式代入每个方程 \( x_j + vb = 0 \)（对 \( j=1,..., n \)），我们得到 \( x_j = \frac{1}{n} \sum_{k=1}^n x_k \) 对 \( j=1,..., n \)。这必然意味着 \( x_j \) 的值全部相同，并且由于 \( \prod_{j=1}^n x_j = b \)，我们有 \( \overline{x}_j = b^{1/n}, \forall j=1,..., n \) 给出唯一的 KKT 解，并且由于 KKT 条件是最优性的必要条件，这给出了上述问题的唯一最优解。因此，\( \frac{1}{n} \sum_{j=1}^n \overline{x}_j = b^{1/n} \) 是最优目标函数值。我们已经证明，对于任何正向量 \( x \) 使得 \( \prod_{j=1}^n x_j = b \)，我们有

$$
\frac{1}{n} \sum_{j=1}^n x_j \ge \text{最小值} \left\{ \frac{1}{n} \sum_{j=1}^n x_j : \prod_{j=1}^n x_j = b \right\} = b^{1/n} = \left( \prod_{j=1}^n x_j \right)^{1/n}.
$$

但是，对于任何给定的正向量 \( x \)，其分量的乘积是一个常数，因此上述不等式意味着 \(\frac{1}{n} \sum_{j=1}^n x_j \ge \left( \prod_{j=1}^n x_j \right)^{1/n}\)。此外，如果任何分量为零，则后者不等式平凡成立。\(\square\)

## 4.27

### a.

\(d=0\) 是一个可行解，并且它使目标函数值等于 0。因此，\(\bar{z} \le 0\)。

### b.

如果 \(\bar{z} < 0\)，则 \(\nabla f(\bar{x})^T \bar{d} < 0\)。根据定理 4.1.2，\(\bar{d}\) 是下降方向。此外，由于 \(g_i(x)\) 在 \(\bar{x}\) 处的凹性，\(i \in I\)，并且 \(g_i(\bar{x}) = 0\)，存在 \(\delta > 0\) 使得对于 \(\lambda \in (0, \delta)\) 有 \(g_i(\bar{x} + \lambda \bar{d}) \le \lambda \nabla g_i(\bar{x})^T \bar{d}\)。由于向量 \(\bar{d}\) 是给定问题的可行解，我们必然有 \(i \in I\) 时 \(\nabla g_i(\bar{x})^T \bar{d} \le 0\)，因此对于 \(\lambda \in (0, \delta)\) 有 \(g_i(\bar{x} + \lambda \bar{d}) \le 0\)。其余所有约束函数在 \(\bar{x}\) 处连续，因此又存在 \(\delta'_1 > 0\) 使得对于 \(\lambda \in (0, \delta'_1)\) 和 \(\forall i = 1, ..., m\) 有 \(g_i(\bar{x} + \lambda \bar{d}) \le 0\)。这表明 \(\bar{d}\) 是 \(\bar{x}\) 处的可行下降方向。

### c.

如果 \(\bar{z} = 0\)，则给定线性规划的对偶问题有一个目标函数值为零的最优解。这个对偶问题可以表述为：

Maximize
\[
-v_1^T e - v_2^T e
\]
subject to
\[
-\sum_{i \in I} \nabla g_i(\bar{x}) u_i - v_1 + v_2 = \nabla f(\bar{x})
\]
\[
u_i \ge 0 \text{ for } i \in I, v_1 \ge 0, v_2 \ge 0,
\]

其中 \(e \in R^n\) 是全一向量。因此，如果 \(\bar{z} = 0\)，则在最优对偶解中 \(v_1\) 和 \(v_2\) 必然等于 0，因此存在非负数 \(u_i, i \in I\)，使得 \(\nabla f(\bar{x}) + \sum_{i \in I} \nabla g_i(\bar{x}) u_i = 0\)。

因此，\(\bar{x}\) 满足 KKT 条件。

## 4.28

考虑单位单纯形 \(S = \{ y : e^T y = 1, y \ge 0 \}\)，它本质上是一个 \((n-1)\)-维体。其中心由 \(y_0 = (\frac{1}{n}, ..., \frac{1}{n})^T\) 给出。





考察一个（最大）球面，其中心为 \( y_0 \)，半径为 \( r \)，且内接于 \( S \)。那么，\( r \) 是 \( y_0 \) 到低一维单纯形中心的距离，该单纯形位于 \( (y_1, ..., y_{n-1})\)-空间中，而后者在完整 \( y \)-空间中的中心因此由 \( (\frac{1}{n-1}, ..., \frac{1}{n-1}, 0) \) 给出。因此，我们得到

```
\( r^2 = (n-1)\left[\frac{1}{(n-1)} - \frac{1}{n}\right]^2 + \frac{1}{n^2} = \frac{1}{n(n-1)} \)。
```

因此，给定问题考察的是由球面 \( \|y - y_0\|^2 \le r^2 \) 与超平面 \( e'y = 1 \) 的交集所形成的 \( (n-1) \) 维球面，且不包含非负性限制 \( y \ge 0 \)，并寻求该区域中任意坐标的最小值，例如 \( y_1 \) 的最小值。该问题的 KKT 条件如下：

```
2(y_1 - y_{0_1})u_0 + v = -1
2(y_i - y_{0_i})u_0 + v = 0 \quad \text{for } i=2,...,n
\|y - y_0\|^2 \le 1/n(n-1)
e'y = 1
u_0 \ge 0, u_0(\|y - y_0\|^2 - \frac{1}{n(n-1)}) = 0.
```

令 \(\bar{y} = [0, \frac{1}{n}, ..., \frac{1}{n-1}]'\)。要证明 \(\bar{y}\) 是该问题的 KKT 点，只需将 \(\bar{y}\) 代入前述 KKT 系统中的 \( y \)，并验证在 \( (u_0, v) \) 中得到的系统是否有解。

显然，\( e'\bar{y} = \frac{n-1}{n-1} = 1 \)，且 \(\bar{y} - y_0\) 有 \( (n-1) \) 个坐标等于 \( \frac{1}{n(n-1)} \)，还有一个坐标（第一个）等于 \( -\frac{1}{n} \)，因此 \( \|\bar{y} - y_0\|^2 = \frac{1}{n(n-1)} \)。这意味着 \(\bar{y}\) 是一个可行解。

此外，KKT 系统中索引从 2 到 \( n \) 的方程给出 \( v = -\frac{2u_0}{n(n-1)} \)，结合第一个方程可得 \( u_0 = \frac{n-1}{2} \ge 0 \)。因此，\(\bar{y}\) 是该问题的 KKT 点。由于该问题是凸规划，这是一个最优解。因此，由于对 \( y \) 的任意坐标求最小值时此结论均成立，即使没有明确存在非负性约束，该交集也嵌入于非负正交中。

## 4.30 令 $y = x - \bar{x}$ 以得到问题 $\bar{\text{P}}$ 的以下等价形式：

最小化 $\left\{ \|y - d\|^2 : Ay = 0 \right\}$。

- a. 问题 $\bar{\text{P}}$ 寻求 $A$ 的零空间中最接近给定向量 $d$（即向量 $-\nabla f(\bar{x})$）的向量。由于 $A$ 的秩为 $m$，问题 $\bar{\text{P}}$ 的一个最优解是向量 $-\nabla f(\bar{x})$ 在 $A$ 的零空间上的正交投影（即，从 $\bar{x}$ 出发，沿 $-\nabla f(\bar{x})$ 方向走一步，然后将得到的点正交投影回约束曲面 $Ax = b$）。

- b. 问题 $\bar{\text{P}}$ 的 KKT 条件如下：

```
\(x + A'v = \bar{x} + d\)
\(Ax = b\)
```

$\bar{\text{P}}$ 的目标函数是严格凸的，且约束是线性的，因此问题 $\bar{\text{P}}$ 的 KKT 条件既是最优性的充要条件。

- c. 如果 \(\bar{x}\) 是问题 \(\bar{\text{P}}\) 的 KKT 点，则存在与方程 \(Ax = b\) 相关的拉格朗日乘数向量 \(\bar{v}\)，使得 \(A'\bar{v} = d\)，即 \(\nabla f(\bar{x}) + A'\bar{v} = 0\)。

因此，当 \(\bar{v} \ge 0\) 时，\(\bar{x}\) 是问题 P 的 KKT 点。

- d. 从 KKT 系统中，我们得到

```
\(\dot{x} = \bar{x} + d - A'v\) (1)
```

将 (1) 乘以 $A$ 并使用 \(A\dot{x} = A\bar{x} = b\)，我们得到 $AA'v = Ad$。

由于 \( A \) 是满行秩，\( (m \times m) \) 矩阵 \( AA' \) 是非奇异的。因此，\( v = (AA')^{-1} Ad \)。将其代入 (1)，我们得到 \( \hat{x} = \bar{x} + d - A'(AA')^{-1} Ad \)。

## 4.31 令 \( c' = \nabla_N f(\bar{x})' - \nabla_B f(\bar{x})' B^{-1} N \)。

所考虑的方向寻找问题是一个线性规划，旨在区域 \( \{d' : 0 \le d_j \le 1, j \in J'\} \) 上最小化函数 \( c'd \)，其中 \( J' \) 是非基变量的索引集。很容易验证在最优时 \( c'\bar{d}_N \le 0 \)。事实上，该问题的一个最优解由以下给出：若 \( c_j \ge 0 \) 则 \( \bar{d}_j = 0 \)，若 \( c_j < 0 \) 则 \( \bar{d}_j = 1 \)，对所有 \( j \in J \)。要验证 \(\bar{d}\) 是否为改进方向，我们需要检查 \( \nabla f(\bar{x})' \bar{d} < 0 \)，其中

\(\nabla f(\bar{x})' \bar{d} = [\nabla_B f(\bar{x})' \quad \nabla_N f(\bar{x})'] \begin{bmatrix} \bar{d}_B \\ \bar{d}_N \end{bmatrix} = [-\nabla_B f(\bar{x})' B^{-1} N + \nabla_N f(\bar{x})'] \bar{d}_N = c'\bar{d}_N.\)

因此，\( c'\bar{d}_N < 0 \) 意味着 \( \nabla f(\bar{x})' \bar{d} < 0 \)。因此，如果 \( \bar{d} \neq 0 \)，则必须有 \( \bar{d}_N \neq 0 \)（否则 \( \bar{d}_B = 0 \) 也成立），由此可知 \( c'\bar{d}_N < 0\)。这意味着 \(\bar{d}\) 是 \(\bar{x}\) 处的一个改进方向。此外，要证明 \(\bar{d}\) 是 \(\bar{x}\) 处的一个可行方向，首先注意

\( A\bar{d} = [B \quad N] \begin{bmatrix} -B^{-1}N\bar{d}_N \\ \bar{d}_N \end{bmatrix} = -N\bar{d}_N + N\bar{d}_N = 0, \quad \text{and therefore,} \quad A(\bar{x} + \lambda\bar{d}) = b \text{ for all } \lambda \ge 0. \text{ Moreover,} \quad \bar{x} + \lambda\bar{d} = \begin{bmatrix} B^{-1}b - \lambda B^{-1}N\bar{d}_N \\ \lambda\bar{d}_N \end{bmatrix} \ge 0 \)

对于 \( \lambda > 0 \) 且足够小，因为 \( B^{-1}b > 0 \) 且 \( \bar{d}_N \ge 0 \)，这意味着对所有 \( 0 \le \lambda \le \bar{\lambda} \)（其中 \( \bar{\lambda} > 0 \)）都有 \( \bar{x} + \lambda\bar{d} \ge 0 \)。因此，\(\bar{d}\) 是 \(\bar{x}\) 处的一个可行方向。因此，\(\bar{d} \neq 0\) 意味着 \(\bar{d}\) 是一个改进的可行方向。

最后，假设 \(\bar{d} = 0\)，这意味着 \(\bar{u}_N^T = 0\)。那么 \(c \ge 0\)。原问题在 \(\bar{x}\) 处的 KKT 条件可以写成如下：

```
\(\nabla_B f(\bar{x}) - u_B + B^T v = 0\)
\(\nabla_N f(\bar{x}) - u_N + N^T v = 0\)
\(u_B^T \bar{x}_B = 0, u_N^T \bar{x}_N = 0, u_B \ge 0, u_N \ge 0.\)
```

令 \(\bar{u}_B = 0, \bar{v}^T = -\nabla_B f(\bar{x})^T B^{-1}\)，以及 \(\bar{u}_N^T = \nabla_N f(\bar{x})^T - \nabla_B f(\bar{x})^T B^{-1} N\)。简单的代数运算表明 \((\bar{u}_B^T, \bar{u}_N^T, \bar{v}^T)\) 满足上述系统（从第一个方程求解 \(v\) 并代入第二个方程）。因此，每当 \(\bar{d} = 0\) 时，\(\bar{x}\) 都是一个 KKT 点（例如，如果 \(f\) 是伪凸的，则它是最优的）。\(\square\)

## 4.33 在第一个问题中，KKT 系统由以下给出：

```
\(c + Hx + A^T u = 0\) (1)
\(Ax + y = b\) (2)
\(u^T y = 0\)
\(x \ge 0, y \ge 0, u \ge 0.\)
```

由于矩阵 \(H\) 是可逆的，方程 (1) 得出 \(H^{-1}c + x + H^{-1}A^T u = 0\)。通过左乘 \(A\) 到该方程，我们得到 \(AH^{-1}c + Ax + AH^{-1}A^T u = 0\)，可以重写为

```
\(AH^{-1}c + b + Ax - b + AH^{-1}A^T u = 0.\) (3)
```

接下来，注意从方程 (2) 我们有 \(y = b - Ax\)，因此方程 (3) 可以进一步重写为

```
\(h + Gu - y = 0, \text{ where } u^T y = 0, u \ge 0, y \ge 0.\) (4)
```

在第二个给定问题中，KKT 系统由以下给出

```
\(h + Gv - z = 0, v^T z = 0, v \ge 0, z \ge 0,\) (5)
```

其中 \( z \) 是拉格朗日乘数向量。通过比较 (4) 和 (5)，我们看到两个问题本质上具有相同的 KKT 系统，其中 \( u \equiv v \) 且 \( y \equiv z \)，即第一个问题中的拉格朗日乘数是第二个问题中的决策变量，而第二个问题中的拉格朗日乘数是第一个问题中的松弛变量。

## 4.37 我们转而最小化函数 \( f(x_1, x_2) = -x_1^2 - 4x_1x_2 - x_2^2 \)。

- a. KKT 系统如下：

```
-2x_1 \quad -4x_2 \quad +2vx_1 \quad = 0
-4x_1 \quad -2x_2 \quad +2vx_2 \quad = 0
x_1^2 \quad +x_2^2 \quad \quad \quad \quad = 1.
```

该系统有四个解：

- \((x_1, x_2) = (1/\sqrt{2}, 1/\sqrt{2})\)，且 \(v = 3\)
- \((x_1, x_2) = (-1/\sqrt{2}, -1/\sqrt{2})\)，且 \(v = 3\)
- \((x_1, x_2) = (1/\sqrt{2}, -1/\sqrt{2})\)，且 \(v = -1\)
- \((x_1, x_2) = (-1/\sqrt{2}, 1/\sqrt{2})\)，且 \(v = -1\)。

目标函数 \( f(x_1, x_2) \) 在前两个点处取值为 \(-3\)，在其余两个点处取值为 \(1\)。由于线性无关性约束资格（CQ）成立，KKT 条件是最优性的必要条件。因此，存在两个最优解：\(\bar{x}_1 = (1/\sqrt{2}, 1/\sqrt{2})\) 和 \(\bar{x}_2 = (-1/\sqrt{2}, -1/\sqrt{2})\)。为了支持这一说法，可以使用图形展示，或使用下面 (b) 部分给出的二阶充分性条件。

- b. \( L(x) = -x_1^2 - 4x_1x_2 + v(x_1^2 + x_2^2 - 1) \)。因此，

```
\nabla^2 L(x) = 2 \begin{bmatrix} v-1 & -2 \\ -2 & v-1 \end{bmatrix}.
```

对于 \( v = 3 \)，\(\nabla^2 L(x)\) 是正定矩阵，因此 \(\bar{x}_1 = (\sqrt{2}/2, \sqrt{2}/2)\) 和 \(\bar{x}_2 = (-\sqrt{2}/2, -\sqrt{2}/2)\) 都是严格局部最优解。





- c. 参见部分 (a) 和 (b) 的答案。

## 4.41
- a. 参见引理 10.5.3 的证明。
- b. 参见定理 10.5.4 的证明。
- c. 令 \( P_d \) 表示给定问题，并注意由于该问题是凸的，KKT 条件是最优性的充分条件。因此，只需给出形式为 \( \hat{d} \) 的问题 \( P_d \) 的 KKT 解即可。为此，考虑问题 \( P_d \) 的 KKT 条件：

\(\nabla F(\bar{x}) + A'_1 v + 2du = 0\) (1)
\( A_1 d = 0 \) (2)
\( \|d\|^2 \le 1, u \ge 0, u(\|d\|^2 - 1) = 0 \).

左乘 (1) 之 \( A_1 \) 并利用 (2)，得

\( A_1 \nabla F(\bar{x}) + A_1 A'_1 v = 0 \).

由于 \( A_1 \) 是满（行）秩的，\( A_1 A'_1 \) 是非奇异的，因此

\( v = -(A_1 A'_1)^{-1} A_1 \nabla F(\bar{x}). \) (3)

于是，(1) 得出

\( 2du = -P\nabla F(\bar{x}) = \bar{d}. \) (4)

因此，若 \( \bar{d} = 0 \)，可取 \( d = \hat{d} = 0 \) 和 \( u = 0 \)，这与 (3) 合并得出 \( \hat{d} = 0 \) 为一个 KKT 点（因此是 \( P_d \) 的一个最优解，例如取 \( \hat{\lambda} \equiv 1 \））。另一方面，若 \( \bar{d} \neq 0 \)，则令 \( \hat{d} = \frac{\bar{d}}{\|\bar{d}\|} \)，\( u = \frac{\|\bar{d}\|}{2} \)，并令 \( v \) 按 (3) 给出。因此，注意到由于 \( A_1 P = 0 \) 有 \( A_1 \hat{d} = 0 \)，可得 \( \hat{d} \) 是一个 KKT 点，因此是 \( P_d \) 的一个最优解（取 \( \hat{\lambda} \equiv \|\bar{d}\| > 0 \））。

- d. 若 \( A = -I_n \)，则 \( A_1 \) 是 \( -I_n \) 的一个 \( m \times n \) 子矩阵，其中 \( m \) 是在当前解 \( \bar{x} \) 中等于零的变量个数。则 \( A_1 A_1^t = I_m \)，且 \( A_1^t A_1 = \begin{bmatrix} I_m & 0 \\ 0 & 0 \end{bmatrix} \)。因此，
\[
P = \begin{bmatrix} 0 & 0 \\ 0 & I_{n-m} \end{bmatrix},
\]
且若 \( \vec{x}_j = 0 \) 则 \( \vec{d}_j = 0 \)，若 \( \vec{x}_j > 0 \) 则 \( \vec{d}_j = -\frac{\partial \tilde{f}(\vec{x})}{\partial x_j} \)。\( \bar{x}_j > 0 \)。因此，\( \vec{d} \) 是 \( -\nabla f(\vec{x}) \) 在活跃（非负性）约束零空间上的投影。

## 4.43
注意 \( C = \{d : Ad = 0\} \) 是 \( A \) 的零空间，且 \( P \) 是投影到 \( A \) 的零空间上的投影矩阵。若 \( d \in C \)，则 \( Pd = d \)，因此 \( d = Pw \)（取 \( w = d \)）。另一方面，若对某些 \( w \in R^n \) 有 \( d = Pw \)，则由于 \( AP = 0 \)，有 \( Ad = APw = 0 \)，故 \( d \in C \)。这表明 \( d \in C \) 当且仅当存在 \( w \in R^n \) 使得 \( Pw = d \)。接下来，我们证明若 \( H \) 是对称矩阵，则对所有 \( d \in C \) 有 \( d^t H d \ge 0 \) 当且仅当 \( P^t H P \) 是半正定的。

( \(\Rightarrow\) ) 假设对所有 \( d \in C \) 有 \( d^t H d \ge 0 \)。考虑任意 \( w \in R^n \) 并令 \( d = Pw \)。由于 \( AP = 0 \)，有 \( Ad = APw = 0 \)，故 \( d \in C \)。因此 \( d^t H d \ge 0 \)，这意味着对任意 \( w \in R^n \) 有 \( w^t P^t H P w \ge 0 \)。故矩阵 \( P^t H P \) 是半正定的。

( \(\Leftarrow\) ) 若对所有 \( w \in R^n \) 有 \( w^t P^t H P w \ge 0 \)，则特别地，对任意 \( d \in C \) 有 \( d^t P^t H P d \ge 0 \)，由于对任意 \( d \in C \) 有 \( Pd = d \)，故得到 \( d^t H d \ge 0 \)。

## 5.1 令 $T$ 表示 $S$ 在 $\overline{x}$ 处的切线锥，如定义 5.1.1 所给。

- a. 令 $W$ 表示本部分练习中定义的方向集。即，$d \in W$ 当且仅当存在一个趋于零的非零序列 $\{\beta_k\}$，以及一个函数 $\alpha: R \to R^n$，当 $\beta \to 0$ 时该函数趋于 $0$，使得对任意 $k$ 都有 $\overline{x} + \beta_k d + \beta_k \alpha(\beta_k) \in S$。我们需要证明 $W = T$。首先，注意 $0 \in W$ 且 $0 \in T$。现在，令 $d$ 为集合 $T$ 中的一个非零向量。则存在一个正序列 $\{\lambda_k\}$ 和 $S$ 中趋于 $\overline{x}$ 的点序列 $\{x_k\}$，使得 $d = \lim_{k \to \infty} \lambda_k (x_k - \overline{x})$。不失一般性，假设 $x_k \neq \overline{x}$ 对所有 $k$ 成立（因为 $d \neq 0$）。因此，对于该序列 $\{x_k\}$，考虑非零序列 $\{\beta_k\}$，使得 $\beta_k d$ 是 $x_k - \overline{x}$ 在向量 $d$ 上的投影。故 $\{\beta_k\} \to 0^+$。进一步，令 $y_k \equiv (x_k - \overline{x}) - \beta_k d$。由于投影运算，有

$$
\|x_k - \overline{x}\|^2 = \beta_k^2 \|d\|^2 + \|y_k\|^2,
$$

即，

$$
\frac{\|y_k\|^2}{\beta_k^2} = \|d\|^2 \left[ \frac{\|x_k - \overline{x}\|^2}{\beta_k^2 \|d\|^2} - 1 \right]. \quad (1)
$$

但有 $\frac{\beta_k \|d\|}{\|x_k - \overline{x}\|} = \cos(\gamma_k)$，其中 $\gamma_k$ 是 $(x_k - \overline{x})$ 与 $d$ 之间的夹角。由于 $d \in T$，有 $\gamma_k \to 0$，故 $\cos(\gamma_k) \to 1$，从而由 (1) 得 $\frac{\|y_k\|}{\beta_k} \to 0$。因此，我们可以定义 $\alpha: R \to R^n$ 使得 $\beta_k \alpha(\beta_k) = y_k$，即 $x_k = \overline{x} + \beta_k d + \beta_k \alpha(\beta_k) \in S$ 对所有 $k$ 成立，且 $\alpha(\beta_k) = y_k / \beta_k \to 0$ 当 $\beta_k \to 0$。故 \(d \in W\)。

接下来，我们证明若 \(d \in W\)，则 \(d \in T\)。为此，注意若 \(d \in W\)，则序列 \(\{x_k\} \subseteq S\)（其中 \(x_k = \bar{x} + \beta_k d + \beta_k \alpha(\beta_k)\)）趋于 \(\bar{x}\)，且序列 \(\left\{ \frac{1}{\beta_k} (x_k - \bar{x}) - d \right\}\) 趋于零向量。这表明存在序列 \(\{\lambda_k\}\)（其中 \(\lambda_k = \frac{1}{\beta_k}\)）和 \(S\) 中趋于 \(\bar{x}\) 的点序列 \(\{x_k\}\)，使得 \(d = \lim_{k \to \infty} \lambda_k (x_k - \bar{x})\)。这意味着 \(d \in T\)，故证毕。

- b. 同样，令 \(W\) 表示本部分练习中定义的方向集。即，\(d \in W\) 当且仅当存在一个非负标量 \(\lambda\) 和 \(S\) 中趋于 \(\bar{x}\) 的点序列 \(\{x_k\}\)（对所有 \(k\) 有 \(x_k \neq \bar{x}\)），使得 \(d = \lim_{k \to \infty} \lambda \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}\)。同样在此情形下，有 \(0 \in W\) 且 \(0 \in T\)，因此令 \(d\) 为 \(T\) 中的一个非零向量。则存在 \(S\) 中不同于 \(\bar{x}\) 的点序列 \(\{x_k\}\) 和一个正序列 \(\{\lambda_k\}\)，使得 \(x_k \to \bar{x}\)，且 \(d = \lim_{k \to \infty} \lambda_k \left\| x_k - \bar{x} \right\| \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}\)。在假设 \(d \in T\) 下，序列 \(\left\{ \lambda_k \left\| x_k - \bar{x} \right\| \right\}\) 包含在一个紧集中。因此，它必有收敛子序列。不失一般性，假设序列 \(\left\{ \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|} \right\}\) 本身是收敛的。若如此，则可得出 \(d = \lim_{k \to \infty} \lambda \frac{x_k - \bar{x}}{\|x_k - \bar{x}\|}\)，其中 \(\lambda = \|d\|\)。故 \(d \in W\)。

反之，令 \( d \in W \)，同样 \( d \neq 0 \)。此时只需取 \(\lambda_k = \frac{\lambda}{\|x_k - \overline{x}\|} > 0\) 即可轻易验证 \( d \in T \)。证毕。\(\square\)

## 5.12
- a. 参见定理 10.1.7 的证明。

- b. 由部分 (a)，\(\overline{x}\) 是一个 FI 点。因此，存在标量 \( u_0 \) 和 \( u_i \)（\( i \in I \)），使得

$$
u_0 \nabla f(\overline{x}) + \sum_{i \in I} u_i \nabla g_i(\overline{x}) = 0,
$$
$$
u_0 \ge 0, u_i \ge 0 \text{ 对 } i \in I, (u_0, u_i \text{ 对 } i \in I) \neq 0.
$$

若 \( u_0 = 0 \)，则系统

$$
\sum_{i \in I} u_i \nabla g_i(\overline{x}) = 0,
$$
$$
u_i \ge 0 \text{ 对 } i \in I
$$

有非零解。然后，由 Gordan 定理，不存在向量 \( d \) 使得对所有 \( i \in I \) 都有 \(\nabla g_i(\overline{x})^t d < 0\)。这意味着 \( G_0 = \emptyset \)，故 \( cl(G_0) = \emptyset \)，而 \( G' \neq \emptyset \)（因为 \( 0 \in G' \)）。这与 Cottle 的约束资格条件矛盾。

## 5.13
- a. \(\overline{x} = [1 \ 0]^t, I = \{1, 2\}, \nabla g_1(\overline{x}) = [2 \ 0]^t, \nabla g_2(\overline{x}) = [0 \ -1]^t\)。活跃约束的梯度线性无关；因此，线性无关约束资格条件成立。这意味着 Kuhn-Tucker 的约束资格条件也成立（参见文中图 5.2 及其相关注释）。

- b. 若 \(\overline{x} = [1 \ 0]^t\)，则 KKT 条件给出：

$$
-1 + 2u_1 = 0
$$
$$
-u_2 = 0,
$$

即，\( u_1 = \frac{1}{2} \) 且 \( u_2 = 0 \)。由于拉格朗日乘数非负，可得出 \(\overline{x}\) 是一个 KKT 点。





请注意，可行解必须位于以原点为中心的单位圆内；因此，没有可行解的第一个坐标可以大于1。因此，\(\bar{x}\)（其目标值为-1）是全局最优解。

## 5.15 X是开集，非约束函数在\(\bar{x}\)处连续，且索引在集合J中的函数在\(\bar{x}\)处是伪凹的。因此，根据与证明引理4.2.4中使用的相同论证，任何满足不等式\(\nabla g_i(\bar{x})^t d \le 0\)（对\(i \in J\)）和\(\nabla g_i(\bar{x})^t d < 0\)（对\(i \in I - J\)）的向量d都是\(\bar{x}\)处的可行方向。因此，如果\(\bar{x}\)是局部最小值，则以下方程组无解：

\(\nabla f(\bar{x})^t d < 0\)
\(\nabla g_i(\bar{x})^t d < 0\) for \(i \in I - J\)
\(\nabla g_i(\bar{x})^t d \le 0\) for \(i \in J\).

Accordingly, consider the following pair of primal and dual programs P and D, where \(y_0 \in R\) is a dummy variable:

P: Maximize \(y_0\)
subject to \(\nabla f(\bar{x})^t d + y_0 \le 0\)
\(\nabla g_i(\bar{x})^t d + y_0 \le 0, \forall i \in I - J\)
\(\nabla g_i(\bar{x})^t d \le 0, \forall i \in J\).

D: Minimize 0
subject to \(u_0 \nabla f(\bar{x}) + \sum_{i \in I} u_i \nabla g_i(\bar{x}) = 0\) (1)
\(u_0 + \sum_{i \in I - J} u_i = 1\) (2)
\((u_0, u_i, \text{for } i \in I) \ge 0\). (3)

Then, since the foregoing system has no solution, then we must have that P has an optimal value of zero (since if \(y_0 > 0\) for a feasible solution \((y_0, d)\), then P is unbounded, which means that D is feasible, i.e., (1) - (3) has a solution. If \(u_0 > 0\) in any such solution, then \(\bar{x}\) is a KKT point and we are done. Else, suppose that \(u_0 = 0\), which implies by (2) that \(I - J \neq \emptyset\). Furthermore, letting d belong to the given nonempty set in the exercise such that \(\nabla g_i(\bar{x})'d \le 0\) for \(i \in J\), and \(\nabla g_i(\bar{x})'d < 0\) for \(i \in I - J \neq \emptyset\), we have by taking the inner product of (2) with \(d\) that

\[\sum_{i \in J} u_i \nabla g_i(\bar{x})'d + \sum_{i \in I - J} u_i \nabla g_i(\bar{x})'d = 0,\]

which yields a contradiction since the first term above is nonpositive and the second term above is strictly negative because \(u_i > 0\) for at least one \(i \in I - J \neq \emptyset\). Thus \(u_0 > 0\), and so \(\bar{x}\) is a KKT point. \(\square\)

## 5.20 令\(g(d) \doteq d'd - 1 \le 0\)为非线性定义约束。则\(\nabla g(\bar{d})'d = 2\bar{d}'d\)。因此，\(G_{\bar{d}}\)是文中定义的集合\(G'\)，且根据引理5.2.1，我们有\(T \subseteq G_{\bar{d}}\)。因此，我们需要证明\(G_{\bar{d}} \subseteq T\)。令\(d\)为\(G_{\bar{d}}\)中的非零向量。如果\(\bar{d}'d < 0\)，即\(\nabla g(\bar{d})'d < 0\)，则很容易得到\(d \in D\)（详情见引理4.2.4的证明），因此\(d \in T\)。因此，假设\(\bar{d}'d = 0\)。则\(d\)与球面\(d'd \le 1\)相切。因此，由于\(C_2 < 0\)，且\(C_1 d \le 0\)与\(d \neq \bar{d}\)，存在可行点序列\(\{d_k\}\)，其中\(d_k \to \bar{d}\)，\(d_k \neq \bar{d}\)，且\(d_k'd_k = 1\)，使得\(\frac{d}{\|d\|} = \lim_{k \to \infty} \frac{d_k - \bar{d}}{\|d_k - \bar{d}\|}\)。因此，\(d \in T\)。

# 第6章：拉格朗奇对偶与鞍点最优性条件

## 6.2 对于图4.13所示的问题，扰动函数\(v(y)\)和集合\(G\)的可能草图与图6.1所示的非常相似（注意，\(G\)的上包络也随\(y\)增加，且图6.1中仅对\(G\)的部分视图（从上方）进行了阴影处理。因此，如图6.1所示，此情况下不存在对偶间隙。

## 6.3 设不等式的左边为\(\phi(\hat{x}, \hat{y})\)。因此，我们得到
\(\sup_{y \in Y} \inf_{x \in X} \phi(x, y) = \phi(\hat{x}, \hat{y}) = \inf_{x \in X} \phi(x, \hat{y}) \le \inf_{x \in X} \sup_{y \in Y} \phi(x, y). \quad \square\)

## 6.4 令\(y_{\lambda} = \lambda y_1 + (1 - \lambda)y_2\)，其中\(y_1\)和\(y_2 \in R^{m+\ell}\)，且\(\lambda \in [0, 1]\)。我们需要证明\(v(y_{\lambda}) \le \lambda v(y_1) + (1 - \lambda)v(y_2)\)。为此，令

\(X(y_1) = \{x : g_i(x) \le y_{1i}, i=1,...,m, h_i(x) = y_{1,m+i}, i=1,...,\ell, x \in X\}\)
\(X(y_2) = \{x : g_i(x) \le y_{2i}, i=1,...,m, h_i(x) = y_{2,m+i}, i=1,...,\ell, x \in X\}\)
\(X(y_{\lambda}) = \{x : g_i(x) \le y_{\lambda i}, i=1,...,m, h_i(x) = y_{\lambda,m+i}, i=1,...,\ell, x \in X\}\)

\(v(y_k) = f(x_k)\)，其中\(x_k\)在\(y = y_k\)时优化(6.9)，对\(k=1, 2\)，并令\(v(y_{\lambda}) = f(x^*)\)，其中\(x^*\)在\(y = y_{\lambda}\)时优化(6.9)。

根据扰动函数\(v(y)\)的定义，这意味着

\(x_k \in X(y_k)\)且\(f(x_k) = \min\{f(x) : x \in X(y_k)\}\)对\(k=1, 2\)成立，且
\(x^* \in X(y_{\lambda})\)且\(f(x^*) = \min\{f(x) : x \in X(y_{\lambda})\}\)。

在给定假设下（函数\(g_i(x)\)是凸的，函数\(h_i(x)\)是仿射的，且集合\(X\)是凸的），根据凸性定义，对于任何\(\lambda \in [0, 1]\)，我们有\(x_{\lambda} = \lambda x_1 + (1 - \lambda)x_2 \in X(y_{\lambda})\)。但是\(f(x^*) = \min\{f(x) : x \in X(y_{\lambda})\}\)，因此\(f(x^*) \le f(x_{\lambda})\)。这与\(f(x)\)的凸性共同意味着\(v(y_{\lambda}) = f(x^*) \le f(x_{\lambda}) \le \lambda f(x_1) + (1 - \lambda) f(x_2) = \lambda v(y_1) + (1 - \lambda) v(y_2)\)。证明完成。\(\square\)

## 6.5 示例6.3.5中方程(6.9)的扰动函数由以下给出

\( v(y) = \min\{-x_1 - x_2 : x_1 + 2x_2 \le 3 + y, \text{ with } x_1, x_2 \in \{0,1,2,3\}\} \).

因此，通过检查\((x_1, x_2)\)空间中不同离散解的组合，我们得到

| 值 | 条件 | 评估 |
| :--- | :--- | :--- |
| \(\infty\) | 如果 \( y < -3 \) | [在\((x_1, x_2) = (0,0)\)处计算] |
| \( 0 \) | 如果 \( -3 \le y < -2 \) | [在\((x_1, x_2) = (0,0)\)处计算] |
| \( -1 \) | 如果 \( -2 \le y < -1 \) | [在\((x_1, x_2) = (1,0)\)处计算] |
| \( -2 \) | 如果 \( -1 \le y < 0 \) | [在\((x_1, x_2) = (2,0)\)处计算] |
| \( -3 \) | 如果 \( 0 \le y < 2 \) | [在\((x_1, x_2) = (3,0)\)处计算] |
| \( -4 \) | 如果 \( 2 \le y < 4 \) | [在\((x_1, x_2) = (3,1)\)处计算] |
| \( -5 \) | 如果 \( 4 \le y < 6 \) | [在\((x_1, x_2) = (3,2)\)处计算] |
| \( -6 \) | 如果 \( y \ge 6 \) | [在\((x_1, x_2) = (3,3)\)处计算] |

请注意，最优原始解由\((\bar{x}_1, \bar{x}_2) = (3,0)\)给出，目标值为-3，这也恰好是底层线性规划松弛的最优解，其中我们将\(x_1\)和\(x_2\)限制在\([0, 3]\)中，从而预示了鞍点解的存在。确实，对于\(\bar{u} = 1\)，我们从示例6.3.5中看到\(\theta(\bar{u}) = -3\)，因此\((\bar{x}_1, \bar{x}_2, \bar{u})\)是鞍点解，且本例中不存在对偶间隙。此外，我们看到\(v(y) \ge 3 - y, \forall y\)，如定理6.2.7中的方程(6.10)所示，从而验证了不存在对偶间隙的必要充分条件。

## 6.7 记\( S = conv\{x \in X : Dx = d\} \)，并注意由于\(X\)是紧致离散集，\(S\)是一个多面体。因此，对于任何线性函数\(f(x)\)，我们有\(\min \{f(x) : Dx = d, x \in X\} = \min\{f(x) : x \in S\}\)。

因此，对于每个固定的\(\pi \in R^m\)，我们得到

\(\theta(\pi) = \min \{c'x + \pi'(Ax - b) : Dx = d, x \in X\} = \min \{c'x + \pi'(Ax - b) : x \in S\}.\)

现在，考虑LP：\(\min \{c'x : Ax = b, x \in S\}\)。然后，根据LP的强对偶性，我们得到

\(\min \{c'x : Ax = b, x \in S\} = \max_{\pi \in R^m} \min_{x \in S} \{c'x + \pi'(Ax - b)\} = \max_{\pi \in R^m} \theta(\pi). \quad (1)\)

这确立了所需结果。此外，问题DP的最优值由\(v^* = \min \{c'x : x \in S^*\}\)给出，其中

\(S^* \equiv conv \{x : Ax = b, Dx = d, x \in X\} \subseteq \{x : Ax = b, x \in S\}. \quad (2)\)

因此，我们得到\(v^* \ge \min \{c'x : Ax = b, x \in S\}\)，由(1)可得\(v^* \ge \max_{\pi \in R^m} \theta(\pi)\)，如果该不等式严格成立，则存在对偶间隙。

因此，(2)中的差距可能导致这种对偶间隙。

## 6.8 为方便起见，按照练习中所述互换x和y的角色，并注意练习6.7和第6.4节，我们有

\(v_1 = \max_\mu \bar{\theta}(\mu) = \max_\mu \min_{(x,y)} \{c'x + \mu'(x - y) : Ay = b, y \in Y, Dx = d, x \in X\}\)

and

\(v_2 = \max_\pi \theta(\pi) = \max_\pi \min_x \{c'x + \pi'(Ax - b) : Dx = d, x \in X\}.\)

令\(S_1 \equiv conv \{x \in X : Dx = d\}\)和\(S_2 \equiv conv \{y \in Y : Ay = b\}\)。

然后，根据练习6.7（另见第6.4节），我们有

\(v_1 = \min \{c'x : x \in S_1, y \in S_2, x = y\} \quad (1)\)

and

\(v_2 = \min \{c'x : Ax = b, x \in S_1\}. \quad (2)\)

因此，我们得到

\(v_2 = \min \{c'x : Ay = b, x = y, x \in S_1\}\)



\(\le \min \{ c' x : x \in S_1, y \in S_2, x = y \} = v_1\)，其中不等式成立是因为 \(S_2 \subseteq \{ y : Ay = b\}\)。这证明了所述结果，其中 (1) 和 (2) 提供了所需的部分凸壳关系。

## 6.9 首先，我们证明如果 \((d'_u, d'_v) = (0, 0)\)，则 \((\bar{u}, \bar{v})\) 求解问题 (D)。问题 (D) 在 \(\{(u, v) : u \ge 0\}\) 上寻求凹函数 \(\theta(u, v)\) 的最大值，因此 KKT 条件是最优性的充分条件。要证明 \((\bar{u}, \bar{v})\) 是 (D) 的 KKT 点，我们需要证明存在一个向量 \(z_1\)，使得

```
\(-\nabla_u \theta(\bar{u}, \bar{v}) - z_1 = 0\)
\(-\nabla_v \theta(\bar{u}, \bar{v}) = 0\)
\(z_1^T \bar{u} = 0, z_1 \ge 0.\)
```

根据假设，我们有 \(\nabla_u \theta(\bar{u}, \bar{v}) = h(\bar{x}) = 0\)，且 \(\nabla_v \theta(\bar{u}, \bar{v}) = g(\bar{x})\)。此外，由于 \(d'_u = 0\)，我们必然有 \(g(\bar{x}) \le 0\) 且 \(g(\bar{x})^T \bar{u} = 0\)。因此，\(z_1 = -g(\bar{x})\) 求解了 KKT 系统，这意味着 \((\bar{u}, \bar{v})\) 求解 (D)。（或者，从上面可知，如果 \(\bar{x}\) 取 \(\theta(\bar{u}, \bar{v})\)，则给定条件意味着 \(\bar{x}\) 对 P 可行且 \(\bar{u}^T g(\bar{x}) = 0\)，因此 \((\bar{x}, \bar{u}, \bar{v})\) 是鞍点，于是根据定理 6.2.5，\(\bar{x}\) 和 \((\bar{u}, \bar{v})\) 分别求解 P 和 D，且无对偶间隙。）

接下来，我们需要证明如果 \((d'_u, d'_v) \neq (0, 0)\)，则 \((d'_u, d'_v)\) 是 \(\theta(u, v)\) 在 \((\bar{u}, \bar{v})\) 处的可行上升方向。注意 \(v\) 是一组无限制变量的向量，并且按构造，当 \(\bar{u}_i = 0\) 时 \(d'_u \ge 0\)。因此，\((d'_u, d'_v)\) 是 \((\bar{u}, \bar{v})\) 处的可行方向。要证明它也是上升方向，让我们考虑 \(\nabla \theta(\bar{u}, \bar{v})^t d\)：

```
\(\nabla \theta(\bar{u}, \bar{v})^t d = \nabla_u \theta(\bar{u}, \bar{v})^t d'_u + \nabla_v \theta(\bar{u}, \bar{v})^t d'_v = g(\bar{x})^t \hat{g}(\bar{x}) + h(\bar{x})^t h(\bar{x})\)
\(= h(\bar{x})^t h(\bar{x}) + \sum_{i: \bar{g}_i > 0} g_i^2(\bar{x}) + \sum_{i: \bar{g}_i = 0} g_i(\bar{x}) \max\{0, g_i(\bar{x})\}.\)
```

上述所有项均非负，且至少有一项为正，否则我们将有 \((d'_u, d'_v) = (0, 0)\)。

因此，\(\nabla \theta(\bar{u}, \bar{v})' d > 0\)。这表明 \((d'_u, d'_v)\) 是 \(\theta(u, v)\) 在 \((\bar{u}, \bar{v})\) 处的上升方向。

在给定的数值示例中，

```
\(\theta(u_1, u_2) = \min \{ x_1^2 + x_2^2 + u_1(-x_1 - x_2 + 4) + u_2(x_1 + 2x_2 - 8) : (x_1, x_2) \in R^2 \}\)
```

### 第 1 次迭代：\((u_1, u_2) = (0, 0)\)

在 \((u_1, u_2) = (0, 0)\) 处，我们有 \(\theta(0, 0) = 0\)，且 \(\bar{x}_1 = \bar{x}_2 = 0\)。因此，\(d_1 = \max \{0, 4\} = 4\)，且 \(d_2 = \max \{0, -8\} = 0\)。接下来，我们需要从 \((0, 0)\) 沿方向 \((4, 0)\) 最大化函数 \(\theta(u_1, u_2)\)。注意

```
\(\theta[(0, 0) + \lambda(4, 0)] = \theta(4\lambda, 0)\)
\(= \min \{ x_1^2 + x_2^2 + 4\lambda(-x_1 - x_2 + 4) : (x_1, x_2) \in R^2 \}\)
\(= \min \{ x_1^2 - 4\lambda x_1 : x_1 \in R \}\)
\(+ \min \{ x_2^2 - 4\lambda x_2 : x_2 \in R \} + 16\lambda\)
\(= -8\lambda^2 + 16\lambda,\)
```

且 \(\max \{ \theta(4\lambda, 0) : \lambda \ge 0 \}\) 在 \(\lambda^* = 1\) 处取得。因此，新的迭代点是 \((4, 0)\)。

### 第 2 次迭代：\((u_1, u_2) = (4, 0)\)

在 \((u_1, u_2) = (4, 0)\) 处，我们很容易得到

```
\(\theta(4, 0) = \min \{ x_1^2 + x_2^2 + 4(-x_1 - x_2 + 4) : (x_1, x_2) \in R^2 \} = 8,\)
```

且 \(\bar{x}_1 = \bar{x}_2 = 2\)。因此，\(d_1 = g_1(2, 2) = 0\)，且 \(d_2 = \max \{0, -2\} = 0\)。基于对偶问题的性质，我们得出在 \((u_1, u_2) = (4, 0)\) 处拉格朗日对偶函数 \(\theta(u_1, u_2)\) 取得其最大值。因此 \((\bar{u}_1, \bar{u}_2) = (4, 0)\) 是问题 D 的最优解。

## 6.14 令 \(\theta_1(v_0, v)\) 为变换问题的拉格朗日对偶函数。

即，\(\theta_1(v_0, v) = \inf\{f(x) + v_0^T(g(x) + s) + v^T h(x) : (x, s) \in X'\}\)。

上述表述在变量 \(x\) 和 \(s\) 上是可分的，从而得到 \(\theta_1(v_0, v) = \inf\{f(x) + v_0^T g(x) + v^T h(x) : x \in X\} + \inf\{v_0^T s : s \ge 0\}\)。

注意，如果 \(v_0 \ge 0\)，则 \(\inf\{v_0^T s : s \ge 0\} = 0\)，否则，我们得到 \(\inf\{v_0^T s : s \ge 0\} = -\infty\)。因此，对偶问题寻求 \(\theta_1(v_0, v)\) 的无约束最大值，其中

\(\theta_1(v_0, v) = \begin{cases} \inf\{f(x) + v_0^T g(x) + v^T h(x) : x \in X\} & \text{如果 } v_0 \ge 0 \\ -\infty & \text{否则.} \end{cases}\)

\(\theta_1(v_0, v)\) 的这种表示表明两个对偶问题是等价的（其中 \(v_0 = u\)）。

## 6.15 为简化起见，我们转而求最小化 \(f(x) = -3x_1 - 2x_2 - x_3\)。

- a. \(\theta(u) = -4u_1 - 3u_2 + \min\{(-3+u_1)x_1 + (-2+2u_1)x_2 + (-1+u_2)x_3 : x \in X\}\)。

集合 \(X\) 有三个极点 \(x_1 = (0, 0, 0)\)、\(x_2 = (1, 0, 0)\) 和 \(x_3 = (0, 2, 0)\)，以及三个极方向 \(d_1 = (0, 0, 1)\)、\(d_2 = (0, \frac{1}{2}, -\frac{1}{2})\) 和 \(d_3 = (\frac{1}{3}, 0, \frac{2}{3})\)。因此，对于 \(\theta(u) > -\infty\)，我们必须有（检查极方向）

\(u \in U \equiv \{(u_1, u_2) : u_2 \ge 1, 2u_1 + u_2 \ge 3, u_1 + 2u_2 \ge 5\}\)。

因此，任何满足 \(u \ge 0\) 且 \(u \in U\) 的 \(u\) 都将在极点处达到 (1) 中的最小值，因此，

\(\theta(u) = \min\{-4u_1 - 3u_2, -3u_1 - 3u_2 - 3, -3u_2 - 4\}\)。

将 (2) 和 (3) 合并并简化条件，我们得到

\(\theta(u) = \begin{cases} -4u_1 - 3u_2 & \text{如果 } u_1 \ge 3 \text{ 且 } u_2 \ge 1 \\ -3u_1 - 3u_2 - 3 & \text{如果 } \frac{1}{3} \le u_1 \le 3, u_2 \ge 1, 2u_1 + u_2 \ge 3, \text{ 且 } u_1 + 2u_2 \ge 5 \\ -3u_2 - 4 & \text{如果 } u_1 \le \frac{1}{3} \text{ 且 } 2u_1 + u_2 \ge 3 \\ -\infty & \text{否则.} \end{cases}\)

- b. 在这种情况下，我们得到

\(\theta(u) = -2u_1 - 3u_2 + \min_{x \in X} \{ (-3 + 2u_1)x_1 + (-2 + u_1)x_2 + (-1 - u_1 + u_2)x_3 \}\)

即，

\(\theta(u) = -2u_1 - 3u_2 + \min \{ (-3 + 2u_1)x_1 + (-2 + u_1)x_2 : x_1 + 2x_2 \le 4, (x_1, x_2) \ge 0 \} + \min \{ (-1 - u_1 + u_2)x_3, x_3 \ge 0 \}\)。

注意，第一个最小化问题在 \((x_1, x_2)\) 中的多极体的极点为 \((0, 0)\)、\((4, 0)\) 和 \((0, 2)\)，并且第二个最小化问题若 \(-u_1 + u_2 \ge 1\) 则给出最优目标函数值为零，否则趋于 \(-\infty\)，我们得到

\(\theta(u) = -2u_1 - 3u_2 + \min\{0, -10 + 8u_1, -4 + 2u_1\}\) 如果 \(-u_1 + u_2 \ge 1\)，

否则为 \(-\infty\)。因此，

\(\theta(u) = \begin{cases} -2u_1 - 3u_2 & \text{如果 } u_1 \ge 2 \text{ 且 } -u_1 + u_2 \ge 1 \\ -12 + 6u_1 - 3u_2 & \text{如果 } u_1 \le 4/3 \text{ 且 } -u_1 + u_2 \ge 1 \\ -4 - 3u_2 & \text{如果 } 4/3 \le u_1 \le 2 \text{ 且 } -u_1 + u_2 \ge 1 \\ -\infty & \text{否则.} \end{cases}\)

- c. 我们可以选择那些定义 \(X\) 的约束，使得对该集合的最小化相对容易，例如，当最小化问题分解为有限个更简单、低维、独立的问题时。

## 6.21 令 \(\gamma = \inf\{f(x) : g(x) \le 0, h(x) = 0, x \in X\}\)。显然，\(\gamma\) 是一个有限数，因为 \(\overline{x}\) 求解问题 P：最小化 \(f(x)\)，受约束于 \(g(x) \le 0, h(x) = 0, x \in X\)。此外，系统

\(f(x) - \gamma < 0, g(x) \le 0, h(x) = 0, x \in X\)

无解。根据引理 6.2.3，由此可知存在一个非零向量 \((\overline{u}_0, \overline{u}, \overline{v})\)，使得 \((\overline{u}_0, \overline{u}) \ge 0\)，且

\(\overline{u}_0(f(x) - \gamma) + \overline{u}^T g(x) + \overline{v}^T h(x) \ge 0\) 对所有 \(x \in X\) 成立。(1)

即，\(\phi(\overline{u}_0, \overline{u}, \overline{v}, x) \ge \overline{u}_0 \gamma\) 对所有 \(x \in X\) 成立。但是，由于 \(\overline{x}\) 求解问题 P，我们有 \(\gamma = f(\overline{x})\)。此外，\(h(\overline{x}) = 0\) 且 \(g(\overline{x}) \le 0\)，因此 \(\overline{v}^T h(\overline{x}) = 0\) 且 \(\overline{u}^T g(\overline{x}) \le 0\)。因此，对于 \(X\) 中的任何 \(x\)

\(\phi(\overline{u}_0, \overline{u}, \overline{v}, x) \ge \overline{u}_0 f(\overline{x}) + \overline{u}^T g(\overline{x}) + \overline{v}^T h(\overline{x}) = \phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x})\)。

这确立了第二个不等式。要证明第一个不等式，注意对于任何 \(u \ge 0\)，我们有

\(\phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}) - \phi(\overline{u}_0, u, v, \overline{x}) = (\overline{u} - u)^T g(\overline{x}) + (\overline{v} - v)^T h(\overline{x}) = (\overline{u} - u)^T g(\overline{x}) \ge \overline{u}^T g(\overline{x})\)。(2)

现在，从 (1) 对 \(x = \overline{x}\) 来看，由于 \(f(\overline{x}) = \gamma\)，我们得到 \(\overline{u}^T g(\overline{x}) + \overline{v}^T h(\overline{x}) \ge 0\)，即 \(\overline{u}^T g(\overline{x}) \ge 0\)。但是，由于 \(\overline{x}\) 是可行解，\(g(\overline{x}) \le 0\)，且 \(\overline{u} \ge 0\)，这必然意味着 \(\overline{u}^T g(\overline{x}) = 0\)。因此，(2) 意味着对于任何 \(u \ge 0\) 和 \(v \in R^l\)，我们有 \(\phi(\overline{u}_0, \overline{u}, \overline{v}, \overline{x}) - \phi(\overline{u}_0, u, v, \overline{x}) \ge 0\)。\(\square\)

- 6.23 a. \(\theta(u) = \min\{-2x_1 + 2x_2 + x_3 - 3x_4 + u_1(x_1 + x_2 + x_3 + x_4 - 8) + u_2(x_1 - 2x_3 + 4x_4 - 2) : x \in X\} = \min\{(-2 + u_1 + u_2)x_1 + (2 + u_1)x_2 : x_1 + x_2 \le 8, x_1 \ge 0, x_2 \ge 0\} + \min\{(1 + u_1 - 2u_2)x_3 + (-3 + u_1 + 4u_2)x_4 : x_3 + 2x_4 \le 6, x_3 \ge 0, x_4 \ge 0\} - 8u_1 - 2u_2\)。





\(\{(x_1, x_2) \ge 0 : x_1 + x_2 \le 8\}\) 的极点在 \((x_1, x_2)\)-空间中为 \((0, 0)\)、\((8, 0)\) 和 \((0, 8)\)，\(\{(x_3, x_4) \ge 0 : x_3 + 2x_4 \le 6\}\) 的极点在 \((x_3, x_4)\)-空间中为 \((0, 0)\)、\((6, 0)\) 和 \((0, 3)\)。因此，

\(\theta(u) = -8u_1 - 2u_2 + \min\{0, -16 + 8u_1 + 8u_2, 16 + 8u_1\} + \min\{0, 6 + 6u_1 - 12u_2, -9 + 3u_1 + 12u_2\}. \quad (1)\)

注意到 \((u_1, u_2) \ge 0\)，可得

\(\min\{0, -16 + 8u_1 + 8u_2, 16 + 8u_1\} = \begin{cases} 0 & \text{如果 } u_1 + u_2 \ge 2 \\ -16 + 8u_1 + 8u_2 & \text{如果 } u_1 + u_2 \le 2. \end{cases} \quad (2)\)

同样，

\(\min\{0, 6 + 6u_1 - 12u_2, -9 + 3u_1 + 12u_2\} = \begin{cases} 0 & \text{如果 } -u_1 + 2u_2 \le 1 \text{ 且 } u_1 + 4u_2 \ge 3 \\ 6 + 6u_1 - 12u_2 & \text{如果 } -u_1 + 2u_2 \ge 1 \text{ 且 } -u_1 + 8u_2 \ge 5 \\ -9 + 3u_1 + 12u_2 & \text{如果 } u_1 + 4u_2 \le 3 \text{ 且 } -u_1 + 8u_2 \le 5. \end{cases} \quad (3)\)

考察由 (2) 和 (3) 给出的六种可能组合，并将其代入 (1)，可得（在消除关于 \((u_1, u_2)\) 的冗余条件后），\(\theta(u) = \theta_i(u)\) 当 \(u \in U_i, i = 1, ..., 6\)，其中

\(\theta_1(u) = -8u_1 - 2u_2\) 且 \(U_1 = \{(u_1, u_2) \ge 0 : -u_1 + 2u_2 \le 1, u_1 + u_2 \ge 2, u_1 + 4u_2 \ge 3\}\)

\(\theta_2(u) = 6 - 2u_1 - 14u_2\) 且 \(U_2 = \{(u_1, u_2) \ge 0 : u_1 + u_2 \ge 2, -u_1 + 2u_2 \ge 1\}\)

\(\theta_3(u) = -9 - 5u_1 + 10u_2\) 且 \(U_3 = \{(u_1, u_2) \ge 0 : u_1 + u_2 \ge 2, u_1 + 4u_2 \le 3, -u_1 + 8u_2 \le 5\}\)

\(\theta_4(u) = -16 + 6u_2\) 且 \(U_4 = \{(u_1, u_2) \ge 0 : -u_1 + 2u_2 \le 1, u_1 + u_2 \le 2, u_1 + 4u_2 \ge 3\}\)

\(\theta_5(u) = -10 + 6u_1 - 6u_2\) 且
\(U_5 = \{(u_1, u_2) \ge 0 : u_1 + u_2 \le 2, -u_1 + 2u_2 \ge 1, -u_1 + 8u_2 \ge 5\}\)

\(\theta_6(u) = -25 + 3u_1 + 18u_2\) 且
\(U_6 = \{(u_1, u_2) \ge 0 : -u_1 + 8u_2 \le 5, u_1 + 4u_2 \le 3, u_1 + u_2 \le 2\}\)

- b. 注意到 \(u = (4, 0)\) 仅属于 \(U_1\)。因此，\(\theta\) 在 \((4, 0)\) 处可微，且 \(\nabla \theta(4, 0) = (-8, -2)\)。

- c. 当 \(u = (4, 0)\) 且 \(d = (-8, -2)\) 时，\(u + \lambda d = (4, 0) + \lambda(-8, -2)\) 的第二个坐标为 \(-2\lambda\)，对所有 \(\lambda > 0\) 均为负。由于 \(u_2 = 0\)，\(\theta(u)\) 在 \((4, 0)\) 处的梯度不是 \((4, 0)\) 处的可行方向。然而，将 \(d\) 投影到 \(\{d : d_2 \ge 0\}\) 上，可得 \(d' = (-8, 0)\) 是 \(\theta\) 在 \((4, 0)\) 处的一个可行方向。而且，\(\nabla \theta(4, 0) d' = 64 > 0\)。因此，\(d'\) 是一个改进的可行方向。

- d. 为保持可行性，必须有 \(4 - 8\lambda \ge 0\)，即 \(\lambda\) 应限制在区间 \([0, 1/2]\) 的值中。而且，

\(\theta(u + \lambda d') = \theta((4, 0) + \lambda(-8, 0)) = \theta([4 - 8\lambda, 0])\)
\(= \min\{(2 - 8\lambda)x_1 + (6 - 8\lambda)x_2 : x_1 + x_2 \le 8, x_1 \ge 0, x_2 \ge 0\}\)
\(= \min\{(5 - 8\lambda)x_3 + (1 - 8\lambda)x_4 : x_3 + 2x_4 \le 6, x_3 \ge 0, x_4 \ge 0\}\)
\(= -32(1 - 2\lambda)\)
\(= -32(1 - 2\lambda) + \min\{0, 16(1 - 4\lambda), 16(3 - 4\lambda)\}\)
\(= \min\{0, (6 - 5\lambda), 8\lambda, 3(1 - 8\lambda)\}\)
\(= -32(1 - 2\lambda) + \min\{0, 16(1 - 4\lambda)\}\)
\(+ \min\{0, 3(1 - 8\lambda)\}\) 当 \(0 \le \lambda \le 1/2\)。

因此，可得

\(\theta(u + \lambda d') = \begin{cases} -32 + 64\lambda & \text{当 } 0 \le \lambda < 1/8 \\ -29 + 40\lambda & \text{当 } 1/8 \le \lambda < 1/4 \\ -13 - 24\lambda & \text{当 } 1/4 \le \lambda \le 1/2. \end{cases}\)

\(\theta(u + \lambda d') = \theta([4 - 8\lambda, 0])\) 在 \(\lambda \in [0, 1/2]\) 上的最大值为 -19，在 \(\lambda = 1/4\) 处取得。

## 6.27 对于任意 \(u \ge 0\)，有

\(\theta(u) = \min_{x \ge 0} \{x + ug(x)\}.\)

- a. 对于这种情况，在 \(x \ge 0\) 范围内有：

\[
x + ug(x) = \begin{cases} x - \frac{2u}{x} & \text{对于 } x > 0 \\ 0 & \text{对于 } x = 0. \end{cases}
\]

当 \(u = 0\) 时，\(\theta(u) = 0\)（在 \(x = 0\) 处唯一取得）。

当 \(u > 0\) 时，\(\theta(u) = -\infty\)（当 \(x \to 0^+\) 时）。

而且，\(\xi\) 是 \(\theta\) 在 \(u = 0\) 处的次梯度，当且仅当

\(\theta(u) \le \theta(0) + u\xi, \forall u \ge 0\)

即，\(\theta(u) \le u\xi, \forall u \ge 0\)。

注意到 \(\theta\) 的形式，可知任何 \(\xi \in R\) 都是次梯度。（注意在 \(u = 0\) 处，\(\theta(u)\) 仅由 \(x = 0\) 计算得出，其中 \(g(0) = 0\) 是一个次梯度，但定理 6.3.3 不适用，因为 \(g\) 在 \(x = 0\) 处不连续。此外，如果考虑所有 \(u \in R\)，则当 \(u < 0\) 时 \(\theta(u) = 0\)，任何 \(\xi \le 0\) 都是 \(\theta\) 在 \(u = 0\) 处的次梯度。）

- b. 对于这种情况，在 \(x \ge 0\) 范围内有：

\[
x + ug(x) = \begin{cases} x - \frac{2u}{x} & \text{对于 } x > 0 \\ -u & \text{对于 } x = 0. \end{cases}
\]

当 \(u = 0\) 时，\(\theta(u) = 0\) 在 \(x = 0\) 处（唯一）取得。

当 \(u > 0\) 时，\(\theta(u) = -\infty\)（当 \(x \to 0^+\) 时）。

如上所述，任何 \(\xi \in R\) 都是 \(\theta\) 在 \(u = 0\) 处的次梯度。而且，如果考虑所有 \(u \in R\)，则对于 \(-8 \le u \le 0\)，可以验证 \(\theta(u) = -u\)（见下文 c 部分），因此任何 \(\xi \le -1\) 都是 \(\theta\) 在 \(u = 0\) 处的次梯度。

- c. 在这种情况下，可得

\[
x + ug(x) = \begin{cases} x + \frac{2u}{x} & \text{对于 } x > 0 \\ u & \text{对于 } x = 0. \end{cases}
\]

当 \(u=0\) 时，\(\theta(u) = 0\)，在 \(x=0\) 处唯一取得。

当 \(u > 0\) 时，\(\theta(u) = \min_{x>0}\{u, x + \frac{2u}{x}\}\)。

凸函数 \(x + \frac{2u}{x}\) 在 \(x > 0\) 上在 \(x = \sqrt{2u}\) 处取得最小值 \(2\sqrt{2u}\)。因此，当 \(u > 0\) 时，\(\theta(u) = \min\{u, 2\sqrt{2u}\}\)，即，

\[
\theta(u) = \begin{cases} 0 & \text{如果 } u = 0 \\ u & \text{如果 } u \le 8 \\ 2\sqrt{2u} & \text{如果 } u > 8. \end{cases}
\]

而且，任何 \(\xi \ge 1\) 都是次梯度，无论是仅考虑 \(u \ge 0\) 还是所有 \(u \in R\)，因为在这种情况下，当 \(u < 0\) 时 \(\theta(u) = -\infty\)。

## 6.29 假设 \(X \neq \emptyset\)。

- a. 对偶问题是：最大化 \(\theta(v)\)，其中 \(\theta(v) = \min\{f(x) + v^T(Ax - b) : x \in X\}\)。

- b. \(\theta(v)\) 凹性的证明与定理 6.3.1 的证明相同。或者，由于 \(X\) 是非空紧多面集，且对于每个固定的 \(v\)，函数 \(f(x) + v^T(Ax - b)\) 是凹的，根据定理 3.4.7，存在 \(X\) 的一个极点来计算 \(\theta(v)\)。因此，如果 \(vert(X)\) 表示 \(X\) 的极点的有限集合，则 \(\theta(v) = \min_{\tilde{x} \in vert(X)}\{f(\tilde{x}) + v^T(A\tilde{x} - b)\}\)。因此，对偶函数 \(\theta(v)\) 由有限个仿射函数的最小值给出，因而是分段线性和凹的[另见练习 3.9]。

- c. 对于给定的 \(\tilde{v}\)，令 \(X(\tilde{v})\) 表示在 \(X\) 上最小化 \(f(x) + \tilde{v}^T(Ax - b)\) 的问题的最优极点解集合。

然后，根据定理 6.3.7，\(\xi(\hat{v})\) 是 \(\theta(v)\) 在 \(\hat{v}\) 处的次梯度，当且仅当 \(\xi(\hat{v}) = Ax - b\) 对某个属于 \(X(\hat{v})\) 凸包的 \(x\) 成立。而且，将 \(\partial\theta(\hat{v})\) 表示为 \(\theta\) 在 \(\hat{v}\) 处的次微分（次梯度集合），\(d\) 是 \(\theta\) 在 \(\hat{v}\) 处的上升方向，当且仅当 \(\inf\{\xi^T d : \xi \in \partial\theta(\hat{v})\} > 0\)，即当且仅当 \(\min\{d^T(A\hat{x} - b) : \hat{x} \in X(\hat{v})\} > 0\)。因此，如果存在 \(x \in X(\hat{v})\) 使得 \(Ax = b\)，则 \(\theta(v)\) 在 \(\hat{v}\) 处的上升方向集合为空。否则，存在上升方向。在这种情况下，最陡上升方向 \(\hat{d}\) 可以通过使用定理 6.3.11 找到。即，\(\hat{d} = \hat{\xi}/\|\hat{\xi}\|\)，其中 \(\hat{\xi}\) 是 \(\theta(v)\) 在 \(\hat{v}\) 处具有最小欧几里得范数的次梯度。

要找到 \(\hat{\xi}\)，可以求解以下问题：在 \(x \in conv(X(\hat{v}))\) 的约束下最小化 \(\|Ax - b\|\)。如果 \(\hat{x}\) 是该问题的最优解，则 \(\hat{\xi} = A\hat{x} - b\)。

- d. 如果 \(X\) 不是有界的，那么对于每个 \(v\)，不一定存在最小化 \(f(x) + v^T(Ax - b)\) 且满足 \(x \in X\) 的问题的最优解。对于所有这样的向量，对偶函数值 \(\theta(v)\) 为 \(-\infty\)。然而，\(\theta(v)\) 在所有使得 \(\min\{f(x) + v^T(Ax - b) : x \in X\}\) 存在的向量 \(v\) 的集合上仍然是凹的且分段线性的。





## 7.1

- a. 令 \(\alpha(x) = x^2\)，且 \(C\) 为练习中定义的映射，则有：
if \(x \in [-1, 1]\), then \(y = C(x) = x\), and hence, \(\alpha(y) = \alpha(x)\);
if \(x < -1\), then \(y = C(x) = x + 1\), and hence,
\(\alpha(y) = (x+1)^2 < x^2 = \alpha(x)\);
if \(x > 1\), then \(y = C(x) = x - 1\), and hence,
\(\alpha(y) = (x-1)^2 < x^2 = \alpha(x)\).

显然，映射 \(B\) 在 \((-\infty, 0) \cup (0, \infty)\) 上是闭的，而且，若 \(x \neq 0\) 且 \(y = B(x)\)，则 \(y = \frac{x}{2}\)，故 \(\alpha(y) = \frac{x^2}{4} < x^2 = \alpha(x)\)。因此，映射 \(C\) 和 \(B\) 均满足定理 7.3.4 的所有假设。

- (b) 对于任意 \(x\)，有 \(A(x) = C(B(x)) = C(\frac{x}{2})\)，根据映射 \(C\) 的定义，这意味着映射 \(A(x)\) 如本练习第 (b) 部分所给出。然而，复合映射 \(A\) 在 \(x = -2\) 和 \(x = 2\) 处不是闭的。要看清这一点，令 \(x_n = -2 - \frac{1}{n}, \forall n\)。则 \(x_n \to -2\)，且 \(y_n = A(x_n) = -\frac{1}{2n}\) 与 \(y_n \to 0\)。但 \(0 \notin A(-2) = -1\)。同样，令 \(x_n = 2 + \frac{1}{n}, \forall n\)。则 \(x_n \to 2\)，且 \(y_n = A(x_n) = \frac{1}{2n}\) 与 \(y_n \to 0\)，但 \(0 \notin A(2) = 1\)。

- c. 若起始点 \(x_0 \in [-2, 2]\)，则对每个 \(k\) 有 \(x_k \in [-2, 2]\)，故 \(x_{k+1} = \frac{x_k}{2}\)，从而 \(\{x_k\} \to 0\)。若起始点 \(x_0 < -2\)，则存在整数 \(K \ge 0\)，使得若 \(k \le K\)，则 \(x_k < -2\)，若 \(k > K\)，则 \(x_k \in [-2, 2]\)。这意味着除了有限个元素外，序列 \(\{x_k\}\) 的所有元素都在区间 \([-2, 2]\) 内，因此由上可知，对 \(k > K\) 有 \(x_{k+1} = \frac{x_k}{2}\)，故 \(\{x_k\} \to 0\)。类似的论证可用于证明，若 \(x_0 > 2\)，则仍可得到 \(\{x_k\} \to 0\)。

## 7.2

- a. 在此情况下，\(A\) 是闭的。要看清这一点，令 \(\{x_n\} \to \overline{x}\) 且 \(\{y_n\} \to \overline{y}\)，其中 \(x_n^2 + y_n^2 \le 2, \forall n\)。因此，取极限可得 \(\overline{x}^2 + \overline{y}^2 \le 2\)。故 \(\overline{y} \in A(\overline{x})\)，所以 \(A\) 是闭的。

- b. 令 \(\{x_n\} \to \overline{x}\) 且 \(\{y_n\} \to \overline{y}\)，其中 \(x'_n y_n \le 2, \forall n\)。因此，对后者不等式取极限可得 \(\overline{x}' \overline{y} \le 2\)，故 \(\overline{y} \in A(\overline{x})\)。因此，\(A\) 是闭的。

- c. 令 \(\{x_n\} \to \overline{x}\) 且 \(\{y_n\} \to \overline{y}\)，其中 \(\left\| y_n - x_n \right\| \le 2, \forall n\)。因此，当 \(n \to \infty\) 时取极限可得 \(\left\| \overline{y} - \overline{x} \right\| \le 2\)，即 \(\overline{y} \in A(\overline{x})\)。故 \(A\) 是闭的。

- d. 考虑序列 \(\{x_n\} = \{ \frac{1}{n} \}\) 和 \(\{y_n\} = \left\{ \sqrt{1 - \frac{1}{n^2}} \right\}\)。则 \(\{x_n\} \to 0^+\)，\(\{y_n\} \to 1\)，且 \(\frac{x_n^2}{n} + y_n^2 = 1, \forall n\)，即 \(y_n \in A(x_n), \forall n\)。然而，取极限时，\(1 \notin A(0) = [-1, 0]\)。因此，\(A\) 在 \(x = 0\) 处不是闭的。

## 7.3

令 \(Y\) 表示集合 \(\{ y : By = b, y \ge 0 \}\)。我们需要证明，对于任意收敛于 \(\overline{x}\) 的序列 \(\{x'_k\}\)，若对每个 \(k\)，\(y_k\) 是问题：在 \(y \in Y\) 的约束下最小化 \(x'_k y\) 的最优解，且 \(\{y_k\} \to \overline{y}\)，则 \(\overline{y}\) 解决了问题：在 \(y \in Y\) 的约束下最小化 \(\overline{x}' y\)。

注意，对每个 \(k\) 我们有

- \(y_k \in Y\) (1)
- 且
- \(x'_k y_k \le x'_k y\) 对所有 \(y \in Y\) 成立。(2)

由于 \(Y\) 是闭的，(1) 蕴含 \(\bar{y} \in Y\)。此外，对任何固定的 \(y \in Y\)，当 \(k \to \infty\) 时对 (2) 中的不等式取极限，可得对所有 \(y \in Y\) 有 \(\bar{x}^T \bar{y} \le x^T y\)。因此，\(\bar{y}\) 解决了最小化 \(\{\bar{x}^T y : y \in Y\}\) 的问题。

## 7.6

需要证明，对于任意序列 \(\{x_k\}\) 和 \(\{v_k\}\)，若

- 1. \( x_k \in X \)，且 \( x_k \to \bar{x} \)，
- 2. \( v_k \in C(x_k), \forall k \)，且 \( v_k \to \bar{v} \)，

则 \(\bar{v} \in C(\bar{x})\)。根据映射 \(C\) 的定义，对于 \(x \in X\)，\(v \in C(x)\) 意味着存在向量 \(a \in A(x)\) 和 \(b \in B(x)\)，使得 \(v = a + b\)。因此，需要证明的是，在给定假设下，有 \(\bar{v} = \bar{a} + \bar{b}\)，其中 \(\bar{a} \in A(\bar{x})\)，\(\bar{b} \in B(\bar{x})\)，且 \(\bar{x} \in X\)。

由于 \(v_k \in C(x_k), \forall k\)，对每个 \(k\)，存在 \(a_k \in A(x_k)\) 和 \(b_k \in B(x_k)\)，使得 \(v_k = a_k + b_k\)。由于 \(Y\) 是紧集，且 \(\{a_k\} \subseteq Y\) 与 \(\{b_k\} \subseteq Y\)，存在一个由 \(K\) 索引的子序列，使得 \(\{a_k\}_K \to \bar{a}\) 且 \(\{b_k\}_K \to \bar{b}\)。由于 \(A\) 和 \(B\) 是闭的，故有 \(\bar{a} \in A(\bar{x})\) 且 \(\bar{b} \in B(\bar{x})\)。此外，当 \(k \to \infty\)，\(k \in K\) 时取极限，可得 \(\{v_k\}_K \to \bar{a} + \bar{b}\)。但根据假设，整个序列 \(\{v_k\} \to \bar{v}\)。因此，\(\bar{v} = \bar{a} + \bar{b}\)，其中 \(\bar{a} \in A(\bar{x})\)，\(\bar{b} \in B(\bar{x})\)，且 \(\bar{x} \in X\)（因为 \(X\) 是闭的）。

## 7.7

我们证明，对于任意序列 \(\{x_n, z_n\} \to (\bar{x}, \bar{z})\)，且对每个 \(n\) 有 \(y_n \in A(x_n, z_n)\) 与 \(\{y_n\} \to \bar{y}\)，则 \(\bar{y} \in A(\bar{x}, \bar{z})\)。下面的证明对任何向量范数都是通用的，因为它没有使用任何特定类型的向量范数。

根据 \(y_n\) 的定义，有

\( y_n = \hat{\lambda}_n x_n + (1 - \hat{\lambda}_n) z_n \)，其中 \(\hat{\lambda}_n \in [0, 1]\) 使得对任何 \(\hat{\lambda} \in [0, 1]\) 有
\( \|y_n\| \le \|\hat{\lambda} x_n + (1 - \hat{\lambda}) z_n\| \)。

注意序列 \(\{\lambda_n\}\) 是有界的，因此必有一个收敛子序列。为简化记号且不失一般性，假设序列 \(\{\lambda_n\}\) 本身收敛，并令 \(\bar{\lambda}\) 表示其极限。然后我们可以直接计算 \(\{y_n\}\) 的极限 \(\bar{y}\)，即 \(\bar{y} = \bar{\lambda}\bar{x} + (1 - \bar{\lambda})\bar{z}\)。还需证明，对任何 \(\lambda \in [0, 1]\) 有 \(\|\bar{y}\| \le \|\bar{\lambda}\bar{x} + (1 - \bar{\lambda})\bar{z}\|\)。为此，注意对每个 \(n\) 我们有

\(\left\| y_n \right\| \le \left\| \lambda(x_n - \bar{x}) + (1 - \lambda)(z_n - \bar{z}) + \bar{\lambda}\bar{x} + (1 - \bar{\lambda})\bar{z} \right\| \text{ 对任何 } \lambda \in [0, 1]\)。

根据向量范数 \(\|\cdot\|\) 的柯西-施瓦茨性质，我们得到，对每个 \(n\)，\(\left\| y_n \right\| \le \left\| \lambda(x_n - \bar{x}) \right\| + \left\| (1 - \lambda)(z_n - \bar{z}) \right\| + \left\| \bar{\lambda}\bar{x} + (1 - \bar{\lambda})\bar{z} \right\|\) 对任何 \(\lambda \in [0, 1]\) 成立。最后，当 \(n \to \infty\) 时取极限，可得对任何 \(\lambda \in [0, 1]\) 有 \(\|\bar{y}\| \le \|\bar{\lambda}\bar{x} + (1 - \bar{\lambda})\bar{z}\|\)，从而完成证明。\(\square\)

## 7.8

我们需要证明，对于任意序列 \(\{x_n, z_n\} \to (\bar{x}, \bar{z})\)，若 \(\{y_n\} \to \bar{y}\)，其中对每个 \(n\)，\(y_n\) 满足

\(\left\| y_n - x_n \right\| \le z_n \text{ 且 } \|y_n\| \le \|w\| \text{ 对任何满足 } \|w - x_n\| \le z_n \text{ 的 } w\)，则

\(\|\bar{y} - \bar{x}\| \le \bar{z}\) (1)
且
\(\|\bar{y}\| \le \|w\| \text{ 对任何满足 } \|w - \bar{x}\| \le \bar{z} \text{ 的 } w\)。(2)

由于 \(\|y_n - x_n\| \le z_n, \forall n\)，当 \(n \to \infty\) 时取极限，可得 (1) 成立。因此，我们需要建立 (2)。注意我们可以假设 \(z_n \ge 0, \forall n\)。若 \(\bar{z} = 0\)，则 (1) 蕴含 \(\bar{y} = \bar{x}\)，且任何满足 \(\|w - \bar{x}\| \le \bar{z}\) 的 \(w\) 都必须满足 \(w = \bar{x}\)，故 (2) 成立。因此，假设 \(\bar{z} > 0\)。现在，根据 \(y_n\) 的定义，可得

\(y_n \text{ 解决 } \min \{ \frac{1}{2}\|w\|^2 : \frac{1}{2}\|w - x_n\|^2 \le \frac{z_n^2}{2} \}, \forall n.\) (3)

由于 KKT 条件是问题 (3) 的必要且充分条件（当 \(n\) 足够大时，Slater 约束资格条件成立）



足够)，我们有存在拉格朗日乘数 $u_n$，使得对每个 $n$，我们得到

$y_n + u_n (y_n - x_n) = 0$ (4)

$\|y_n - x_n\| \le z_n$ (5)

$u_n \ge 0, u_n[\|y_n - x_n\| - z_n] = 0.$ (6)

现在，如果 $\bar{y} = \bar{x}$，则由于 $\bar{z} > 0$，(6) 意味着在极限下，$\{u_n\} \to \bar{u} \equiv 0$。否则，(4) 得出 $\{u_n\} \to \bar{u}$，其中 $\bar{u} = \|\bar{y}\| / \|\bar{x} - \bar{y}\|$。无论如何，$\{u_n\}$ 的极限 $\bar{u}$ 存在，因此对 (4) - (6) 在 \(n \to \infty\) 时取极限，我们得到

$\bar{y} + \bar{u}(\bar{y} - \bar{x}) = 0, \|\bar{y} - \bar{x}\| \le \bar{z}, \bar{u} \ge 0, \bar{u}[\|\bar{y} - \bar{x}\| - \bar{z}] = 0.$ (7)

这意味着 $\bar{y}$ 满足下面的 KKT 条件：

$$\min \frac{1}{2}\|w\|^2 : \frac{1}{2}\|w - \bar{x}\|^2 \le \frac{\bar{z}^2}{2}, \quad \text{i.e., } \bar{y} \text{ solves this (convex) program, and so (2) holds true. } \square$$

7.19 参见 Willard I. Zangwill 所著 *非线性规划*（Prentice Hall, Inc., Englewood Cliffs, NJ, 1969）中 Lemma 5.1 的证明及其后的评论。

# 第 8 章：无约束优化

## 8.10 a.

(=>) 在给定假设下，我们有：
存在 \(\bar{\lambda} \in [a, b]\)，使得对所有 \(\lambda \in [a, b]\) 都有 \(\theta(\bar{\lambda}) \le \theta(\lambda)\)，
并且对于任何 \(\lambda_1, \lambda_2 \in [a, b]$ 使得 \(\lambda_1 < \lambda_2$，我们有：

- (1) 如果 \(\lambda_2 \le \bar{\lambda}$，则 \(\theta(\lambda_1) > \theta(\lambda_2)\)
- (2) 如果 \(\lambda_1 \ge \bar{\lambda}$，则 \(\theta(\lambda_1) < \theta(\lambda_2)\)

令 \(\lambda_1\) 和 \(\lambda_2\) 为区间 \([a, b]$ 中的任意两个不同值。
不失一般性，假设 \(\lambda_1 < \lambda_2$。此外，令
\(\hat{\lambda} \in (\lambda_1, \lambda_2)$。我们需要证明对于任何 \(\hat{\lambda} \in (\lambda_1, \lambda_2)$，都有 \(\theta(\hat{\lambda}) < \max\{\theta(\lambda_1), \theta(\lambda_2)\}\)。

如果 \(\lambda_2 \le \bar{\lambda}$，则由 (1) 可得 \(\max\{\theta(\lambda_1), \theta(\lambda_2)\} = \theta(\lambda_1)$。
此外，(1) 得出 \(\theta(\hat{\lambda}) < \theta(\lambda_1)$，因为 \(\lambda_1 < \hat{\lambda} < \bar{\lambda}$。因此，
\(\theta(\hat{\lambda}) < \max\{\theta(\lambda_1), \theta(\lambda_2)\}\)。

如果 \(\lambda_1 \ge \bar{\lambda}$，则由 (2) 可得 \(\max\{\theta(\lambda_1), \theta(\lambda_2)\} = \theta(\lambda_2)$，并且
此外，(2) 又得出 \(\theta(\hat{\lambda}) < \theta(\lambda_2)$，因为 \(\lambda_2 > \hat{\lambda} > \bar{\lambda}$。

最后，如果 \(\lambda_1 < \bar{\lambda} < \lambda_2$，则 \(\hat{\lambda}$ 必须位于区间
\((\lambda_1, \bar{\lambda}]\) 或区间 \((\bar{\lambda}, \lambda_2)\) 中。在后一种情况下，根据上述性质 (2)，我们有
\(\theta(\hat{\lambda}) < \theta(\lambda_2) \le \max\{\theta(\lambda_1), \theta(\lambda_2)\}$。在前一种情况下，上述性质 (1) 得出
\(\theta(\hat{\lambda}) < \theta(\lambda_1) \le \max\{\theta(\lambda_1), \theta(\lambda_2)\}\)。
因此，对于任何 \(\hat{\lambda} \in (\lambda_1, \lambda_2)$，都有 \(\theta(\hat{\lambda}) < \max\{\theta(\lambda_1), \theta(\lambda_2)\}$，这证明了 \(\theta(\lambda)\) 在区间 \([a, b]$ 上是强准凸的。

(<=) 假设 \(\theta(\lambda)\) 在区间 \([a, b]$ 上是强准凸的，并且在该区间上于 \(\bar{\lambda}$ 处取得其最小值。注意，极小点 \(\bar{\lambda}$ 必然是唯一的。考虑区间 \([a, b]$ 中的任意两个值 \(\lambda_1\) 和 \(\lambda_2\)，使得 \(\lambda_1 < \lambda_2$。如果 \(\lambda_2 = \bar{\lambda}$ 或 \(\lambda_1 = \bar{\lambda}$，则我们很容易分别得到 \(\theta(\lambda_1) > \theta(\lambda_2)$ 或 \(\theta(\lambda_2) > \theta(\lambda_1)$，因为 \(\bar{\lambda}$ 是 \(\theta(\lambda)\) 在区间 \([a, b]$ 上的唯一极小点。如果 \(\lambda_1 > \bar{\lambda}$，则 \(\lambda_1 \in (\bar{\lambda}, \lambda_2)$，并且 \(\theta(\lambda_1) < \max\{\theta(\bar{\lambda}), \theta(\lambda_2)\} = \theta(\lambda_2)$。最后的不等式源于对 \(\theta(\lambda)\) 强准凸性的假设，等式源于 \(\bar{\lambda}$ 在 \([a, b]$ 上最小化 \(\theta(\lambda)$ 的假设。如果 \(\lambda_2 < \bar{\lambda}$，则 \(\lambda_2 \in (\lambda_1, \bar{\lambda})$，通过类似论证我们得到 \(\theta(\lambda_2) < \max\{\theta(\lambda_1), \theta(\bar{\lambda})\} = \theta(\lambda_1)$。这证明了 \(\theta(\lambda)\) 在区间 \([a, b]$ 上是强单峰的。 \(\square\)

- b. 此部分的证明基本上遵循与部分 (a) 相同类型的论证。

## 8.11 通过函数空间中的点 \((\lambda_i, \theta_i)\)、\(i = 1, 2, 3\) 的二次函数 \(q(\lambda) = a\lambda^2 + b\lambda + c\) 意味着

\(a\lambda_1^2 + b\lambda_1 + c = \theta_1\)
\(a\lambda_2^2 + b\lambda_2 + c = \theta_2\)
\(a\lambda_3^2 + b\lambda_3 + c = \theta_3\)

求解 \((a, b, c)$ 得到如所述的函数（它是拉格朗日插值多项式的形式，并且容易验证可得 \(q(\lambda_i) = \theta_i, \forall i = 1, 2, 3$）。

此外，我们有

\(q'(\lambda) = \frac{\theta_1(2\lambda - \lambda_2 - \lambda_3)}{(\lambda_1 - \lambda_2)(\lambda_1 - \lambda_3)} + \frac{\theta_2(2\lambda - \lambda_1 - \lambda_3)}{(\lambda_2 - \lambda_1)(\lambda_2 - \lambda_3)} + \frac{\theta_3(2\lambda - \lambda_1 - \lambda_2)}{(\lambda_3 - \lambda_1)(\lambda_3 - \lambda_2)} = 0 \quad (1)\)

当 \(\theta_1[2\lambda - (\lambda_2 + \lambda_3)](\lambda_2 - \lambda_3) + \theta_2[2\lambda - (\lambda_1 + \lambda_3)](\lambda_3 - \lambda_1) + \theta_3[2\lambda - (\lambda_1 + \lambda_2)](\lambda_1 - \lambda_2) = 0$ 时。

按照练习中定义 \(a_y\) 和 \(b_y$，这得出

\(2\lambda[\theta_1 a_{23} + \theta_2 a_{31} + \theta_3 a_{12}] = \theta_1 b_{23} + \theta_2 b_{31} + \theta_3 b_{12}, \quad \text{i.e., } \lambda = \bar{\lambda} \text{ as defined in the exercise.}\)

对于示例，我们有 \(\theta_1 = 4, \theta_2 = 1, \theta_3 = 7, a_{23} = -1, a_{31} = 3, a_{12} = -2, b_{23} = -7, b_{31} = 15, \text{和 } b_{12} = -8$。因此，我们得到

\(\overline{\lambda} = \frac{1}{2} \cdot \frac{(-7)(4) + (15)(1) + (-8)(7)}{(-1)(4) + (3)(1) + (-2)(7)} = 2.3.\)

为了证明当 \((\lambda'_1, \lambda'_2, \lambda'_3)$ 满足 TPP 时 \(\lambda'_1 < \overline{\lambda} < \lambda'_3\)，首先，注意通过对 (1) 求导，我们（经过一些代数运算后）得到

\(q^*(\lambda) = \frac{2[(\theta_2 - \theta_3)(\lambda_3 - \lambda'_1) + (\theta_1 - \theta_2)(\lambda'_3 - \lambda_2)]}{(\lambda_2 - \lambda'_1)(\lambda_3 - \lambda'_1)(\lambda'_3 - \lambda_2)}, \quad (2)\)

其中 (2) 的分母为正，因为 \(\lambda'_1 < \lambda_2 < \lambda'_3$，分子为正，因为 TPP。因此，\(q(\lambda)$ 是严格凸的，所以 \(\overline{\lambda}$ 是其唯一极小点。此外，从 (1) 我们得到（经过一些代数运算后）

\(q'(\lambda'_1) = \frac{(\theta_2 - \theta_1)(\lambda'_3 - \lambda_2)(\lambda_2 + \lambda_3 - 2\lambda'_1) + (\theta_2 - \theta_3)(\lambda_2 - \lambda'_1)^2}{(\lambda_2 - \lambda'_1)(\lambda_3 - \lambda'_1)(\lambda'_3 - \lambda_2)}. \quad (3)\)

在 (3) 中，注意所有涉及 \(\lambda$-变量的因子均为正，且 \((\theta_2 - \theta_1) \le 0$ 和 \((\theta_2 - \theta_3) \le 0$，其中至少一个不等式严格成立（由 TPP 得出）。因此，\(q'(\lambda'_1) < 0$，所以 \(q$ 在 \(\lambda'_1$ 处严格递减。同样，可以验证 \(q'(\lambda'_3) > 0$，所以 \(q$ 在 \(\lambda'_3$ 处严格递增。由于 \(q'(\overline{\lambda}) = 0$ 且 \(q$ 是严格凸的，我们得出 \(\lambda'_1 < \overline{\lambda} < \lambda'_3$。

- a. 我们可以从 \(\lambda_1 = 0$ 和 \(\theta_1 = \theta(0)$ 开始。假设定义 \(\theta(\lambda)$ 的方向 \(d$ 是下降方向（否则，此过程将确定一个趋近于零的 \(\lambda_2$ 序列），我们可以取一个试步 \(\hat{\lambda} > 0$ 并计算 \(\hat{\theta} = \theta(\hat{\lambda})$。

情况 (i)：\(\hat{\theta} \ge \theta_1$。在这种情况下，我们令 \(\lambda_3 = \hat{\lambda}, \theta_3 = \hat{\theta}$，并继续对区间 \([\lambda_1, \lambda_3]$ 进行二分，向 \(\lambda_1$ 移动，直到找到一个二分点 \(\hat{\lambda}$ 使得 \(\hat{\theta} = \theta(\hat{\lambda}) < \theta_1$（这样的点存在，因为 \(d$ 是一个



descent direction). Then we set \(\lambda_2 = \tilde{\lambda}\) and \(\theta(\lambda_2) = \tilde{\theta}\), to obtain a TPP \((\lambda_1, \lambda_2, \lambda_3)\).

**Case (ii):** \(\tilde{\theta} < \theta_1\). In this case, we set \(\lambda_2 = \tilde{\lambda}\), \(\theta_2 = \tilde{\theta}\), and we continue doubling the interval \([\lambda_1, \lambda_2]\) until we find a right end-point \(\tilde{\lambda}\) such that \(\tilde{\theta} \equiv \theta(\tilde{\lambda}) \ge \theta_2\). If no such \(\tilde{\lambda}\) exists, then \(\theta\) is monotonically decreasing along \(d\) (not necessarily \(\to -\infty\)), and no TPP exists. Else, we set \(\lambda_3 = \tilde{\lambda}\) and \(\theta_3 = \tilde{\theta}\) to obtain a TPP \((\lambda_1, \lambda_2, \lambda_3)\).

- b. Suppose that \(\theta\) is strictly quasiconcave. By virtue of the TPP, there exists a minimizing solution \(\lambda^* \in [\lambda_1, \lambda_3]\), and by Exercise 8.10b, \(\theta\) is strictly unimodal over \([\lambda_1, \lambda_3]\).

**Case (i):** First consider the case when \(\theta_1 \neq \theta_3\), where, without loss of generality, suppose that \(\theta_1 < \theta_3\) (the case of \(\theta_1 > \theta_3\) is similar). In this case, we get \(\lambda_1 < \overline{\lambda} < \lambda_3\) from above, where by the strict quasiconvexity of \(\theta\), we have that \(\overline{\theta} = \theta(\overline{\lambda}) < \max\{\theta_1, \theta_3\} = \theta_3\). Now, consider the three cases discussed in Section 8.3.

**Case 1:** If \(\overline{\lambda} > \lambda_2\), then the new TPP is \(\lambda_{new}^1 = (\lambda_1, \lambda_2, \overline{\lambda})\) if \(\overline{\theta} \ge \theta_2\) and is \(\lambda_{new}^2 = (\lambda_2, \overline{\lambda}, \lambda_3)\) if \(\overline{\theta} \le \theta_2\). In the case of \(\lambda_{new}^1\), if \(\overline{\theta} > \theta_2\), then strict unimodality asserts that \(\lambda^* \in [\lambda_1, \overline{\lambda}]\). Furthermore, if \(\overline{\theta} = \theta_2\), then if \(\theta_1 > \overline{\theta}\), we again get \(\lambda^* \in [\lambda_1, \overline{\lambda}]\), and if \(\theta_1 = \overline{\theta}\) also, then the function is constant over \([\lambda_1, \overline{\lambda}]\) with any point in this interval being an optimum. For the case of \(\lambda_{new}^2\), since \(\overline{\theta} < \theta_3\) and \(\theta_2 \ge \overline{\theta}\), we again conclude the existence of \(\lambda^* \in [\lambda_2, \lambda_3]\).

**Case 2:** If \(\overline{\lambda} < \lambda_2\), the argument is similar to Case 1.

**Case 3:** If \(\overline{\lambda} = \lambda_2\) and \(\lambda_3 - \lambda_1 > \varepsilon\) (else we stop), we replace \(\overline{\lambda}\) at a distance \(\varepsilon/2\) away from \(\lambda_2\) as described in Section 8.3, which yields Case 1 or Case 2 above.

**Case (ii):** \(\theta_1 = \theta_3\). In this case, by the TPP, we must have \(\theta_2 < \theta_1 = \theta_3\), and from above, we would obtain \(\bar{\lambda}_1 < \bar{\lambda} < \bar{\lambda}_3\). By the strict quasiconvexity of \(\theta\), whether \(\bar{\lambda} > \bar{\lambda}_2\), \(\bar{\lambda} < \bar{\lambda}_2\), or \(\bar{\lambda} = \bar{\lambda}_2\), we must have \(\bar{\theta} = \theta(\bar{\lambda}) < \theta_1 = \theta_3\). Now we can analyze the three cases of \(\bar{\lambda} > \bar{\lambda}_2\), \(\bar{\lambda} < \bar{\lambda}_2\), and \(\bar{\lambda} = \bar{\lambda}_2\) similar to above in order to conclude that the new TPP contains a minimizing solution.

- c. Let \(\theta(\lambda) = -3\lambda - 2\lambda^2 + 2\lambda^3 + 3\lambda^4\) for \(\lambda \ge 0\). Hence, we get \(\theta(0) = 0\) and \(\theta(1) = 0\), and so we try \(\lambda = 1/2\) to obtain \(\theta(1/2) = -25/16 = -1.5625\). Thus, \((\lambda_1, \lambda_2, \lambda_3) = (0, 1/2, 1)\) yields a TPP, with \(\theta_1 = 0\), \(\theta_2 = -1.5625\), and \(\theta_3 = 0\). For this case, we get \(b_{31} = 1\) and \(a_{31} = 1\). Thus, \(\bar{\lambda} = \frac{1}{2} = \bar{\lambda}_2\). Using \(\varepsilon = 0.1\) for the sake of illustration, we replace \(\bar{\lambda}\) at \(0.5 + \varepsilon/2\), say, i.e., \(\bar{\lambda} = 0.55\), which yields \(\theta(0.55) = -1.6477 < \theta(\bar{\lambda})\). Thus, the new TPP is given by \((0.5, 0.55, 1)\) with the interval of uncertainty being \(0.5\). We can continue in this fashion until \(\bar{\lambda}_3 - \bar{\lambda}_1 \le \varepsilon\). The actual optimal solution for this instance is \(\lambda^* = 0.638\) (to a tolerance of \(0.001\)) with \(\theta(\lambda^*) = -1.7116\).

## 8.12 a. We need to show that if \(\theta_1 = \theta_2 = \theta_3 \equiv \theta\), then \(\min\{\theta(\lambda) : \lambda \ge 0\} = \theta\).

By contradiction, suppose that \(\min\{\theta(\lambda) : \lambda \ge 0\} = \theta(\lambda^*) < \theta\). Then by the strict quasiconvexity of \(\theta(\lambda)\), since \(\max\{\theta(\lambda^*), \theta(\lambda_i)\} = \theta(\lambda_i) = \theta, \forall i = 1, 2, 3\), we obtain:

- (i) If \(\lambda^* < \lambda_1\), then \(\theta(\lambda) < \theta, \forall \lambda \in (\lambda^*, \lambda_2)\), which contradicts that \(\theta(\lambda_1) = \theta\) because \(\lambda_1 \in (\lambda^*, \lambda_2)\).

- (ii) If \(\lambda_1 < \lambda^* < \lambda_2\), then \(\theta(\lambda) < \theta, \forall \lambda \in I \equiv (\lambda_1, \lambda^*) \cup (\lambda^*, \lambda_3)\), which contradicts that \(\theta(\lambda_2) = \theta\) because \(\lambda_2 \in I\).

- (iii) If \(\lambda^* > \lambda_2\), then \(\theta(\lambda) < \theta, \forall \lambda \in (\lambda_2, \lambda^*)\), which contradicts that \(\theta(\lambda_3) = \theta\) because \(\lambda_3 \in (\lambda_2, \lambda^*)\).

Therefore, \(\min\{\theta(\lambda) : \lambda \ge 0\} = \theta\). \(\square\)

## 8.12 b. The continuity of \(\bar{\theta}(\lambda)\), where \(\lambda \equiv (\lambda_1, \lambda_2, \lambda_3)\), follows directly from the definition of continuity and the fact that \(\theta\) is continuous. Hence, we need to show that \(\bar{\theta}(\lambda_{new}) < \bar{\theta}(\lambda)\) whenever \(\theta_1, \theta_2,\) and \(\theta_3\) are not all equal to each other. The minimizer \(\lambda^*\) of the quadratic fit function lies in the interval \((\lambda_1, \lambda_3)\). Let \(\theta^* \equiv \theta(\lambda^*)\). First, suppose that \(\lambda^* > \lambda_2\). If \(\theta^* > \theta_2\), then \(\lambda_{new} = (\lambda_1, \lambda_2, \lambda^*)\) and \(\theta^* < \theta_3\) (by the strict quasiconvexity of \(\theta\) and since \(\theta_1, \theta_2, \theta_3\) are not all equal to each other), and so \(\bar{\theta}(\lambda_{new}) = \bar{\theta}(\lambda) + \theta^* - \theta_3 < \bar{\theta}(\lambda) + \theta_3 - \theta_3 = \bar{\theta}(\lambda)\). If \(\theta^* < \theta_2\), then \(\lambda_{new} = (\lambda_2, \lambda^*, \lambda_3)\), and noting that \(\theta^* < \theta_1\) since \(\theta^* < \theta_2 \le \theta_1\), we get \(\bar{\theta}(\lambda_{new}) = \bar{\theta}(\lambda) + \theta^* - \theta_1 < \bar{\theta}(\lambda) + \theta_1 - \theta_1 = \bar{\theta}(\lambda)\). Hence, \(\bar{\theta}(\lambda_{new}) < \bar{\theta}(\lambda)\) in this case. Similar derivations lead to \(\bar{\theta}(\lambda_{new}) < \bar{\theta}(\lambda)\) if \(\lambda^* < \lambda_2\), and likewise if \(\lambda^* = \lambda_2\).

## 8.18 By the definition of \(f(x) \equiv c'x + \frac{1}{2} x' H x\) and \(F(x)\), we have

\(F(x) = \nabla f(x)' \nabla f(x) = (c + Hx)'(c + Hx) = d'x + \frac{1}{2} x' D x + c'c,\)

where \(d = 2Hc\) and \(D = 2H'H = 2H^2\).

If the steepest descent method is used to find the minimum of \(F(x)\), then its rate of convergence is governed by the condition number of the matrix \(D\). More precisely, the rate of convergence is bounded above by \((\beta - 1)^2 / (\beta + 1)^2\), where \(\beta\) is the ratio of the largest to the smallest eigenvalue of \(D\). Since \(D = 2H^2\), the eigenvalues of \(D\) are two times the squares of the eigenvalues of \(H\), and so \(\beta = \alpha^2\), where \(\alpha\) is the ratio of the largest to the smallest eigenvalue of matrix \(H\). Next, simple algebra yields \((\alpha^2 - 1)^2 / (\alpha^2 + 1)^2 > (\alpha - 1)^2 / (\alpha + 1)^2\) whenever \(\alpha > 1\). Since the smaller this ratio, the faster the convergence rate of the steepest descent method, this implies that the steepest descent method applied to the minimization of \(F(x)\) will converge at a slower rate than when applied to minimizing \(f(x)\).





## 8.19

令 \( y \equiv K_k^2 \ge 0 \)，并注意到 \( \alpha > 1 \)，定义 \( g(y) \equiv \frac{y}{(y + \alpha^3)(y + \alpha)} \)。

我们需要证明 \( g(y) \) 在 \( y \ge 0 \) 上在 \( y = \alpha^2 \) 处取得最大值。

对 \( g \) 求导，我们得到

\( g'(y) = \frac{\alpha^4 - y^2}{[(y + \alpha^3)(y + \alpha)]^2} \)。

令其为零唯一地得到 \( y = \alpha^2 \)。此外，我们得到

\( g''(y) = \frac{-2(y + \alpha^3)(y + \alpha)[\alpha^5 + \alpha^7 + y(3\alpha^4 - y^2)]}{[(y + \alpha^3)(y + \alpha)]^4} \)。

因此，至少在 \( 0 \le y \le \sqrt{3}\alpha^2 \) 上，\( g \) 是凹的，所以 \( g \) 在区间 \( [0, \sqrt{3}\alpha^2] \) 上在 \( y = \alpha^2 \) 处取得最大值。但对于 \( y \ge \sqrt{3}\alpha^2 \)，我们得到 \( g'(y) < 0 \)，即 \( g \) 是递减的。因此，\( g \) 在 \( y \ge 0 \) 上在 \( y = \alpha^2 \) 处取得最大值。

## 8.21

首先，让我们建立 Kantorovich 不等式。由于矩阵 \( H \) 是对称正定的，存在矩阵 \( Q \) 和 \( D \)，其中 \( Q \) 是正交的，\( D \) 是对角矩阵，其正对角线元素由 \( H \) 的特征值 \( 0 < d_1 \le d_2 \le ... \le d_n \) 给出，使得 \( H = QDQ' \)。现在，考虑非奇异线性变换 \( x = Qy \)。然后，注意到由于 \( Q \) 是正交的，即 \( Q^{-1} = Q' \)，所以 \( Q'Q = I \)，我们得到

\[
x'x = y'Q'Qy = y'y
\]
\[
x'Hx = y'Q'[QDQ']Qy = y'Dy
\]
和
\[
x'H^{-1}x = y'Q'[QD^{-1}Q']Qy = y'D^{-1}y.
\]

因此 Kantorovich 不等式的左边等于

\( f(y) \equiv \frac{(y'y)^2}{(y'Dy)(y'D^{-1}y)} \) 对于 \( y \in R^n \)。

现在，注意到对于任何 \( \alpha > 0 \) 都有 \( f(\alpha y) = f(y) \)，我们可以不失一般性地将注意力限制在 \( \|y\| = 1 \) 的 \( y \) 上，因此，我们需要等价地证明

\(\min_{\|y\|=1} \left[ \frac{1}{(y^T D y)(y^T D^{-1} y)} \right] \ge \frac{4\alpha}{(1+\alpha)^2}\)

即，\(\max_{\|y\|=1} [(y^T D y)(y^T D^{-1} y)] \le \frac{(1+\alpha)^2}{4\alpha}\)。(1)

对于任何归一化向量 \( y \)，表达式 \( y^T D y = \sum_{i=1}^n d_i y_i^2 \) 只是 \( d_1, ..., d_n \) 的凸组合，也就是说，它表示区间 \( [d_1, d_n] \) 中的某个值，其中 \( d_1 \) 和 \( d_n \) 分别是 \( H \) 的最小和最大特征值。因此，对于任何固定的 \( y \)，存在唯一的 \( \beta \in [0, 1] \) 使得 \( y^T D y = \beta d_1 + (1 - \beta) d_n \)，通过代数，我们有 \( \beta = \sum_i y_i^2 \frac{(d_n - d_i)}{(d_n - d_1)} \)。

同样，\( y^T D^{-1} y = \hat{\beta} (\frac{1}{d_1}) + (1 - \hat{\beta}) (\frac{1}{d_n}) \)，其中 \( \hat{\beta} = \sum_i y_i^2 \left[ \begin{matrix} \frac{1}{d_1} - \frac{1}{d_i} \\ \frac{1}{d_1} - \frac{1}{d_n} \end{matrix} \right] = \sum_i y_i^2 \frac{(d_n - d_i)}{(d_n - d_1)} \cdot \frac{d_1}{d_i} \)。

因此，由于 \( d_i / d_1 \le 1, \forall i \)，我们有 \( \hat{\beta} \le \beta \)。进而，由于 \( \frac{1}{d_1} \ge \frac{1}{d_n} \)，我们得到 \( y^T D^{-1} y \le \beta (\frac{1}{d_1}) + (1 - \beta) (\frac{1}{d_n}) \)。因此，对于 (1) 的左边，我们得到

\(\min_{\|y\|=1} [(y^T D y)(y^T D^{-1} y)] \le \max_{0 \le \beta \le 1} \left[ \beta d_1 + (1 - \beta) d_n \right] \left[ \beta \left( \frac{1}{d_1} \right) + (1 - \beta) \left( \frac{1}{d_n} \right) \right]\)
\(= \max_{0 \le \beta \le 1} \left[ - \frac{(\alpha - 1)^2}{\alpha} \beta^2 + \frac{(\alpha - 1)^2}{\alpha} \beta + 1 \right].\) (2)

其中 \(\alpha \equiv d_n / d_1\)。最后极大化目标中的凹函数在 \(\beta = 1/2\) 时取得最大值，其值为 \(\frac{(\alpha - 1)^2}{4\alpha} + 1 = \frac{(\alpha + 1)^2}{4\alpha}\)，因此由 (2) 可知 (1) 成立。这建立了 Kantorovich 不等式。

对于收敛速率的界，我们随后对任何 \(x \in R^n\) 有
\[
1 - \frac{(x'x)^2}{(x'Hx)(x'H^{-1}x)} \le 1 - \frac{4\alpha}{(1+\alpha)^2} = \frac{1-2\alpha+\alpha^2}{(1+\alpha)^2} = \frac{(\alpha-1)^2}{(\alpha+1)^2}
\]
这从而建立了 (8.18)。\(\square\)

## 8.23 作者注

这是一个适合作为项目练习布置给学生的好问题，因为它很好地说明了部分 a - h 中不同算法方案的数值行为，揭示了病态条件对这些方法的影响。请注意，该问题的最优解由 \((1, 1, ..., 1)\) 给出，目标值等于零。

## 8.27

由于 \(f(x + \lambda d_j)\) 在 \(\lambda \in R\) 上的最小值发生在 \(\lambda = 0\) 处，\(\forall j = 1, ..., n\)，我们有
\[
\frac{d}{d\lambda} f(x + \lambda d_j) \big|_{\lambda=0} = \nabla f(x)' d_j = 0, \forall j = 1, ..., n,
\]
即，\(D \nabla f(x) = 0\)，其中 \(D\) 是一个 \(n \times n\) 矩阵，其行由 \(d'_1, ..., d'_n\) 给出。由于 \(d'_1, ..., d'_n\) 是线性无关的，我们有 \(D\) 是非奇异的，这因此意味着 \(\nabla f(x) = 0\)。然而，这并不意味着 \(f\) 在 \(x\) 处有局部最小值（例如，参见 Figure 4.1，其中 \(x = (0, 0)\)，\(d_1 = (1, 0)\)，\(d_2 = (0, 1)\)）。

## 8.28

由于 \(H\) 是 \(n \times n\) 对称矩阵，它有 \(n\) 个实特征值 \(\lambda_1, ..., \lambda_n\) 及其对应的 \(n\) 个正交（因此线性无关）特征向量或特征向量 \(d_1, ..., d_n\)，使得 \(H d_i = \lambda_i d_i, \forall i = 1, ..., n\)。对于任何 \(i \neq j \in \{1, ..., n\}\)，我们因此有 \(d'_i H d_j = \lambda_j d'_i d_j = 0\)，所以 \(d_1, ..., d_n\) 是 \(H\)-共轭的。

## 8.32

### a.

我们通过归纳法建立此结果。首先，考虑 \(d_1\) 和 \(d_2\)，其中 \(d_1 = a_1\) 且 \(d_2 = a_2 - \left[ \frac{d_1^t H a_2}{d_1^t H d_1} \right] d_1\)。然后，我们有

\[
d_1^t H d_2 = d_1^t H a_2 - \left[ \frac{d_1^t H a_2}{d_1^t H d_1} \right] (d_1^t H d_1) = 0.
\]

此外，\(d_1\) 和 \(d_2\) 是线性无关的，因为 \(a_2\) 不属于由 \(a_1 \equiv d_1\) 张成的一维空间。现在，通过归纳法假设 \(d_1, \dots, d_{k-1}\) 是线性无关的，且 \(d_i^t H d_j = 0, \forall i \neq j \in \{1, \dots, k-1\}\) 对于某些 \(3 \le k \le n\)，并考虑 \(d_k\) 的情况。注意 \(d_1, \dots, d_{k-1}\) 位于由线性无关向量 \(a_1, \dots, a_{k-1}\) 张成的 \((k-1)\) 维空间中，但由于 \(a_k\) 不属于此空间，我们有 \(d_1, \dots, d_k\) 是线性无关的。因此，为了完成证明，我们需要证明 \(d_p^t H d_k = 0, \forall p = 1, \dots, k-1\)。因此，考虑任意 \(p \in \{1, \dots, k-1\}\)。我们有

\[
d_p^t H d_k = d_p^t H a_k - \sum_{i=1}^{k-1} \left( \frac{d_i^t H a_k}{d_i^t H d_i} \right) d_i^t H d_i
\]
\[
= d_p^t H a_k - \left( \frac{d_p^t H a_k}{d_p^t H d_p} \right) d_p^t H d_p
\]
\([\text{因为 } d_p^t H d_i = 0, \forall i \in \{1, \dots, k-1\}, i \neq p]\)。

这建立了 H-共轭结果。

### b.

由于向量 \(a_1 \dots a_n\) 是 \(R^n\) 中的单位向量，且每个 \(d_k\) 是向量 \(a_j\)（\(1 \le i \le k\)）的某个线性组合，我们显然有 \(D\) 是上三角矩阵。此外，\(d_k\) 的第 \(k\) 行中唯一的非零元素来自 \(a_k\)，因此为单位值。因此，\(D\) 在其对角线上具有单位元素。

### c.

在此例中，我们得到 \(d_1 = (1, 0, 0)^t\),

\[
d_2 = \begin{bmatrix} 1 \\ -1 \\ 4 \end{bmatrix} - \begin{bmatrix} d_1^T H a_2 \\ d_1^T H d_1 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} = -1 \begin{bmatrix} 1 \\ -4 \end{bmatrix} - \begin{pmatrix} -2 \\ 2 \end{pmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} = \begin{bmatrix} 2 \\ -1 \\ 4 \end{bmatrix}.
\]
\[
d_3 = \begin{bmatrix} 2 \\ -1 \\ 6 \end{bmatrix} - \begin{bmatrix} d_1^T H a_3 \\ d_1^T H d_1 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} - \begin{bmatrix} d_2^T H a_3 \\ d_2^T H d_2 \end{bmatrix} \begin{bmatrix} 2 \\ -1 \\ 4 \end{bmatrix},
\]

即，

\[
d_3 = \begin{bmatrix} 2 \\ -1 \\ 6 \end{bmatrix} - \begin{pmatrix} -2 \\ 2 \end{pmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} - \begin{pmatrix} 19 \\ -11 \end{pmatrix} \begin{bmatrix} 2 \\ -1 \\ 4 \end{bmatrix} = \begin{bmatrix} -5/11 \\ 8/11 \\ -10/11 \end{bmatrix}.
\]

### d.

在此例中，\(a_1 = (1, 0, 0)^T\)，\(a_2 = (0, 1, 0)^T\)，且 \(a_3 = (0, 0, 1)^T\)。

因此，我们得到 \(d_1 = (1, 0, 0)^T\),

\[
d_2 = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} - \begin{bmatrix} d_1^T H a_2 \\ d_1^T H d_1 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} - \begin{pmatrix} 0 \\ -1/2 \end{pmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} = \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix}.
\]

\[
d_3 = \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} - \begin{bmatrix} d_1^T H a_3 \\ d_1^T H d_1 \end{bmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} - \begin{bmatrix} d_2^T H a_3 \\ d_2^T H d_2 \end{bmatrix} \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix}
\]
\[
= \begin{bmatrix} 0 \\ 0 \\ 1 \end{bmatrix} - \begin{pmatrix} -1 \\ -2 \end{pmatrix} \begin{bmatrix} 1 \\ 0 \\ 0 \end{bmatrix} - \begin{pmatrix} 2 \\ -3 \end{pmatrix} \begin{bmatrix} 0 \\ 1 \\ 0 \end{bmatrix} = \begin{bmatrix} 1/2 \\ -2/3 \\ 1 \end{bmatrix}.
\]

请注意，\(D = \begin{bmatrix} 1 & 0 & 1/2 \\ 0 & 1 & -2/3 \\ 0 & 0 & 1 \end{bmatrix}\) 是上三角矩阵，对角线上为 1。

## 8.35

为了记号简洁，下标 \(j\) 被省略，即，我们令 \(D \equiv D_j\)，\(f(y) \equiv \nabla f(y)_j\)，\(q \equiv q_j\)，\(p \equiv p_j\)，\(\lambda \equiv \lambda_j\)，\(\tau \equiv \tau_j\)，且 \(v \equiv v_j\)。

此外，我们令 \(\nabla f(y_+) \equiv \nabla f(y_{j+1})\) 和 \(D_+ \equiv D_{j+1}\)，并记

\(a \equiv \nabla f(y)' \nabla f(y)\)，\(b \equiv \nabla f(y_+)' \nabla f(y_+)\)，且 \(c \equiv q' D q\)。我们需要证明存在一个 \(\phi\) 的值使得 \(D_+ \nabla f(y_+) = 0\)。根据方程 (8.45) 和 (8.46)，我们有



D_+ \nabla f(y_+) = [D + \frac{pp'}{p'q} - \frac{Dqq'D}{c} + \phi \tau \frac{v'q'}{p'q}](q + \nabla f(y))
= Dq + \frac{pp'q}{p'q} - \frac{Dqq'Dq}{c} + \phi \tau \frac{v'q'q}{p'q} + D\nabla f(y) + \frac{pp'\nabla f(y)}{p'q} - \frac{Dqq'D\nabla f(y)}{c}
+ \phi \tau \frac{v'\nabla f(y)}{p'q}
= p + D\nabla f(y) + \frac{pp'\nabla f(y)}{p'q} - \frac{Dqq'D\nabla f(y)}{c} + \phi \tau \frac{v'\nabla f(y)}{p'q},

where the last step follows from \(c = q'Dq\), and \(v'q = 0\) (by virtue of the selection of \(\tau\)). Furthermore, since \(p'q = -p'\nabla f(y)\) (because \(p'\nabla f(y_+) = 0\) due to exact line searches), we obtain

\(D_+ \nabla f(y_+) = D\nabla f(y) - \frac{Dqq'D\nabla f(y)}{c} + \phi \tau \frac{v'\nabla f(y)}{p'q}.\) (1)

By Equation (8.47) and the definition of \(v = p - \frac{Dq}{\tau}\), we get

\(\frac{\tau v v' \nabla f(y)}{p'q} = \frac{cpp'\nabla f(y)}{(p'q)^2} - \frac{pq'D\nabla f(y)}{p'q} - \frac{Dqp'\nabla f(y)}{p'q} + \frac{Dqq'D\nabla f(y)}{c}.\) (2)

Now, as per the Hint, and due to exact line searches, let us note the following relationships:

\(pp'\nabla f(y) = \lambda^2 a D\nabla f(y), \quad p'q = \lambda a, \quad q' D\nabla f(y) = -q' p/\lambda = -a,\)
\(pq' D\nabla f(y) = -ap, \text{ and}\)
\(Dqp'\nabla f(y) = -\lambda Dq\nabla f(y)' D\nabla f(y) = -\lambda a Dq.\) (3)

Based on (3), we get from Equation (2) that

\(\tau \frac{v v' \nabla f(y)}{p'q} = \frac{c}{a} D\nabla f(y) - D\nabla f(y) + Dq - \frac{a}{c} Dq.\)

Note that \( c = a + b \) since \( \nabla f(y'_+) D \nabla f(y'_+) = 0 \), which results in
\( \tau \frac{v \nabla f(y)}{p' q'} = \frac{b}{a} D \nabla f(y) + \frac{b}{c} Dq \). Substituting this in (1), we get (3),

\( D_+ \nabla f(y_+) = D \nabla f(y) + \frac{a}{c} Dq + \phi \frac{b}{a} D \nabla f(y) + \frac{b}{c} Dq \)
\( = (1 + \phi \frac{b}{a}) D \nabla f(y) + \frac{a}{c} (1 + \phi \frac{b}{a}) Dq = (1 + \phi \frac{b}{a}) D \nabla f(y) + \frac{a}{c} q. \)

This demonstrates that if \( \phi = -\frac{a}{b} = - \frac{\nabla f(y)' D \nabla f(y)}{\nabla f(y)' D \nabla f(y)} \), then \( D_+ \nabla f(y_+) \) is automatically zero, thus completing the proof. \(\square\)

## 8.41 我们通过求解以下问题来推导 \( C \)：

**P:** 最小化 \( \frac{1}{2} \sum_{i} \sum_{j} C_{ij}^2 \)
受约束于
\( [C + B_k]_k p_k = q_k \)
\( C_{ij} = C_{ji} \quad \forall i, j. \)

令 \( b \equiv q_k - B_k p_k \)，并令 \( p_k \equiv [a_1, ..., a_n]' \)。将其代入问题 P，并通过仅对 \( i \le j \) 定义 \( C_{ij} \) 来考虑对称性条件，我们得到：

**P:** 最小化 \( \frac{1}{2} \sum_{i=1}^n C_{ii}^2 + \sum_{i=1}^{n-1} \sum_{j=i+1}^n C_{ij}^2 \)
受约束于
\( C_{ii} a_i + \sum_{j<i} C_{ji} a_j + \sum_{j>i} C_{ij} a_j = b_i, \quad \forall i = 1, ..., n. \)

由于 P 是一个线性约束凸规划，KKT 条件对最优性既是必要的也是充分的。将 \( \lambda_1, ..., \lambda_n \) 表示为与相应等式约束相关的（无限制）拉格朗日乘数，KKT 条件产生

\( C_{ii} - \lambda_i a_i = 0, \quad \forall i = 1, ..., n \) (1)

2C_{ij} - a_j \lambda_i - a_i \lambda_j = 0, \forall i < j \quad (2)
C_{ii} a_i + \sum_{j<i} C_{ij} a_j + \sum_{j>i} C_{ij} a_j = b_i, \forall i = 1, ..., n. \quad (3)

从 (1) 和 (2)，我们得到

C_{ii} = a_i \lambda_i, \forall i = 1, ..., n \quad (4)
C_{ij} = \frac{a_j \lambda_i + a_i \lambda_j}{2}, \forall i < j. \quad (5)

将 (4) 和 (5) 代入 (3) 并合并同类项得到

\lambda_i \left[a_i^2 + \frac{1}{2} \sum_{j \neq i} a_j^2 \right] + \frac{a_i}{2} \sum_{j \neq i} a_j \lambda_j = b_i, \forall i = 1, ..., n. \quad (6)

定义

Q = \frac{1}{2} \|p_k\|^2 I + \frac{1}{2} p_k p_k^T. \quad (7)

注意 Q 是对称且正定的（因为 \( p_k \neq 0 \)），因此是非奇异的。此外，(6) 由 \( Q\lambda = b \) 给出。因此，我们得到

\lambda = \left[\frac{1}{2} \|p_k\|^2 I + \frac{1}{2} p_k p_k^T \right]^{-1} \left[q_k - B_k p_k \right].

或使用 Sherman-Morrison-Woodbury 公式（参见公式 (8.55)），我们得到

\lambda = \frac{2}{\|p_k\|^2} \left[I - \frac{1}{2} \frac{p_k p_k^T}{\|p_k\|^2} \right] \left[q_k - B_k p_k \right]. \quad (8)

因此，修正矩阵 C 由 (4) 和 (5) 给出，其中 \( C_{ij} = C_{ji}, \forall i < j \)，而 \( \lambda \) 通过 (8) 计算。

## 8.47 考虑以下问题：

P: 最小化 \( x_1^2 + x_2^2 \)
受约束于 \( x_1 + x_2 - 4 = 0 \).

a. 由于问题 P 是一个线性约束凸规划，请注意 KKT 条件对最优性既是必要的也是充分的。问题 P 的 KKT 条件产生（v 无限制）：

```
2x_1 - v = 0
2x_2 - v = 0
x_1 + x_2 = 4,
```

或 \( x_1 = x_2 = 2 \) 和 \( v = 4 \)。因此 \( x = (2, 2)' \) 求解了问题 P.

b. 考虑以下（惩罚）问题：

PP: 最小化 \( \{F(x) = x_1^2 + x_2^2 + \mu(x_1 + x_2 - 4)^2\} \)，其中 \( \mu > 0 \). 对于 \( \mu = 10 \)，我们得到

```
\nabla F(x) = \begin{bmatrix} 2x_1 + 20(x_1 + x_2 - 4) \\ 2x_2 + 20(x_1 + x_2 - 4) \end{bmatrix}
```

从 \( x^1 = (0, 0)' \) 开始，并使用 Fletcher 和 Reeves 的共轭梯度方法，我们得到：

(i) \( y^1 = (0, 0)' \)，\( d^1 = -\nabla F(y^1) = \begin{bmatrix} 80 \\ 80 \end{bmatrix} \)，且 \( \lambda_1 \) 由以下给出

```
minimize_{\lambda \ge 0} F(y^1 + \lambda d^1) = minimize_{\lambda \ge 0} [2(80\lambda)^2 + 10(160\lambda - 4)^2].
```

因此 \( \lambda_1 = 0.0249843 \)，且 \( y^2 = y^1 + \lambda_1 d^1 = \begin{bmatrix} 1.998744 \\ 1.998744 \end{bmatrix} \).

(ii) 接下来，我们计算 \( d^2 = -\nabla F(y^2) + \alpha_1 d^1 \)，其中

\( \alpha_1 = \frac{\|\nabla F(y^2)\|^2}{\|\nabla F(y^1)\|^2} \). 注意 \( \nabla F(y^2) = \begin{bmatrix} 3.947248 \\ 3.947248 \end{bmatrix} \)，这

给出 \( \alpha_1 = \frac{31.161532}{12800} \). 因此，

```
d^2 = \begin{bmatrix} -3.947248 \\ -3.947248 \end{bmatrix} + \frac{31.161532}{12800} \begin{bmatrix} 80 \\ 80 \end{bmatrix}, i.e.,
```

\( d^2 = \begin{bmatrix} -3.75244885 \\ -3.75244885 \end{bmatrix} \). 我们因此通过最小化

\( F(y^2 + \lambda d^2) \) 在 \( \lambda \ge 0 \) 上来计算 \( \lambda_2 \). 求解 \( \frac{d}{d\lambda}F(y^2 + \lambda d^2) = 0 \) 得到

\( \hat{\lambda}_2 = 0.0250452 \)，这给出 \( y^3 = y^2 + \hat{\lambda}_2 d^2 = \begin{bmatrix} 1.9047622 \\ 1.9047622 \end{bmatrix} \).

这完成了算法的一个循环，我们得到 \( x^2 = \begin{bmatrix} 1.9047622 \\ 1.9047622 \end{bmatrix} \)，重置 \( y^1 \equiv x^2 \) 并重复。以这种方式继续，我们在某个容差 \( \epsilon > 0 \) 内找到问题 PP 的一个 \( \epsilon \)-最优解，基于在某个迭代 \( j \) 时终止程序当 \( \|\nabla F(y^j)\| < \epsilon \)，其中真实最优解由 \( \begin{bmatrix} 1.9047619 \\ 1.9047619 \end{bmatrix} \) 给出。

## 8.51 a.

注意，如果点 \( \{x_i, x_i + d_j \text{ for } j=1,...,n\} \) 是仿射无关的，即如果 \( d_1,...,d_n \) 是线性无关的，则它们定义单纯形的顶点。为了证明这一点，考虑由 \( \sum_{j=1}^n d_j \lambda_j = 0 \) 定义的线性方程组。这产生

\( a\lambda_i + \sum_{j \neq i} b\lambda_j = 0, \forall i = 1,...,n. \) (1)

通过对 (1) 进行行运算，即对 \( i=1,...,n-1 \) 从第 \( i \) 个方程中减去第 \( (i+1)^{th} \) 个方程，得到以下等价方程组：

\( (a-b)\lambda_i + (b-a)\lambda_{i+1} = 0, \forall i = 1,...,n-1 \) (2)

\( b \sum_{j=1}^n \lambda_j + a\lambda_n = 0. \) (3)

由于 \( (a-b) = c/\sqrt{2} > 0 \)，方程 (2) 产生 \( \lambda_1 = \lambda_2 = \cdots = \lambda_n \)，当代入 (3) 时意味着 \( \lambda_1 = \lambda_2 = \cdots = \lambda_n = 0 \)。因此，\( d_1,...,d_n \) 是线性无关的。

此外，观察到

\( \|d_j\|^2 = a^2 + (n-1)b^2 = \frac{c^2}{2n^2}[\sqrt{n+1} + n - 1]^2 +\)

\( \frac{(n-1)c^2}{2n^2}[\sqrt{n+1}-1]^2 = c^2. \)

因此，\( c \) 表示从 \( x_1 \) 到其他每个顶点 \( x_2, ..., x_{n+1} \) 的距离。此外，

\( \|x'_{r+1} - x'_{s+1}\|^2 = \|d_r - d_s\|^2 = 2(a-b)^2 = c^2, \quad \forall r \neq s \in \{1, ..., n\}. \)

因此，\( c \) 表示构造单纯形的每条边的长度。

- b. 考虑最小化问题

\( f(x) = 2x_1^2 + 2x_1x_2 + x_2^2 + 3x_3^2 - 3x_1 - 10x_3. \)

用上标表示迭代，并注意 \( n = 3 \)，并取 \( c = 3\sqrt{2} \)，我们得到 \( a = 4 \) 和 \( b = 1 \)。取 \( x^1 = (0, 0, 0)' \)，这产生 \( x^2 = (4, 1, 1)' \)，\( x^3 = (1, 4, 1)' \)，和 \( x^4 = (1, 1, 4)' \).（注意这个单纯形的每条边长度为 \( c = 3\sqrt{2} \).）然后我们得到：

- 步骤 1: \( f(x^1) = 0, \quad f(x^2) = 22, \quad f(x^3) = 46, \quad \text{和} \quad f(x^4) = -20. \)

因此，\( x' \equiv x^4 \) 和 \( x'' \equiv x^3 \)，这产生

\( \bar{x} = \frac{1}{3}[x^1 + x^2 + x^4] = [5/3, 2/3, 5/3]'. \)

- 步骤 2: 使用 \( \alpha = 1 \)，我们得到

\( \hat{x} = \begin{bmatrix} 5/3 \\ 2/3 \\ 5/3 \end{bmatrix} + \begin{bmatrix} 2/3 \\ -10/3 \\ 2/3 \end{bmatrix} = \begin{bmatrix} 7/3 \\ -8/3 \\ 7/3 \end{bmatrix}, \text{且} \quad f(\hat{x}) = \frac{-46}{9} > f(x^4),\)

因此我们进入步骤 4。

- 步骤 4: 由于 \( \max\{f(x^1), f(x^2), f(x^4)\} = 22 > f(\hat{x}) \)，我们用 \( \hat{x} \) 替换 \( x^3 \) 以得到由 \( \{x^1, x^2, x^4, \hat{x}\} \) 定义的单纯形，其中 \( \hat{x} \) 现在扮演修订后的 \( x^3 \) 的角色（即，\( x^3 \leftarrow \hat{x} \)），并返回步骤 1 进行下一次迭代。

迭代现在继续，直到单纯形收缩到接近一个点。





8.52 为简化记法，令 \( D = D_j \)，且 \( d = D\nabla f(y_j) \)。则 \( y_{j+1} = y_j - \lambda_j d \)，其中 \( \lambda_j \) 沿方向 \( -d \) 最小化 \( f(y_j - \lambda d) \)。注意

\[
f(y_j - \lambda d) = c'(y_j - \lambda d) + \frac{1}{2}(y_j - \lambda d)'H(y_j - \lambda d)
= \frac{1}{2}\lambda^2 d'Hd - \lambda(c + Hy_j)'d + c'y_j + \frac{1}{2}y_j'Hy_j
= \frac{1}{2}\lambda^2 d'Hd - \lambda d'D^{-1}d + c'y_j + \frac{1}{2}y_j'Hy_j,
\]

since \( (c + Hy_j) = \nabla f(y_j) = D^{-1}d \), where \( D \) is assumed to be symmetric and positive definite. Thus, the minimizing value of \( \lambda \) is given by

\[
\lambda_j = \frac{d'D^{-1}d}{d'Hd}. \tag{1}
\]

Next, we examine \( e(y_{j+1}) \), where \( y^* \) is a minimizing solution for \( f \).

\[
2e(y_{j+1}) = (y_{j+1} - y^*)'H(y_{j+1} - y^*) = (y_{j+1} - y_j)'H(y_{j+1} - y_j)
+ 2(y_{j+1} - y_j)'H(y_j - y^*) + (y_j - y^*)'H(y_j - y^*)
= \lambda_j^2 d'Hd - 2\lambda_j d'D^{-1}d + 2e(y_j),
\]

since \( (y_{j+1} - y_j) = -\lambda_j d \) and \( H(y_j - y^*) = Hy_j + c = D^{-1}d \) as above. Hence,

\[
\frac{e(y_{j+1})}{e(y_j)} = 1 - \frac{\left[ \lambda_j d'D^{-1}d - \lambda_j^2 \left( \frac{1}{2}d'Hd \right) \right]}{e(y_j)}. \tag{2}
\]

Note that

\[
2e(y_j) = (y_j - y^*)'H(y_j - y^*) = d'D^{-1}H^{-1}D^{-1}d \tag{3}
\]

because \(\nabla f(y^*) = Hy^* + c = 0\), and so, \(H(y_{j+1} - y^*) = c + Hy_j = \nabla f(y_j) = D^{-1}d\), which yields \((y_j - y^*) = H^{-1}D^{-1}d\) or \((y_j - y^*) = d' D^{-1} H^{-1}\). Substituting Equations (1) and (3) into (2) yields

\[
e(y_{j+1}) = e(y_j) \left[ 1 - \frac{(d' D^{-1} d)^2}{(d' H d)(d' D^{-1} H^{-1} D^{-1} d)} \right]. \tag{4}
\]

By assumption, the matrix \(D\) is symmetric and positive definite. Therefore, there exists an orthonormal matrix \(Q\) and a diagonal positive definite matrix (with the square-root of the eigenvalues of \(D\) along the diagonal) such that \(D = Q P Q'\). In order to express Equation (4) in a more convenient form, let \(r \equiv P^{-1} Q' d\) and let \(G \equiv P Q' H Q P\). Then, since \(Q Q' = I\), we get

\[
d' D^{-1} d = d' Q P^{-1} P^{-1} Q' d = r' r,
\]
\[
d' H d = d' Q P^{-1} P Q' H Q P P^{-1} Q' d = r' P Q' H Q P r = r' G r,
\]
\[
d' D^{-1} H^{-1} D^{-1} d = r' P^{-1} Q' H^{-1} Q P^{-1} r = r' G^{-1} r,
\]

which allows us to rewrite Equation (4) as

\[
e(y_{j+1}) = e(y_j) \left[ 1 - \frac{(r' r)^2}{(r' G r)(r' G^{-1} r)} \right].
\]

The matrix \(G\) is readily verified to be positive definite, and so the Kantorovich inequality (see Exercise 8.21 and Equation (8.18)) can be applied to obtain an upper bound on the convergence rate as

\[
e(y_{j+1}) \le \frac{(\beta - 1)^2}{(\beta + 1)^2} e(y_j),
\]

where \(\beta\) is the ratio of the largest to the smallest eigenvalue of the matrix \(G\).

It remains to show that the matrices \(G\) and \(DH\) have the same eigenvalues. For this purpose note that if \(\lambda\) is an eigenvalue of \(DH\) and \(x\) is a corresponding eigenvector, then \(DHx = \lambda x\), i.e., \(Q P Q' H x = \lambda x\), which yields \(P Q' H Q P z = \lambda z\), where \(z \equiv P^{-1} Q' x\). This demonstrates that

\[
Gz = \lambda z,
\]

i.e., \(\lambda\) is an eigenvalue of \(G\). The converse is likewise true. Therefore, \(\beta = \alpha_j\), which completes the proof.

# 第 9 章：罚函数与障碍函数

## 9.2 使用二次罚函数，罚问题如下：

PP: 最小化_{(x_1, x_2)} \( F_\mu(x) \equiv 2e^{x_1} + 3x_1^2 + 2x_1x_2 + 4x_2^2 + \mu[3x_1 + 2x_2 - 6]^2 \).

注意

\[
\nabla F_\mu(x) = \begin{bmatrix} 2e^{x_1} + 6x_1 + 2x_2 + 6\mu[3x_1 + 2x_2 - 6] \\ 2x_1 + 8x_2 + 4\mu[3x_1 + 2x_2 - 6] \end{bmatrix}
\]

因此，当 \(\mu = 10\) 时，我们得到

\[
F_\mu(x) \equiv 2e^{x_1} + 3x_1^2 + 2x_1x_2 + 4x_2^2 + 10[3x_1 + 2x_2 - 6]^2
\]

且

\[
\nabla F_\mu(x) = \begin{bmatrix} 2e^{x_1} + 6x_1(1 + 3\mu) + 2x_2(1 + 6\mu) - 36\mu \\ 2x_1(1 + 6\mu) + 8x_2(1 + \mu) - 24\mu \end{bmatrix} = \begin{bmatrix} 2e^{x_1} + 186x_1 + 122x_2 - 360 \\ 122x_1 + 88x_2 - 240 \end{bmatrix}
\]

使用 Fletcher 和 Reeves 的共轭梯度法，以 \(x = (1, 1)^t\) 作为初始解，我们进行以下两次迭代：

### 迭代 1:

\(x^1 = (1, 1)^t, \nabla F_\mu(x^1) = \begin{bmatrix} 2e - 52 \\ -30 \end{bmatrix}, d^1 = -\nabla F_\mu(x^1) = \begin{bmatrix} 52 - 2e \\ 30 \end{bmatrix} = \begin{bmatrix} 46.563436 \\ 30 \end{bmatrix}\)，步长 \(\lambda\) 通过最小化_{\lambda \ge 0} F_\mu(x^1 + \lambda d^1) 得到。最优步长由 \(\lambda^* = 0.004\) 给出，从而得到新的迭代

\[
x^2 = x^1 + \lambda^* d^1 = [1.186253744, 1.12]^T.
\]

### 迭代 2:

\[
\nabla F_\mu(x^2) = \begin{bmatrix} 3.832776378145 \\ 3.282956768 \end{bmatrix}.
\]

因此，我们计算

\[
d^2 = -\nabla F_\mu(x^2) + \alpha_1 d^1, \text{ where } \alpha_1 = \frac{\|\nabla F_\mu(x^2)\|^2}{\|\nabla F_\mu(x^1)\|^2} = 0.0083.
\]

这给出

\[
d^2 = \begin{bmatrix} -3.4463 \\ -3.033957 \end{bmatrix}.
\]

对 \(\lambda \ge 0\) 最小化 \(F_\mu(x^2 + \lambda d^2)\) 的线搜索问题得到最优步长 \(\lambda^* = 0.0041\)。因此，下一次迭代由

\[
x^3 = x^2 + \lambda^* d^2 = [1.172123914, 1.107560776]^T.
\]

现在我们可以重置，并继续（沿 \(d^3 = -\nabla F_\mu(x^3)\) 搜索），直到 \(\left\|\nabla F_\mu\right\|\) 足够小。

## 9.7 a.

此处为最优性所必需的 KKT 条件给出

\[
\begin{bmatrix} 3x_1^2 \\ 3x_2^2 \end{bmatrix} - v \begin{bmatrix} 1 \\ 1 \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}, \text{ i.e., } x_1 = \pm \sqrt{v/3} \text{ and } x_2 = \pm \sqrt{v/3}.
\]

但 \(x_1 + x_2 = 1 \Rightarrow x_1 = x_2 = 0.5\) 且 \(v = 3/4\) 给出唯一的 KKT 解，从而提供最优解（因为存在最优解）。因此，\(x^* = (0.5, 0.5)\)。

## 9.7 b.

考虑 \((x_1, x_2) = (-\gamma \mu, 1)\)，其中 \(\gamma > 0\)。则罚问题的目标函数值等于 \(-\gamma^3 \mu^3 + 1 + \mu^2 \gamma^2 = \gamma^2 \mu^2 (1 - \gamma) + 1\)，对于任何 \(\mu > 0\)，当 \(\gamma \to \infty\) 时该值无界下降。因此，对于每个 \(\mu > 0\)，罚问题是无界的。

## 9.7 c.

定理 9.2.2 要求罚问题对每个 \(\mu > 0\) 都有最优解，因此该结果不适用于当前问题。

## 9.7 d.

添加边界后的罚问题如下：

最小化 \(x_1^3 + x_2^3 + \mu(x_1 + x_2 - 1)^2\)
受约束于 \(-1 \le x_1 \le 1, -1 \le x_2 \le 1\)。

为方便起见，我们假设 \(\mu > 1\) 足够大。很容易验证，目标函数梯度消失的 KKT 解优于任何 \(x_1\) 或 \(x_2\) 处于其边界的其他解。由于在此情况下 KKT 条件是最优性的必要条件，该 KKT 点必为最优解。为推导该解，我们考察方程组

\[
\begin{bmatrix} 3x_1^2 + 2\mu(x_1 + x_2 - 1) \\ 3x_2^2 + 2\mu(x_1 + x_2 - 1) \end{bmatrix} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}.
\]

用第一个方程减去第二个方程得到 \(x_1^2 = x_2^2\)，即 \(x_1 = \pm x_2\)。但 \(x_1 = -x_2\) 给出的目标值为 \(\mu\)，例如不如目标值为 \(1/4\) 的解 \((1/2, 1/2)\)。因此，在最优性下 \(x_1 = x_2\)，这给出 \(3x_1^2 + 4\mu x_1 - 2\mu = 0\)，或 \(x_1 = x_2 = \frac{-4\mu + \sqrt{16\mu^2 + 24\mu}}{6}\)。当 \(\mu\) 足够大时，可行性要求取 \(+\sqrt{}\) 选项，从而得到最优解 \(x = x_\mu\)，由

\[
x_{\mu 1} = x_{\mu 2} = \frac{-2\mu + \sqrt{4\mu^2 + 6\mu}}{3} = \frac{2\mu}{(2\mu + \sqrt{4\mu^2 + 6\mu})} = \frac{1}{1 + \sqrt{1 + \frac{3}{2\mu}}}.
\]

因此，当 \(\mu \to \infty\) 时，\((x_{\mu 1}, x_{\mu 2}) \to (1/2, 1/2)\)，这与部分 (a) 和定理 9.2.2 所期望的一致。

## 9.8 a.

设 \((a_i, b_i), i=1, ..., m\) 表示 \(m=4\) 个现有设施的坐标。则问题如下：

最小化 \( f(x) = \frac{1}{2} \sum_{i=1}^m [(x_1 - a_i)^2 + (x_2 - b_i)^2] \)
受约束于 \( 3x_1 + 2x_2 = 6 \)
\( (x_1, x_2) \ge 0 \)。

## 9.8 b.

目标函数的黑塞矩阵由 \(\begin{bmatrix} m & 0 \\ 0 & m \end{bmatrix}\) 给出，它是正定的。因此，\(f\) 是严格凸的。

## 9.8 c.

记 \((u_1, u_2, v)\) 分别为与约束 \(x_1 \ge 0\)、\(x_2 \ge 0\) 和 \(3x_1 + 2x_2 = 6\) 相关的拉格朗日乘数（均乘以 -1 以便以标准形式书写），我们得到以下 KKT 条件组，其中 \(m=4\)：

\[
mx_1 - \sum_{i=1}^m a_i - u_1 - 3v = 0
\]
\[
mx_2 - \sum_{i=1}^m b_i - u_2 - 2v = 0
\]
\[
3x_1 + 2x_2 = 6
\]
\[
(x_1, x_2 \ge 0, (u_1, u_2) \ge 0)
\]
\[
u_1 x_1 = u_2 x_2 = 0.
\]

该方程组给出唯一解 \(u_1 = u_2 = 0\)，\((x_1, x_2) = (\frac{9}{26}, \frac{129}{52})\)，且 \(v = \frac{19}{13}\)。由于在此情况下 KKT 条件是充分（且必要）的，这是一个最优解。

## 9.8 d.

二次罚函数方法给出以下罚问题：

\[
\text{PP}(\mu): \text{最小化}_{(x_1, x_2)} \{ \frac{1}{2} \sum_{i=1}^m [(x_1 - a_i)^2 + (x_2 - b_i)^2] + \frac{1}{2} \mu \left[ (3x_1 + 2x_2 - 6)^2 + \sum_{j=1}^2 \max^2(0, -x_j) \right] \},
\]



其中，\(\mu/2\) 是罚参数。记 \(F_\mu(x)\) 为问题 PP(\(\mu\)) 的目标函数，则有

```
\(\nabla F_\mu(x) = \begin{bmatrix} (4+9\mu)x_1 + 6\mu x_2 - \mu \max\{0, -x_1\} - [\sum a_j + 18\mu] \\ 6\mu x_1 + 4(1+\mu)x_2 - \mu \max\{0, -x_2\} - [\sum b_j + 12\mu] \end{bmatrix}\)
```

我们从 \(x^1 = (0, 0)\) 开始，使用 \(\mu = 10\) 应用 Fletcher 和 Reeves 共轭梯度法。

迭代 1：我们得到 \(\nabla F_\mu(x^1) = \begin{bmatrix} -177 \\ -127 \end{bmatrix}\)，因此 \(d^1 = \nabla F_\mu(x^1) = \begin{bmatrix} 177 \\ 127 \end{bmatrix}\)。执行线搜索以最小化 \(\nabla F_\mu(x^1 + \lambda d^1)\)，得到 \(\lambda\) 作为 \(\nabla F_\mu(x^1 + \lambda d^1)^T d^1 = 0\) 的解，即 \(\begin{pmatrix} 24258\lambda - 177 \\ 16208\lambda - 127 \end{pmatrix} \begin{bmatrix} 177 \\ 127 \end{bmatrix} = 0\)，由此得出 \(\lambda = 0.0074712\)，或 \((x^1 + \lambda d^1) = \begin{bmatrix} 1.3224 \\ 0.9488 \end{bmatrix} = x^2\)。

迭代 2：接下来我们计算 \(\nabla F_\mu(x^2) = \begin{bmatrix} 4.2336 \\ -5.9088 \end{bmatrix}\)。因此，我们计算

```
\(d^2 = -\nabla F_\mu(x^2) + \alpha_1 d^1\) where \(\alpha_1 = \frac{\|\nabla F_\mu(x^2)\|^2}{\|\nabla F_\mu(x^1)\|^2}\).
```

这得到 \(\alpha_1 = 0.0011133\)，且

```
\(d^2 = \begin{bmatrix} -4.2336 \\ 5.9088 \end{bmatrix} + 0.0011133 \begin{bmatrix} 177 \\ 127 \end{bmatrix} = \begin{bmatrix} -4.03655 \\ 6.0502 \end{bmatrix}\).
```

沿 \(d^2\) 从 \(x^2\) 执行线搜索，我们实际上将最优步长 \(\lambda\) 计算为 \(\nabla F_\mu(x^2 + \lambda d^2)^T d^2 = 0\) 的解，即只要 \(x^2 + \lambda d^2 \ge 0\)，即可得到 \(\lambda = 0.24975\)，从而产生 \( x^3 = x^2 + \lambda d^2 = \begin{bmatrix} 0.3142 \\ 2.4598 \end{bmatrix} \)。这得到 \( \nabla F_\mu(x^3) = \begin{bmatrix} 0.1228 \\ 0.0832 \end{bmatrix} \)，它接近（尽管容差较宽松）\( \begin{bmatrix} 0 \\ 0 \end{bmatrix} \)。（注意，由于优化本质上涉及最小化一个严格凸二次函数（因为此处 \(\max^2[0, -x_j]\)-项未发挥作用），我们预期共轭梯度法将在 \( n=2 \) 次迭代中收敛。因此，通过精确计算，我们应当实现 \( \nabla F_\mu(x^3) = \begin{bmatrix} 0 \\ 0 \end{bmatrix} \)。）检查该解的可行性，我们发现 \( 3x_1^3 + 2x_2^3 = 5.8622 \)。因此，我们可以重置共轭梯度算法，将 \(\mu\) 增加到 100，并重复直到达到所需容差下的近似可行性。

## 9.12 遵循第 9.2 节中关于最优性 KKT 拉格朗日乘数的推导，并假设定理 9.2.2 的条件对 \( X = \{x : g_i(x) \le 0 \text{ for } i = m+1, ..., m+M; h_i(x) = 0 \text{ for } i = \ell+1, ..., \ell+L\} \) 成立，令 \( x_\mu \) 为每个 \(\mu > 0\) 的以下罚问题的最优解：

**PP:** 最小化 \( f(x) + \mu \alpha(x) \) 受约束于 \( g_i(x) \le 0 \) 对 \( i = m+1, ..., m+M \)，\( h_i(x) = 0 \) 对 \( i = \ell+1, ..., \ell+L \)，

其中 \( \alpha(x) = \sum_{i=1}^m \phi[g_i(x)] + \sum_{i=1}^\ell \psi[h_i(x)] \)，并且我们假设：

- 所有函数 \( f, g_i, h_i, \phi \)，和 \( \psi \) 都是连续可微的。
- 函数 \( \phi(\cdot) \) 和 \( \psi(\cdot) \) 满足 (9.1b)，并且此外，对所有 \( y \) 有 \( \phi'(y) \ge 0 \)，且若 \( y \le 0 \) 则 \( \phi'(y) = 0 \)。

因此，由于 \( x_\mu \) 对任何 \(\mu > 0\) 都求解罚问题 PP，根据 KKT 必要最优性条件，我们可以断言存在标量 \( y_{\mu i}^* \)，\( i = m+1, ..., m+M \)，和 \( w_{\mu i}^* \)，\( i = \ell+1, ..., \ell+L \)，使得

\(\nabla f(x_\mu) + \mu \nabla \alpha(x_\mu) + \sum_{i=m+1}^{m+M} y_\mu \nabla g_i(x_\mu) + \sum_{i=\ell+1}^{\ell+L} w_\mu^i \nabla h_i(x_\mu) = 0, \quad (1)\)
\(y_\mu^T g_i(x_\mu) = 0 \quad \text{for } i = m+1, \dots, m+M, \quad (2)\)
\(y_{\mu i} \ge 0 \quad \text{for } i = m+1, \dots, m+M. \quad (3)\)

此外，根据 \(\alpha(x)\) 的定义，我们有

\(\mu \nabla \alpha(x_\mu) = \mu \sum_{i=1}^m \phi'[g_i(x_\mu)] \nabla g_i(x_\mu) + \mu \sum_{i=1}^\ell \psi'[h_i(x_\mu)] \nabla h_i(x_\mu). \quad (4)\)

令 \(\bar{x}\) 为生成序列 \(\{x_\mu\}\) 的一个累积点，且不失一般性，令 \(\{x_\mu\} \to \bar{x}\)。同时，定义集合 \(I_0\) 和 \(I_1\) 如下：

\(I_0 = \{i \in \{1, \dots, m\} : g_i(\bar{x}) = 0\},\)
\(I_1 = \{i \in \{m+1, \dots, m+M\} : g_i(\bar{x}) = 0\}.\)

对于足够大的 \(\mu\)，我们有对于任何不在 \(I_0 \cup I_1\) 中的 \(i\)，\(g_i(x_\mu) < 0\)，因此

\(\phi'[g_i(x_\mu)] = 0 \quad \text{if } i \in \{1, \dots, m\} \text{ and } i \notin I_0,\)
\(y_{\mu i} = 0 \quad \text{if } i \in \{m+1, \dots, m+M\} \text{ and } i \notin I_1 \text{ (from (2))}. \quad (5)\)

因此，对于足够大的 \(\mu\)，根据 (1)、(4) 和 (5) 我们有

\(\nabla f(x_\mu) + \mu \sum_{i \in I_0} \phi'[g_i(x_\mu)] \nabla g_i(x_\mu) + \mu \sum_{i=1}^\ell \psi'[h_i(x_\mu)] \nabla h_i(x_\mu) + \sum_{i \in I_1} y_\mu \nabla g_i(x_\mu) + \sum_{i=\ell+1}^{\ell+L} w_\mu^i \nabla h_i(x_\mu) = 0. \quad (6)\)

令

\(u_{\mu i} = \begin{cases} \mu \phi'[g_i(x_\mu)] & \text{if } i \in I_0 \\ y_{\mu i} & \text{if } i \in I_1 \\ 0 & \text{if } i \notin I_0 \cup I_1 \end{cases} \quad (7a)\)

\( v_{\mu i} = \begin{cases} \mu \psi'[h_i(x_\mu)] & \text{for } i=1,...,\ell \\ w_{\mu i} & \text{for } i=\ell+1,...,\ell+L. \end{cases} \quad (7b) \)

注意，根据假设 2 和等式 (3)，对于 \(i=m+1,...,m+M\) 有 \(u_{\mu i} \ge 0\)。由于 \(\{x_\mu\} \to \bar{x}\) 且 (7) 中的所有函数都是连续的，则在 \(\bar{x}\) 处的拉格朗日乘数 \(\bar{u}\) 和 \(\bar{v}\) 可以通过极限如下获取：

\( \bar{u}_i = \lim_{\mu \to \infty} u_{\mu i} \text{ for } i=1,...,m+M, \quad \bar{v}_i = \lim_{\mu \to \infty} v_{\mu i} \text{ for } i=1,...,\ell+L. \)

## 9.13 首先，注意根据 \( F_E(x) \) 的定义，我们需要证明 \(\bar{x}\) 是以下问题的一个局部最小化器，该问题记为 EPP，它等价于最小化 \( F_E(x) \)：

**EPP:** 最小化 \( f(x) + \mu \left( \sum_{i=1}^m y_i + \sum_{i=1}^\ell z_i \right) \)
受约束于
\( y_i \ge g_i(x) \text{ for } i=1,...,m \)
\( z_i \ge h_i(x) \text{ and } z_i \ge -h_i(x) \text{ for } i=1,...,\ell \)
\( y_i \ge 0 \text{ for } i=1,...,m. \)

我们将证明，在问题假设下，解 \(\bar{x}\) 满足问题 EPP 局部最小化器的二阶充分条件，如定理 4.4.2 所给出。

为此，注意到 \( g_i(\bar{x}) \le 0, \forall i=1,...,m, \) 且 \( h_i(\bar{x}) = 0, \forall i=1,...,\ell, \) 因为 \(\bar{x}\) 是原始问题 P 的可行解，我们首先证明如果

\( \bar{y}_i = \max\{0, g_i(\bar{x})\} = 0 \text{ for } i=1,...,m \quad \bar{z}_i = \max\{h_i(\bar{x}), -h_i(\bar{x})\} = 0 \text{ for } i=1,...,\ell, \)

那么 \((\bar{x}, \bar{y}, \bar{z})\) 是问题 EPP 的一个 KKT 点。

注意，\((\bar{x}, \bar{y}, \bar{z})\) 是 EPP 的 KKT 点，当且仅当存在与各自约束 \(g_i(x) - y_i \le 0\)、\(-y_i \le 0\)、\(h_i(x) - z_i \le 0\) 和 \(-h_i(x) - z_i \le 0\) 相关的标量 \(u_i^+\)、\(u_i^-\)、\(v_i^+\) 和 \(v_i^-\)，使得

```
\(\nabla f(\bar{x}) + \sum_{i=1}^m u_i^+ \nabla g_i(\bar{x}) + \sum_{i=1}^\ell (v_i^+ - v_i^-) \nabla h_i(\bar{x}) = 0\)
\(\mu - u_i^+ - u_i^- = 0 \text{ for } i = 1,...,m\)
\(\mu - v_i^+ - v_i^- = 0 \text{ for } i = 1,...,\ell\)
\(u_i^+ \ge 0 \text{ and } u_i^- \ge 0 \text{ for } i = 1,...,m\)
\(v_i^+ \ge 0 \text{ and } v_i^- \ge 0 \text{ for } i = 1,...,\ell\)
\(u_i^+ = 0 \text{ for } i \in I\)
```

其中 \(I = \{i \in \{1,...,m\} : g_i(\bar{x}) = 0\}\)，并且注意，问题 EPP 在 \((\bar{x}, \bar{y}, \bar{z})\) 处不活跃的唯一约束是不等式 \(0 = y_i \ge g_i(x)\) 对 \(i \notin I\)（即，对于 \(g_i(\bar{x}) < 0\) 的情况）。令 \(\mu \ge \max\{|\bar{u}_i|, i \in I, |\bar{v}_i|, i = 1,...,\ell\}\)，其中 \(\bar{u}_i, i = 1,...,m\)，和 \(\bar{v}_i, i = 1,...,\ell\)，是问题 P 对应于 \(\bar{x}\) 的拉格朗日乘数。接下来，令

```
\(\bar{u}_i^+ = \bar{u}_i^- \text{ if } i \in I \text{ and } \bar{u}_i^+ = 0 \text{ if } i \notin I\)
\(\bar{u}_i^- = \mu - \bar{u}_i^+ \text{ for } i = 1,...,m\)
\(\bar{v}_i^+ = \frac{1}{2}(\mu + \bar{v}_i) \text{ for } i = 1,...,\ell\)
\(\bar{v}_i^- = \frac{1}{2}(\mu - \bar{v}_i) \text{ for } i = 1,...,\ell\)
```

可以轻松验证 \(\bar{u}_i^+, \bar{u}_i^-, \bar{v}_i^+\) 和 \(\bar{v}_i^-\) 满足 KKT 系统 (1)。因此，\((\bar{x}, \bar{y}, \bar{z})\) 是问题 EPP 的一个 KKT 点。

接下来，我们需要证明问题 EPP 的受限拉格朗日函数的黑塞矩阵在下面定义的锥 \(C_\mu\) 上是正定的。为了记号简洁且不失一般性，我们考虑 \(\mu \ge \max\{|\bar{u}_i|, i \in I, |\bar{v}_i|, i = 1,...,\ell\}\)。在这种情况下，the



拉格朗日乘数 $\overline{u}^-$, $v^+$, 和 $\overline{v}^-$ 都取正值。现在，考虑以下集合：

$I^+ = \{i \in I : \overline{u}_i^- > 0\} \text{ and } I^0 = \{i \in I : \overline{u}_i^- = 0\},$

and notice that $\overline{u}_i^- > 0$ only if $i \in I^+$ and is zero otherwise.

The cone $C_\mu$ for Problem EPP as per Theorem 4.4.2 is the cone of all nonzero vectors $[d_x^T \ d_y^T \ d_z^T]$ such that

$\nabla g_i(\overline{x})^T d_x - e_i^T d_y = 0 \quad \text{for } i \in I^+,$
$-e_i^T d_y = 0 \quad \text{for } i = 1, ..., m,$
$\nabla h_i(\overline{x})^T d_x - e_i^T d_z = 0 \quad \text{for } i = 1, ..., \ell,$
$-\nabla h_i(\overline{x})^T d_x - e_i^T d_z = 0 \quad \text{for } i = 1, ..., \ell,$
$\nabla g_i(\overline{x})^T d_x - e_i^T d_y \le 0 \quad \text{for } i \in I^0,$

where $e_i$ is the $i$th unit vector. Since $e_i^T d_y = 0$ for $i = 1, ..., m$, we necessarily obtain $d_y = 0$, and furthermore, the last and the first of the above conditions reduce to $\nabla g_i(\overline{x})^T d_x = 0$ for $i \in I^+$ and $\nabla g_i(\overline{x})^T d_x \le 0$ for $i \in I^0$, respectively. Moreover, the third and fourth conditions yield $d_z = 0$ (upon summing these), and $\nabla h_i(\overline{x})^T d_x = 0$ for $i = 1, ..., \ell$. Hence, the cone $C_\mu$ is the cone of all nonzero vectors $[d^T \ 0^T \ 0^T]$ such that

$\nabla g_i(\overline{x})^T d = 0 \text{ for } i \in I^+, \nabla g_i(\overline{x})^T d \le 0 \text{ for } i \in I^0, \text{ and } \nabla h_i(\overline{x})^T d = 0 \text{ for } i = 1, ..., \ell.$

Next, consider the Hessian matrix of the restricted Lagrange function $L(x, y, z)$ for Problem EPP, where by (4.25), we have

$L(x, y, z) = f(x) + \mu (\sum_{i=1}^m y_i + \sum_{i=1}^\ell z_i) + \sum_{i \in I} \overline{u}_i^- (g_i(x) - y_i) - \sum_{i=1}^m \overline{u}_i^- y_i +\sum_{i=1}^{\ell} \overline{v}_i^+ (h_i(x) - z_i) - \sum_{i=1}^{\ell} \overline{v}_i^- (h_i(x) + z_i).$

Therefore, the Hessian matrix $\nabla^2 L(\overline{x}, \overline{y}, \overline{z})$ of $L(x, y, z)$ evaluated at $(\overline{x}, \overline{y}, \overline{z})$ is given by

$\nabla^2 L(\overline{x}, \overline{y}, \overline{z}) = \begin{bmatrix} L_1 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix}.$

where $L_1 = \nabla^2 f(\overline{x}) + \sum_{i \in I} \overline{u}_i \nabla^2 g_i(\overline{x}) + \sum_{i=1}^{\ell} (\overline{v}_i^+ - \overline{v}_i^-) \nabla^2 h_i(\overline{x})$, and the remaining blocks are zero matrices of appropriate sizes.

Now, consider the quadratic form

$[d_x^T \quad d_y^T \quad d_z^T] \nabla^2 L(\overline{x}, \overline{y}, \overline{z}) [d_x^T \quad d_y^T \quad d_z^T]^T.$

Due to the structure of $\nabla^2 L(\overline{x}, \overline{y}, \overline{z})$ we obtain

$[d_x^T \quad d_y^T \quad d_z^T] \nabla^2 L(\overline{x}, \overline{y}, \overline{z}) [d_x^T \quad d_y^T \quad d_z^T]^T = d_x^T L_1 d_x$
$= d_x^T [\nabla^2 f(\overline{x}) + \sum_{i \in I} \overline{u}_i \nabla^2 g_i(\overline{x}) + \sum_{i=1}^{\ell} (\overline{v}_i^+ - \overline{v}_i^-) \nabla^2 h_i(\overline{x})] d_x$
$= d_x^T [\nabla^2 f(\overline{x}) + \sum_{i \in I} \overline{u}_i \nabla^2 g_i(\overline{x}) + \sum_{i=1}^{\ell} \overline{v}_i \nabla^2 h_i(\overline{x})] d_x = d^T \nabla^2 L(\overline{x}) d,$

where $L(x)$ is the restricted Lagrange function for Problem P, and $d \equiv d_x$. But the quadratic form $d^T \nabla^2 L(\overline{x}) d$ is known to be positive for all nonzero vectors $d$ such that $\nabla g_i(\overline{x})^T d = 0$ for $i \in I^+$, $\nabla g_i(\overline{x})^T d \le 0$ for $i \in I^0$, and $\nabla h_i(\overline{x})^T d = 0$ for $i = 1, \dots, \ell$, since $\overline{x}$ satisfies the second-order sufficient conditions for Problem P as given in Theorem 4.4.2. By Equation (2), we can thus assert that the Hessian of the restricted Lagrange function $L(x, y, z)$ at $(\overline{x}, \overline{y}, \overline{z})$ for Problem EPP is positive definite on the cone $C_\mu$. Therefore, $(\overline{x}, \overline{y}, \overline{z})$ satisfies the conditions of Theorem 4.4.2 for the Problem EPP, and hence is a strict local minimizer for this problem. This means that \(\bar{x}\) is a local minimizer of the function \(F_{E_i^-}\), which completes the proof. \(\square\)

## 9.14

As in Equation (9.26), let

\(F_{ALAG}(x, u, v) = f(x) + \mu \sum_{i=1}^m \max\{g_i(x) + \frac{u_i}{2\mu}, 0\} - \sum_{i=1}^m \frac{u_i^2}{4\mu} + \sum_{i=1}^\ell v_i h_i(x) + \mu \sum_{i=1}^\ell h_i^2(x).\)

By assumption, \(x_k\) minimizes \(F_{ALAG}(\bar{x}, \bar{u}, \bar{v})\), where \(\bar{u}\) and \(\bar{v}\) are given vectors, so that \(\nabla_x F_{ALAG}(x_k, \bar{u}, \bar{v}) = 0\). This means that

\(\nabla f(x_k) + 2\mu \sum_{i=1}^m \max\{g_i(x_k) + \frac{u_i}{2\mu}, 0\} \nabla g_i(x_k) + \sum_{i=1}^\ell \bar{v}_i \nabla h_i(x_k) + 2\mu \sum_{i=1}^\ell h_i(x_k) \nabla h_i(x_k) = 0,\)

or equivalently,

\(\nabla f(x_k) + 2\mu \sum_{i=1}^m \max\{g_i(x_k) + \frac{u_i}{2\mu}, 0\} \nabla g_i(x_k) + \sum_{i=1}^\ell (\bar{v}_i + 2\mu h_i(x_k)) \nabla h_i(x_k) = 0.\) (1)

If \(L(x, u, v) = f(x) + \sum_{i=1}^m u_i g_i(x) + \sum_{i=1}^\ell v_i h_i(x)\), then

\(\nabla_x L(x_k, \bar{u}_{new}, \bar{v}_{new}) = \nabla f(x_k) + \sum_{i=1}^m (\bar{u}_{new})_i \nabla g_i(x_k) + \sum_{i=1}^\ell (\bar{v}_{new})_i \nabla h_i(x_k).\)

The requirement that \(\nabla_x L(x_k, \bar{u}_{new}, \bar{v}_{new}) = 0\) together with Equation (1) (known to hold), yields the following expressions for \(\bar{u}_{new}\) and \(\bar{v}_{new}\) :

\((\bar{u}_{new})_i = 2\mu \max\{g_i(x_k) + \frac{\bar{u}_i}{2\mu}, 0\} \text{ for } i = 1, ..., m,\) (2)

\((\bar{v}_{new})_i = \bar{v}_i + 2\mu h_i(x_k) \text{ for } i = 1, ..., \ell.\) (3)

By taking the factor $2\mu$ within the maximand in (2) and factoring out $\bar{u}_i^-$, we get

\((\bar{u}_{new})_i = \bar{u}_i^- + \max\{2\mu g_i^-(x_k), -\bar{u}_i^-\}\) for \(i=1,...,m\). (4)

Equations (4) and (3) show that \(\bar{u}_{new}^-\) and \(\bar{v}_{new}^-\) are given by Equations (9.27) and (9.19), respectively. \(\square\)

## 9.16

We are given that \(\bar{x}\) is a KKT point for P, and that \(\bar{u}\) and \(\bar{v}\) are the corresponding Lagrange multipliers. Therefore,

\(\nabla f(\bar{x}) + \sum_{i=1}^m \bar{u}_i \nabla g_i(\bar{x}) + \sum_{i=1}^\ell \bar{v}_i \nabla h_i(\bar{x}) = 0\)
\(g_i(\bar{x}) \le 0\) for \(i=1,...,m\)
\(h_i(\bar{x}) = 0\) for \(i=1,...,\ell\)
\(\bar{u}_i g_i(\bar{x}) = 0\) and \(\bar{u}_i \ge 0\) for \(i=1,...,m\).

We are also given that the second-order sufficiency conditions and strict complementarity hold at \((\bar{x}, \bar{u}, \bar{v})\) (so that \(I^* = I\) in Theorem 4.4.2). Thus, we have

\(d^T \nabla^2 L(\bar{x}) d > 0\) for all \(d \in C = \{d \neq 0 : \nabla g_i(\bar{x})^T d = 0\) for \(i \in I\),
\(\nabla h_i(\bar{x})^T d = 0\) for \(i=1,...,\ell\}\).

The KKT conditions for Problem P' are:

\(\nabla f(x) + \sum_{i=1}^m u_i \nabla g_i(x) + \sum_{i=1}^\ell v_i \nabla h_i(x) = 0\)
\(2s_i u_i = 0\) for \(i=1,...,m\)
\(g_i(x) + s_i^2 = 0\) for \(i=1,...,m\)
\(h_i(x) = 0\) for \(i=1,...,\ell\).

Readily, if \((\bar{x}, \bar{u}, \bar{\tau})\) is a KKT point for P, then \((\bar{x}, \bar{s}, \bar{u}, \bar{\tau})\), where \(\bar{\tau}_i^2 = -g_i(\bar{x}), i=1,...,m\), is a KKT point for P'. The Hessian of the restricted Lagrangian function for Problem P' at \((\bar{x}, \bar{\tau})\) is given by

\(H(\bar{x}, \bar{s}) = \begin{bmatrix} \nabla^2 L(\bar{x}) & 0 \\ 0 & D \end{bmatrix},\)

where \(D\) is a diagonal matrix with \(2\bar{\tau}_i, i=1,...,m\), along the diagonal.

We need to show that the quadratic form \([d_x^T \ d_s^T] H \begin{bmatrix} d_x \\ d_s \end{bmatrix}\) is positive definite on the cone

\(C' = \left\{ \begin{bmatrix} d_x \\ d_s \end{bmatrix} \neq \begin{bmatrix} 0 \\ 0 \end{bmatrix} : \begin{array}{l} \nabla g_i(\bar{x})^T d_x + 2\bar{\tau}_i d_{si} = 0 \text{ for } i=1,...,m, \\ \nabla h_i(\bar{x})^T d_x = 0 \text{ for } i=1,...,\ell. \end{array} \right.\)

Note that by the strict complementarity condition and the definition of s, we have \(\bar{\tau}_i = 0\) and \(\bar{u}_i > 0\) for each \(i \in I\). Also, \(\bar{u}_i = 0\) and \(\bar{\tau}_i > 0\) for \(i \notin I\). Therefore,

\([d_x^T \ d_s^T] H \begin{bmatrix} d_x \\ d_s \end{bmatrix} = d_x^T \nabla^2 L(\bar{x}) d_x + 2 \sum_{i=1}^m d_{si}^2 \bar{\tau}_i = d_x^T \nabla^2 L(\bar{x}) d_x + 2 \sum_{i \notin I} d_{si}^2 \bar{\tau}_i, \quad (1)\)

and the system

\(\nabla g_i(\bar{x})^T d_x + 2\bar{\tau}_i d_{si} = 0 \text{ for } i=1,...,m, \quad (2)\)

is equivalent to

\(\nabla g_i(\bar{x})^T d_x = 0 \text{ for } i \in I, \quad (3a)\)

\(\nabla g_i(\bar{x})^T d_x + 2\bar{\tau}_i d_{si} = 0 \text{ for } i \notin I. \quad (3b)\)





因此，对于任何 \(\begin{bmatrix} d \\ d_x \end{bmatrix} \in C'\)，根据 (2) 和 (3)，若 \(d_x \neq 0\)，则 \(d_x \in C\)，这意味着在 (1) 中 \(d_x^T \nabla^2 L(\bar{x}) d_x > 0\) 且 \(2 \sum_{i \notin I} d_{s_i}^T \bar{v}_i \ge 0\)。另一方面，若 \(d_x = 0\)，则由 (2) 可知对于 \(i \notin I\) 有 \(d_{s_i} = 0\)（因为当 \(i \notin I\) 时 \(\bar{v}_i > 0\)），并且由于 \(d \neq 0\)，故 \((d_{s_i}, i \in I) \neq 0\)。因此，在这种情况下，在 (1) 中 \(2 \sum_{i \in I} d_{s_i}^T \bar{v}_i > 0\) 且 \(d_x^T \nabla^2 L(\bar{x}) d_x = 0\)。因此，无论哪种情况，(1) 中的表达式均为正值。故 \(H(\bar{x}, \bar{s})\) 在锥 \(C'\) 上正定，从而完成证明。

若严格互补条件不成立，则我们只能断言 \(H(\bar{x}, \bar{s})\) 在锥 \(C'\) 上半正定，因为可能存在 \(\begin{bmatrix} d \\ d_x \end{bmatrix} \in C'\) 使得 \(d_x = 0, d \neq 0\)，但 (1) 的右侧却等于零。

## 9.19 对应的障碍问题如下：

最小化 \(f(x) + \mu \sum_{i=1}^m \phi[g_i(x)]\)
受约束 \(g_i(x) < 0\) 对 \(i = 1, ..., m\)，
\(g_i(x) \le 0\) 对 \(i = m+1, ..., m+M\)，
\(h_i(x) = 0\) 对 \(i = 1, ..., \ell\)。

我们根据第 9.4 节做如下假设：

- 1. 函数 \(\phi\) 满足 (9.28) 且连续可微。
- 2. 函数 \(f, g_i\)（\(i = 1, ..., m+M\)）以及 \(h_i(x)\)（\(i = 1, ..., \ell\)）均连续可微。
- 3. 引理 9.4.2 和定理 9.4.3 的假设成立，其中
  \(X \equiv \{x : g_i(x) \le 0, i = m+1, ..., m+M, h_i(x) = 0, i = 1, ..., \ell\}\)。
- 4. 问题
  \(\min \{f(x) : g_i(x) \le 0, i = 1, ..., m+M, h_i(x) = 0, i = 1, ..., \ell\}\)
  的最优解 \(\bar{x}\) 作为序列 \(\{x_\mu\}\) 的聚点而得到，是一个正则点。

为简化起见，且不失一般性，考虑 \(\{x_\mu\}\) 本身收敛到 \(\overline{x}\) 的情况。定义如下两个集合 \(I_0\) 和 \(I_1\)：

\( I_0 = \{i \in \{1, ..., m\} : g_i(\overline{x}) = 0\} \)
\( I_1 = \{i \in \{m+1, ..., m+M\} : g_i(\overline{x}) = 0\} \)。

由于 \(\overline{x}\) 是正则点，存在唯一的拉格朗日乘数 \(\overline{u}_i\)（\(i = 1, ..., m+M\)）和 \(\overline{v}_i\)（\(i = 1, ..., \ell\)），使得

\(\nabla f(\overline{x}) + \sum_{i=1}^m \overline{u}_i \nabla g_i(\overline{x}) + \sum_{i=m+1}^{m+M} \overline{u}_i \nabla g_i(\overline{x}) + \sum_{i=1}^\ell \overline{v}_i \nabla h_i(\overline{x}) = 0 \quad (1)\)
\(\overline{u}_i \ge 0\) 对 \(i = 1, ..., m+M\)
\(\overline{u}_i = 0\) 对 \(i \notin I_0 \cup I_1\)。

根据假设，\(x_\mu\) 求解障碍问题，因此对于每个 \(\mu > 0\)，存在拉格朗日乘数 \(y_{\mu i}\)（\(i = m+1, ..., m+M\)）和 \(w_{\mu i}\)（\(i = 1, ..., \ell\)），使得

\(\nabla f(x_\mu) + \mu \sum_{i=1}^m \phi'(g_i(x_\mu)) \nabla g_i(x_\mu)\)
\(+ \sum_{i=m+1}^{m+M} y_{\mu i} \nabla g_i(x_\mu) + \sum_{i=1}^\ell w_{\mu i} \nabla h_i(x_\mu) = 0, \quad (2)\)
\(y_{\mu i} \ge 0\) 对 \(i = m+1, ..., m+M\)，
\(y_{\mu i} g_i(x_\mu) = 0\) 对 \(i = m+1, ..., m+M\)。

我们进一步假设，\(\{y_{\mu i}\}\)（\(i = m+1, ..., m+M\)）和 \(\{w_{\mu i}\}\)（\(i = 1, ..., \ell\)）包含在一个紧集中，因此存在收敛子序列。不失一般性，假设 \(\{y_{\mu i}\} \to y_i\) 对 \(i = m+1, ..., m+M\)，且 \(\{w_{\mu i}\} \to w_i\) 对 \(i = 1, ..., \ell\)。

根据上述假设，由于 \(x_\mu \to \overline{x}\) 当 \(\mu \to 0^+\)，我们得到

\(\nabla f(x_\mu) \to \nabla f(\bar{x})\)，
\(\nabla g_i(x_\mu) \to \nabla g_i(\bar{x})\) 对 \(i = 1, ..., m + M\)，
\(\nabla h_i(x_\mu) \to \nabla h_i(\bar{x})\) 对 \(i = 1, ..., \ell\)，
\(\mu \phi'[g_i(x_\mu)] \to\) 某个 \(y_i\) 对 \(i = 1, ..., m\)，其中若 \(i \notin I_0\) 则 \(y_i = 0\)
\(\{y_\mu^i\} \to y_i \ge 0\) 对 \(i = m + 1, ..., m + M\)，其中若 \(i \notin I_1\) 则 \(y_i = 0\)。
\(\{w_\mu^i\} \to w_i\) 对 \(i = 1, ..., \ell\)。

特别是，当 \(\mu \to 0^+\) 时，从 (2) 的极限得到

\(\nabla f(\bar{x}) + \sum_{i=1}^{m+M} y_i \nabla g_i(\bar{x}) + \sum_{i=1}^\ell w_i \nabla h_i(\bar{x}) = 0, \quad (3)\)

其中 \(y_i = 0\) 对 \(i \notin I_0 \cup I_1\)。由于 \(\bar{x}\) 是正则点，根据满足方程 (1) 的乘数的唯一性，由 (1) 和 (3) 可知，唯一的拉格朗日乘数 \(\bar{u}_i\)（\(i = 1, ..., m + M\)）和 \(\bar{v}_i\)（\(i = 1, ..., \ell\)）分别可作为 \(\{y_\mu^i\}\) 和 \(\{w_\mu^i\}\) 的极限得到。即

\(\bar{u}_i = y_i = \lim_{\mu \to 0^+} \mu \phi'[g_i(x_\mu)]\) 对 \(i = 1, ..., m\)，
\(\bar{u}_i = y_i = \lim_{\mu \to 0^+} y_\mu^i\) 对 \(i = m + 1, ..., m + M\)，
\(\bar{v}_i = \lim_{\mu \to 0^+} w_\mu^i\) 对 \(i = 1, ..., \ell\)。

## 9.32 对于例 9.5.1 中的问题，其中 \(A = [1 \ 2]\) 且 \(b = 2\)，利用方程 (9.43)，我们得到方向向量 \(d_v, d_u\) 和 \(d_x\) 在 \(\bar{u}, \bar{v}\) 和 \(\bar{x}\) 处的如下闭式表达式：

\(d_v = \frac{2\bar{u}_1 \bar{u}_2 - \hat{\mu}(2\bar{u}_1 + \bar{u}_2)}{\bar{x}_1 \bar{u}_2 + 4\bar{x}_2 \bar{u}_1} \quad (1a)\)

\(d_u = - \begin{bmatrix} 1 \\ 2 \end{bmatrix} d_v \quad (1b)\)

\(d_x = \begin{bmatrix} \frac{\hat{\mu} - \bar{x}_1 \bar{u}_1 + \bar{x}_1 d_v}{\bar{u}_1}, \frac{\hat{\mu} - \bar{x}_2 \bar{u}_2 + 2\bar{x}_2 d_v}{\bar{u}_2} \end{bmatrix}^T \quad (1c)\)

### 第 1 次迭代：（\(d_v, d_u\) 和 \(d_x\) 按例 9.5.1 计算）：

\(\mu_1 = \beta \mu_0 = 0.6689001\) \(x_1 = \hat{x} = [0.17484, 0.9125797]^T, u_1 = \hat{u} = [3.8629302, 0.7258604]^T, v_1 = \hat{v} = -0.8629302.\) 对偶间隙等于 \(2\mu_1 = 1.3378002.\)

### 第 2 次迭代：

\(\mu_2 = \beta \mu_1 = 0.5033558\)

利用方程 (1)，得到

\(d_v = 0.0951426, d_u = \begin{bmatrix} -0.0951426 \\ -0.1902852 \end{bmatrix}, \text{且 } d_x = \begin{bmatrix} -0.0402296 \\ 0.0201151 \end{bmatrix}.\)

这给出

\(x_2 = [0.1346104, 0.9326948]^T\)

\(u_2 = [3.7677876, 0.5355752]^T \text{ 且}\)

\(v_2 = -0.7677876.\)

注意，对偶间隙现在由

\([3, -1]^T x_2 - 2v_2 = 2\mu_2 = 1.0067116.\)

给出。

迭代现在可以继续，直到对偶间隙足够小。（当 \(\varepsilon = 0.001\) 时，再进行 25 次迭代后，即在得到 \(x_{27}\) 后，对偶间隙将等于 0.0008233 < \(\varepsilon = 0.001\)。）

10.3 a. 令 \(S = \{x : Ax = b, x \ge 0\}\)。给定 \(\bar{x} \in S\)，令 \(I = \{j : \bar{x}_j = 0\}\)。则 \(\bar{x}\) 处的可行方向集合由 \(D = \{d : Ad = 0, d_j \ge 0 \text{ 对 } j \in I\}\) 给出。

b. 令 \(S = \{x : Ax \le b, Qx = q, x \ge 0\}\)。给定 \(\bar{x} \in S\)，令 \(I_1 = \{i : A_i \bar{x} = b_i\}\)，且 \(I_2 = \{j : \bar{x}_j = 0\}\)，其中 \(A_i x \le b_i\)（\(i = 1, ..., m\)）表示 \(Ax \le b\) 的各行。则 \(\bar{x}\) 处的可行方向集合由 \(D = \{d : A_i d \le 0, \forall i \in I_1; Qd = 0; d_j \ge 0, \forall j \in I_2\}\) 给出。

c. 令 \(S = \{x : Ax \ge b, x \ge 0\}\)。给定 \(\bar{x} \in S\)，并沿用上述 (b) 部分的相同记号，令 \(I_1 = \{i : A_i \bar{x} = b_i\}\) 和 \(I_2 = \{j : \bar{x}_j = 0\}\)。则 \(\bar{x}\) 处的可行方向集合由 \(D = \{d : A_i d \ge 0, \forall i \in I_1; d_j \ge 0, \forall j \in I_2\}\) 给出。

10.4 a. 在这种情况下，方向寻找问题分解为 \(n\) 个（独立的）线性一维问题，每个 \(d_j\) 对应一个问题，在第 \(j\) 个问题中，函数 \(\nabla_j d_j\) 在区间上被最小化

- \([-1, 1]\) 若 \(a_j < x_j < b_j\)
- \([0, 1]\) 若 \(x_j = a_j\)
- \([-1, 0]\) 若 \(x_j = b_j\)

因此，最优解由以下给出：
\(d_j = -1\) 若 \(\nabla_j \ge 0\) 且 \(x_j > a_j\)
\(d_j = 1\) 若 \(\nabla_j < 0\) 且 \(x_j < b_j\)



$d_j = 0 \quad \text{otherwise.}$

### b.
假设存在至少一个 $j$ 使得 $\nabla_j \neq 0$（否则 $d=0$ 是最优的）。方向寻找问题如下：

最小化 $\sum_{j=1}^n \nabla_j d_j$
受约束于
$d_j \le 0$ 对于满足 $x_j = b_j$ 的 $j$ (1)
$d_j \ge 0$ 对于满足 $x_j = a_j$ 的 $j$ (2)
$\sum_{j=1}^n d_j^2 \le 1$. (3)

可以轻松验证，向量 $d^* \equiv [d_j^*, j=1,...,n]$，其中

$d_j^* = \begin{cases} -\nabla_j / \left( \sum_{j \in I} \nabla_j^2 \right)^{1/2} & \text{if } j \in I \\ 0 & \text{if } j \notin I, \end{cases}$

且其中 $I = \{j : x_j > a_j \text{ and } \nabla_j \ge 0, \text{ or } x_j < b_j \text{ and } \nabla_j < 0\}$ 是该问题的一个可行解。为了证明 $d^*$ 是最优解，我们首先展示向量 $d^*$ 是该问题的一个 KKT 点。为此，令 $u_j$ 对于满足 $x_j = b_j$ 或 $x_j = a_j$ 的 $j$，以及 $w$ 分别表示与约束 (1) - (3) 相关的拉格朗日乘数。除了已验证的原始可行性限制外，KKT 系统如下：

- $\nabla_j + u_j + 2wd_j = 0$ 对于满足 $x_j = b_j$ 的 $j$
- $\nabla_j - u_j + 2wd_j = 0$ 对于满足 $x_j = a_j$ 的 $j$
- $\nabla_j + 2wd_j = 0$ 对于满足 $a_j < x_j < b_j$ 的 $j$
- $u_j d_j = 0$ 且 $u_j \ge 0$ 对于所有满足 $x_j = a_j$ 或 $x_j = b_j$ 的 $j$
- $w \left( \sum_{j=1}^n d_j^2 - 1 \right) = 0, w \ge 0.$

可以轻松验证，如果 $d_j = d^*_j, j=1,...,n$，则

- $u_j = 0$ 如果 $j \in I$
- $u_j = -\nabla_j$ 如果 $j \notin I$ 且 $\nabla_j < 0$
- $u_j = \nabla_j$ 如果 $j \notin I$ 且 $\nabla_j \ge 0$
- $w = \frac{1}{2} \left( \sum_{j \in I} \nabla_j^2 \right)^{1/2}$

满足该问题的 KKT 系统。因此，$d^*$ 是方向寻找问题的一个 KKT 点。此外，该问题的目标函数是线性的，所有约束函数都是凸的。因此，根据定理 4.3.8，我们可以断言 $d^*$ 是一个最优解。 $\square$

### c.
注意 $\nabla f(x) = \begin{bmatrix} 6x_1 - 2x_2 - 4 \\ -2x_1 + 8x_2 - 3 \end{bmatrix}$，且黑塞矩阵为 $H = \begin{bmatrix} 6 & -2 \\ -2 & 8 \end{bmatrix}$，它是正定的。因此，$f$ 是严格凸的。在下面的计算中，为了记号方便，所有向量均作为行向量给出。部分 (a) 的方法产生以下结果：

### 第 1 次迭代。
$x^1 = [-2 \quad -3], \nabla f(x^1) = [-10 \quad -23], f(x^1) = 53$
$d^1 = [1 \quad 1], \lambda_1 = \min\{\frac{33}{10}, 2\} = 2.$

### 第 2 次迭代。
$x^2 = [0 \quad -1], \nabla f(x^2) = [-2 \quad -11], f(x^2) = 7$
$d^2 = [0 \quad 1], \lambda_2 = \min\{\frac{11}{8}, 2\} = 11/8.$

### 第 3 次迭代。
$x^3 = [0 \quad 3/8], \nabla f(x^3) = [-19/4 \quad 0], f(x^3) = -9/16,$
$d^3 = [0 \quad -1].$

$\nabla f(x^3)$ 与 $d^3$ 的内积为零，因此我们停止。向量 $[0 \quad 3/8]$ 是该问题的一个 KKT 点。由于定理 4.3.8 的假设成立，我们可以得出这是一个最优解。

部分 (b) 的方法产生以下结果：

### 第 1 次迭代。
$x^1 = [-2 \quad -3], \ \nabla f(x^1) = [-10 \quad -23], \ f(x^1) = 53, \ I = \{1, 2\}$
$d^1 = \frac{1}{\sqrt{629}}[10 \quad 23], \ \lambda_1 = \min(\frac{629\sqrt{629}}{3912}, \ 2) = 2.$

### 第 2 次迭代。
$x^2 = [0 \quad -1], \ \nabla f(x^2) = [-2 \quad -11], \ f(x^2) = 7, \ I = \{2\}$
$d^2 = [0 \quad 1], \ \lambda_2 = \min(\frac{11}{8}, \ 2) = 11/8.$

### 第 3 次迭代。
$x^3 = [0 \quad 3/8], \ \nabla f(x^3) = [-19/4 \quad 0], \ f(x^3) = -9/16, \ I = \{2\}$
$d^3 = [0 \quad 0].$

因此，如上所述，我们以 $[0 \quad 3/8]$ 作为最优解终止。注意，对于这个问题，两种方法碰巧产生了相同的迭代序列。

### d.
考虑在部分 (c) 给出的矩形上最小化函数 $f(x_1, x_2) = x_1 - 2x_2$ 的问题。因此，$\nabla f(x) = [1 \quad -2]$。令 $x^k = [0 \quad 1-1/k], \ k=1,2,...$。对于每个迭代 $x^k$，部分 (a) 定义的方向寻找映射 $D(x)$ 给出 $D(x^k) = d^k = [-1 \quad -1]$。因此，我们有 $\{x^k, d^k\} \to (\bar{x}, \bar{d})$，其中 $\bar{x} = [0 \quad 1]$ 且 $\bar{d} = [-1 \quad -1]$。然而，$D(\bar{x}) = [-1 \quad 0] \neq [-1 \quad -1]$。这意味着 $D(x)$ 在 $\bar{x}$ 处不是闭合的。

对于部分 (b) 描述的方向寻找映射 $D(x)$，使用此相同示例我们得到

$D(x^k) = d^k = \frac{1}{\sqrt{5}}[-1 \quad 2], \{x^k, d^k\} \to (\bar{x}, \bar{d}), \text{ where } \bar{x} = [0 \quad 1]$

且 $\bar{d} = \frac{1}{\sqrt{5}}[-1 \quad 2]$，但 $D(\bar{x}) = [-1 \quad 0] \neq \bar{d}$。因此，在这种情况下，方向寻找映射同样不是闭合的。

- c. 例如，对于部分 (b)，参见示例 10.2.3 中给出的反例。

## 10.9
令 P 表示原始问题，令 DF 表示给定的方向寻找问题。首先，注意 $d=0$ 且目标值等于零是问题 DF 的一个可行解，且问题 DF 的可行域是有界的，因为 $\|d\|_\infty \le 1$。因此，问题 DF 有一个非正最优目标值的最优解。此外，$d$ 是 $x$ 处的一个改进可行方向，当且仅当

$\nabla f(x)^t d < 0 \text{ and } \nabla g_i(x)^t d \le 0, \forall i \in I, \quad (1)$

因为 $\nabla f(x)^t d < 0 \Rightarrow f(x + \lambda d) < f(x), \forall 0 \le \lambda \le \delta, \text{ for some } \delta > 0, \text{ by the differentiability of } f$，且因为对于每个 $i \in I$，我们有

$\nabla g_i(x)^t d \le 0 \Rightarrow g_i(x + \lambda d) \le g_i(x), \forall \lambda \ge 0,$

这是由 $g$ 在 $x$ 处的准凹性得出的。

因此，如果问题 DF（记为 $v^*$）的最优目标值为零，则在 $x$ 处不存在任何改进可行方向，因为否则，(1) 将有解，通过对 $d$ 进行缩放使得 $\|d\|_\infty \le 1$，将得到 DF 的一个目标值为负的可行解，从而与 $v^* = 0$ 矛盾。另一方面，如果 $v^* < 0$，则问题 DF 的最优解 $d^*$ 满足 (1)，从而产生一个改进可行方向。

## 10.12
a. 如果 $\hat{x}$ 是问题 $\min \{f(x) : g_i(x) \le 0, i = 1, ..., m\}$ 的一个 Fritz John 点，则存在一个向量 $(u_i, i \in I)$，其中 $I = \{i : g_i(\hat{x}) = 0\}$，以及一个标量 $u_0$，使得

$\nabla f(\hat{x})u_0 + \sum_{i \in I} u_i \nabla g_i(\hat{x}) = 0$
$u_0 \ge 0, u_i \ge 0$
$(u_0, u_i \text{ for } i \in I) \neq (0, 0).$

这意味着系统 $A'y = 0, y \ge 0, y \neq 0$ 有解，其中 $A'$ 的列为 $\nabla f(\hat{x})$ 和 $\nabla g_i(\hat{x}), i \in I$（这里 $y \equiv [u'_0, u'_i \text{ for } i \in I]'$）。因此，根据 Gordan 定理，系统 $Ad < 0$ 无解。即，不存在（非零）向量 $d$ 使得 $\nabla f(\hat{x})'d < 0$ 且 $\nabla g_i(\hat{x})'d < 0, i \in I$。这意味着以下问题的可行集没有 $z < 0$ 的点：

最小化 $z$
受约束于
$\nabla f(\hat{x})'d \le z$
$\nabla g_i(\hat{x})'d \le z \text{ 对于 } i \in I,$
$d_j \ge -1 \text{ 如果 } \frac{\partial f(\hat{x})}{\partial x_j} > 0$
$d_j \le 1 \text{ 如果 } \frac{\partial f(\hat{x})}{\partial x_j} < 0$

然而，$(\hat{z}, \hat{d}) = (0, 0)$ 是该问题的一个可行解，因此它必须是最优的。

类似的论证可以用来证明，如果 $(\hat{z}, \hat{d}) = (0, 0)$ 求解上述问题，则 $\hat{x}$ 是问题 $\min f(x) : g_i(x) \le 0, i = 1, \dots, m\}$ 的一个 Fritz John 点，注意对 $d_j$ 分量的限制仅用于在存在使得 $\nabla f(\hat{x})'d < 0$ 且 $\nabla g_i(\hat{x})'d < 0, \forall i \in I$ 的 $d$ 时从下方界定目标值。

- b. 根据问题的表述，我们有 $\hat{z} = \max\{\nabla f(\hat{x})'d, \nabla g_i(\hat{x})'d \text{ 对于 } i \in I\}$。由于 $\hat{z} < 0$，我们必然有 $\nabla f(\hat{x})'d < 0$。因此，$\hat{d}$ 是 $\hat{x}$ 处 $f(x)$ 的一个改进方向。此外，由于 $\nabla g_i(\hat{x})'d < 0, \forall i \in I$，存在 $\hat{\lambda} > 0$ 使得




$g_i(\hat{x} + \lambda \hat{d}) \le 0$ 对于任何 $\lambda \in (0, \hat{\lambda}), \forall i = 1, ..., m$ 成立，因此 $\hat{d}$ 也是 $\hat{x}$ 处的可行方向。这表明 $\hat{d}$ 是 $\hat{x}$ 处的改进可行方向。$\square$

- c. 我们同样可以选择任意 $k \in I$，并使用以下边界约束：

$d_j \ge -1 \text{ 如果 } \frac{\partial g_k(\hat{x})}{\partial x_j} > 0$

$d_j \le 1 \text{ 如果 } \frac{\partial g_k(\hat{x})}{\partial x_j} < 0.$

## 10.19 令 $Q(d; \bar{x}) = \nabla f(\bar{x})' + \frac{1}{2} d' H(\bar{x}) d$.

- a. 所需的二阶近似问题（QA）如下所示：

```
**QA:** Minimize $Q(d; \bar{x})$
subject to $Ad = 0$
$d_j \ge 0, \forall j \in J_0$
$-1 \le d_j \le 1, \forall j = 1, ..., n.$
```

令 $d^*$ 表示问题 QA 的一个最优解。

- b. 注意，问题 QA 涉及在非空多面体上最小化一个严格凸函数。因此，KKT 条件对最优性既是必要的也是充分的。如果 $d^* = 0$，则存在标量 $u_j \ge 0, j \in J_0$ 和向量 $v$，使得

$\nabla Q(0; \bar{x}) - \sum_{j \in J_0} u_j e_j + v = 0,$

其中 $e_j$ 是 $R^n$ 中的第 $j$ 个单位向量。

注意 $\nabla Q(d; \bar{x}) = \nabla f(\bar{x}) + H(\bar{x})d$，由此得出 $\nabla Q(0; \bar{x}) = \nabla f(\bar{x})$。因此，如果 $d^* = 0$ 求解了问题 QA，则存在标量 $u_j \ge 0, j \in J_0$ 和向量 $v$，使得
$\nabla f(\bar{x}) - \sum_{j \in J_0} u_j e_j + A'v = 0$。

这意味着 $\bar{x}$ 是原问题的一个 KKT 点。

- c. 假设 $d^* \neq 0$。那么问题 QA 的最优目标值为 $Q(d^*; \bar{x}) < 0$，因为 $d=0$ 是一个可行解。因此，由于 $\nabla f(\bar{x})'d^* + \frac{1}{2} d^{*'} H(\bar{x}) d^* < 0$ 且 $H(\bar{x})$ 是正定矩阵，我们必然有 $\nabla f(\bar{x})'d^* < 0$。因此，$d^*$ 是问题 P 在 $\bar{x}$ 处的改进可行方向，$d^*$ 的可行性直接来自问题 QA 约束的表述。

## 10.20 KKT 条件如下：

- $4x_1 - 2x_2 + 4x_1 u_1 + u_2 - u_3 = 4$
- $-2x_1 + 4x_2 - u_1 + 5u_2 - u_4 = 6$
- $u_1(2x_1^2 - x_2) = 0, u_2(x_1 + 5x_2 - 5) = 0$
- $u_3 x_1 = 0, u_4 x_2 = 0$
- $x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ 对于 } i = 1, 2, 3, 4.$

上述 KKT 系统具有以下唯一解：

- $\bar{x}_1 = (\sqrt{201} - 1)/20$
- $\bar{x}_2 = (101 - \sqrt{201})/100$
- $\bar{u}_1 = 0.82243058, \bar{u}_2 = 0.93345463, \text{ 且 } \bar{u}_3 = \bar{u}_4 = 0.$

根据定理 9.3.1，$\mu$ 的一个合适值是任何满足 $\mu \ge 0.93345463$ 的实数。目标函数 $f(x)$ 的黑塞矩阵 $H$ 由 $H = \begin{bmatrix} 4 & -2 \\ -2 & 4 \end{bmatrix}$ 给出。其特征值为 $\lambda_1 = 6$ 和 $\lambda_2 = 2$。向量 $[-1\ 1]^T$ 和 $[1\ 1]^T$ 分别是对应于 $\lambda_1$ 和 $\lambda_2$ 的特征向量。$f(x)$ 的无约束最小值可以通过求解系统 $\nabla f(x) = 0$ 找到，其结果为

$4x_1 - 2x_2 = 4$
$-2x_1 + 4x_2 = 6.$

上述系统的唯一解为 $x_1^* = 7/3$ 和 $x_2^* = 8/3$。

因此，$f(x)$ 的等高线是椭圆，中心位于 $(7/3, 8/3)'$，长轴和短轴分别沿 $(1, 1)'$ 和 $(-1, 1)'$ 方向，如图 10.13a 所示。

将算法 PSLP 应用于此问题的连续迭代（超出示例 10.32 中展示的迭代 1）如下（注意，常数项 $f(x_k) - \nabla f(x_k)'x_k$ 未包含在问题 LP($x_k, \nabla_k$) 的目标函数中）：

### 迭代 2.

$\mathbf{x}_2 = (0.5, 0.9)', \mathbf{\Delta}_2 = (1, 1)'$，

LP($\mathbf{x}_2, \mathbf{\Delta}_2$): 最小化 $-3.8x_1 - 3.4x_2 + 10 \max\{0, -0.5 + 2x_1 - x_2\}$ 受约束于 $x_1 + 5x_2 \le 5$ $0 \le x_1 \le 1.5, 0 \le x_2 \le 1.9$.

LP($\mathbf{x}_2, \mathbf{\Delta}_2$) 的一个最优解由 $x_1 = 15/22$ 和 $x_2 = 19/22$ 给出，其中 $\Delta'_{E_2} = -0.13868$ 且 $\Delta f_{E_2} = 0.5672$，因此 $R_2 < 0$。

因此，我们需要将 $\mathbf{\Delta}_2$ 缩小到 $(0.5, 0.5)$ 并重复此步骤。

LP($\mathbf{x}_2, \mathbf{\Delta}_2$): 最小化 $-3.8x_1 - 3.4x_2 + 10 \max\{0, -0.5 + 2x_1 - x_2\}$ 受约束于 $x_1 + 5x_2 \le 5$ $0 \le x_1 \le 1, 0.4 \le x_2 \le 1.4$.

LP($\mathbf{x}_2, \Delta_2$) 的一个最优解由 $x_1 = 15/22$ 和 $x_2 = 19/22$ 给出，其中 $\Delta F_{E_2} = -0.13868$ 且 $\Delta F_{EL_2} = 0.5672$，因此 $R_2 < 0$。因此，再次，我们需要将 $\Delta_2$ 缩小到 $(0.25, 0.25)$ 并重复此步骤。

LP($\mathbf{x}_2, \Delta_2$): 最小化 $-3.8x_1 - 3.4x_2 + 10 \max\{0, -0.5 + 2x_1 - x_2\}$ 受约束于 $x_1 + 5x_2 \le 5$ $0.25 \le x_1 \le 0.75, 0.65 \le x_2 \le 1.15$.

LP($\mathbf{x}_2, \Delta_2$) 的一个最优解由 $x_1 = 15/22$ 和 $x_2 = 19/22$ 给出，其中 $\Delta F_{E_2} = -0.13868$ 且 $\Delta F_{EL_2} = 0.5672$，因此 $R_2 < 0$。再一次，我们需要将 $\Delta_2$ 缩小到 $(0.125, 0.125)$ 并重复此步骤。

LP($\mathbf{x}_2, \Delta_2$): 最小化 $-3.8x_1 - 3.4x_2 + 10 \max\{0, -0.5 + 2x_1 - x_2\}$ 受约束于 $x_1 + 5x_2 \le 5$ $0.375 \le x_1 \le 0.625, 0.785 \le x_2 \le 1.0125$.

LP($\mathbf{x}_2, \Delta_2$) 的一个最优解由 $x_1 = 0.625$ 和 $x_2 = 0.875$ 给出，其中 $\Delta F_{E_2} = 0.51325$ 且 $\Delta F_{EL_2} = 0.39$，因此 $R_2 = 1.1316 > \rho_2$。我们接受新解 $\mathbf{x}_3 = (0.625, 0.875)$，并将信任区域放大 2 倍。

### 迭代 3.

$\mathbf{x}_3 = (0.625, 0.875), \Delta_3 = (0.25, 0.25)$.

LP($\mathbf{x}_3, \Delta_3$): 最小化 $-3.25x_1 - 3.75x_2 + 10 \max\{0, -0.78125 + 2.5x_1 - x_2\}$ 受约束于 $x_1 + 5x_2 \le 5$ $0.375 \le x_1 \le 0.875, 0.625 \le x_2 \le 1.125$.

LP($\mathbf{x}_3, \Delta_3$) 的一个最优解由 $x_1 = 0.6597$ 和 $x_2 = 0.86806$ 给出，其中 $\Delta F_{E_3} = 0.060282056$ 且 $\Delta F_{EL_3} = 0.8675$，因此 $R_2 = 0.6949$。我们接受新迭代为 $\mathbf{x}_4$，但保留 $\Delta_3$ 作为 $\Delta_4$ 的值。

### 迭代 4.

$x_4 = (0.6597, 0.86806), \Delta_4 = (0.25, 0.25).$

#### LP(x_4, \Delta_4):

最小化
$$-3.09732x_1 - 3.84716x_2 + 10 \max\{0, -0.87040818 + 2.6388x_1 - x_2\}$$
受约束于
$$x_1 + 5x_2 \le 5$$
$$0.4097 \le x_1 \le 0.9097, 0.61806 \le x_2 \le 1.11806.$$

LP(x_4, \Delta_4) 的一个最优解由 x_1 = 0.65887 和 x_2 = 0.86823 给出，其中 \Delta F_{E_4} = 0.021547944 且 \Delta F_{EL_4} = 0.022137689，因此 R_2 = 0.97336。我们接受新迭代为 x_5，并放大 \Delta_4 以得到 \Delta_5。

### 迭代 5.

$x_5 = (0.65887, 0.86823), \Delta_5 = (0.5, 0.5).$

#### LP(x_5, \Delta_5):

最小化
$$-3.10098x_1 - 3.84482x_2 + 10 \max\{0, -0.868219353 + 2.63548x_1 - x_2\}$$
受约束于
$$x_1 + 5x_2 \le 5$$
$$0.15887 \le x_1 \le 1.15887, 0.36823 \le x_2 \le 1.36823.$$

LP(x_5, \Delta_5) 的一个最优解由 x_1 = 0.65887 和 x_2 = 0.86826 给出，其中 \Delta F_{E_5} = 0.0 且 \Delta F_{EL_5} = 0.0001153。由于 \Delta F_{EL_5} 足够小（方向 d_5 = (0, 0.00003)^T 的范数足够小），我们停止；解 (x_1, x_2) = (0.65887, 0.86826) 足够接近所需的 KKT 点。

## 10.25 将算法 RSQP 应用于示例 10.4.3：

使用上标来区分向量迭代及其分量，下一次迭代如下：

$x^2 = (1.1290322, 0.7741936)'$
$u^2 = (0, 1.032258, 0, 0)'$
$\nabla f(x) = \begin{bmatrix} 4x_1 - 2x_2 - 4 \\ 4x_2 - 2x_1 - 6 \end{bmatrix}, \nabla^2 f(x) = \begin{bmatrix} 4 & -2 \\ -2 & 4 \end{bmatrix}$
$\nabla f(x^2) = \begin{bmatrix} -1.0322584 \\ -5.16129 \end{bmatrix}$
$\nabla^2 L(x^2) = \nabla^2 f(x^2) + u_2 \nabla^2 g_2(x^2) = \nabla^2 f(x^2) = \begin{bmatrix} 4 & -2 \\ -2 & 4 \end{bmatrix}$
$g_1(x^2) = 1.7752338, \nabla g_1(x^2) = \begin{bmatrix} 4.5161288 \\ -1 \end{bmatrix}$
$g_2(x^2) = 0, \nabla g_2(x^2) = \begin{bmatrix} 1 \\ 5 \end{bmatrix}$
$g_3(x^2) = -1.1290322, \nabla g_3(x^2) = \begin{bmatrix} -1 \\ 0 \end{bmatrix}$
$g_4(x^2) = -0.7741936, \nabla g_4(x^2) = \begin{bmatrix} 0 \\ -1 \end{bmatrix}$

因此，寻找方向的二次规划问题（QP）如下所示：

### QP(x^2, u^2):

最小化 $-1.0322584d_1 - 5.16129d_2 + \frac{1}{2}[4d_1^2 + 4d_2^2 - 4d_1d_2]$
受约束于 $1.7752338 + 4.5161288d_1 - d_2 \le 0$
$d_1 + 5d_2 \le 0$
$-1.1290322 - d_1 \le 0$
$-0.7741936 - d_2 \le 0.$

在 QP(x<sup>2</sup>, u<sup>2</sup>) 的最优解处，前两个约束是活跃的，从而通过 KKT 条件得出以下最优解：

$d^2 = [-0.411302, 0.0822604]'$
$u^3 = [0.4325705, 0.8884432, 0, 0]'.$

沿 $d^2$ 取单位步长得到


$x^3 = x^2 + d^2 = [0.7177302, 0.8564454]^T$.

请注意，由图 10.13(a) 可知，给定原问题的一个最优解为

$x^* = [0.6588722, 0.8682256]^T$.

因此，我们正在趋近 $x^*$，迭代现在可以像上面一样继续。

## 算法 MSQP 应用于示例 10.4.3.

在这种情况下，第一次迭代后的解 $x^2$ 如下所示

$x^2 = [0.6588722, 0.8682256]^T$.

注意，这与上面的 $x^*$ 一致，其最优性将在下面验证。

$u^2 = [0, 1.032258, 0, 0]^T$.

$\nabla f(x^2) = \begin{bmatrix} -3.1009624 \\ -3.844842 \end{bmatrix}, \nabla^2 L(x^2) = \begin{bmatrix} 4 & -2 \\ -2 & 4 \end{bmatrix} \text{ (as before)}$

$g_1(x^2) = 0, \nabla g_1(x^2) = \begin{bmatrix} 2.6354888 \\ -1 \end{bmatrix}$

$g_2(x^2) = 0, \nabla g_2(x^2) = \begin{bmatrix} 1 \\ 5 \end{bmatrix}$

$g_3(x^2) = -0.6588722, \nabla g_3(x^2) = \begin{bmatrix} -1 \\ 0 \end{bmatrix}$

$g_4(x^2) = -0.8682256, \nabla g_4(x^2) = \begin{bmatrix} 0 \\ -1 \end{bmatrix}$.

因此，寻找方向的 QP 如下所示：

### QP(x^2, u^2):

最小化 $-3.1009624d_1 - 3.844842d_2 + \frac{1}{2}[4d_1^2 + 4d_2^2 - 4d_1d_2]$

受约束于
$$
\begin{aligned}
2.6354888d_1 - d_2 &\le 0 \\
d_1 + 5d_2 &\le 0 \\
-0.6588722 - d_1 &\le 0 \\
-0.8682256 - d_2 &\le 0.
\end{aligned}
$$

请注意，\((d_1, d_2) = (0, 0)\) 是该问题的一个 KKT 解，与各约束相关的拉格朗日乘数向量由 \(u^3 = [0.822431039, 0.933454607, 0, 0]^T\) 给出。因此，我们以 \(x^2\) 作为最优解停止（拉格朗日乘数为 \(u^3\)）。

## 10.33 令 \(F(d) \equiv -\nabla f(x) - d^T = d^T d + 2\nabla f(x)^T d + \nabla f(x)^T \nabla f(x)\)。令 \(\bar{d}\) 表示问题的一个最优解：

D: \(\min \frac{1}{2} \langle F(d) : A_4 d = 0 \rangle.\)

- a. 函数 \(F(d)\) 是严格凸的，而约束系统 \(A_4 d = 0\) 是线性且相容的。因此，KKT 条件对最优性既是必要的也是充分的。向量 \(\bar{d}\) 是问题 D 的一个 KKT 点，当且仅当 \(\bar{d} = -\nabla f(x) + A^T u\) 且 \(A_4 \bar{d} = 0\)。如果 \(\bar{d}\) 求解了问题 D，那么它必须是一个 KKT 点，即：
  - 1. 它在 \(A_1\) 的零空间 \(N(A_1)\) 中（因为 \(A_4 \bar{d} = 0\)）。
  - 2. 它是 \(A_1^T u\)（位于 \(A_1\) 零空间的正交补空间中）与 \(-\nabla f(x)\) 的和。

因此，根据线性代数，我们可以断言 \(\bar{d}\) 是 \(-\nabla f(x)\) 在 \(A_1\) 零空间上的投影向量。如果是这样，在 \(N(A_1)\) 的所有向量中，\(\bar{d}\) 最接近 \(-\nabla f(x)\)。

如果 \(\bar{d}\) 是 \(-\nabla f(x)\) 在 \(N(A_1)\) 上的投影向量，则
- 1. \(\bar{d}\) 必须是 \(N(A_1)\) 中的一个向量，即 \(A_4 \bar{d} = 0\)。
- 2. 存在一个唯一的向量 \(-z\) 在 \(N(A_1)\) 的正交补空间中，使得 \(\bar{d} - z = -\nabla f(x)\)。

也就是说，存在一个向量 \(u\) 使得 \(A_1^t u = z\)，这进一步得出系统 \(A_1 \overline{d} = 0\)、\(-\nabla f(x) = \overline{d} - A_1^t u\) 存在解。因此，\(\overline{d}\) 是一个 KKT 点。\(\square\)

- b. 通过将方程 \(\overline{d} = -\nabla f(x) + A_1^t u\) 左乘 \(A_1\)，并注意到 \(A_1 \overline{d} = 0\)，我们得到 \(-A_1 \nabla f(x) + A_1 A_1^t u = 0\)。如果 \(A_1\) 是满行秩，则 \(A_1 A_1^t\) 是正定的，因此非奇异，我们得到 \(u = (A_1 A_1^t)^{-1} A_1 \nabla f(x)\)，从而 \(\overline{d} = [-I + A_1^t (A_1 A_1^t)^{-1} A_1] \nabla f(x)\)。（注意，根据部分 (a) 的推导，我们直接有 \(\overline{d} = -P \nabla f(x)\)，其中 \(P = I - A_1^t (A_1 A_1^t)^{-1} A_1\) 是投影到 \(A_1\) 零空间上的投影矩阵。）\(\square\)

- c. 已知 \(\nabla f(x) = [2 -3 3]^t\)，\(A_1 = \begin{bmatrix} 2 & 2 & -3 \\ 2 & 1 & 2 \end{bmatrix}\)，我们得到 KKT 系统

\( d_1 = -2 + 2u_1 + 2u_2 \)
\( d_2 = 3 + 2u_1 + u_2 \)
\( d_3 = -3 - 3u_1 + 2u_2 \)
\( 2d_1 + 2d_2 - 3d_3 = 0 \)
\( 2d_1 + d_2 + 2d_3 = 0 \).

这给出 \((u_1, u_2) = (\frac{-11}{17}, \frac{7}{9})\)，以及 \(\overline{d} = (d_1, d_2, d_3)^t = (\frac{-266}{153}, \frac{380}{153}, \frac{76}{153})^t\)。

## 10.36

- a. 令 \(M^t = [A^t - E^t]\)，其中 \(E^t\) 是 \(I_n\) 的一个 \(n \times (n-m)\) 子矩阵（\(I_n\) 的列对应于非基本变量）。根据假设，\(A\) 是一个 \(m \times n\) 矩阵，其秩为 \(m\)。此外，rank \((E^t) = n-m\)，因此按构造，\(M^t\) 是一个满秩的 \(n \times n\) 矩阵。这意味着矩阵 \(M^t M\) 是可逆的。将投影到约束梯度零空间上的投影矩阵 P 给出为 \(P = I - M' (MM')^{-1} M\)，方向向量 d 给出为 \(d = -Pc\)。注意 \(Md = -MPc\)，根据 P 的公式，这给出 \(Md = -Mc + MM' (MM')^{-1} Mc = 0\)。因此，\(Md = 0\)，由于 \(M\) 是非奇异的，所以 \(d = 0\)。

- b. 令 \(u' = [u_0^T u_1^T]\)，其中 \(u_0\) 和 \(u_1\) 分别是 \(m \times 1\) 和 \((n-m) \times 1\) 向量。向量 \(u_0\) 与等式约束 \(Ax = b\) 相关，而向量 \(u_1\) 与对应于非基本变量的 \(n-m\) 个非负性约束 \(x_j \ge 0\) 相关。方程 \(u = -(MM')^{-1} Mc\) 可以改写为 \(MM'u = -Mc\)，根据矩阵 \(M\) 和向量 \(u\) 的结构，这给出以下系统：

```
AA'u_0 - AE'u_1 = -Ac (1a)
-EAu'_0 + EE'u_1 = Ec. (1b)
```

如果 \(A = [B\ N]\)，其中 \(B\) 是一个 \(m \times m\) 可逆矩阵，且 \(c' = [c'_B\ c'_N]\)，则 \(AA' = BB' + NN'\)，\(AE' = N\)，\(EE' = I_{n-m}\)，且 \(Ec = c_N\)。

因此，我们可以将方程 (1) 的系统改写为

```
BB'u_0 + NN'u_0 - Nu_1 = -Bc_B - Nc_N (2a)
-N'u_0 + u_1 = c_N. (2b)
```

通过将 (2b) 左乘矩阵 \(N\)，并将得到的方程加到 (2a) 上，我们得到 \(BB'u_0 = -Bc_B\)。即，\(u_0 = -(B')^{-1} c_B\)，这进一步给出 \(u_1 = c_N - N' (B')^{-1} c_B\)。因此，\(u'_0 = -c'_B B^{-1}\) 且 \(u'_1 = c'_N - c'_B B^{-1} N\)。这意味着向量 \(u_1\) 的第 \(j\) 个分量仅仅是单纯形法中使用的约简成本 \(c_j - z_j\) 的值。因此，与任何非基本变量的约束 \(x_j \ge 0\) 相关的最负 \(u_j\) 是单纯形法中 \(c_j - z_j\) 的最负值。

已知 \(d' = P'c\)，我们有 \(x' = x + \lambda d'\)，其中 \(\lambda \ge 0\) 表示最优步长，因此我们现在需要证明 \(d' = [ -B^{-1} a_j ; e_j ]\)，其中 \(j\) 是单纯形法中进入变量的索引。

按构造，\(P' = I - M^t(MM^t)^{-1} M'\)，其中 \(M' = [ A ; -E' ]\)，且 \(E'\) 是通过从 \(E\) 中删除对应于 \(e'_j\) 的行形成的。让我们用三个块重写矩阵 \(A\)：矩阵 \(B\)、列 \(a_j\) 和矩阵 \(N'\)（注意 \(N = [a_j\ N']\)）。这允许我们按如下方式重写矩阵 \(M'\)：

\(M' = [ B\ a_j\ N' ; 0\ 0\ -I ]\)，其中 \(I\) 的阶为 \(n - m - 1\)。

此外，令 \(d'' = [d_B^t\ d_j\ d_{N'}^t]\)。由于 \(M'd' = M'Pc = 0\)，我们得到

\(Bd_B + a_j d_j + N'd_{N'} = 0\) 且 \(d_{N'} = 0\)。

取 \(d_j = 1\) 作为将第 \(j\) 个非基本变量增加一个单位，这给出 \(d_B = -B^{-1} a_j\) 和 \(d_{N'} = 0\)。因此 \(d' = [ -B^{-1} a_j ; e_j ]\)。

□

- c. 上述步骤现在与单纯形法的应用相匹配。

## 10.41

- a. 下图说明了迭代的轨迹。这些迭代的详细信息如下：

### 迭代 1:

从原点开始 \(x^1 = (0, 0)'\)（坐标在 \((x_1, x_2)\) 变量空间中指定）。非基本变量是 \(\{x_1, x_2\}\)，基本变量是 \(\{x_3, x_4, x_5\}\)。注意 \(-\nabla f(x')\) 的方向，我们得到 \(r_1 < 0\) 和 \(r_2 < 0\)。假设 \(|r_2| > |r_1|\)，我们增加 \(x_2\) 并执行线搜索以得到新的迭代 \(x^2\)，如图所示。

### 迭代 2:

在 \(x^2\) 处我们得到以下内容：

非基本变量：\(\{x_1, x_2\}\)；

基本变量：\(\{x_3, x_4, x_5\}\)；

\(r_1 < 0\) 和 \(r_2 < 0\)。

因此，我们增加 \(x_1\)。执行线搜索得到 \(x^3\)，如图所示。

### 后续迭代:

轨迹如图所示呈锯齿状，最终得到一个迭代 \(x^k\)，如图所示，其中我们有以下内容：

非基本变量：\(\{x_1, x_5\}\)；

基本变量：\(\{x_2, x_3, x_4\}\)；

\(r_1 > 0\) 和 \(r_5 > 0\)。

由于 \(x_5 = 0\) 且 \(x_1 > 0\)，我们减少 \(x_1\) 以在执行线搜索后达到最优解 \(x^*\)。





在 \(x^*\) 处，基保持不变，但现在我们有 \(r_1 = 0\)（其中 \(x_1 > 0\)）和 \(r_5 > 0\)（其中 \(x_5 = 0\)），因此解 \(x^*\) 是一个 KKT 点（在此情况下是最优解）。

![](img/2ce420a32f8b3962c0be959feb5a63d9_133_0.png)

b. 对于本例，缩减梯度法在初始迭代中基本上会模仿最陡下降法，沿着负（缩减）梯度方向进行，如下图所示，直到轨迹与约束 \(x_5 = 0\) 相交，如下图所示的点 \(x^4\) 处所示。在此解处，我们现在有以下内容：

- 非基变量：\(\{x_1, x_5\}\)；
- 基变量：\(\{x_2, x_3, x_4\}\)；
- \(r_1 > 0\) 且 \(r_5 > 0\)。

由于 \(x_5 = 0\)，该方法将减小 \(x_1\)（保持 \(x_5 = 0\)），从而达到解 \(x^*\) 并验证其为最优，如上文第 (a) 部分所述。

![](img/2ce420a32f8b3962c0be959feb5a63d9_134_0.png)

c. 在这种情况下，使用起始解 \(x^1\) 处超基变量空间中的二次规划子问题 (10.62)，其中 \(\{x_1, x_2\}\) 作为超基变量，\(\{x_3, x_4, x_5\}\) 作为基变量，生成的方向基本上指向无约束最优解（给定的 *二次* 目标函数）。沿此方向进行线搜索会产生新的迭代 \(x^2\)，如图所示。

现在，在 \(x^2\) 处，由于基变量 \(x_5\) 已变为零，我们将其与 \(x_2\) 在基中交换，假设如此，因此我们现在有：

- 非基变量：\(\{x_5\}\)；
- 超基变量：\(\{x_1\}\)；
- 基变量：\(\{x_2, x_3, x_4\}\)；
- \(r_1 < 0\)。

在 \(x_5 = 0\) 定义的一维子空间上的超基变量空间中的二次逼近基本上生成与本例中凸单纯形法或缩减梯度法所获得的相同方向，并在下一次迭代中导向解 \(x^*\)，随后验证其为 KKT 点（在此情况下为最优解），如上文第 (a) 和 (b) 部分所述。

![](img/2ce420a32f8b3962c0be959feb5a63d9_135_0.png)

## 10.44

我们首先向前两个不等式添加松弛变量 \(x_3\) 和 \(x_4\)。

从 \(x^1 = [0 \ 0 \ 6 \ 6 \ 4]^t\) 开始。\(I_1 = \{3, 4\}\)

### 第 1 次迭代：

| | 非基 \(x_1\) | 非基 \(x_2\) | 基 \(x_3\) | 基 \(x_4\) |
|---|---|---|---|---|
| 解 \(x^1\) | 0 | 0 | 6 | 4 |
| \(\nabla f(x^1)\) | 3 | -4 | 0 | 0 |
| | 3 | 2 | 1 | 0 |
| \(\nabla_B f(x^1) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}\) | -1 | 2 | 0 | 1 |
| \(\mathbf{r}\) | 3 | -4 | 0 | 0 |

\(\alpha = 4, \beta = 0; \alpha > \beta; v = 2; d = [0 \ 1 \ -2 \ -2]^t\)；

\(\hat{\lambda}_{\max} = \min\{6/2, 4/2\} = 2; \hat{\lambda}_1 = \min\{2, \sqrt{\frac{2}{3}}\} = \sqrt{\frac{2}{3}}\)。因此，
\(x^2 = \left[ 0, \frac{\sqrt{2}}{\sqrt{3}}, 6 - \frac{2\sqrt{2}}{\sqrt{3}}, 4 - \frac{2\sqrt{2}}{\sqrt{3}} \right]^T\)。

### 第 2 次迭代：\(I_2 = \{3, 4\}\)。

| | 非基 \(x_1\) | 非基 \(x_2\) | 基 \(x_3\) | 基 \(x_4\) |
|---|---|---|---|---|
| 解 \(x^2\) | 0 | \(\sqrt{2}/\sqrt{3}\) | \(6 - \frac{2\sqrt{2}}{\sqrt{3}}\) | \(4 - \frac{2\sqrt{2}}{\sqrt{3}}\) |
| \(\nabla f(x^2)\) | 3 | 0 | 0 | 0 |
| | 1 | 2 | 1 | 0 |
| \(\nabla_{B^-} f(x^2) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}\) | -1 | 2 | 0 | 1 |
| r | 3 | 0 | 0 | 0 |

已知 \(\alpha = 0\) 且 \(\beta = 0\)，因此我们停止。解 \(\overline{x}_1 = 0, \overline{x}_2 = \sqrt{2}/\sqrt{3}\) 是一个 KKT 点。注意，Hessian \(H(x) = \begin{bmatrix} 6x_1 - 2 & 0 \\ 0 & 12x_2 \end{bmatrix}\) 在可行域上是不定的，\(H(\overline{x})\) 亦然。然而，问题 P' 在松弛非负区域 \(x \ge 0\) 上最小化 \(f(x)\) 的 KKT 系统由以下给出

- \(3x_1^2 - 2x_1 + 3 - u_1 = 0\) (1)
- \(6x_2^2 - 4 - u_2 = 0\) (2)
- \((x_1, x_2) \ge 0, (u_1, u_2) \ge 0, x_1 u_1 = x_2 u_2 = 0\)。(3)

将 (1) 乘以 \(x_1\)，将 (2) 乘以 \(x_2\)，并利用 (3) 得到

- \(3x_1^3 - 2x_1^2 + 3x_1 = 0\) (4)
- \(6x_2^3 - 4x_2 = 0\)。(5)

因此，(4) 得出 \(x_1 = 0\) 作为唯一实根，由 (1) 得出拉格朗日乘数 \(u_1 = 3\)。另外，由 (5) 得出，要么 \(x_2 = 0\)，这意味着由 (2) 得出 \(u_2 = -4\)，要么 \(x_2 = \sqrt{2}/\sqrt{5}\)，这得出 \(u_2 = 0\)。因此，问题 P' 的 *唯一* KKT 解是 \(\bar{x} = (0, \sqrt{2}/\sqrt{3})\)，其拉格朗日乘数为 (3, 0)，并且由于 KKT 条件对于问题 P' 是 *必要* 的（因为约束是线性的），我们得到 \(\bar{x}\) 唯一地求解了问题 P'。但 \(\bar{x}\) 也是给定问题的一个可行（KKT）解，给定问题是问题 P' 的一个限制，因此 \(\bar{x}\) 是给定问题的唯一全局最优解。

## 10.47

- a. 根据给定公式，对于所有 \(j \in J\)，我们有 \(d = 0 \iff r_j \ge 0\)，且若 \(x_j > 0\) 则 \(r_j = 0\)，其中 \(J\) 是非基变量的索引集。根据定理 10.6.1，当且仅当给定点 \(x\) 是 KKT 点时才会发生这种情况。（注意，此条件意味着 \(\min\{r_N^T d_N : d_j \ge 0 \text{ if } x_j = 0 \text{ for } j \in J\} = 0\)。）

- b. 根据第 (a) 部分，若在某点 \(\bar{x}\) 处 \(\bar{d} \neq 0\)，则 \(\bar{d}_N \neq 0\) 且我们有 \(\nabla f(\bar{x})^T \bar{d} = r_N^T \bar{d}_N < 0\)，其中 \(d_N = \bar{d}_N\) 求解以下问题：
  \[
  \min\{r_N^T d_N : d_j \ge 0 \text{ if } x_j = 0 \text{ for } j \in J\}. \quad (1)
  \]

因此，\(\bar{d}\) 是一个改进方向。此外，由于 \(\bar{x}_B > 0\) 且对于 \(j \in J\) 若 \(\bar{x}_j = 0\) 则 \(\bar{d}_j \ge 0\)，我们有 \(\bar{d}\) 也是一个可行方向（其中 \(\bar{d}_B = -B^{-1} N \bar{d}_N\)）。

- c. 设 \( f(x) = 3e^{-2x_1+x_2} + 2x_1^2 + 2x_1x_2 + 3x_2^2 + x_1 + 3x_2 \)。

分别令 \(x_3\) 和 \(x_4\) 为两个结构不等式约束中的松弛变量，并令 \(x^k\) 和 \(d^k\) 分别为第 \(k\) 次迭代的迭代点和搜索方向。因此，

\[
\nabla f(x) = \begin{bmatrix} -6e^{-2x_1+x_2} + 4x_1 + 2x_2 + 1 \\ 3e^{-2x_1+x_2} + 2x_1 + 6x_2 + 3 \\ 0 \\ 0 \end{bmatrix}
\]

### 第 1 次迭代。

\(x^1 = (0, 0, 4, 3)^t\)，其中 \(f(x^1) = 3\)。
\(\nabla f(x^1) = (-5, 6, 0, 0)^t\)。

非基变量：\((x_1, x_2) = (0, 0)\)

基变量：\((x_3, x_4) = (4, 3)\)。

| | 非基 \(x_1\) | 非基 \(x_2\) | 基 \(x_3\) | 基 \(x_4\) |
|---|---|---|---|---|
| 解 \(x^1\) | 0 | 0 | 4 | 3 |
| \(\nabla f(x^1)\) | -5 | 6 | 0 | 0 |
| \(\nabla_B f(x^1) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}\) | 2 | 1 | 1 | 0 |
| | -1 | 1 | 0 | 1 |
| \(r\) | -5 | 6 | 0 | 0 |

因此，\(d_N = \begin{bmatrix} 5 \\ 0 \end{bmatrix}\) 且 \(d_B = -\begin{bmatrix} 2 \\ -5 \\ -1 \end{bmatrix}\)。于是，\(d^1 = [5, 0, -10, 5]^t\)。
其中 \(\lambda_{max} = 4/10 = 0.4\)。线搜索问题如下：

minimize \(\{f(x^1 + \lambda d^1) : 0 \le \lambda \le \lambda_{max}\}\)，

这得出 \(\lambda^* = 0.08206\)。这导致新的迭代点

\(x^2 = (0.4103, 0, 3.1794, 3.4103)^t\)，其中 \(f(x^2) = 2.0675\)。

保持相同的基，我们得到以下内容：

### 第 2 次迭代。

| | 非基 \(x_1\) | 非基 \(x_2\) | 基 \(x_3\) | 基 \(x_4\) |
|---|---|---|---|---|
| 解 \(x^2\) | 0.4103 | 0 | 3.1794 | 3.4103 |
| \(\nabla f(x^2)\) | 0 | 2.5 | 0 | 0 |
| \(\nabla_B f(x^1) = \begin{bmatrix} 0 \\ 0 \end{bmatrix}\) | 2 | 1 | 1 | 0 |
| | -1 | 1 | 0 | 1 |
| \(r\) | 0 | 2.5 | 0 | 0 |

由于 \(r_1 = 0\) 且 \(r_2 > 0\) 伴随 \(x_2 = 0\)，当前解 \(x^2\) 是一个 KKT 点。因为 \(f\) 是严格凸的（\(f\) 的 Hessian 在 \((x_1, x_2)\)-空间中是正定的），我们得到 \(x^2\) 是唯一全局最小值。

- d. 考虑以下问题：
- 最小化 \(-x_1 - x_2\)
- 受约束于
- \( x_1 + x_3 = 1 \)
- \( x_2 + x_4 = 1 \)
- \( (x_1, x_2, x_3, x_4) \ge 0 \)。

对于 \(k \ge 3\)，令 \(x^k = (0, 1 - \frac{1}{k}, 1, \frac{1}{k})'\)，这样我们就有 \(\{x_2, x_3\}\) 作为基变量，\(\{x_1, x_4\}\) 作为非基变量。在第 \(k\) 次迭代中，我们有以下内容：

| | 非基 \( x_1 \) | 基 \( x_2 \) | 基 \( x_3 \) | 非基 \( x_4 \) |
|---|---|---|---|---|
| 解 \( x^k \) | 0 | \( 1 - \frac{1}{k} \) | 1 | \( \frac{1}{k} \) |
| \( \nabla f(x^k) \) | -1 | -1 | 0 | 0 |
| \( \nabla_B f(x^k) = \begin{bmatrix} 0 \\ -1 \end{bmatrix} \) 基：\( x_3 \ x_2 \) | 1 | 0 | 1 | 0 |
| | | 0 | 1 | 0 | 1 |
| \( \mathbf{r} \) | -1 | 0 | 0 | 1 |

因此，\(d_N = -r_N = \begin{bmatrix} 1 \\ -1 \end{bmatrix}'\)，且 \(d_B = 1 \begin{bmatrix} -1 \\ 0 \end{bmatrix} - 1 \begin{bmatrix} 0 \\ -1 \end{bmatrix}\)，即，

\(d_B = \begin{bmatrix} 1 \\ -1 \end{bmatrix}\)

因此，\(d^k = [1, 1, -1, -1]'\)。

当 \(k \to \infty\) 时，我们得到 \(x^k \to \bar{x} \equiv [0, 1, 1, 0]'\) 且



$d^k \to \vec{d} = [1, 1, -1, -1]^t$. 然而，在 $\bar{x}$ 处的极限中，$\vec{d}$ 不是可行方向，因为 $\bar{x}_4 = 0$ 且 $\bar{d}_4 = -1$。事实上，对于 $\bar{x}$，算法将使用与上述相同的基并计算相同的 r-向量，但由于 $\bar{x}_4 = 0$ 且 $r_4 > 0$，它将选择

$d_N = [1 \quad 0]^t$，因此 $d_B = [-1 \quad 0]^t$，从而得到方向 $d = [1, 0, -1, 0]^t \neq \vec{d}$。因此，给定的方向查找映射不是闭合的。

## 10.52

由于 $Bx_B + Nx_N = b$，我们得到 $x_B = B^{-1}b - B^{-1}Nx_N$。为了保证所有变量仅取非负值，我们需要要求 $B^{-1}b - B^{-1}Nx_N \ge 0$ 且 $x_N \ge 0$。此外，通过将 $B^{-1}b - B^{-1}Nx_N$ 代入目标函数中的 $x_B$，我们在非基变量空间中得到一个等价问题 P($x_N$)。

- a. 在当前解 $\bar{x}_N$ 处，令 $J_{nb} \equiv \{j : x_j \text{ 是非基变量}\}$，$J_0 \equiv \{j \in J_{nb} : \bar{x}_j = 0\}$，且 $J_+ \equiv \{j \in J_{nb} : \bar{x}_j > 0\}$，我们有（注意 $\bar{x}_B > 0$），活约束集合由 $x_j \ge 0$ 对 $j \in J_0$ 给出。此外，根据求导链式法则，我们得到

```
\(\nabla F(x_N)' = -\nabla_b f(B^{-1}b - B^{-1}Nx_N, x_N)' B^{-1}N\)
\(+\nabla_N f(B^{-1}b - B^{-1}Nx_N, x_N)'.\)
```

从上述方程可知，在缩减梯度法中 $\nabla F(x_N) = r_N$。

- b. P($x_N$) 的 KKT 系统如下：

```
$-(B^{-1}N)'\nabla_b f(B^{-1}b - B^{-1}Nx_N, x_N)$
\(+\nabla_N f(B^{-1}b - B^{-1}Nx_N, x_N) + (B^{-1}N)'u - w = 0;\)
\(B^{-1}b - B^{-1}Nx_N \ge 0;\)
\(x_N \ge 0, u \ge 0, w \ge 0,\)
$u'(B^{-1}b - B^{-1}N\bar{x}_N) = 0, \quad x_N^T w = 0.$
```

令 $\bar{u}$ 和 $\bar{w}$ 表示上述系统在 $\bar{x}_N = \bar{x}_N$ 处的拉格朗日乘数。由于 $\bar{r}_B = B^{-1}b - B^{-1}N\bar{x}_N > 0$，必然有 $\bar{u} = 0$。因此，在 $\bar{x}_N$ 处，我们有

$$\bar{w} = \nabla_N f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) -(B^{-1}N)^T \nabla_B f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N),$$

因此 KKT 系统简化为以下形式：

$$\nabla_N f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) - (B^{-1}N)^T \nabla_B f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) \ge 0; \bar{x}_N^T [\nabla_N f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) - (B^{-1}N)^T \nabla_B f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N)] = 0,$$

或更简洁地，

$r_N \ge 0 \text{ and } \bar{x}_N^T r_N = 0,$

其中

$r_N = \nabla_N f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) - (B^{-1}N)^T \nabla_B f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) \ge 0.$

上述 $\bar{x}_N$ 作为 P($x_N$) 的 KKT 点的必要充分条件等价于对 $j \in J_0$ 有 $r_j \ge 0$，且对 $j \in J_+$ 有 $r_j = 0$，而这反过来与缩减梯度法中使用的停止规则（定理 10.6.1）相同。因此，这给出了 $(\bar{x}_B, \bar{x}_N)$ 作为原问题 KKT 点的必要充分条件。

# 第 11 章：线性互补问题，以及二次、可分、分式和几何规划

## 11.1

- a. 给定 LP 的 KKT 系统如下：

-u + A'v = -c
Ax = b
u'x = 0, x >= 0, u >= 0.

- b. 部分 (b) 中给出问题的 KKT 系统如下：

2u_1 - u_2 - u_3 = 1
3u_1 + 2u_2 - u_4 = 3
2x_1 + 3x_2 + y_1 = 6
-x_1 + 2x_2 + y_2 = 2,
x_1 u_3 = 0, x_2 u_4 = 0, u_1 y_1 = 0, u_2 y_2 = 0
x_1 >= 0, x_2 >= 0, y_1 >= 0, y_2 >= 0, u_i >= 0 for i = 1, 2, 3, 4.

令 $w = [u_3\ u_4\ y_1\ y_2]^T$，$z = [x_1\ x_2\ u_1\ u_2]^T$，$q = [-1\ -3\ 6\ 2]^T$，
且 $M = [[0\ 0\ 2\ -1], [0\ 0\ 3\ 2], [-2\ -3\ 0\ 0], [1\ -2\ 0\ 0]]$。

因此 KKT 系统可以重写为以下线性互补问题：$w - Mz = q$，$w \ge 0$，$z \ge 0$，$w'z = 0$。

互补主元算法随后按如下步骤进行：

| | w1 | w2 | w3 | w4 | z1 | z2 | z3 | z4 | z0 | RHS |
|---|---|---|---|---|---|---|---|---|---|---|
| w1 | 1 | 0 | 0 | 0 | 0 | 0 | -2 | 1 | -1 | -1 |
| w2 | 0 | 1 | 0 | 0 | 0 | 0 | -3 | -2 | -1 | -3 |
| w3 | 0 | 0 | 1 | 0 | 2 | 3 | 0 | 0 | -1 | 6 |
| w4 | 0 | 0 | 0 | 1 | -1 | 2 | 0 | 0 | -1 | 2 |

| | \(w_1\) | \(w_2\) | \(w_3\) | \(w_4\) | \(z_1\) | \(z_2\) | \(z_3\) | \(z_4\) | \(z_0\) | RHS |
|---|---|---|---|---|---|---|---|---|---|---|
| \(w_1\) | 1 | -1 | 0 | 0 | 0 | 0 | 1 | 3 | 0 | 2 |
| \(z_0\) | 0 | -1 | 0 | 0 | 0 | 0 | 3 | 2 | 1 | 3 |
| \(w_3\) | 0 | -1 | 1 | 0 | 2 | 3 | 3 | 2 | 0 | 9 |
| \(w_4\) | 0 | -1 | 0 | 1 | -1 | (2) | 3 | 2 | 0 | 5 |
| \(w_1\) | 1 | -1 | 0 | 0 | 0 | 0 | 1 | (3) | 0 | 2 |
| \(z_0\) | 0 | -1 | 0 | 0 | 0 | 0 | 3 | 2 | 1 | 3 |
| \(w_3\) | 0 | 1/2 | 1 | -3/2 | 7/2 | 0 | -3/2 | -1 | 0 | 3/2 |
| \(z_2\) | 0 | -1/2 | 0 | 1/2 | -1/2 | 1 | 3/2 | 1 | 0 | 5/2 |
| \(z_4\) | 1/3 | -1/3 | 0 | 0 | 0 | 0 | 1/3 | 1 | 0 | 2/3 |
| \(z_0\) | -2/3 | -1/3 | 0 | 0 | 0 | 0 | 7/3 | 0 | 1 | 5/3 |
| \(w_3\) | 1/3 | 1/6 | 1 | -3/2 | (7/2) | 0 | -7/6 | 0 | 0 | 13/6 |
| \(z_2\) | -1/3 | -1/6 | 0 | 1/2 | -1/2 | 1 | 7/6 | 0 | 0 | 11/6 |
| \(z_4\) | 1/3 | -1/3 | 0 | 0 | 0 | 0 | 1/3 | 1 | 0 | 2/3 |
| \(z_0\) | -2/3 | -1/3 | 0 | 0 | 0 | 0 | (7/3) | 0 | 1 | 5/3 |
| \(z_1\) | 2/21 | 1/21 | 2/7 | -3/7 | 1 | 0 | -1/3 | 0 | 0 | 13/21 |
| \(z_2\) | -2/7 | -1/7 | 1/7 | 2/7 | 0 | 1 | 1 | 0 | 0 | 15/7 |
| \(u_2 \equiv z_4\) | 3/7 | -2/7 | 0 | 0 | 0 | 0 | 0 | 1 | -1/7 | 3/7 |
| \(u_1 \equiv z_2\) | -2/7 | -1/7 | 0 | 0 | 0 | 0 | 1 | 0 | 3/7 | 5/7 |
| \(x_1 \equiv z_1\) | 0 | 0 | 2/7 | -3/7 | 1 | 0 | 0 | 0 | 1/7 | 6/7 |
| \(x_2 \equiv z_2\) | 0 | 0 | 1/7 | 2/7 | 0 | 1 | 0 | 0 | -3/7 | 10/7 |

由于 $z_0 = 0$，算法停止，得到线性互补问题的解如下：$x_1 = 6/7$，$x_2 = 10/7$，$u_1 = 5/7$，$u_2 = 3/7$，其余所有变量均等于零。

- c. 对于修改后的 LP，KKT 系统如下：

```
\(u_2 + u_3 = -1\)
\(-u_1 - 2u_2 + u_4 = -3\)
\(x_2 + y_1 = 2\)
\(-x_1 + 2x_2 + y_2 = 2\)
\((x_1, x_2, y_1, y_2, u_1, u_2, u_3, u_4) \ge 0\)
x_1 u_3 = x_2 u_4 = y_1 u_1 = y_2 u_2 = 0.
```

注意，第一个约束（在 $u \ge 0$ 下）意味着对偶不可行，由于原问题是可行的，因此原问题是无界的。故不存在互补解，我们预期 Lemke 算法将以射线终止停止。将上述 KKT 系统放入标准表格中（为方便起见，保持互补变量对的列相邻），我们得到以下表格及所示的主元序列：

| | x_1 | u_3 | x_2 | u_4 | y_1 | u_1 | y_2 | u_2 | \bar{z}_0 | RHS |
|---|---|---|---|---|---|---|---|---|---|---|
| u_3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 | -1 | -1 |
| u_4 | 0 | 0 | 0 | 1 | 0 | -1 | 0 | -2 | -1 | -3 |
| y_1 | 0 | 0 | 1 | 0 | 1 | 0 | 0 | 0 | -1 | 2 |
| y_2 | -1 | 0 | 2 | 0 | 0 | 0 | 1 | 0 | -1 | 2 |

| | x_1 | u_3 | x_2 | u_4 | y_1 | u_1 | y_2 | u_2 | \bar{z}_0 | RHS |
|---|---|---|---|---|---|---|---|---|---|---|
| u_3 | 0 | 1 | 0 | -1 | 0 | 1 | 0 | 3 | 0 | 2 |
| \bar{z}_0 | 0 | 0 | 0 | -1 | 0 | 1 | 0 | 2 | 1 | 3 |
| y_1 | 0 | 0 | 1 | -1 | 1 | 1 | 0 | 2 | 0 | 5 |
| y_2 | -1 | 0 | 2 | -1 | 0 | 1 | 1 | 2 | 0 | 5 |

| | x_1 | u_3 | x_2 | u_4 | y_1 | u_1 | y_2 | u_2 | \bar{z}_0 | RHS |
|---|---|---|---|---|---|---|---|---|---|---|
| u_3 | 0 | 1 | 0 | -1 | 0 | 1 | 0 | 3 | 0 | 2 |
| \bar{z}_0 | 0 | 0 | 0 | -1 | 0 | 1 | 0 | 2 | 1 | 3 |
| y_1 | 1/2 | 0 | 0 | -1/2 | 1 | 1/2 | -1/2 | 1 | 0 | 5/2 |
| x_2 | -1/2 | 0 | 1 | -1/2 | 0 | 1/2 | 1/2 | 1 | 0 | 5/2 |

| | x_1 | u_3 | x_2 | u_4 | y_1 | u_1 | y_2 | u_2 | \bar{z}_0 | RHS |
|---|---|---|---|---|---|---|---|---|---|---|
| u_2 | 0 | 1/3 | 0 | -1/3 | 0 | 1/3 | 0 | 1 | 0 | 2/3 |
| \bar{z}_0 | 0 | -2/3 | 0 | -1/3 | 0 | 1/3 | 0 | 0 | 1 | 5/3 |
| y_1 | 1/2 | -1/3 | 0 | -1/6 | 1 | 1/6 | -1/2 | 0 | 0 | 11/6 |
| x_2 | -1/2 | -1/3 | 1 | -1/6 | 0 | 1/6 | 1/2 | 0 | 0 | 11/6 |

| | x_1 | u_3 | x_2 | u_4 | y_1 | u_1 | y_2 | u_2 | \bar{z}_0 | RHS |
|---|---|---|---|---|---|---|---|---|---|---|
| u_2 | 0 | 1/3 | 0 | -1/3 | 0 | 1/3 | 0 | 1 | 0 | 2/3 |
| \bar{z}_0 | 0 | -2/3 | 0 | -1/3 | 0 | 1/3 | 0 | 0 | 1 | 5/3 |
| x_1 | 1 | -2/3 | 0 | -1/3 | 2 | 1/3 | -1 | 0 | 0 | 11/3 |
| x_2 | 0 | -2/3 | 1 | -1/3 | 1 | 1/3 | 0 | 0 | 0 | 11/3 |

| | x_1 | u_3 | x_2 | u_4 | y_1 | u_1 | y_2 | u_2 | \bar{z}_0 | RHS |
|---|---|---|---|---|---|---|---|---|---|---|



| $u_1$ | 0 | 1 | 0 | -1 | 0 | 1 | 0 | 3 | 0 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|
| $z_0$ | 0 | -1 | 0 | 0 | 0 | 0 | 0 | -1 | 1 | 1 |
| $x_1$ | 1 | -1 | 0 | 0 | 2 | 0 | -1 | -1 | 0 | 3 |
| $x_2$ | 0 | -1 | 1 | 0 | 1 | 0 | 0 | -1 | 0 | 3 |

此时，由于 \( u_2 \) 在上一迭代中刚离开基，我们将 \( y_2 \) 引入基并实现射线终止。根据定理 11.2.4（其中 \( H \equiv 0 \)），由于原问题是可行的（在此情况下通过第一阶段或图形法验证），我们得出原问题是无界的。

## 11.5 设 P 和 PKKT 表示以下给定问题：

**P:** 最小化 \( f(x) = c'x + \frac{1}{2}x'Hx \)
受约束于 \( Ax = b \)
\( x \ge 0 \),

和

**PKKT:** 最小化 \( g(x, u, v) = c'x - b'u \)
受约束于 \( Ax = b \)
\( Hx + A'u - v = -c \)
\( v'x = 0 \)
\( x \ge 0, v \ge 0, u \) 无限制.

- a. 从问题 P 的 KKT 系统表述可以断言，\( (x, u, v) \) 是问题 PKKT 的可行解当且仅当 \( x \) 是问题 P 的 KKT 点。此外，如果三元组 \( (x, u, v) \) 对 PKKT 可行，则必然有 \( u'Ax = u'b \)，且 \( x'Hx + x'A'u = -x'c \)，由此得出 \( x'Hx = -(c'x + b'u) \)。因此，对于任何这样的 \( (x, u, v) \)，目标函数 \( f(x) \) 可改写为 \( f(x) = c'x - \frac{1}{2}(c'x + b'u) = \frac{1}{2}(c'x - b'u) = \frac{1}{2}g(x, u, v) \)。因此，问题 PKKT 的最优解是问题 P 中目标函数 \( f(x) \) 取最小值的 KKT 点。

此外，由于 KKT 条件对问题 P 是必要的，我们可以将问题 P 的全局优化表述为寻找目标值最小的 KKT 解。但这正是问题 PKKT 所完成的。因此，对于任何对称矩阵 $H$，问题 PKKT 确定了问题 P 的全局最优解。

- b. 由部分 (a) 显而易见。此外，基于 Dorn 对偶性（参见第 6 章），这类似于在原问题和对偶问题空间上最小化原问题和对偶问题目标值之差，并辅以互补松弛条件，基于写成 $\min \{ \frac{1}{2}x'Hx + u'b : Hx + A'u - v = -c, v \ge 0, u \text{ unrestricted} \}$ 的对偶问题。

- c. 对于给定问题，我们有以下内容：

```
**P:** Minimize $f(x) =$
$-(x_1 - 2)^2 - (x_2 - 2)^2 = -x_1^2 - x_2^2 + 4x_1 + 4x_2 - 8$
subject to
$-2x_1 + x_2 + x_3 = 4$
$3x_1 + 2x_2 + x_4 = 12$
$3x_1 - 2x_2 + x_5 = 6$
$(x_1, x_2, x_3, x_4, x_5) \ge 0$
```

并且（目标写成 $\frac{1}{2}g \equiv f$），我们有，

```
**PKKT:** Minimize $\frac{1}{2}[4x_1 + 4x_2 - 4u_1 - 12u_2 - 6u_3] - 8$
subject to
$-2x_1 + x_2 + x_3 = 4$
$3x_1 + 2x_2 + x_4 = 12$
$3x_1 - 2x_2 + x_5 = 6$
$-2x_1 - 2u_1 + 3u_2 + 3u_3 - v_1 = -4$
$-2x_2 + u_1 + 2u_2 - 2u_3 - v_2 = -4$
$x_1 v_1 = x_2 v_2 = x_3 u_1 = x_4 u_2 = x_5 u_3 = 0$
$(x, u, v) \ge 0.$
```

根据练习 11.4，我们可以使用基于每对互补变量中有一个为零的二分法的分支定界算法来求解 PKKT。但是，在此情况下，在 $(x_1, x_2)$ 空间中观察问题，并注意到问题 P 的目标函数是凹的，我们必须有一个极点最优解。图形上，问题 P 的最优解由 $(x_1^*, x_2^*) = (\frac{4}{7}, \frac{36}{7})$ 给出，其中 $(x_3^*, x_4^*, x_5^*) = (0, 0, \frac{102}{7})$，$(v_1^*, v_2^*) = (0, 0)$，以及 $(u_1^*, u_2^*, u_3^*) = (\frac{172}{49}, \frac{68}{49}, 0)$，目标值（在 P 和 PKKT 中）等于 $\frac{-584}{49}$。

## 11.12 a.

设 $1_p$ 表示一个 $p \times 1$ 的全1向量。带有损失矩阵 A 和 B 的双矩阵博弈的平衡对 $(\overline{x}, \overline{y})$ 可表征如下：

- $\overline{x}$ 求解 P1：最小化 $x^T A \overline{y}$
  受约束于 $-1_m^T x \ge -1 \leftarrow v_1$ (1)
  $1_m^T x \ge 1 \leftarrow v_2$ (2)
  $x \ge 0$

- $\overline{y}$ 求解 P2：最小化 $\overline{x}^T B y$
  受约束于 $-1_n^T y \ge -1 \leftarrow v_3$ (3)
  $1_n^T y \ge 1 \leftarrow v_4$ (4)
  $y \ge 0$

其中 $(v_1, v_2)$ 和 $(v_3, v_4)$ 分别是与 P1 和 P2 的约束相关的对偶变量，相应的对偶问题如下：

- D1：最大化 $v_2 - v_1$
  受约束于 $-1_m v_1 + 1_m v_2 \le A^T \overline{y}$ (5)
  $(v_1, v_2) \ge 0$

- D2：最大化 $v_4 - v_3$
  受约束于 $-1_n v_3 + 1_n v_4 \le B^T \overline{x}$ (6)
  $(v_3, v_4) \ge 0$

为上述原-对偶问题对写出原-对偶可行性和互补松弛的必要充分最优性条件，并分别为约束 (1)–(4) 表示盈余变量 $s_1, s_2, s_3, s_4$，为约束 (5) 和 (6) 表示松弛变量 $w_1$ 和 $w_2$，我们有 $(\bar{x}, \bar{y})$ 是平衡对当且仅当存在非负变量 $v_1, v_2, v_3, v_4, s_1, s_2, s_3, s_4, w_1$ 和 $w_2$ 使得

```
-A\bar{y} - 1_m v_1 + 1_m v_2 + w_1 = 0
-B'\bar{x} - 1_n v_3 + 1_n v_4 + w_2 = 0
1_m' \bar{x} + s_1 = 1
-1_m' \bar{x} + s_2 = -1
1_n' \bar{y} + s_3 = 1
-1_n' \bar{y} + s_4 = -1
\bar{x} \ge 0, \bar{y} \ge 0, (s_1, s_2, s_3, s_4) \ge 0,
(v_1, v_2, v_3, v_4) \ge 0, w_1 \ge 0, w_2 \ge 0,
s_1 v_1 = s_2 v_2 = s_3 v_3 = s_4 v_4 = \bar{x}' w_1 = \bar{y}' w_2 = 0,
```

其中 \(\bar{x} \in R^n, \bar{y} \in R^n, w_1 \in R^m, w_2 \in R^n, \{s'_1, s'_2, s'_3, s'_4, v'_1, v'_2, v'_3, v'_4\} \subseteq R,\) 且 \(A\) 和 \(B\) 是 \(m \times n\) 矩阵。上述系统代表以下类型的线性互补问题：

```
w - Mz = q, w \ge 0, z \ge 0, \text{and } w'z \ge 0, (7)
```

其中 \(w' = [w'_1 w'_2 s'_1 s'_2 s'_3 s'_4], z' = [\bar{x}' \bar{y}' v_1 v_2 v_3 v_4], q' = [0' 0' 1 -1 1 -1],\) 且

```
M = \left[ \begin{array}{cccccc}
0 & A & 1_m & -1_m & 0 & 0 \\
B' & 0 & 0 & 0 & 1_n & -1_n \\
-1_m' & 0 & 0 & 0 & 0 & 0 \\
1_m' & 0 & 0 & 0 & 0 & 0 \\
0 & -1_n' & 0 & 0 & 0 & 0 \\
0 & 1_n' & 0 & 0 & 0 & 0
\end{array} \right]
```

其中 0 表示适当阶数的零矩阵。

- b. 对于任何 \( z' = [\bar{x}' \bar{y}' v_1 v_2 v_3 v_4] \)，我们有 \( z'Mz = \bar{x}'A\bar{y} + \int_m \bar{v}(v_1 - v_2) + \bar{x}'B\bar{y} + \int_n \bar{v}(v_3 - v_4) + \int_m \bar{v}(v_1 - v_1) + \int_n \bar{v}(v_4 - v_3) = \bar{x}'(A + B)\bar{y} \)。因此，如果矩阵 \( A + B \) 是非负的，则矩阵 \( M \) 是半正的。然而，即便如此，矩阵 \( M \) 不一定是半正严格的。要看到这一点，请注意 \( (M + M')z = [\bar{x}'(A' + B') \bar{x}'(A + B) 0 0 0] \)。因此，\( (M + M')z \neq 0 \) 当且仅当 \( [\bar{x}'(A' + B'), \bar{x}'(A + B)] \neq 0 \)。但是，例如，考虑以下矩阵 \( A + B \)：
\( A + B = \begin{bmatrix} 2 & 4 \\ 0 & 10 \end{bmatrix} \)。在此，对于 \( \bar{x}' = [0 1] \) 和 \( \bar{y}' = [1 0] \)，我们有 \( z'Mz = \bar{x}'(A + B)\bar{y} = 0 \)，其中 \( z \ge 0 \)（对于任何 \( (v_1', v_2', v_3', v_4') \ge 0 \)），但 \( \bar{x}'(A + B) = [0 10] \) 和 \( \bar{y}'(A' + B') = [2 0] \)，即，\( [M + M']z \neq 0 \)，这意味着本例中的矩阵 \( M \) 不是半正严格的。尽管如此，对于每个双矩阵博弈，都存在一个平衡对，如 Guillermo Owen 在《博弈论》（Academic Press, 第二版，1982）中所证明。

- c. 对于给定矩阵 \( A \) 和 \( B \)，部分 (a) 中用于寻找平衡的 LP 问题 P1 和 P2 的对给出如下：

\( (\bar{x}_1, \bar{x}_2) \) 求解 P1：
最小化 \( x_1(3\bar{y}_1 + 2\bar{y}_2 + 3\bar{y}_3) + x_2(\bar{y}_1 + 3\bar{y}_2 + 4\bar{y}_3) \)
受约束于 \( x_1 + x_2 = 1 \leftarrow u_1 \)
\( (x_1, x_2) \ge 0 \)。

\( (\bar{y}_1, \bar{y}_2, \bar{y}_3) \) 求解 P2：
最小化 \( (2\bar{x}_1 + 3\bar{x}_2)y_1 + (4\bar{x}_1 + 2\bar{x}_2)y_2 + (3\bar{x}_1 + \bar{x}_2)y_3 \)
受约束于 \( y_1 + y_2 + y_3 = 1 \leftarrow u_2 \)
\( (y_1, y_2, y_3) \ge 0 \)。

问题 P1 和 P2 的对偶问题 D1 和 D2 分别如下：

D1：最大化 \( u_1 \)
受约束于 \( u_1 \le 3\bar{y}_1 + 2\bar{y}_2 + 3\bar{y}_3 \leftarrow x_1 \)
\( u_1 \le \bar{y}_1 + 3\bar{y}_2 + 4\bar{y}_3 \leftarrow x_2 \)




D2: 最大化 \( u_2 \)
受约束于 \( u_2 \le 2\overline{x}_1 + 3\overline{x}_2 \leftarrow y_1 \)
\( u_2 \le 4\overline{x}_1 + 2\overline{x}_2 \leftarrow y_2 \)
\( u_2 \le 3\overline{x}_1 + \overline{x}_2 \leftarrow y_3 \)

我们可以如第(a)部分一样制定一个LCP，并使用互补主元算法来确定一个均衡对。然而，假设 \(\overline{x} > 0\)，根据D1的互补松弛条件，我们得到 \(u_1 = 3\overline{y}_1 + 2\overline{y}_2 + 3\overline{y}_3 = \overline{y}_1 + 3\overline{y}_2 + \overline{y}_3\)，这与 \(\overline{y}_1 + \overline{y}_2 + \overline{y}_3 = 1\) 共同给出 \(\overline{y}_1 = 1/3\) 和 \((\overline{y}_2 + \overline{y}_3) = 2/3\)。可以验证 \(\overline{y} > 0\) 从D2得出矛盾。然而，令 \(\overline{y}_2 = 0\)，我们得到 \((\overline{y}_1, \overline{y}_2, \overline{y}_3) = (\frac{1}{3}, 0, \frac{2}{3})\) 和 \(u_1 = 3\)，这由D2中的互补松弛条件和P1中的原始可行性得出 \(u_2 = 2\overline{x}_1 + 3\overline{x}_2 = 3\overline{x}_1 + \overline{x}_2\) 和 \(\overline{x}_1 + \overline{x}_2 = 1\)，即 \((\overline{x}_1, \overline{x}_2) = (\frac{2}{3}, \frac{1}{3})\)，其中 \(\overline{u}_2 = \frac{7}{3}\)。现在，可以验证 \((\overline{x}_1, \overline{x}_2) = (\frac{2}{3}, \frac{1}{3})\)，\(\overline{u}_1 = 3\)，\((\overline{y}_1, \overline{y}_2, \overline{y}_3) = (\frac{1}{3}, 0, \frac{2}{3})\)，\(\overline{u}_2 = \frac{7}{3}\) 满足与问题对(P1, D1)和(P2, D2)相关的原始-对偶最优性条件。因此，这给出了给定双矩阵游戏的一个均衡对。

## 11.18

- a. 假设矩阵 \(\begin{bmatrix} H & A' \\ A & 0 \end{bmatrix}\) 是奇异的。那么存在一个非零向量 \([x' \ y']\)，其中 \(x \in R^n\) 且 \(y \in R^m\)，使得

  \(Hx + A'y = 0 \quad (1)\)
  \(Ax = 0 \quad (2)\)

  用 \(x'\) 左乘(1)并用 \(y'\) 左乘(2)，我们得到

  \(x'Hx + x'A'y = 0\)
  \(y'Ax \quad = 0, \text{即，} x'A'y = 0,\)

  这得出 \(x'Hx = 0\)。现在，如果 \(x = 0\)，则 \(y \neq 0\)，但(1)通过 \(A'y = 0\) 得出 \(y=0\)，因为 \(A'\) 有满列积，这是一个矛盾。因此，\(x \neq 0\)。但是，那么由(2)，我们必须有 \(x'Hx > 0\)，因为矩阵 \(H\) 在 \(A\) 的零空间上是正定的。这与前述 \(x'Hx = 0\) 的陈述矛盾。因此，给定的矩阵是非奇异的。\(\square\)

- b. 问题QP的KKT系统由以下给出

  ```
  Hx + A'v = -c (3)
  Ax = b. (4)
  ```

  这具有形式

  ```
  \begin{bmatrix} H & A' \\ A & 0 \end{bmatrix} \begin{bmatrix} x \\ v \end{bmatrix} = \begin{bmatrix} -c \\ b \end{bmatrix}.
  ```

  因此根据第(a)部分得出唯一解。

- c. 考虑KKT系统(3)–(4)。由于矩阵 \(H\) 是正定的，因此非奇异，方程(3)得出 \(x = -H^{-1}(c + A'v)\)。为了计算 \(v\)，我们将此 \(x\) 的表达式代入方程(4)以得到 \(AH^{-1}A'v = -(AH^{-1}c + b)\)。由于 \(H\) 是正定的且 \(A\) 有满行秩，\(AH^{-1}A'\) 也是正定的，因此非奇异。这给出 \(v = -(AH^{-1}A')^{-1}(AH^{-1}c + b)\)。因此，

  ```
  x = -H^{-1}c + H^{-1}A'(AH^{-1}A')^{-1}(AH^{-1}c + b).
  ```

  由于KKT条件对QP是必要且充分的，这得出了QP的唯一最优解。

## 11.19

- a. 令 \(x = x_k + d\)。那么

  ```
  c'x + \frac{1}{2}x'Hx = c'd + \frac{1}{2}d'Hd + x'_kHd + c'x_k + \frac{1}{2}x'_kHx_k, (1)
  ```

  并且对于每个 \(i \in W_k\)，我们有

  ```
  A'_ix - b_i = A'_ix_k + A'_id - b_i = A'_id. (2)
  ```

  因此，从(1)和(2)，(11.74)中给出的问题等价于问题QP($x_k$)，在从目标函数中丢弃(1)中的常数项 $c^T x_k + \frac{1}{2} x_k^T H x_k$ 之后。因此，如果 $d_k$ 求解QP($x_k$)，那么 $x_k + d_k$ 求解(11.74)中给出的问题。

- b. 问题QP($x_k$)的必要且充分的KKT条件在最优性处意味着 \(c + Hx_k + Hd_k + \sum_{i \in W_k} A_i^* v_i^* = 0\)，其中 \(i \in W_k\) 的 \(v_i^*\) 是与约束 \(A_i^T d = 0\)（\(i \in W_k\)）相关的最优拉格朗日乘数。如果 \(d_k = 0\)，那么 \(v_i^*, i \in W_k\)，求解系统

  $c + Hx_k + \sum_{i \in E} A_i^* v_i^* + \sum_{i \in I_k} A_i^* v_i^* = 0.$ (3)

  但是，原始问题QP在 \(x_k\) 处的KKT系统如下（除了 \(x_k\) 的原始可行性外）：

  $c + Hx_k + \sum_{i \in E} A_i^* v_i + \sum_{i \in I_k} A_i^* v_i = 0,$
  $v_i \ge 0 \text{ for all } i \in I_k.$

  因此，如果对于所有 \(i \in I_k\) 都有 \(v_i^* \ge 0\)，那么(3)意味着 \(x_k\) 是QP的KKT点，因此对该问题是最优的。

- c. 考虑给定的可行解 \(x_k\)。如果作为问题QP($x_k$)最优解找到的方向向量 \(d_k\) 不是零向量，则沿方向 \(d_k\) 进行移动。如果 \(x_k + d_k\) 是可行的，那么下一个迭代 \(x_{k+1} = x_k + d_k\) 即是可行解。如果 \(x_k + d_k\) 不是可行解，那么我们计算 \(x_{k+1} = x_k + \alpha_k d_k\)，其中 \(\alpha_k\) 是沿 \(d_k\) 保持可行性的最大步长，通过练习中给出的方程计算得出。要验证这一点，请注意对于所有 \(i \in W_k\) 都有 \(A_i^T x_k = b_i\)，并且对于所有 \(i \in W_k\) 都有 \(A_i^T d_k = 0\)，因为 \(d_k\) 求解问题QP($x_k$)。

  因此，对于所有 \(i \in W_k\) 和任何 \(\alpha \ge 0\)，都有 \(A_i^T(x_k + \alpha d_k) = b_i\)。这意味着对于任何 \(\alpha \ge 0\)，工作集 \(W_k\) 中的所有约束在 \(x_k + \alpha d_k\) 处保持活性，因此在 \(\alpha = \alpha_k\) 处也是如此。另一方面，对于任何 \(i \notin I_k\)，要么有 \(A_i^T d_k \le 0\)，要么有 \(A_i^T d_k > 0\)。在前一种情况下，由于 \(A_i^T x_k \le b_i\)，该第 \(i\) 个约束对于任何步长 \(\alpha \ge 0\) 都将被满足。在后一种情况下，可行性要求 \(A_i^T(x_k + \alpha d_k) \le b_i\)，即

  \(\alpha \le \frac{b_i - A_i^T x_k}{A_i^T d_k} \quad (\text{因为 } A_i^T d_k > 0). \quad (4)\)

  因此，保持 \(x_{k+1} \equiv x_k + \alpha_k d_k\) 可行性的最大步长 \(\alpha_k\) 由(4)和前述论证给出如下：

  \(\alpha_k = \min_{i \notin I_k : A_i^T d_k > 0} \left[ \frac{b_i - A_i^T x_k}{A_i^T d_k} \right]^+, \quad (5)\)

  如练习中所述，在某些 \(i = q\) 处取得。因此，我们已经证明，如果算法以可行解 \(x_1\) 初始化，那么在整个算法过程中都保持可行性。

  接下来，我们表明如果 \(d_k \neq 0\)，那么 \(f(x_{k+1}) < f(x_k)\)。请注意，\(d = 0\) 是问题QP(\(x_k\))的一个可行解。因此，根据 \(d_k\) 的最优性及其唯一性（根据练习11.18），我们有

  \(\nabla f(x_k)^T d_k + \frac{1}{2} d_k^T H d_k < 0, \quad (6)\)

  其中 \(f(x)\) 是问题QP的目标函数。但是，由于 \(H\) 是正定的（PD）且 \(d_k \neq 0\)，所以 \(\frac{1}{2} d_k^T H d_k > 0\)，因此 \(\nabla f(x_k)^T d_k < 0\)。这表明 \(d_k\) 是在 \(x_k\) 处的下降方向。此外，由于 \(f(x)\) 是二次函数，\(f(x_k + \alpha d_k) = f(x_k) + \alpha \nabla f(x_k)^T d_k +\)

  \(\frac{1}{2} \alpha^2 d_k^T H d_k = f(x_k) + \alpha \nabla f(x_k)^T d_k + \frac{1}{2} d_k^T H d_k) + \frac{1}{2} \alpha(\alpha - 1) d_k^T H d_k\)，因此，根据(6)，每当 \(0 < \alpha \le 1\) 且 \(d_k \neq 0\) 求解 QP\((x_k)\) 时，就有 \(f(x_k + \alpha d_k) < f(x_k)\)。在给定的算法中，如果找到下降方向，那么因为如果 \(x_k + d_k\) 可行我们取 \(\alpha_k = 1\)，否则，由(5)计算的 \(\alpha_k\) 必然位于区间 \((0, 1)\) 中，所以我们有 \(f(x_{k+1}) < f(x_k)\)。前述分析断言，算法要么验证可行解是最优的，要么，如第(b)部分所述，经过有限次工作集缩减，找到一个 \(d_k \neq 0\)，它产生一个严格更好的可行解，如第(c)部分所述。

  现在，反之，假设算法不在有限步内终止，从而产生无限次迭代。在任何一次迭代中，只要 \(d_k = 0\)，那么要么验证了最优性，要么，经过有限次工作集缩减后，算法要么停止于最优解，要么实现严格下降。一旦发生后一种情况，相同的工作集就不能与(11.74)一起出现并产生 \(d_k = 0\)，因为这将意味着（根据(11.74)解的唯一性）之前的迭代重复了，这与严格下降性质矛盾。因此，由于只有有限个 \(W\)-集，并且 \(W\)-集与事件 \(d_k = 0\) 的每种组合在严格下降步之后不能再次出现，我们必须在有限次迭代后的无限序列中有 \(d_k \neq 0\)，并且每次迭代随后都产生严格下降。现在，在每次这样的迭代中，要么对应于某个 \(W_k\)-集的(11.74)的最优解 \(x_k + d_k\) 对QP是可行的，要么，算法通过一系列向 \(W\)-集添加索引的过程，由于严格下降性质，必须在有限次内用不同的 \(W\)-集产生对QP的可行性。然而，由于这样的 \(W\)-集只有有限个可能，这与产生无限序列相矛盾。因此，算法是在有限步内收敛的。

- d. 待求解的示例11.2.1的问题如下：

  最小化
  \(-2x_1 - 6x_2 + x_1^2 - 2x_1x_2 + 2x_2^2\)
  受约束于
  \(x_1 + x_2 \le 2\)




-x_1 + 2x_2 \le 2
x_1 \ge 0, x_2 \ge 0.

因此，对于上述四个不等式（$E = \emptyset, I = \{1, 2, 3, 4\}$），我们有

$A_1 = \begin{bmatrix} 1 \\ 1 \end{bmatrix}, A_2 = \begin{bmatrix} -1 \\ 2 \end{bmatrix}, A_3 = \begin{bmatrix} -1 \\ 0 \end{bmatrix}, A_4 = \begin{bmatrix} 0 \\ 1 \end{bmatrix}, c = \begin{bmatrix} -2 \\ -6 \end{bmatrix}, \text{和}
H = \begin{bmatrix} 2 & -2 \\ -2 & 4 \end{bmatrix}.$

下面，我们用上标 $k$ 表示向量 $x^k$ 和 $d^k$，以将它们与它们的分量区分开来。

### 第 1 次迭代:

$x^1 = [0 \ 0]^t, W_1 = I_1 = \{3, 4\}.$

QP(x^1): 最小化 $-2d_1 - 6d_2 + d_1^2 - 2d_1d_2 + 2d_2^2$ 受约束于 $d_1 = 0, d_2 = 0.$

最优解是 $d^1 = [0 \ 0]^t$，其中 QP(x^1) 在 $d^1$ 处的 KKT 系统给出 $v_3 = -2$ 和 $v_4 = -6$。因此，我们从工作集中删除约束 $i=4$。这给出了

$W_2 = I_2 = \{3\}, x^2 = x^1 = [0 \ 0]^t.$

### 第 2 次迭代:

$x^2 = [0 \ 0]^t, W_2 = I_2 = \{3\}.$

QP(x^2): 最小化 $-2d_1 - 6d_2 + 2d_1^2 - d_1d_2 + 2d_2^2$ 受约束于 $d_1 = 0.$

最优解是 \( d^2 = [0 \ 3/2]' \)。解 \( x^2 + d^2 \) 违反了约束 \( i=2 \)，因此我们需要按以下方式确定步长 \( \alpha_2 < 1 \)：

对于约束 \( i=2 \)：\( A_2^T d^2 = 3 \) 和 \( b_2 - A_2^T x^2 = 2 \)。

因此，\( \alpha_2 = 2/3 \)，且 \( q=2 \)。这给出了 \( W_3 = I_3 = \{2, 3\} \)，以及 \( x^3 = x^2 + \alpha_2 d^2 = [0 \ 1]' \)。

### 第 3 次迭代:

\( x^3 = [0 \ 1]' \)，\( W_3 = I_3 = \{2, 3\} \).

QP(x^3): 最小化 \( -4d_1 - 2d_2 + d_1^2 - 2d_1d_2 + 2d_2^2 \)
受约束于 \( -d_1 + 2d_2 = 0 \)
\( d_1 = 0 \).

最优解是 \( d^3 = [0 \ 0]' \)，其中 QP(x^3) 在 $d^3$ 处的 KKT 系统给出 $v_2 = 1$ 和 $v_3 = -5$。因此，我们从工作集中删除约束 $i=3$。这给出了

\( W_4 = I_4 = \{2\}, x^4 = x^3 = [0 \ 1]' \).

### 第 4 次迭代:

\( x^4 = [0 \ 1]' \)，\( W_4 = I_4 = \{2\} \).

QP(x^4): 最小化 \( -4d_1 - 2d_2 + d_1^2 - 2d_1d_2 + 2d_2^2 \)
受约束于 \( -d_1 + 2d_2 = 0 \).

最优解是 \( d^4 = [5 \ 5/2]' \)。解 $x^4 + d^4$ 仅违反了约束 $i=1$，因此步长 $\alpha_4$ 计算为

\( \alpha_4 = \frac{b_1 - A_1^T x^4}{A_1^T d^4} = \frac{1}{7.5} = \frac{2}{15} \).

且 $q = 1$。这给出了 $W_5 = I_5 = \{1, 2\}$，以及 $x^5 = x^4 + \alpha_4 d^4 = [2/3 \ 4/3]^T$。

### 第 5 次迭代:

\( x^5 = [2/3 \ 4/3]^T \)，\( W_5 = I_5 = \{1, 2\} \).

**QP(\( x^5 \)) :** 最小化 \( -\frac{10}{3} d_1 - 2d_2 + d_1^2 - 2d_1d_2 + 2d_2^2 \) 受约束于 \( d_1 + d_2 = 0 \)，\( -d_1 + 2d_2 \ge 0 \).

最优解是 \( d^5 = [0 \ 0]^T \)，其中 QP(\( x^5 \)) 在 $d^5$ 处的 KKT 系统给出 $v_1 = 25/9$ 和 $v_2 = -4/9$。因此，我们从工作集中删除约束 $i = 2$，这给出了 $W_6 = I_6 = \{1\}$，$x^6 = x^5 = [2/3 \ 4/3]^T$。

### 第 6 次迭代:

\( x^6 = [2/3 \ 4/3]^T \)，\( W_6 = I_6 = \{1\} \).

**QP(\( x^6 \)) :** 最小化 \( -\frac{10}{3} d_1 - 2d_2 + d_1^2 - 2d_1d_2 + 2d_2^2 \) 受约束于 \( d_1 + d_2 = 0 \).

最优解是 \( d^6 = [2/5 \ -2/15]^T \)。解 $x^6 + d^6 = [4/5 \ 6/5]^T$ 满足 QP 的所有约束，因此我们取 $x^7 = [4/5 \ 6/5]^T$，其中 $W_7 = I_7 = \{1\}$。

### 第 7 次迭代:

\( x^7 = [4/5 \ 6/5]^T \)，\( W_7 = I_7 = \{1\} \).

**QP(\( x^7 \)) :** 最小化 \( -\frac{14}{5} d_1 - \frac{14}{5} d_2 + d_1^2 - 2d_1d_2 + 2d_2^2 \)
受约束于 \( d_1 + d_2 = 0 \).

最优解是 \( d^7 = [0 \ 0]^t \)，其中 QP(\( x^7 \)) 在 $d^7$ 处的 KKT 系统给出 $v_1 = 14/5$。因此我们停止，将 $x^* = [4/5 \ 6/5]^t$ 作为问题 QP 的最优解。

## 11.22 矩阵 \( H \) 是半正定的，因此 \( f(x) = c^t x + \frac{1}{2} x^t H x \) 是凸的。由于 \( f \) 也是可微的，这意味着当且仅当 \( f(x) \) 在 \( R^n \) 中从下方无界时，它才没有最小化解，而这当且仅当不存在使得 \( \nabla f(x) = 0 \) 的向量 \( x \) 时发生。由于 \( \nabla f(x) = c + Hx \)，证明完成。

## 11.23 a. 假设 \( G_r x \le g_r \) 由其余不等式 \( G_i x \le g_i \)（\( i = 1, ..., \overline{m}, i \ne r \)）蕴含。将后者约束表示为 \( \bar{G}x \le \bar{g} \)。那么根据 LP 对偶性，我们有

\( g_r \ge \max \{ G_r x : \bar{G}x \le \bar{g} \} = \min \{ \bar{g}^t u : u^t \bar{G} = G_r, u \ge 0 \} \).

因此，由于存在最优解（给定 \( \bar{G}x \le \bar{g} \) 的可行性以及 \( g_r < \infty \)），我们有

存在 \( \bar{u} \ge 0 : \bar{u}^t \bar{G} = G_r \) 且 \( \bar{g}^t \bar{u} \le g_r \)。 (1)

现在，对于任何 \( k \in \{1, ..., \overline{m}\} \setminus \{r\} \)，考虑 RLT 约束

[(g_r - G_r x)(g_k - G_k x)]_L \ge 0 (2)

其中 \( [\cdot]_L \) 表示在代换 (11.16) 下 \( [\cdot] 中的表达式的线性化版本。我们需要证明 (2) 由其余 RLT 不等式蕴含，这些不等式特别包括以下内容：

[(g_k - G_k x)(\bar{g} - \bar{G}x)]_L \ge 0. (3)

将 (3) 与 (1) 给出的 \( \bar{u} \ge 0 \) 取内积得到

[(g_k - G_k x)(\bar{u}^t \bar{g} - G_r x)]_L \ge 0，

即，(g_k - G_k x)\bar{u}^t \bar{g} - [(g_k - G_k x)(G_r x)]_L \ge 0. (4)

但根据 (1) 有 \bar{u}^t \bar{g} \le g_r，且根据 RLT 系统的可行性有 (g_k - G_k x) \ge 0，因此 (4) 蕴含

(g_k - G_k x)g_r - [(g_k - G_k x)(G_r x)]_L \ge 0，

即，[(g_k - G_k x)(g_r - G_r x)]_L \ge 0，或者说 (2) 成立。

b. 对于示例 11.28，请注意定义不等式的加权和

{\frac{1}{8}(120 - 3x_1 - 8x_2 \ge 0) + \frac{3}{8}(x_1 \ge 0)} 得到 (15 - x_2) \ge 0 (5)

因此 $x_2 \le 15$ 由 $3x_1 + 8x_2 \le 120$ 和 $x_1 \ge 0$ 蕴含。相应地，在部分 (a) 的记法中，任何类型的 RLT 不等式

[(15 - x_2)(g_k - G_k x)]_L \ge 0 (6)

均由其余 RLT 不等式蕴含，这些不等式特别包括以下 RLT 限制：

[(120 - 3x_1 - 8x_2)(g_k - G_k x)]_L \ge 0 (7a)

[x_1(g_k - G_k x)]_L \ge 0, (7b)

如同在 (5) 中通过对 (7a) 和 (7b) 分别加权 1/8 和 3/8 并求和得到 (6) 所示。

省略 $(15 - x_2) \ge 0$ 的成对乘积得到的 15 个 RLT 不等式由下方练习 11.24 的解中 LP($\Omega^1$) 的约束给出，其中该 LP 产生与示例 11.2.8 中 LP($\Omega$) 相同的最优值（和解）。

## 11.24 考虑 LP($\Omega^1$)。由于 $x_2 \le 15$ 由第二个结构约束蕴含，我们将其从表述中删除，并考虑以下边界和约束因子：

- \(x_1 \ge 0\)
- \(x_2 \ge 0\)
- \(24 - x_1 \ge 0\)
- \(24 + 3x_1 - 4x_2 \ge 0\)
- \(120 - 3x_1 - 8x_2 \ge 0\).

对这些因子（系统地）取成对乘积，包括自乘，产生 \(\binom{5+1}{2} = \binom{6}{2} = 15\) 个约束，从而得到以下表述（请注意上述限制均由 LP($\Omega^1$) 的约束蕴含）：

### LP(\(\Omega^1\)) : 最小化 \(-w_{11} - w_{22} + 24x_1 - 144\)
受约束于
- \(w_{11} \ge 0\)
- \(w_{12} \ge 0\)
- \(24x_1 - w_{11} \ge 0\)
- \(24x_1 + 3w_{11} - 4w_{12} \ge 0\)
- \(120x_1 - 3w_{11} - 8w_{12} \ge 0\)
- \(w_{22} \ge 0\)
- \(24x_2 - w_{12} \ge 0\)
- \(24x_2 + 3w_{12} - 4w_{22} \ge 0\)
- \(120x_2 - 3w_{12} - 8w_{22} \ge 0\)
- \(576 + w_{11} - 48x_1 \ge 0\)
- \(576 - 48x_1 - 96x_2 - 3w_{11} + 4w_{12} \ge 0\)
- \(2880 - 192x_1 + 192x_2 + 3w_{11} + 8w_{12} \ge 0\)
- \(576 + 9w_{11} + 16w_{22} + 144x_1 - 192x_2 - 24w_{12} \ge 0\)
- \(2880 + 288x_1 - 672x_2 - 9w_{11} - 12w_{12} + 32w_{22} \ge 0\)
- \(14400 + 9w_{11} + 64w_{22} - 720x_1 - 1920x_2 + 48w_{12} \ge 0\).

最优解由 \((\bar{x}_1, \bar{x}_2, \bar{w}_{11}, \bar{w}_{12}, \bar{w}_{22}) = (8, 6, 192, 48, 72)\) 给出，其中 \(v[\text{LP}(\Omega^1)] = -216\)。解 \((\bar{x}_1, \bar{x}_2) = (8, 6)\) 是原问题 NQP 的一个可行解，目标值为 \(-52\)。因此目前，$(x_1^*, x_2^*) = (8, 6)$，其中 $v^* = -52$ 且 $LB = -216$。如同示例 11.2.8 中一样，我们在 $x_1$ 处取值 $8 \in (0, 24)$ 进行分支，以获得以下划分：

![](img/2ce420a32f8b3962c0be959feb5a63d9_161_0.png)

### LP(\(\Omega^2\)) 的表述 :

考虑以下边界和约束因子限制：

- \(x_1 \ge 0\) (1a)
- \(x_2 \ge 0\) (1b)
- \(8 - x_1 \ge 0\) (1c)
- \(24 + 3x_1 - 4x_2 \ge 0\) (1d)

请注意 (1d) 和 (1c) 蕴含 $x_2 \le 12$（因此，$x_2 \le 15$ 被蕴含），且 (1c) 和 $x_2 \le 12$ 蕴含 $3x_1 + 8x_2 \le 24 + 96 = 120$。因此对于 LP(\(\Omega^2\))，我们只需考虑 (1a–d) 的 \(\binom{4+1}{2} = 10\) 个成对乘积，包括自乘。这给出了以下表述：

**LP(\(\Omega^2\)) :** 最小化 \(-w_{11} - w_{22} + 24x_1 - 144\)
受约束于 \(w_{11} \ge 0\)
\(w_{12} \ge 0\)
\(8x_1 - w_{11} \ge 0\)





24x_1 + 3w_{11} - 4w_{12} \ge 0
w_{22} \ge 0
8x_2 - w_{12} \ge 0
24x_2 + 3w_{12} - 4w_{22} \ge 0
64 + w_{11} - 16x_1 \ge 0
192 - 32x_2 - 3w_{11} + 4w_{12} \ge 0
576 + 9w_{11} + 16w_{22} + 144x_1 - 192x_2 - 24w_{12} \ge 0.

The optimal solution to LP(\(\Omega^2\)) is given by \((\overline{x}_1, \overline{x}_2, \overline{w}_{11}, \overline{w}_{12}, \overline{w}_{22}) = (0, 6, 0, 0, 36)\) with \(v[\text{LP}(\Omega^2)] = -180\). The solution \((\overline{x}_1, \overline{x}_2) = (0, 6)\) is feasible to NPQ with objective value -180. Hence, since \(-180 < -52\), we update \((x_1^*, x_2^*) = (0, 6)\) and \(v^* = -180\), and we fathom Node 2.

### Formulation of LP(\(\Omega^3\))

Consider the following bound-and constraint-factors:

- 1. \(x_1 - 8 \ge 0\) (2a)
- 2. \(x_2 \ge 0\) (2b)
- 3. \(24 - x_1 \ge 0\) (2c)
- 4. \(24 + 3x_1 - 4x_2 \ge 0\) (2d)
- 5. \(120 - 3x_1 - 8x_2 \ge 0.\) (2e)

Note that these are all the original restrictions of the problem except for \(x_1 \ge 0\), which is implied by (2a), and \(x_2 \le 15\), which is implied by (2a) and (2e), where the latter actually yield \(x_2 \le 12\). Hence, taking pairwise products of (2a) - (2e), including self-products, produces the following model with \(\binom{6}{2} = 15\) constraints:

LP(\(\Omega^3\)) : Minimize \(-w_{11} - w_{22} + 24x_1 - 144\)
subject to
\(64 + w_{11} - 16x_1 \ge 0\)
\(w_{12}^2 - 8x_2 \ge 0\)
\(32x_1 - w_{11} - 192 \ge 0\)
- \(3w_{11} - 4w_{12} + 32x_2 - 192 \ge 0\)
- \(144x_1 + 64x_2 - 3w_{11} - 8w_{12} - 960 \ge 0\)
- \(w_{22} \ge 0\)
- \(24x_1 - w_{12} \ge 0\)
- \(24x_2 + 3w_{12} - 4w_{22} \ge 0\)
- \(120x_2 - 3w_{12} - 8w_{22} \ge 0\)
- \(576 + w_{11} - 48x_1 \ge 0\)
- \(576 + 48x_1 - 96x_2 - 3w_{11} + 4w_{12} \ge 0\)
- \(2880 - 192x_1 + 192x_2 + 3w_{11} + 8w_{12} \ge 0\)
- \(576 + 9w_{11} + 16w_{22} + 144x_1 - 192x_2 - 24w_{12} \ge 0\)
- \(2880 + 288x_1 - 672x_2 - 9w_{11} - 12w_{12} + 32w_{22} \ge 0\)
- \(14400 + 9w_{11} + 64w_{22} - 720x_1 - 1920x_2 + 48w_{12} \ge 0.\)

The optimal solution to LP(\(\Omega^3\)) is given by \((\bar{x}_1, \bar{x}_2, \bar{w}_{11}, \bar{w}_{12}, \bar{w}_{22}) = (24, 6, 576, 144, 36)\) with objective value \(v(\text{LP}(\Omega^3)) = -180\). Also, the feasible solution \((\bar{x}_1, \bar{x}_2) = (24, 6)\) yields an objective value of -180 in Problem NPQ. Hence, we fathom Node 3 as well, and the solutions \((x_1^*, x_2^*)\) equal to (0, 6) or (24, 6) are alternative optimal solutions to Problem NPQ of objective value -180.

## 11.36 By substituting \(\Delta_j = \mu_{j+1} - \mu_j\) as given in Exercise 11.35 in the \(\delta\)-form: we obtain the following representation for x:

```
x = \mu_1 + \sum_{j=1}^{k-1} (\mu_{j+1} - \mu_j) \delta_j = \mu_1 + \sum_{j=2}^{k-1} \mu_j \delta_{j-1} + \mu_k \delta_{k-1} - \sum_{j=2}^{k-1} \mu_j \delta_j - \mu_1 \delta_1
= \mu_1(1 - \delta_1) + \sum_{j=2}^{k-1} \mu_j (\delta_{j-1} - \delta_j) + \mu_k \delta_{k-1}.
```

Hence,

```
x = \sum_{j=1}^{k-1} \mu_j (\delta_{j-1} - \delta_j) + \mu_k \delta_{k-1}. \quad (1)
```

where \(\delta_0 \equiv 1\). Therefore, the equations representing x in the \(\lambda\)-form and in the \(\delta\)-form are equivalent if \(\delta_j, j=1..k\), is as given in the exercise.

Next, define a \( k \times k \) matrix \( T = [t_{ij}] \), where \( t_{ii} = 1 \) for \( i = 1, \dots, k \), \( t_{i,i+1} = -1 \) for \( i = 1, \dots, k-1 \), and \( t_{ij} = 0 \) otherwise. Then, \( \lambda = T\delta \) where \( \lambda = (\lambda_1, \dots, \lambda_k)' \) and \( \delta = (\delta_0, \delta_1, \dots, \delta_{k-1})' \). The matrix \( T \) is upper triangular with ones along the diagonal, and is therefore invertible.

To see how the other restrictions in \( \lambda \) and \( \delta \) are related via this relationship, note that because \( \delta_0 = 1 \), \( 0 \le \delta_j \le 1 \) for \( j = 1, \dots, k-1 \), and because \( \delta_i = 0 \) implies that \( \delta_j = 0 \) for all \( j > i \), we have that all elements of the vector \( \lambda \) computed via \( \lambda = T\delta \) lie in the interval \( [0, 1] \). Moreover, \( e' \lambda = e' T\delta = \delta_0 = 1 \), where \( e \) is a conformable vector of ones. Also, since \( \delta = T^{-1}\lambda \), where \( T^{-1} \) is an upper triangular matrix whose diagonal entries and all entries above it are equal to 1, we obtain \( \delta_0 = 1 \) and \( 0 \le \delta_j \le 1 \) for \( j = 1, \dots, k-1 \) whenever \( \lambda_j \ge 0 \) for \( j = 1, \dots, k \) and \( \sum_{j=1}^k \lambda_j = 1 \). What remains to be verified is that the two nonlinear requirements are also equivalent.

Consider the requirement “ \( \lambda_p \lambda_q = 0 \) if \( \mu_p \) and \( \mu_q \) are not adjacent,” and suppose that for some \( p \in \{1, \dots, k-1\} \) we have \( \lambda_p > 0 \) and \( \lambda_{p+1} > 0 \). Then \( \lambda_j = 0 \) for the remaining indices \( j \). From the relationship between \( \lambda \) and \( \delta \) (in particular, using \( \delta = T^{-1}\lambda \)) we then obtain

\(\delta_j = 1\) for \( j = 0, 1, \dots, p-1 \)
\(\delta_p = \lambda_{p+1} = 1 - \lambda_p\), and
\(\delta_{p+r} = 0\) for \( r = 1, \dots, k-p \).

Also, if \( \lambda_p = 1 \) for some \( p \in \{1, \dots, k\} \) and \( \lambda_j = 0 \) for all \( j \neq p \), then \( \delta_j = 1 \) for \( j \le p \), and \( \delta_j = 0 \) for \( j > p \). Thus the requirement “ \( \delta_i > 0 \) implies that \( \delta_j = 1 \) for \( j < i \)” is met.

It can be shown similarly by viewing the form of \( \lambda = T\delta \) that if \( \delta_j, j = 0, 1, \dots, k-1 \), satisfy the restriction that “ \( \delta_j > 0 \) implies that \( \delta_j = 1 \) for \( j \)", then \(\hat{\lambda}_j, j=1,\dots,k\), are such that "\(\hat{\lambda}_p \hat{\lambda}_q = 0\) if \(\mu_p\) and \(\mu_q\) are not adjacent." Therefore, the two requirements are equivalent. This completes the proof of the equivalence of the two representations.

### 11.4.1

In the case of linear fractional programs, if the feasible region is not bounded, then an optimal solution may not exist. This does not necessarily mean that the objective function (to be minimized) is unbounded below. As opposed to linear programs we may be faced with the case where the objective function is bounded but does not attain its lower bound on the feasible region.

In particular, consider the line search along the direction identified in the exercise. Without loss of generality, suppose that the objective function \(f(x) = (p^T x + \alpha)/(q^T x + \beta)\) satisfies \(q^T x + \beta > 0\) for all \(x \in X = \{x : Ax = b, x \ge 0\}\). Consider the solution \(\bar{x}\) at which the search direction \(d = [d_B; d_N]\) satisfies \(d_N = e_j\) and \(d_B = -B^{-1} a_j \ge 0\), where \(e_j\) is the \(j\)th unit vector, so that \(d\) is a recession direction of \(X\). We then have

\(\theta(\lambda) \equiv f(\bar{x} + \lambda d) = \frac{p_B^T(\bar{x}_B + \lambda d_B) + p_N^T(\bar{x}_N + \lambda d_N) + \alpha}{q_B^T(\bar{x}_B + \lambda d_B) + q_N^T(\bar{x}_N + \lambda d_N) + \beta} = \frac{p_B^T \bar{x}_B + p_N^T \bar{x}_N + \alpha + \lambda [p_{N_j} - p_B^T B^{-1} a_j]}{q_B^T \bar{x}_B + q_N^T \bar{x}_N + \beta + \lambda [q_{N_j} - q_B^T B^{-1} a_j]}\)

i.e., in obvious notation, \(\theta(\lambda)\) is of the form

\(\theta(\lambda) \equiv f(\bar{x} + \lambda d) = \frac{p_0 + \lambda \bar{p}_j}{q_0 + \lambda \bar{q}_j}, \quad \text{where } \bar{q}_j \ge 0 \quad (1)\)

since \(q_0 + \lambda \bar{q}_j > 0, \forall \lambda \ge 0\). Note also from (1) that

\(\theta'(\lambda) = \frac{q_0 \bar{p}_j - p_0 \bar{q}_j}{[q_0 + \lambda \bar{q}_j]^2} < 0, \quad \forall \lambda \ge 0 \text{ by Lemma 11.4.2.} \quad (2)\)

Now, consider the following two cases:

Case (i): \(\bar{q}_j = 0\). In this case, since \(q_0 = q^T \bar{x} + \beta > 0\), we get from (2) that \(\bar{p}_j < 0\), and so this implies from (1) that \(\theta(\lambda) \to -\infty\) as \(\lambda \to \infty\), and the objective value is indeed unbounded by moving from \(\bar{x}\) along the direction \(d\).

Case (ii): \(\bar{q}_j > 0\). In this case, \(\theta(\lambda) \to \bar{p}_j / \bar{q}_j\), where from (2), we get \(-\infty < \bar{p}_j / \bar{q}_j < p_0/q_0 = f(\bar{x})\). Hence, in this case, the objective value decreases toward the finite lower bounding value \(\bar{p}_j / \bar{q}_j\) as \(\lambda \to \infty\).

## 11.42

- a. For any \(\lambda'_1\) and \(\lambda'_2 \in R\), and for any \(\alpha \in [0, 1]\) we have

```
\(\theta(\alpha \lambda'_1 + (1-\alpha)\lambda'_2) = f[x + (\alpha \lambda'_1 + (1-\alpha)\lambda'_2)d]\)
\(= f[\alpha x + (1-\alpha)x + (\alpha \lambda'_1 + (1-\alpha)\lambda'_2)d]\)
\(= f[\alpha(x + \lambda'_1 d) + (1-\alpha)(x + \lambda'_2 d)]\)
\(\ge \min \{f(x + \lambda'_1 d), f(x + \lambda'_2 d)\} = \min \{\theta(\lambda'_1), \theta(\lambda'_2)\}.\)
```

Here, the above inequality follows from the assumed quasiconcavity of the function \(f(x)\). The foregoing derivation shows that the function \(\theta(\lambda)\) is also quasiconcave.

- b. From Theorem 3.5.3, we can conclude that the minimum of the function \(f(x + \lambda d)\) over an interval \([0, b]\) must occur at one of the two endpoints. However, at \(\lambda = 0\) we have \(\theta'(0) = \nabla f(x)' d < 0\), and so the minimum value must occur for \(\lambda = b\).

- c. By Lemma 11.4.1, the given fractional function is quasiconcave, and so from Part (b), in the case of the convex simplex method, the linear search process reduces to evaluating \(\lambda'_{max}\), and then directly setting \(\lambda'_k\) equal to \(\lambda'_{max}\). (Also, see Lemma 11.4.2 for a related argument.)

## 11.47

By defining \(x_0 \equiv f_2(x)\), we obtain the following equivalent problem:

```
Minimize \(f_1(x) + x_0^{-1} f_3(x)\)
subject to \(x_0 = f_2(x)\).
```




然而，由于函数 \( f_2(x) \) 和 \( f_3(x) \) 取正值，且目标函数需最小化，我们可以将等式约束替换为不等式 \( x_0 \ge f_3(x) \)，因为该约束在最优时会自动作为等式满足。此外，由于 \( f_2(x) \) 对任何正 \( x \) 均为正，\( x_0 \) 亦然。这使我们可以将问题改写如下：

$$
\text{Minimize } \{ f_1(x) + x_0^\alpha f_3(x) : x_0^{-1} f_2(x) \le 1, x > 0 \}. \tag{1}
$$

最后，请注意，若函数 \( h(x) \) 是 \( x_1, ..., x_n \) 的一个正多项式，且 \( x_0 > 0 \)，则对任意实数 \( a \)，\( x_0^a h(x) \) 是 \( x_0, x_1, ..., x_n \) 的一个正多项式。另外，正多项式函数之和也是一个正多项式。因此，由 (1) 给出的问题属于标准正多项式几何规划形式。

数值示例可重述如下：

$$
\begin{aligned}
\text{Minimize } & 2x_1^{-1/3} x_2^{-1/6} + x_0^{-1/4} x_1^{-4/3} x_2^{-1/3} \\
\text{subject to } & \frac{3}{5} x_0^{-1} x_1^{1/2} x_2^{3/4} + \frac{2}{5} x_0^{-1} x_2^{1/2} x_1^{-2} \le 1 \\
& x > 0.
\end{aligned}
$$

因此，我们有：

$$
M = 4, J_0 = \{1, 2\}, J_1 = \{3, 4\}, n = 3 \quad (\text{thus } DD = 0), \alpha_1 = 2, \alpha_2 = 1,
$$

$$
\alpha_3 = 3/5, \alpha_4 = 2/5,
$$

$$
a_1^t = [0\ -1/3\ 1/6], a_2^t = [1/2\ 3/4\ -1/3], a_3^t = [-1\ 1/2\ 3/4], \text{and}
$$

$$
a_4^t = [-1\ 2/3\ 1].
$$

### 第 1 步。求解对偶问题：

由于 DD = 0，对偶问题具有由问题 DGP 关于 \( \delta_i, i = 1, ..., 4 \) 和 \( u_1 \) 的以下约束给出的唯一可行解：

$$
\begin{aligned}
\frac{1}{2} \delta_2 - \delta_3 - \delta_4 &= 0 \\
-\frac{1}{3} \delta_1 + \frac{3}{4} \delta_2 + \frac{1}{2} \delta_3 + \frac{2}{3} \delta_4 &= 0 \\
\frac{1}{6} \delta_1 - \frac{1}{3} \delta_2 + \frac{3}{4} \delta_3 + \delta_4 &= 0 \\
\delta_1 + \delta_2 &= 1 \\
\delta_3 + \delta_4 - u_1 &= 0
\end{aligned}
$$

该系统的唯一解，因此也是对偶问题的唯一最优解，由以下给出

$$
\delta_1 = \frac{35}{51}, \delta_2 = \frac{16}{51}, \delta_3 = \frac{34}{51}, \delta_4 = \frac{-26}{51}, \text{and } u_1 = \frac{8}{51}. \tag{2}
$$

请注意，\(\delta_4 < 0\)，因此对偶问题不可行。事实上，(11.53) 不存在 KKT 解。要理解这一点，请注意 (11.53) 由以下给出

$$
\begin{aligned}
\text{Minimize } & \ln[r_1 + \tau_2] \\
\text{subject to } & \ln[r_3 + \tau_4] \le 0.
\end{aligned}
$$

将 \(u_1\) 表示为拉格朗日乘数，KKT 系统由以下给出

$$
\frac{r_1 a_1 + r_2 a_2}{(r_1 + r_2)} + \frac{u_1 [r_3 a_3 + r_4 a_4]}{(r_3 + r_4)} = 0 \tag{3}
$$

$$
u_1 \ge 0, (r_3 + r_4) \le 1, u_1[r_3 + r_4 - 1] = 0. \tag{4}
$$

表示 \(\delta_1 = \frac{\tau_1}{r_1 + \tau_2}, \delta_2 = \frac{\tau_2}{r_1 + \tau_2}, \delta_3 = \frac{u_1 \tau_3}{r_3 + r_4}, \text{and } \delta_4 = \frac{u_1 \tau_4}{r_3 + r_4}\)

如同 (11.57) 中所示，由 (3) 可得 \(\sum_{k=1}^4 \delta_k a_k = 0\)，其中 \(\delta_1 + \delta_2 = 1\)，且 \(u_1 = \delta_3 + \delta_4\)。但这导致了唯一解 (2)，其中 \(\delta_4 < 0\)，产生矛盾。（请注意，当 \(u_1 = 0\) 时，(3) 得出 \(a_1 \delta_1 + a_2 \delta_2 = 0\)，进而得出 \(\delta_1 = \delta_2 = 0\)，这与 \(\delta_1 + \delta_2 = 1\) 矛盾。）因此，不存在 KKT 解。

为提供更多洞察，请注意，若考虑解 \(x_1 = 1/\lambda^{2/5}\) 和 \(x_2 = \lambda\)（其中 \(\lambda > 0\)），并取 \(x_0 = \frac{3}{5} x_1^{1/2} x_2^{3/4} + \frac{2}{5} x_1^{2/3} x_2 = \frac{3}{5} \lambda^{73/100} + \frac{2}{5} \lambda^{73/75}\)，则这定义了一条可行轨迹，其目标值为 \( 2\lambda^{27/150} \left[ + \frac{3}{5} \lambda^{1/300} + \frac{2}{5} \lambda^{37/150} \right]^{1/2} \)。因此，当 \( \lambda \to 0^+ \) 时，目标值趋近于零，这是正多项式的下界，此时 \( x_1 \to \infty \) 且 \( x_2 \to 0^+ \)。因此，最优解不存在，尽管零是下确界值。

## 11.48 对于给定问题，我们有 \( M = 5 \) 项和 \( n = 3 \) 个变量。因此，难度 DD = 1。要构建对偶规划 DGP，请注意：

\( J_0 = \{1, 2, 3\} \) 和 \( J_1 = \{4, 5\} \)，其中 \( m = 1 \)；\( \alpha_1 = 25, \alpha_2 = 20, \alpha_3 = 30, \alpha_4 = \frac{5}{3}, \) 和 \( \alpha_5 = \frac{4}{3} \)；

\( a_1 = \begin{bmatrix} -2 \\ -1/2 \\ -1 \end{bmatrix}, a_2 = \begin{bmatrix} 2 \\ 0 \\ 1 \end{bmatrix}, a_3 = \begin{bmatrix} 2 \\ 1 \\ 1 \end{bmatrix}, a_4 = \begin{bmatrix} -1 \\ -2 \\ 0 \end{bmatrix}, \text{and } a_5 = \begin{bmatrix} 0 \\ 1/2 \\ -2 \end{bmatrix} \)。

这得出以下对偶规划：

### DGP：

$$
\begin{aligned}
\text{Maximize } & \sum_{k=1}^5 \delta_k \ln(\alpha_k / \delta_k) + u_1 \ln(u_1) \tag{1} \\
\text{subject to } & -2\delta_1 + 2\delta_2 + \delta_3 - \delta_4 = 0 \tag{2} \\
& -\frac{1}{2}\delta_1 + 2\delta_3 - 2\delta_4 + \frac{1}{2}\delta_5 = 0 \tag{3} \\
& -\delta_1 + \delta_2 + \delta_3 - 2\delta_5 = 0 \tag{4} \\
& \delta_1 + \delta_2 + \delta_3 = 1 \tag{5} \\
& \delta_4 + \delta_5^2 = u_1 \tag{6} \\
& (\delta, u_1) \ge 0. \tag{7}
\end{aligned}
$$

由方程 (2) - (6) 可得

$$
\delta_2 = \frac{3}{4}\delta_1 + \frac{1}{16}\delta_3, \delta_3 = \frac{15}{7} - \frac{5}{4}\delta_1, \delta_4 = \frac{17}{16} - \frac{9}{4}\delta_1, \delta_5 = \frac{1}{2} - \delta_1, \text{and } u_1 = \frac{25}{16} - \frac{13}{14}\delta_1. \tag{8}
$$

限制 \((\delta, u_1) \ge 0\) 结合 (8) 得出

$$
0 \le \delta_1 \le \frac{17}{36}. \tag{9}
$$

利用 (8) 和 (9) 将问题 DGP 投影到 \(\delta_1\) 空间，并求解由此产生的问题，可得以下解 \((\delta^*, u_1^*)\)（使用 (8) 和 (9)）：

$$
\delta_1^* = 0.06967, \delta_2^* = 0.11475, \delta_3^* = 0.81558, \delta_4^* = 0.90575, \delta_5^* = 0.43033, \text{and } u_1^* = 1.33608. \tag{10a}
$$

目标值为

$$
v^* = 5.36836. \tag{10b}
$$

利用方程 (11.71a, b)，因此可得

$$
\begin{aligned}
-2y_1 - 0.5y_2 - y_3 &= -0.5145 \\
2y_1 + y_3 &= 0.20763 \\
y_1 + 2y_2 + y_3 &= 1.76331 \\
-y_2 &= -0.89956 \\
0.5y_2 - 2y_3 &= -1.42062.
\end{aligned}
$$

上述（一致）系统的解由以下给出

$$
y_1^* = -0.32792, y_2^* = 0.61374, \text{and } y_3^* = 0.86347. \tag{11}
$$

利用 \(x_j = e^{y_j}\) 这一事实，我们得到原问题的以下最优解：

$$
x_1^* = 0.72042, x_2^* = 1.84733, \text{and } x_3^* = 2.37138, \text{with optimal objective value } e^{v^*} = 214.51078 \text{ as given via (10b) (since } v^* = \ln[F(y^*)]).
$$

## 11.50 给定问题可表述如下：

$$
\begin{aligned}
\text{Minimize } & 2\sqrt{x_1^2 + x_2^2} + 6x_1 + 6x_2 + 4x_3 \\
\text{subject to } & x_1 x_2 x_3 \ge 15 \\
& (x_1, x_2, x_3) > 0.
\end{aligned}
$$

令 \(x_0 \equiv x_1^2 + x_2^2\)，该问题可等价地（参见练习 11.47）表述为以下正多项式几何规划（GP）：

### GP：

$$
\begin{aligned}
\text{Minimize } & 2x_0^{1/2} + 6x_1 + 6x_2 + 4x_3 \\
\text{subject to } & 15x_1^{-1}x_2^{-1}x_3^{-1} \le 1 \\
& x_0^{-1}x_1^2 + x_0^{-1}x_2^2 \le 1 \\
& (x_0, x_1, x_2, x_3) > 0.
\end{aligned}
$$

对于问题 GP，我们有 \(M=7, n=4, DD=M-n-1=2, m=2, J_0=\{1, 2, 3, 4\}, J_1=\{5\}, J_2=\{6, 7\}\)，其中 \(\alpha_1=2, \alpha_2=6, \alpha_3=6, \alpha_4=4, \alpha_5=15, \alpha_6=1, \alpha_7=1\)，且

\( a_1 = \begin{bmatrix} 1/2 \\ 0 \\ 0 \\ 0 \end{bmatrix}, a_2 = \begin{bmatrix} 0 \\ 1 \\ 0 \\ 0 \end{bmatrix}, a_3 = \begin{bmatrix} 0 \\ 0 \\ 1 \\ 0 \end{bmatrix}, a_4 = \begin{bmatrix} 0 \\ 0 \\ 0 \\ 1 \end{bmatrix}, a_5 = \begin{bmatrix} 0 \\ 0 \\ -1 \\ -1 \end{bmatrix} \)。

\( a_6 = \begin{bmatrix} -1 \\ 2 \\ 0 \\ 0 \end{bmatrix} \) 和 \( a_7 = \begin{bmatrix} -1 \\ 0 \\ 2 \\ 0 \end{bmatrix} \)。

因此，对偶几何规划如下所示：

### DGP：

$$
\begin{aligned}
\text{Maximize } & \sum_{k=1}^7 \delta_k \ln(\frac{\alpha_k}{\delta_k}) + u_1 \ln(u_1) + u_2 \ln(u_2) \\
\text{subject to } & \frac{1}{2}\delta_1 - \delta_6 - \delta_7 = 0 \\
& \delta_2 - \delta_6 + 2\delta_6 = 0 \\
& \delta_3 - \delta_5 + 2\delta_7 = 0 \\
& \delta_4 - \delta_5 = 0 \\
& \delta_1 + \delta_2 + \delta_3 + \delta_4 = 1 \\
& u_1 = \delta_5 \\
& u_2 = \delta_6 + \delta_7 \\
& (\delta, u) \ge 0.
\end{aligned}
$$

将问题 DGP 投影到 \((\delta_1, \delta_2)\) 空间，可得

$$
\delta_3 = \frac{2}{3} - \delta_1 - \delta_2, \delta_4 = \frac{1}{3}, \delta_5 = \frac{1}{3}, \delta_6 = \frac{1}{6} - \frac{1}{2}\delta_2, \delta_7 = -\frac{1}{6} + \frac{1}{2}\delta_1 + \frac{1}{2}\delta_2, u_1 = \frac{1}{3}, \text{and } u_2 = \frac{1}{2}\delta_1. \tag{1}
$$

求解此投影问题并使用 (1) 可得以下解 \((\delta^*, u^*)\)：

$$
\delta_1^* = 0.12716, \delta_2^* = 0.26975, \delta_3^* = 0.26975, \delta_4^* = 0.33333, \delta_5^* = 0.33333, \delta_6^* = 0.03179, \delta_7^* = 0.03179, u_1^* = 0.33333, \text{and } u_2^* = 0.06358,
$$

目标值为 \(v^* = 3.798999\)。用于恢复 y-变量的系统 (11.71) 如下所示：

$$
\begin{aligned}
\frac{1}{2}y_0 &= 1.04353 \\
y_1 &= 0.69697 \\
y_2 &= 0.69697 \\
y_3 &= 1.31407 \\
-y_1 - y_2 - y_3 &= -2.70805 \\
-y_0 + 2y_1 &= -0.69315 \\
-y_0 + 2y_2 &= -0.69315.
\end{aligned}
$$

该系统得出（保留四位小数一致）

$$
y_0^* = 2.08706, y_1^* = 0.69697, y_2^* = 0.69697, \text{and } y_3^* = 1.31407.
$$

因此，使用 \(x_j = e^{y_j}, \forall j = 0, 1, 2, 3\)，我们得到

$$
x_0^* = 8.06118, x_1^* = 2.00766, x_2^* = 2.00766, \text{and } x_3^* = 3.72129, \text{with objective value } e^{v^*} = 44.65606 (\text{since } v^* = \ln[F(y^*)]).
$$




## 11.51

设 \( x^* \) 求解最小化 \( f_1(x) - f_2(x) \) 的问题。根据假设，\( f_2(x^*) - f_1(x^*) > 0 \)。因此，\( (x_0^*, x^*) \) 求解以下问题：

\(\text{最大化 } \{x_0 : x_0 \le f_2(x) - f_1(x)\}.\)

此外，由于 \( f_2(x) \) 是正值函数，且在此处最大化 \( x_0 \) 等价于最小化其倒数，我们得到以下等价优化问题：

\(\text{最小化 } \{x_0^{-1} : \frac{x_0}{f_2(x)} + \frac{f_1(x)}{f_2(x)} \le 1\}.\)

最后，我们注意到，根据与下方练习 11.52 解答中相同的论证，可以很容易地证明目标函数和约束左侧的函数都是正多项式。

## 11.52

贯穿全文，我们假设 \( f_3(x) - f_4(x) > 0, \forall x > 0 \)，因为 \( a \) 可以是一般有理指数。以下问题

- **P1:** 最小化 \( f_1(x) + \frac{f_2(x)}{[f_3(x) - f_4(x)]^a} \)

和

- **P2:** 最小化 \( f_1(x) + f_2(x)x_0^{-a} \) 受约束于 \( x_0 \le f_3(x) - f_4(x) \)

显然是等价的。还要注意，\( f_3(x) \) 是正值函数，因此问题 P2 中的约束可以改写为

\(\frac{x_0}{f_3(x)} + \frac{f_4(x)}{f_3(x)} \le 1. \quad (1)\)

剩下要证明的是目标函数以及 (1) 左侧的表达式都是正多项式。显然，如果 \(f_1(x)\) 和 \(f_2(x)\) 是 \(x_1, ..., x_n\) 的正多项式，那么 \(f_1(x) + f_2(x)x_0^\alpha\) 是 \(x_0, x_1, ..., x_n\) 的正多项式。根据假设，\(f_3(x)\) 是单项式正多项式，例如形式为 \(f_3(x) = \alpha \prod_{j=1}^n x_j^{a_j}\)，其中 \(\alpha > 0\) 且 \(a_j, j = 1, ..., n\) 是有理指数。那么 \(\frac{x_0}{f_3(x)} = \frac{1}{\alpha} \prod_{j=0}^n x_j^{\bar{a}_j}\)，其中对于 \(j = 1, ..., n\) 有 \(\bar{a}_j \equiv -a_j\)，且 \(\bar{a}_0 \equiv 1\)。因此，\(\frac{x_0}{f_3(x)}\) 是一个正多项式。同样地，按 (11.49) 的记法，令 \(f_4(x) = \sum_{k \in J_4} \alpha_k \prod_{j=1}^n x_j^{a_{kj}}\)。那么 \(\frac{f_4(x)}{f_3(x)} = \sum_{k \in J_4} \bar{\alpha}_k \prod_{j=1}^n x_j^{\bar{a}_{kj}}\)，其中对于每个 \(k \in J_4\)，有 \(\bar{\alpha}_k \equiv \alpha_k / \alpha\) 和 \(\bar{a}_{kj} = a_{kj} - a_j\)。这表明约束函数也是一个正多项式，从而完成了证明。\(\square\)

