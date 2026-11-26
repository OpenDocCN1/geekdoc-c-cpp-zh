

## 11.4 设计策略

存在多种基本的 PFA 风格策略供我们考虑。我们首先假设，总是根据可用库存来满足请求，因此

```
$x_{t,q,q-1}^{fill} = \min\{x_{t-1,q-1,q}^{req}, R_{tq}^{inv}\}$.
```

需要注意的是，在设计不同策略时，我们可能需要向状态变量中引入额外元素，以满足策略的信息需求。

### 11.4.1 一些简单规则

我们先从一些简单的订购规则开始热身：

- 向代理 q + 1 请求上一时段代理 q 所请求的数量：

```
$X_{t,q,q+1}^{\pi,req}(S_{tq}|\theta) = W_{t-1,q-1,q}^{req} + \theta_q$.
```

该策略忽略我们库存中的数量；它是一种纯跟踪策略。该策略要求我们将上一时段的请求 $W_{t-1,q-1,q}^{req}$ 存储在状态变量中，状态变量变为 $S_{tq} = (R_{tq}^{inv}, R_{tq}^{back}, W_{t-1,q-1,q}^{req})$。然后我们将其提高 $\theta$ 以防范不确定性。

- 请求满足当前和过去请求所需的数量：

```
$X_{t,q,q+1}^{\pi,req}(S_{tq}|\theta) = R_{tq}^{back} + \theta_q$.
```

当存在未满足的需求时，该策略会导致重复计数，即提出多次请求。

- 目标库存策略：

\( X_{t,q+1}^{t,req}(S_{t|q}|\theta) = \max\{0, \theta^{target} - R_{t|q}^{inv}\} \).

该策略旨在维持一个指定的目标库存 \(\theta^{target}\)，该目标库存不随条件变化。

这些是易于实现但当然需要调整的基本参数化 PFA。同时，它们非常简单，并忽略了尚未填充的过去订单历史等因素（事实上，这些策略各自都有根本性缺陷）。

请记住，\( R_{t|q}^{back} \) 是 \( q-1 \) 向 \( q \) 下达但 \( q \) 尚未填充的订单。\( q \) 向 \( q+1 \) 下达但尚未填充的订单由 \( R_{t,q+1}^{back} \) 给出，但代理 \( q \) 并不立即知道这一点。令：

\(\overleftarrow{R}_{t|q,q+1}^{back} = \text{The estimate of } R_{t,q+1}^{back} \text{ made by agent } q \text{ of the back-ordered demands known by } q+1 \text{. These are the unfilled orders that } q \text{ placed to } q+1 \text{, which is a statistic normally maintained by } q+1.\)

通常，一个代理（如 \( q+1 \)）所知的信息不能被另一个代理（如 \( q \)）完美知晓，但在此情况下，这是 \( q \) 可以自行使用以下公式维护的统计量：

\(\overleftarrow{R}_{t+1,q+1}^{back} = \max\{0, \overleftarrow{R}_{t|q+1}^{back} + x_{t,q+1}^{req} - W_{t+1,q+1,q}^{fill}\}\).

我们可以使用此统计量来建议一个调整后的目标库存策略，即将 \(\overleftarrow{R}_{t+1,q+1}^{back}\) 捕获的未填充订单加到当前库存 \( R_{t|q}^{inv} \) 中，我们这样写：

- 调整后的目标库存策略：

\( x_{t,q+1}^{req} = \max\{0, \theta^{target} - (R_{t|q}^{inv} + \overleftarrow{R}_{t+1,q+1}^{back})\} \).

该策略是一种 PFA（没有嵌入式优化），但它反映了未来将到达的供应。

### 11.4.2 锚定与调整启发法

1989 年，John Sterman（MIT 教授，商业动力学专家）撰写了一篇论文（Sterman, 1989），将 Tversky 和 Kahneman（1974）开发的“锚定与调整”原则应用于啤酒游戏。我们将在此概述这一想法。

我们首先定义一组状态变量。我们实际使用的变量可能取决于策略。

- 物理状态变量：

\( R_{tq}^{inv} = \) 当前库存。

\( R_{tq}^{back} = \) 积压需求。

\( R_{tq}^{transit} = \) 当前在途库存（我们不捕获库存在途的时间）。

资源状态随后为 \( R_{tq} = (R_{tq}^{inv}, R_{tq}^{back}, R_{tq}^{transit}) \)。

- 信息变量：

\( F_{t-1,q,q-1} = \) 上一时段从 \( q \) 到 \( q-1 \) 的实际填充量，

\( = x_{t-1,q,q-1}^{fill} \).

\( A_{t-1,q+1,q} = \) 上一时段从 \( q+1 \) 到 \( q \) 的实际到达量，

\( = x_{t-1,q+1,q}^{fill} \).

信息状态随后为 \( I_{tq} = (F_{t-1,q-1,q}, A_{t-1,q-1,q}) \)。使用这些变量，我们是在“记住”上一时段的活动。它们的使用取决于策略。

- 信念状态变量：

\( \bar{A}_{t,q+1,q} = \) 来自代理 \( q+1 \) 的产品预计到达率。这是产品从 \( q+1 \) 到达 \( q \) 的速率的估计值。

\( \bar{F}_{t,q,q-1} = \) 交付给代理 \( q-1 \) 的预计填充率。这是产品运往 \( q-1 \) 的速率的估计值。

\(\bar{D}_{t,q-1,q} = \text{来自 } q-1 \text{ 的预计需求率。如果我们完全填充每个订单，这将等于 } \bar{F}_{t,q-1,q} \text{。这意味着 } \bar{F}_{t-1,q-1,q} \le \bar{D}_{t,q-1,q}.\)

信念状态随后为 \(B_{tq} = (\bar{A}_{t,q+1,q}, \bar{F}_{t,q-1,q}, \bar{D}_{t,q-1,q})\)。与 \(I_{tq}\) 类似，这些变量的使用取决于策略。稍后我们将提出计算这些估计的不同方法。

我们的完整状态变量随后为

\(S_{tq} = (R_{tq}, I_{tq}, B_{tq}).\)

预计填充率 \(\bar{F}_{t,q,q-1}\) 可以通过多种方式计算：

- 反应式

\(\bar{F}_{t,q-1,q} = F_{t-1,q-1,q}.\)

- 稳定式

\(\bar{F}_{t,q-1,q} = \theta_q^{trgt-fill}\)

其中 \(\theta_q^{trgt-fill}\) 是由代理 \(q\) 设定的目标填充率。

- 回归期望

\(\bar{F}_{t,q-1,q} = (1-\gamma)\bar{F}_{t-1,q-1,q} + \gamma\theta_q^{trgt-fill}\)

对于指定的平滑因子 \(0 \le \gamma \le 1\)。

- 自适应期望

\(\bar{F}_{t,q-1,q} = (1-\gamma)\bar{F}_{t-1,q-1,q} + \gamma\bar{F}_{t,q-1,q}.\)

将“锚定与调整”原则应用于此场景，是选择一个“锚点”，指定我们平均预期应订购多少，并进行“调整”以反映当前条件。

- 基本补货策略 - 我们可以使用计算 \(\bar{F}\) 的任何方法来获得策略

\(X_{t,q,q+1}^{\pi,req}(S_{tq}) = \bar{F}_{t,q-1,q}.\)

- 锚定与调整策略 - 我们将使用我们的预计订购率 $F_{t,q+1,q}$ 作为我们的“锚点”，即我们预期应订购的数量，但我们将根据手头库存和在途库存进行调整。我们使用以下公式表示这些调整：

$\delta R_{tq}^{inv} = \text{基于当前库存 } R_{tq}^{inv} \text{ 的调整}.$
$\delta R_{tq}^{transit} = \text{基于当前在途库存 } R_{tq}^{transit} \text{ 的调整}.$

我们可以使用这些来创建一个“锚定与调整”策略，如下所示

$X_{t,q+1}^{\pi,req}(S_q|\theta_q) = \max\{0, F_{t,q+1,q} + \delta R_{tq}^{inv} + \delta R_{tq}^{transit}\}.$

现在我们需要设计调整机制。$\delta R_{tq}^{inv}$ 的一种可能策略是

$\delta R_{tq}^{inv} = \theta_q^{inv} (R_q^{inv-tgt} - R_{tq}^{inv}),$

其中 $\theta_q^{inv}$ 是平滑因子，目标库存 $R^{inv-tgt}$ 是可调参数。

$\delta R_{tq}^{transit}$ 的一种可能策略是

$\delta R_{tq}^{transit} = \theta^{transit} (R_q^{transit-tgt} - R_{tq}^{transit}).$

我们的可调参数向量随后为

$\theta_q = (\theta_q^{inv}, R_q^{inv-tgt}, \theta_q^{transit}, R_q^{transit-tgt}).$

这些参数必须为每个代理 \(q\) 进行调整。

锚定与调整策略源于人类行为，而非任何其接近最优的理由。其优势在于简单、透明且直观。挑战始终在于可调参数，特别是目标 $R^{inv-tgt}$ 和 $R^{transit-tgt}$，因为这些被呈现为静态参数，但实际上它们确实需要响应条件。找到这些参数的最优值并不意味着我们拥有最优策略；只是在这个类别中是最优的策略。

