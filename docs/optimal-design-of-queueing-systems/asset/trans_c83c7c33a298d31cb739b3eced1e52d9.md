

对于特定的价格预测 \(\hat{\pi}_2\)，比均匀情况下更大比例的客户将具有超过 \(\hat{\pi}_2\) 的值。因此，得到的到达率 \(\lambda_2 = \Lambda F(\hat{\pi}_2)\) 和相关的预期排队延迟都将更大。出于同样的原因，均匀分布比右偏分布更频繁地实现混沌。

周期倍增通向混沌的路径已被证明普遍存在于各种一维不可逆映射中，这些映射通常被称为“一般二次”，因为它们具有一个临界点和一个负的施瓦西导数。在我们的自适应预期模型中，映射 \(\Pi_\mu(\hat{\pi})\) 通常包含一个最小值。这是由于 \(\Pi_\mu(\hat{\pi})\) 在 \(\hat{\pi}\) 中是递减的，但渐近于 \(\pi + h W_\mu(0)\)。因此，随着 \(\hat{\pi}\) 的增加，递增线性项 \((1 - \omega)\hat{\pi}\) 在映射 \(\hat{\Pi}(\cdot)\) 中变得占主导地位。因此，我们预期一般来说我们的模型将表现出通向混沌状态的周期倍增行为。

在下一节中，我们将研究具有均匀值分布的 M/GI/1 排队模型。在此环境下，我们将探讨本节涵盖的问题，即，均衡稳定性、均衡分叉以及 Li/Yorke 混沌的产生。

### 3.2.2 示例：M/GI/1 排队

在本节中，我们考虑一群具有线性等待成本函数且服务值在区间 \([d, a]\) 上均匀分布的客户。潜在到达来自平均速率 \(\Lambda\) 的泊松过程。因此，对于价格预测 \(\hat{\pi}\)，客户按照平均速率 \(\lambda\) 的泊松过程进入系统，由

```
\(\lambda = \Lambda F(\hat{\pi}) = \left\{ \begin{array}{ll} \Lambda & , 0 \le \hat{\pi} \le d \\ \Lambda(a - \hat{\pi})/(a - d) & , d \le \hat{\pi} \le a \\ 0 & , \hat{\pi} \ge a \end{array} \right. \quad (3.11)\)
```

对于特例 \(\hat{\pi} = \delta\)，将得到的到达率表示为 \(\Lambda' := \Lambda(a - \delta)/(a - d)\)。客户服务需求的大小是独立同分布的随机变量，服从 \(S\) 分布，其一阶和二阶矩分别为 \(E[S] = 1\) 和 \(E[S^2] = 2\beta\)，其中 \(\beta \ge 1/2\) 是给定参数。换句话说，不失一般性，我们以平均需求为单位来衡量工作需求。为了记号的简洁性，我们经常使用替代参数 \(\beta' := 1 - \beta \le 1/2\) 来捕捉这些请求的变化。如果 \(\lambda < \mu\)，则该设施在稳态下表现为 M/GI/1 排队。换句话说，在我们的动态系统模型中，我们假设到达率在每个时间段内保持固定，并且一个时间段持续足够长的时间以使系统达到稳态（近似）。

根据 Pollaczek-Khintchine 公式，系统和队列中的平均等待时间分别为，

```
\(W_\mu(\lambda) = (\mu - \beta'\lambda)[\mu(\mu - \lambda)]^{-1}, \quad \text{and} \quad (3.12)\)
```

$D_\mu(\lambda) = (1 - \beta')\lambda[\mu(\mu - \lambda)]^{-1}. \quad (3.13)$

当 \(\mu \le \lambda \le \Lambda\) 时，预期延迟为无穷大，这对应于价格预测 \(\le \bar{c} := F^{-1}(\mu/\Lambda) = a - (a - d)\mu/\Lambda\)。

内部均衡到达率 \(\lambda = \lambda_\mu^e \in (0, \Lambda)\) 满足均衡方程 (3.3)，该方程现在采用形式

\(a - (a - d)\lambda/\Lambda = \delta + h(\mu - \beta'\lambda)[\mu(\mu - \lambda)]^{-1}.\)

通过两边减去 \(\delta\) 并除以 \(a - \delta > 0\)，这变为

\(1 - \lambda/\Lambda' = \underline{\mu}(\mu - \beta'\lambda)[\mu(\mu - \lambda)]^{-1}.\)

因此，\(\lambda_\mu^e\) 是二次方程 \((\Lambda' - \lambda)(\mu - \lambda) = \Lambda'(\mu\underline{\mu}^{-1})(\mu - \beta'\lambda)\) 的一个根，我们将其重写为

\(\lambda^2 + (\kappa_\mu - 2\mu)\lambda + \Lambda'(\mu - \underline{\mu}) = 0, \quad (3.14)\)

其中

\(\kappa_\mu := \mu - \Lambda' + \beta'\Lambda'(\mu\underline{\mu}^{-1}).\)

(3.14) 的两个根为 \(\lambda = (2\mu - \kappa_\mu \pm [\kappa_\mu^2 + 4\tau]^{1/2})/2\)，其中 \(\tau := (1 - \beta')\Lambda'\mu > 0\)。由于 \(\lambda_\mu^e < \mu\)，所需的根是较小的那个，即，

\(\lambda_\mu^e = (2\mu - \kappa_\mu - [\kappa_\mu^2 + 4\tau]^{1/2})/2. \quad (3.15)\)

然后给出了以均衡到达率 (3.15) 表示的均衡价格表达式

\(\pi_\mu^e = F^{-1}(\lambda_\mu^e/\Lambda) = a - (a - d)\lambda_\mu^e/\Lambda. \quad (3.16)\)

### 3.2.2.1 稳定性

对于均匀奖励分布 \(F(\cdot)\)，定理 3.3 中的（充分）稳定性条件采用形式

\((\omega - 2)/\omega < \frac{\partial}{\partial \lambda} \Pi_\mu(\pi_\mu^e) = h\Lambda F'(\pi_\mu^e) \frac{\partial}{\partial \lambda} W_\mu(\lambda_\mu^e) = -\Lambda' \frac{\mu}{\Lambda} \frac{\partial}{\partial \lambda} W_\mu(\lambda_\mu^e). \quad (3.17)\)

在分叉点，(3.17) 中的不等式被等式取代，产生方程

\(\omega \Lambda' \underline{\mu} \frac{\partial}{\partial \lambda} W_\mu(\lambda_\mu^e) = 2 - \omega. \quad (3.18)\)

我们现在研究定理 3.4 的条件，以确定分叉点的行为，即当 (3.18) 满足时。根据定理 3.4 的条件，以下结果表明分叉点是一个稳定均衡。

**Lemma 3.7** 在分叉点处，施瓦西导数为负。

根据定理 3.3 和 3.4，我们对 M/GI/1 环境有以下必要且充分的稳定性条件：

\((\mu - \lambda_\mu^*)^2 \ge \tau\omega / (2 - \omega). \tag{3.19}\)

条件 (3.19) 对于 \(\lambda_\mu^* < \mu\) 成立，当且仅当

\(\lambda_\mu^* \le \mu - [\tau\omega / (2 - \omega)]^{1/2}. \tag{3.20}\)

使用稳定性条件 (3.20) 中 \(\lambda_\mu^*\) 的闭式表达式 (3.15)，我们得到以下结果。

**Lemma 3.8** 均衡 \(\lambda_\mu^*\) 稳定，当且仅当 \(\kappa_\mu \ge \kappa\)，其中

\(\kappa := -2(1 - \omega)\tau / [\omega((2 - \omega))]^{1/2} < 0.\)

现在使用 Lemma 3.8 来建立入场费 \(\delta\) 的稳定性阈值。

**Theorem 3.9** 对于具有均匀服务值分布和线性等待成本的 M/GI/1 排队，内部均衡 (3.16) 稳定，当且仅当 \(\delta \ge \tilde{\delta}\)，其中

\(\tilde{\delta} := a - (\mu - \kappa)/\Lambda'' - \beta'h/\mu < a ,\)

其中 \(\Lambda'' := \Lambda/(a - d)\)。

由于 \(\mu > 0\)，Lemma 3.8 的稳定性条件 \(\kappa_\mu \ge \kappa\) 可以写成 \(\mu/\mu_\mu \ge \mu_\kappa\)，或者简单地作为二次条件 \(\hat{\phi}(\mu) \ge 0\)，其中 \(\hat{\phi}(\mu) := \mu^2 - (N' + \kappa)\mu + \beta'\Lambda'\mu\)。如果 \(\hat{\phi}(\mu)\) 存在实值根，则分叉值由

\(\hat{\mu}_\pm := (N' + \kappa \pm [(N' + \kappa)^2 - 4\beta'\Lambda'\mu]^{1/2})/2. \tag{3.21}\)

\(\hat{\phi}(\mu)\) 的凸性则意味着 \(\hat{\phi}(\mu) \ge 0\) 当且仅当 \(\mu \le \hat{\mu}_-\) 或 \(\mu \ge \hat{\mu}_+\)，从而提供了关于服务容量 \(\mu\) 的以下必要且充分的稳定性条件。

**Theorem 3.10** 对于具有均匀服务值分布和线性等待成本的 M/GI/1 排队，内部均衡 (3.16) 稳定，当且仅当 \(\mu \notin (\hat{\mu}_-, \hat{\mu}_+)\)。

### 3.2.2.2 周期倍增

我们现在希望刻画这些分叉点附近的行为。在自适应预期下，我们想知道是否会在分叉点发生周期倍增，从而产生一个稳定的 2-循环。

**Lemma 3.11** 分叉值 \(\hat{\mu}_- < \hat{\mu}_+\) 满足

- 1. \(\hat{\mu}_-^2 < \beta'N'\mu < \hat{\mu}_+^2\).
- 2. \(\frac{\partial}{\partial\mu} \lambda_\mu^*|_{\mu=\hat{\mu}_-} > 1 \text{ 且 } \frac{\partial}{\partial\mu} \lambda_\mu^*|_{\mu=\hat{\mu}_+} < 1\).

