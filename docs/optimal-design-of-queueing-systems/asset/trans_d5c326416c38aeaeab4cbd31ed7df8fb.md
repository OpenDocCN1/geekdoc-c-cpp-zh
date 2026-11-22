

![](img/704c4163085b3594b6cf3b05535f948a_86_0.png)

context, the benefits and costs do not accrue to the same entity. Note that \(\lambda\) is a measure of benefit (per unit time) to the system operator or (in the case of social optimality) to the collective of all customers, whereas \(W(\lambda)\) is a cost incurred by *each* customer. By contrast, a benefit-cost ratio in which both benefit and cost are measured per unit time and accrue to the same entity would be
\[\frac{\text{throughput per unit time}}{\text{waiting cost per unit time}} = \frac{\lambda}{L(\lambda)} = \frac{\lambda}{\lambda W(\lambda)} = \frac{1}{W(\lambda)}\)
which is maximized by setting \(\lambda = 0\): a not-very-interesting result.

### 2.5.0.1 练习

- 1. 证明在稳态 \(M/GI/1\) 排队中，\(P(\lambda)\) 严格凹。
- 2. 证明在稳态 \(M/GI/1\) 排队中，\(W(\lambda)\) 严格凸。

### 2.5.1 广义功率准则

功率的定义（2.35）意味着吞吐量与延迟之间存在特定的权衡。然而，不同的系统运营商对吞吐量和延迟的相对敏感度可能不同。为了适应此类差异，多位作者提出了广义功率准则，其中原始功率定义被替换为

\[P(\lambda) := \frac{\lambda^\alpha}{W(\lambda)} . \quad (2.38)\]

此处参数 \(\alpha > 0\) 是权重因子，系统管理员可利用它在吞吐量与平均等待时间之间实现所需的权衡。

与特例 \(\alpha = 1\)（已在上文讨论）一样，对所有 \(0 < \lambda < \mu\) 均有 \(P(\lambda) > 0\)，且当 \(\lambda \to 0\) 和 \(\lambda \to \mu\) 时，\(P(\lambda) \to 0\)。因此，最优解始终位于可行域内部：\(0 < \lambda^p < \mu\)。内部解的必要条件是 \(\lambda = \lambda^p\) 时 \(P'(\lambda) = 0\)。由于

\[P'(\lambda) = \frac{\lambda^{\alpha-1}}{(W(\lambda))^2} \left( \alpha W(\lambda) - \lambda W'(\lambda) \right) ,\]

\(P'(\lambda) = 0\) 当且仅当

\[\alpha W(\lambda) - \lambda W'(\lambda) = 0 . \quad (2.39)\]

**备注 8** 对于线性等待成本函数 \(G(\lambda) = h \cdot W(\lambda)\)，最大广义功率在外部效应等于 \(\alpha\) 倍内部效应的点处取得。因此，在广义功率准则中选择参数 \(\alpha\)，实际上就是在为线性等待成本函数的情况选择外部效应与内部效应的比率。

同样，我们想知道必要条件（2.37）在何时也是充分条件。请注意，若 \(W(\lambda)\) 为凸函数且 \(\alpha < 1\)，则 \(\alpha W(\lambda) - \lambda W'(\lambda)\) 在 \(\lambda\) 中严格递减，因此（2.37）有唯一解 \(\lambda = \lambda^p\)。然而，当 \(\alpha > 1\) 时，除非对 \(W(\lambda)\) 作进一步假设，否则无法确立充分性。

例如，考虑服务速率为 \(\mu\) 的 \(M/M/1\) 排队的特例，此时

\[P(\lambda) = \lambda^\alpha (\mu - \lambda) ,\]

因此

\[P'(\lambda) = \lambda^{\alpha-1} \left( \alpha \mu - (\alpha + 1)\lambda \right) ,\]

故必要条件 \(P'(\lambda) = 0\) 有唯一解

\[\lambda = \left( \frac{\alpha}{\alpha + 1} \right) \mu , \quad (2.40)\]

这 *事实上* 即为最优到达率 \(\lambda^p\)。请注意，在此特例中，无论 \(\alpha\) 取何值，必要条件始终有唯一解，尽管除非 \(\alpha \le 1\)，否则 \(P(\lambda)\) 并非凹函数。

## 2.5.2 广义功率准则作为净收益准则的特例

请注意，最大化（2.38）定义的 \(P(\lambda)\) 等价于最大化

\[\ln(P(\lambda)) = \alpha \ln(\lambda) - \ln(W(\lambda)) . \quad (2.41)\]

该目标函数符合我们净收益模型的一般形式，采用对数效用函数

\[U(\lambda) = \alpha \ln(\lambda) , \tag{2.42}\]

以及单位时间等待成本

\[H(\lambda) = \lambda G(\lambda) = \ln(W(\lambda)) . \tag{2.43}\]

因此，每位客户的等待成本形式为

\[G(\lambda) = \frac{\ln(W(\lambda))}{\lambda} .\]

由于 \(\ln(\cdot)\) 是凹函数、递增且可微的，因此（2.42）定义的效用函数满足我们的默认条件。等待成本函数 \(G(\lambda) = H(\lambda)/\lambda\) 的默认假设是其可微且严格递增。当且仅当

\[\ln(W(\lambda)) < \frac{\lambda W'(\lambda)}{W(\lambda)} , \lambda \ge 0 . \tag{2.44}\]

时，此结论才成立。因此，在条件（2.44）下，（广义）功率准则完全可以被视为我们净收益准则的特例。

然而，请注意，假设 \(H(\lambda) = \lambda G(\lambda)\) 为凸函数——我们在净收益模型的许多结果中需要此假设——未必成立。\(H(\lambda) = \ln(W(\lambda))\) 的凸性等价于 \(W(\lambda)\) 的对数凸性——这是比 \(W(\lambda)\) 仅具凸性更强的性质。例如，再次考虑服务速率为 \(\mu\) 的 \(M/M/1\) 排队，此时

\[\ln(W(\lambda)) = \ln((\mu - \lambda)^{-1}) = -\ln(\mu - \lambda) ,\]

在 \(\lambda\) 中为凸函数。

请注意，由于 \(H(0) = 0\)，\(H(\lambda)\) 的凸性（即 \(W(\lambda)\) 的严格对数凸性）意味着 \(G(\lambda) = H(\lambda)/\lambda\) 严格递增，亦即条件（2.44）成立。

因此，若 \(W(\lambda)\) 为对数凸函数，则净收益最大化问题的所有默认假设均成立：（2.41）等价于功率最大化问题。剩下的问题：

从净收益准则的角度来看，功率准则所隐含的特定效用函数和等待成本函数（参见（2.42）和（2.43））有多现实？

当然，要求对数效用函数非常具体，但它确实满足我们对效用函数的默认假设。然而，假设 \(H(\lambda) = \ln(W(\lambda))\) 相当限制。请注意，这意味着 \(G(\lambda) = f(W(\lambda), \lambda)\)，其中

\[f(w, \lambda) := \frac{\ln w}{\lambda} , w > 0 , 0 < \lambda < \mu .\]

因此，对于固定的 \(\lambda\)，客户对延迟的敏感度仅取决于其平均等待时间 \(W(\lambda)\)。等待时间的高阶矩无关紧要。此外，随着平均等待时间增加，边际敏感度降低（因为对数是凹函数）。最后，对于固定的 \(w\)，随着 \(\lambda\) 增加，对延迟的敏感度降低。同样，这些假设相当限制，甚至违反直觉。

我们的结论是，在采用功率准则之前，应当意识到其在标准效用理论视角下所具有的非传统行为含义。

## 2.6 竞标优先权

考虑个体优化问题的以下变体。个体优化客户不再支付固定过路费 \(\delta\) 进入系统，而是向系统控制器提交竞标，并按竞标大小的递减顺序接受服务。本节考虑该模型的一个特例。

我们考虑一个稳态 \(M/M/1\) 排队，服务速率为 \(\mu\)，线性效用函数 \(U(\lambda) = r - \lambda\)，以及线性等待成本，其中 \(h = \text{在系统中等待的单位时间成本}\)。也就是说，每个加入的客户获得固定奖励 \(r\)，并在系统中以每单位时间 \(h\) 的速率承担等待成本。然而，现在决定加入的客户可以提供付款以购买优先权。加入的客户将排在所有付款较小的客户之前，包括正在服务的客户。也就是说，当付款更高的客户加入时，正在服务的客户会被抢占。被抢占客户的服务将在系统中不再有付款更大的客户的下一时间点从中断处恢复。如常，我们假设到达的客户无法观察系统状态（即，系统中存在的客户数量及其付款情况），而是根据对系统参数 \(\mu, r, \text{和 } h\) 的了解来做出加入和付款决策。

我们将刻画个体最优加入概率及其相关的付款分布，并将由此产生的到达率与社会最优到达率 \(\lambda^*\) 进行比较。如前所述，\(\lambda^*\) 最大化社会福利，即单位时间的总体预期净收益 \(B(\lambda) = \lambda(r - hW(\lambda))\)。如同先前讨论的拥堵过路费一样，客户的付款仅作为转移支付；设施运营商收取付款，然后将其平均重新分配给所有潜在到达者。因此，它们对社会福利没有影响。另请注意，由于服务时间分布为指数分布，系统中每位客户的剩余服务时间具有相同的（指数）分布。因此，服务顺序对 \(W(\lambda)\)（即所有加入客户在系统中的平均等待时间）没有影响，其因此由

\( W(\lambda) = \frac{1}{\mu - \lambda} ,\)

给出，如同先进先出队列规则的情况。为简化分析，让我们

