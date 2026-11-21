

足够)，我们有存在拉格朗日乘数 $u_n$，使得对每个 $n$，我们得到

$y_n + u_n (y_n - x_n) = 0$ (4)

$\|y_n - x_n\| \le z_n$ (5)

$u_n \ge 0, u_n[\|y_n - x_n\| - z_n] = 0.$ (6)

现在，如果 $\bar{y} = \bar{x}$，则由于 $\bar{z} > 0$，(6) 意味着在极限下，$\{u_n\} \to \bar{u} \equiv 0$。否则，(4) 得出 $\{u_n\} \to \bar{u}$，其中 $\bar{u} = \|\bar{y}\| / \|\bar{x} - \bar{y}\|$。无论如何，$\{u_n\}$ 的极限 $\bar{u}$ 存在，因此对 (4) - (6) 在 \(n \to \infty\) 时取极限，我们得到

$\bar{y} + \bar{u}(\bar{y} - \bar{x}) = 0, \|\bar{y} - \bar{x}\| \le \bar{z}, \bar{u} \ge 0, \bar{u}[\|\bar{y} - \bar{x}\| - \bar{z}] = 0.$ (7)

这意味着 $\bar{y}$ 满足下面的 KKT 条件：

$$\min \frac{1}{2}\|w\|^2 : \frac{1}{2}\|w - \bar{x}\|^2 \le \frac{\bar{z}^2}{2}, \quad \text{i.e., } \bar{y} \text{ solves this (convex) program, and so (2) holds true. } \square$$

7.19 参见 Willard I. Zangwill 所著 *非线性规划*（Prentice Hall, Inc., Englewood Cliffs, NJ, 1969）中 Lemma 5.1 的证明及其后的评论。

## 第 8 章：无约束优化

### 8.10 a.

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

### 8.11 通过函数空间中的点 \((\lambda_i, \theta_i)\)、\(i = 1, 2, 3$ 的二次函数 \(q(\lambda) = a\lambda^2 + b\lambda + c$ 意味着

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

