

\(\lambda \ge 0\)
\(\lambda(G(\lambda) + \lambda G'(\lambda) - U'(\lambda) - \lambda U''(\lambda)) = 0 .\)

(假设 \(U(\lambda)\) 的一阶和二阶导数存在)。最优性条件可以等价地写为

\(U'(\lambda-) \ge \pi(\lambda) \ge U(\lambda) ,\)

其中，在设施最优的情况下，

\(\pi(\lambda) = -\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda) .\)

因此，正如我们所观察到的，设施最优到达率 \(\lambda^f\) 可以通过向客户（他们是个体优化者）收取过路费来诱导，

\(\delta^f = -\lambda^f U''(\lambda^f) + \lambda^f G'(\lambda^f) .\)

我们已经表明（参见定理 2.3 和 2.7），给定过路费 \(\delta\) 对应的个体最优到达率的另一种表征是

\(\bar{F}^{-1} \left( \frac{\lambda}{\Lambda} \right) \ge \pi(\lambda) \ge \bar{F}^{-1} \left( \frac{\lambda}{\Lambda} \right) ,\)

或者等价地，

\(\lambda = \Lambda [\bar{F}(\tilde{\pi}) + p(\bar{F}(\tilde{\pi}-) - \bar{F}(\tilde{\pi}))]\)
\(\tilde{\pi} = \pi(\lambda)\)

对于某些 \(0 \le p \le 1\)，其中 \(\pi(\lambda) = \delta + G(\lambda)\)。由此可见，设施最优到达率 \(\lambda^f\) 满足以下条件：

\(\lambda = \Lambda [\bar{F}(\tilde{\pi}) + p(\bar{F}(\tilde{\pi}-) - \bar{F}(\tilde{\pi}))]\)
\(\tilde{\pi} = -\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda) .\)

在连续奖励分布 \(F\) 的情况下，这些条件简化为

\(\lambda = \Lambda \bar{F}(-\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda)) .\)

## 2.3.3.1 重尾奖励

在第 2.1.3 节中我们指出，当 \(\lambda \to 0\) 时 \(\lambda U'(\lambda) \to \kappa\)，其中 \(0 < \kappa \le \infty\)，设施最优到达率可能为 \(\lambda^f = 0+\)。也就是说，\(\tilde{\mathcal{U}}(\lambda)\) 的最大值可能不被达到，而是我们有

\(\lim_{\lambda \to 0+} \tilde{\mathcal{U}}(\lambda) = \kappa .\)

特别是，当 \(\lambda \to \infty\) 时 \(\lambda U'(\lambda) \to \kappa\)，该问题具有无界目标函数，并且可以通过收取任意大的过路费来获得任意大的利润，从而导致任意小的到达率。

这种情况在带有概率性加入规则的 \(GI/GI/1\) 排队系统中可能如何出现？首先观察到，我们可以将利润最大化设施运营商的问题替代地表述为选择一个全价 \(\pi\) 以最大化利润 \(\lambda(\pi - G(\lambda))\)，其中 \(\lambda\) 满足均衡方程 \(U'(\lambda) = \pi\)。（相应的过路费是 \(\bar{\iota} = \pi - G(\lambda)\)。）在带有概率性加入规则的 \(GI/GI/1\) 排队系统中，我们有 \(U'(\lambda) = \bar{F}^{-1}(\lambda/\Lambda)\)。在假设奖励分布函数 \(F(x)\) 连续且严格递增的前提下，均衡方程 \(U'(\lambda) = \pi\) 等价于

\(\lambda = \Lambda \bar{F}(\pi).\)

因此，设施优化的目标函数可以重写为

\(\Lambda \bar{F}(\pi)(\pi - G(\Lambda \bar{F}(\pi))).\)

由此可见，条件 \(\lim_{\lambda \to 0} \lambda U'(\lambda) = \kappa\) 等价于

\(\lim_{x \to \infty} x \bar{F}(x) = \kappa.\) (2.26)

注意，当 \(\kappa > 0\) 时，(2.26) 意味着当 \(x \to \infty\) 时 \(\bar{F}(x) \sim \kappa x^{-1}\)，这进一步意味着奖励分布函数 \(F\) 具有无限均值。

分布函数 \(F\) 满足 (2.26) 的一个必要（但不充分）条件是它具有 *重尾*。

### 定义

设 \(\mathbf{X}\) 为非负随机变量，其分布函数为 \(F(x) = P\{\mathbf{X} \le x\}\)，\(x \ge 0\)。分布 \(F\)（或随机变量 \(X\)）被认为具有 *重尾*，如果

\(\mathrm{E}\left[e^{\nu \mathbf{X}}\right] = \int_0^\infty e^{\nu x} dF(x) = \infty,\)

对于所有 \(\nu > 0\)。

由于对于所有 \(x \ge 0\) 都有 \(\int_x^\infty e^{\nu y} dF(y) \ge e^{\nu x} \bar{F}(x)\)，我们可以看出 (2.26) 意味着 \(F\) 具有重尾。

### 示例 1

考虑一个帕累托奖励分布，其中

\(\bar{F}(x) = \left(\frac{\kappa}{\kappa + x}\right)^\alpha, x \ge 0,\)

其中 \(\alpha > 0, \kappa > 0\)。很容易验证

\[
\lim_{x \to \infty} x \bar{F}(x) = \begin{cases} \infty, & \text{if } \alpha < 1 \\ \kappa, & \text{if } \alpha = 1 \\ 0, & \text{if } \alpha > 1 \end{cases}.
\]

因此，特别是我们可以得出结论：当 \(\alpha < 1\) 时，当 \(\lambda \to 0\) 时 \(\lambda U'(\lambda) \to \infty\)。因此，在这种情况下，\(\lambda\) 的设施最优值为 \(\lambda^f = 0+\)。也就是说，设施运营商可以通过选择任意小（但为正）的到达率来获得任意大的利润。

### 示例 2

考虑一个奖励分布 \(F\)，其尾部在 \(\infty\) 处具有指数 \(-\alpha\) 的 *正则变化*（记作 \(F \in \mathcal{R}_{-\alpha}\)）；也就是说，

\(\lim_{x \to \infty} \frac{F(tx)}{F(x)} = t^{-\alpha}, t > 0,\)

其中 \(0 < \alpha < 1\)。可以证明

\[
\lim_{x \to \infty} x \bar{F}(x) = \infty .
\]

由此可见，当 \(\lambda \to 0\) 时 \(\lambda U''(\lambda) \to \infty\)，因此同样，\(\lambda\) 的设施最优值为 \(\lambda^f = 0+\)。

在帕累托奖励分布的情况下，详细考察函数 \(\lambda U'(\lambda)\) 的行为是很有趣的。由于 \(F(x)\) 在 \(x \ge 0\) 上连续且严格递减，我们对所有 \(\lambda \in [0, \Lambda]\) 都有 \(U'(\lambda) = \bar{F}^{-1}(\lambda/\Lambda)\)，其中 \(\Lambda\) 是潜在客户的到达率。我们可以通过求解方程来轻松显式地计算 \(\bar{F}^{-1}(y)\)

以 \(y\) 表示 \(x\)，得到

\[
x = \bar{F}^{-1}(y) = \kappa(y^{-\beta} - 1) ,
\]

其中 \(\beta := \alpha^{-1}\)。因此，

\[
\lambda U'(\lambda) = \kappa \lambda \left[ \left( \frac{\Lambda}{\lambda} \right)^\beta - 1 \right] .
\]

为了检查 \(\lambda U'(\lambda)\) 是否非递减和/或凹，我们计算其一阶和二阶导数：

\[
\frac{d}{d\lambda} (\lambda U'(\lambda)) = U'(\lambda) + \lambda U''(\lambda)
\]
\[
= -\kappa \left[ (\beta - 1) \left( \frac{\Lambda}{\lambda} \right)^\beta + 1 \right]
\]
\[
\frac{d^2}{d\lambda^2} (\lambda U'(\lambda)) = \left( \frac{\kappa(\beta-1)\beta}{\Lambda} \right) \left( \frac{\Lambda}{\lambda} \right)^{\beta+1} .
\]

由此可见，当 \(\beta > 1\)（即当 \(\alpha < 1\)）时，函数 \(\lambda U'(\lambda)\) 既非非递减也非凹。事实上，它在其整个定义域 \(\lambda \in [0, \Lambda]\) 上是 *严格递减且严格凸* 的。图 2.10 说明了 \(\kappa = 1\)、\(\alpha = 1/2\) 且 \(\Lambda = 400\) 的帕累托奖励分布情况下 \(\lambda U'(\lambda)\) 的行为。

由于 \(\lambda G(\lambda)\) 在 \(\lambda\) 中是非递减的，因此目标函数

\[
\tilde{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda) ,
\]

在设施优化中，当 \(\alpha < 1\) 时，在 \(\lambda \in [0, \Lambda]\) 上是严格递减的。因此，在这种情况下，不仅 \(\lambda^f = 0+\)，而且 \(\tilde{\mathcal{U}}(\lambda)\) 在 \((0, \Lambda]\) 中没有局部最大值。图 2.11 显示了在稳态 \(M/M/1\) 排队系统中 \(\tilde{\mathcal{U}}(\lambda)\) 的图形，其中 \(\Lambda = 400, \mu = 450\)，线性等待成本 \(h = 500\)，以及 \(\kappa = 1\) 和 \(\alpha = 1/2\) 的帕累托奖励分布。

![](img/704c4163085b3594b6cf3b05535f948a_68_0.png)

图 2.10 \(\lambda U'(\lambda)\) 的图：帕累托奖励分布（\(\alpha < 1\)）

![](img/704c4163085b3594b6cf3b05535f948a_68_1.png)

图 2.11 \(\tilde{\mathcal{U}}(\lambda)\) 的图：带有帕累托奖励分布的 \(M/M/1\) 排队系统（\(\alpha < 1\)）

![](img/704c4163085b3594b6cf3b05535f948a_69_0.png)

图 2.12 \(\lambda U'(\lambda)\) 的图：帕累托奖励分布（\(\alpha > 1\)）

另一方面，当 \(\beta < 1 (\alpha > 1)\) 时：

- 当 \(0 \le \lambda \le \lambda_0\) 时，\(\lambda U'(\lambda)\) 是凹且非递减的；
- 当 \(\lambda_0 \le \lambda \le \Lambda\) 时，\(\lambda U''(\lambda)\) 是凹且非递增的；

其中

\(\lambda_0 := \Lambda(1-\beta)^{1/\beta} = \Lambda \left(\frac{\alpha-1}{\alpha}\right)^\alpha .\)

图 2.12 说明了 \(\kappa = 50\)、\(\alpha = 2\) 且 \(\Lambda = 400\) 的帕累托奖励分布情况下 \(\lambda U'(\lambda)\) 的行为。在这种情况下，我们有 \(\lambda_0 = 100\)。

由于 \(H(\lambda) = \lambda G(\lambda)\) 是凸的（根据假设），当 \(\beta < 1 (\alpha > 1)\) 时，目标函数 \(\tilde{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda)\) 是凹的。因此，设施最优到达率 \(\lambda^f\) 是一阶最优性条件的唯一解，

\(U'(\lambda) + \lambda U''(\lambda) = G(\lambda) + \lambda G'(\lambda) ,\)

在这种情况下，这归约为

\(\kappa \left[ (1-\beta) \left(\frac{\lambda}{\Lambda}\right)^\beta - 1 \right] = G(\lambda) + \lambda G'(\lambda) .\)

注意，当 \(\lambda \ge \lambda_0\) 时 \(\tilde{\mathcal{U}}(\lambda)\) 是递减的，因此 \(\lambda^f \le \lambda_0\)。这一性质的一个有趣含义是，我们对设施最优到达率有一个上界，它完全独立于等待成本函数 \(G(\lambda)\)。特别是，即使在没有拥塞效应的系统中或

