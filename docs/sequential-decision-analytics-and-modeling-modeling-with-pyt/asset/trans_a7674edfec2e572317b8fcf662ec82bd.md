

## 14.2.3 外源性信息

如果我们停止试验，我们必须宣布该药物是成功还是失败，

$x_t^{drug} = \begin{cases} 1 & \text{if the drug is declared a success,} \\ 0 & \text{if the drug is declared a failure.} \end{cases}$

我们将创建策略 $X^{enroll}(S_t)$、$X^{trial}(S_t)$ 和 $X^{drug}(S_t)$，它们分别决定 $x_t^{enroll}$、$x_t^{trial}$ 和 $x_t^{drug}$。我们可以写出

$X^\pi(S_t) = (X^{enroll}(S_t), X^{trial}(S_t), X^{drug}(S_t))$。

与往常一样，我们稍后设计策略。

我们首先使用以下公式识别新患者和试验中的患者流入与流出：

$\hat{R}_{t+1} = \text{the number of new patients joining the trial during week } t+1\text{, which depends on the potential population of patients that were signed up, given by } R_{t+1} = R_t + x_t^{enroll}$。

例如，我们可以假设，总体 $R_{t+1}$ 中的每位患者以某个概率 $\lambda^{response}$ 报名参加临床试验，该概率需要从数据中估计。

接下来，我们使用以下公式跟踪成功数：

$\hat{X}_{t+1} = \text{the number of successes during week } t+1\text{,}$
$\breve{Y}_{t+1} = \text{the number of failures during week } t+1\text{.}$

第 $t$ 周的失败数可计算为

$\hat{Y}_{t+1} = \hat{R}_{t+1} - \hat{X}_{t+1}$。

这些变量取决于第 $t$ 周结束时系统中的患者数量 $R_t$。与往常一样，这些随机变量底层概率模型的开发留待不确定性建模章节讨论。

那么，我们的外源性信息过程为

$W_{t+1} = (\hat{R}_{t+1}, \hat{X}_{t+1})$，

其中我们排除了 $\breve{Y}_{t+1}$，因为它可以从其他变量中计算得出。

## 14.2.4 转移函数

注册患者数量的转移方程由以下给出：

```
\( R_{t+1} = x_t^{trial}(R_t + x_t^{enroll}). \quad (14.1) \)
```

我们通过计算成功和失败的数量来更新药物成功的概率，使用以下公式：

```
\(\begin{aligned} \alpha_{t+1} &= \alpha_t + \hat{X}_{t+1}, \\ \beta_{t+1} &= \beta_t + (\hat{R}_{t+1} - \hat{X}_{t+1}). \end{aligned} \quad (14.2) \quad (14.3) \)
```

最后，我们通过将当前估计值 \(\bar{\lambda}_t^{response}$ 与第 $t+1$ 周的最新注册比率（即注册人数 $\hat{R}_{t+1}$ 与当前已报名人数 $R_t + x_t^{enroll}$ 的比率）进行平滑，来更新我们对试验注册患者数量的估计。

```
\(\bar{\lambda}_{t+1}^{response} = (1 - \eta)\bar{\lambda}_t^{response} + \eta \frac{\hat{R}_{t+1}}{R_t + x_t^{enroll}}. \quad (14.4) \)
```

方程 (14.1) - (14.4) 构成了转移函数，我们使用以下公式通用地表示它：

```
\( S_{t+1} = S^M(S_t, x_t, W_{t+1}). \)
```

## 14.2.5 目标函数

我们需要考虑以下成本：

- \(c^{enroll}\) = 每个时间段内维持试验中一名患者的成本。
- \(c^{trial}\) = 维持试验进行的持续行政管理费用（停止测试时停止）。
- \(p^{success}\) = 如果我们停止并宣布成功，将获得的（巨额）收入，这通常意味着将专利出售给制造商。

一个时间段内的利润（贡献）将由以下给出：

```
\( C(S_t, x_t) = (1 - x_t^{trial})x_t p^{success} - x_t^{trial}(c^{trial} + c^{enroll}x_t^{enroll}). \quad (14.5) \)
```

那么，我们的目标函数将是我们的标准目标，表述为

max_\pi \mathbb{E} \left\{ \sum_{t=0}^T C(S_t, X^\pi(S_t)) | S_0 \right\}, \quad (14.6)

其中我们认识到，我们的策略是患者注册策略 \(X^{\pi^{enroll}}(S_t)$、试验继续策略 \(X^{\pi^{trial}}(S_t)$ 和药物成功/失败策略 \(X^{\pi^{drug}}(S_t)$ 的组合。

## 14.3 建模不确定性

开发正式不确定性模型有两个潜在原因。第一个是用于基础模型，我们可以同时用它来设计策略和运行研究。第二个是我们可能希望在随机前瞻策略中建模不确定性。

我们首先通过开发概率基础模型来着手，这意味着我们将尽力建模真实问题，认识到所有数学模型都是现实世界的近似。

我们需要建模三个随机变量：

- 报名参加试验的客户数量 \(\hat{R}_{t+1}\)。
- （不可观察的）成功率 \(\rho^{true}\)。
- 我们观察到的成功数量 \(\hat{X}_{t+1}$。

我们将在下文分别介绍这些内容。

## 14.3.1 患者注册过程 \(\hat{R}_t\)

我们将使用一个简单模型：我们做出选择（例如，通过签约医院和诊所），使我们预计在第 $t+1$ 周注册 \(x_t^{enroll}$ 名患者，从而总人口为 \(R_{t+1} = R_t + x_t^{enroll}$。现实情况会有所不同。我们建议通过假设实际到达人数服从均值为 \(\bar{\lambda}^{response}(R_t + x_t^{enroll})$ 的泊松分布来建模，其中 \(0 < \bar{\lambda}^{response} < 1$ 是选择参加试验的潜在患者比例（未知）。这意味着我们可以写出

```
Prob[\hat{R}_{t+1}(R_t) = r] = \frac{(\bar{\lambda}_t^{response}(R_t + x_t^{enroll}))^r e^{-\bar{\lambda}_t^{response}(R_t + x_t^{enroll})}}{r!}.
```

我们可以对 \(\hat{R}_{t+1}$ 使用截断泊松分布，其中必须认识到加入试验的患者数量受限于潜在患者数量 \(R_{t+1} = R_t + x_t^{enroll}$。令

```
\(\bar{R}_t = \bar{\lambda}_t^{response}(R_t + x_t^{enroll})\)
```

为（在给定 \(R_t$ 下）将志愿参加试验的预期患者数量，且

```
P_{R_{t+1}}(r|x_t^{enroll}, \bar{R}_t) = Prob[\hat{R}_{t+1}(x_t^{enroll}) = r|\bar{R}_t].
```

我们将 \(P_{\hat{R}_{t+1}}(x_t|x_t^{enroll}, \bar{R}_t)$ 写为 \(x_t^{enroll}$ 和 \(\bar{R}_t$ 的函数，以反映其对决策以及患者数量 \(R_{t+1} = R_t + x_t^{enroll}$ 的依赖。截断泊松分布如下给出

```
P_{R_{t+1}}(r|x_t^{enroll}, \bar{R}_t) = \left\{ \begin{array}{ll} \frac{(\bar{R}_t)^r e^{-\bar{R}_t}}{r!} & r=0, \dots, x_t^{enroll}-1 \\ 1 - \sum_{r=0}^{x_t^{enroll}-1} P_{R_{t+1}}(r|x_t^{enroll}, \bar{R}_t) & r = R_t + x_t^{enroll} \end{array} \right.
```

对于此类人口过程，泊松过程是一个很好的起点。它具有均值等于方差且均值等于 \(\bar{R}_t$ 的特性。

## 14.3.2 成功概率 \(\rho^{true}\)

成功由底层但不可观察的概率驱动，即治疗在一周内使患者成功的概率。我们使用贝叶斯风格，为 \(\rho^{true}$ 分配概率分布。表示我们对 \(\rho^{true}$ 信念分布的有三种方式：

- 均匀先验，即假设 \(\rho^{true}$ 在 0 和 1 之间均匀分布。
- 参数为 \((\alpha_0, \beta_0)$ 的贝塔分布。
- 采样分布，即假设 \(\rho^{true}$ 取值集合 \((\rho_1, \dots, \rho_K)$ 中的一个值，我们令初始分布为

```
\(p^0_k = Prob[\rho^{true} = \rho_k].\)
```

我们可以令 \(p_{0k} = 1/K$（这与使用均匀先验相当）。或者，我们可以从贝塔分布中估计这些值。

目前，我们将使用采样分布，因为它最易于处理。

## 14.3.3 成功过程 \(\hat{X}_t\)

在已知时间 \(t$ 的信息条件下，随机成功数量 \(\hat{X}_{t+1}$ 首先取决于随机变量 \(\hat{R}_{t+1}$（即进入试验的患者数量）以及试验中未知的成功概率 \(\rho^{true}$。创建 \(\hat{X}_{t+1}$ 分布的方法是利用条件概率的威力。我们假设 \(\hat{R}_{t+1} = r$ 且 \(\rho^{true} = \rho_k$。

鉴于有 \(r$ 名患者进入试验，并假设成功概率为 \(\rho_k$，成功数量 \(\hat{X}_{t+1}$ 是 \(r$ 个伯努利（即 0/1）随机变量的和。\(r$ 个伯努利随机变量的和服从二项分布，这意味着

```
\(Prob[\hat{X}_{t+1} = s | \hat{R}_{t+1} = r, \rho^{true} = \rho_k] = \binom{r}{s} \rho_k^s (1-\rho_k)^{r-s}.\)
```

我们可以通过对 \(r$ 和 \(k$ 求和并乘以相应的概率来找到 \(\hat{X}_{t+1}$ 的无条件分布，从而得到

```
\(Prob[\hat{X}_{t+1} = s | \hat{R}_t] = \sum_{k=1}^K \left( \sum_{r=0}^{R_t} Prob[\hat{X}_{t+1} = s | \hat{R}_{t+1} = r, \rho^{true} = \rho_k] P_{\hat{R}_{t+1}}(r | x_t^{enroll}, \bar{R}_t) \right) p^0_k.\) (14.9)
```

当我们能够找到（并计算）方程 (14.9) 中 \(\hat{X}_{t+1}$ 这样的显式概率分布时，这很好，但是

