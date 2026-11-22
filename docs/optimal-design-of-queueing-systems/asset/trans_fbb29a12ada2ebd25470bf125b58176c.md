

可以从系统外部到达任何节点，也可以从任何节点离开系统，无论是直接还是通过其他节点的路径间接到达。在这些条件下，交通方程

\(\lambda_j = v_j + \sum_{i=1}^n \lambda_i r_{ij}, \quad j \in J, \quad (6.67)\)

有唯一的正解，\(\{\lambda_j, j \in J\}\)，并且每个节点 \(j\) 在稳态下的行为类似于均匀到达率为 \(\lambda_j\) 和均匀服务率为 \(\mu_j\) 的 M/M/1 排队，前提是 \(\lambda_j < \mu_j, j \in J\)。

因此，节点 \(j\) 的稳态预期客户数由以下公式给出：

\(L_j(\mu_j) := \frac{\lambda_j}{\mu_j - \lambda_j}.\)

因此，关于 \(n\) 个并行排队的最优服务率 \(\mu_j^*\) 的上述所有结果都扩展到开放 Jackson 网络。

## 6.3 最优到达率和服务率

在本节中，我们考虑一个最优设计模型，其中设施 \(j \in J\) 的到达率（或通行费）和服务率都是设计变量。通行费和服务率共同决定了到达率，这是通过个体优化客户的均衡条件来实现的。

我们的模型基本上与第 6.1 节开头介绍的模型相同，但具有额外特征：每个设施的等待成本既取决于可变服务率，也取决于到达率，并且每个设施的服务率都有一个关联的服务成本函数。我们的模型也可以被视为第 5 章第 5.5 节模型对并行设施的推广。为方便读者，我们在此提供完整模型的自包含描述。

我们考虑一个具有 \(n\) 个独立并行设施的系统，具有可变服务率 \(\mu_j\) 和可变到达率 \(\lambda_j, j \in J := \{1, ..., n\}\)。变量 \(\mu_j\) 衡量设施 \(j\) 忙碌时每单位时间完成的平均服务数。例如，当服务设施是 GI/GI/1 排队时，\(\mu_j\) 是单服务器的服务率（预期服务时间的倒数）。在本节中，\(\mu_j\) 将是一个决策变量，从可行区域 \(B_j \subseteq [0, \infty), j \in J\) 中选择。我们的默认假设是 \(B_j = [0, \infty)\)。\(\lambda_j\) 的可行值集合表示为 \(A_j\)。我们的默认假设将是 \(A_j = [0, \mu_j)\)。

当总到达率为 \(\lambda = \sum_{j \in J} \lambda_j\) 时，系统每单位时间获得效用 \(U(\lambda)\)。和往常一样，我们假设 \(U(\lambda)\) 在 \(\lambda \ge 0\) 时是非递减、可微且凹的。

我们假设在每个设施中，每个客户的平均等待成本是该设施到达率和服务率的函数。对于给定的到达率 \(\lambda_j\) 和服务率 \(\mu_j\)，令 \(G_j(\lambda_j, \mu_j)\) 表示设施 \(j\) 中一项工作的平均等待成本，对问题期间到达的所有客户进行平均。我们对每个 \(G_j(\lambda_j, \mu_j)\) 作出与第 5 章单设施模型相同的假设；我们在此重复它们以便于参考。

对于所有 \(j \in J\)，我们假设 \(G_j(\lambda_j, \mu_j)\) 在 \((\lambda_j, \mu_j)\) 上定义良好、有限且可微，\(0 \le \lambda_j < \mu_j\)，且当 \(\lambda_j \ge \mu_j \ge 0\) 时 \(G_j(\lambda_j, \mu_j) = \infty\)。我们还假设：

- (i) 对于每个固定的 \(\mu_j > 0\)，\(G_j(\lambda_j, \mu_j)\) 在 \(\lambda_j\) 上严格递增，\(0 \le \lambda_j < \mu_j\)，并且当 \(\lambda_j \uparrow \mu_j\) 时 \(G_j(\lambda_j, \mu_j) \to \infty\)；
- (ii) 对于每个固定的 \(\lambda_j \ge 0\)，\(G_j(\lambda_j, \mu_j)\) 在 \(\mu_j\) 上严格递减，\(\mu_j > \lambda_j\)，并且当 \(\mu_j \downarrow \lambda_j\) 时 \(G_j(\lambda_j, \mu_j) \to \infty\)。

还可能有一项入场费（或通行费）\(\delta_j\)，对每个加入设施 \(j, j \in J\) 的客户收取。

最后，对于每个设施 \(j \in J\)，都有一个服务成本率 \(c_j(\mu_j)\)，它衡量以速率 \(\mu_j\) 运行设施所关联的平均单位时间成本。我们的默认假设是 \(c_j(\cdot)\) 是 \(\mu_j \in B_j\) 的非递减、凸且可微函数，且 \(c_j(0) = 0\) 以及当 \(\mu_j \to \infty\) 时 \(c_j(\mu_j) \to \infty, j \in J\)。（然而，在第 6.3.2.1 节中，我们也考虑了*凹*服务成本函数的情况。）

和往常一样，决策问题的解取决于谁在做决策以及使用什么标准。决策可以由个体客户做出，每个客户只关心自己的净效用（*个体最优*），也可以由客户整体的代理人做出，该代理人可能有兴趣最大化所有客户的总净效用（*社会最优*），或者由每个设施 \(j\) 的系统运营商做出，该运营商有兴趣最大化该设施的利润（*设施最优*）。

与单设施的情况一样，通行费可以是固定的，也可以是可变的。固定通行费模型的分析是相应单设施模型分析的直接扩展，留给读者。在本节余下部分，我们将假设通行费（以及到达率和服务率）是决策变量。

## 6.3.1 个体最优

对于给定的通行费 \(\delta_j\) 和服务率 \(\mu_j\)，我们可以应用第 6.1.1 节的分析。回顾，个体最优的流量分配 \(\{\lambda_j^* \in J\}\) 唯一地满足条件 (6.2)-(6.7)。我们将这些条件重新写在下面，其中 \(G_j(\lambda_j)\) 现在写为 \(G_j(\lambda_j, \mu_j)，以指示对服务率的依赖：

\(U'(\lambda) \le \pi, \qquad (6.68)\)
\(\lambda(\pi - U'(\lambda)) = 0, \qquad (6.69)\)
\(\sum_{j \in J} \lambda_j = \lambda, \qquad (6.70)\)
\(G_j(\lambda_j, \mu_j) + \delta_j \ge \pi, j \in J, \qquad (6.71)\)

\(\lambda_j(G_j(\lambda_j, \mu_j) + \delta_j - \pi) = 0, \quad j \in J, \quad (6.72)\)
\(\lambda_j \ge 0, \quad j \in J. \quad (6.73)\)

### 6.3.2 社会最优

现在从社会优化的角度考虑这个问题。目标是选择每个设施 \(j \in J\) 的到达率 \(\lambda_j\) 和服务率 \(\mu_j\)，以最大化每单位时间的稳态预期净收益（效用减去等待成本和服务成本之和）。因此，问题采取以下形式：

\(\max_{(\lambda, \lambda_j, \mu_j)} \quad U(\lambda) - \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j))\)
\(\text{s.t.} \quad \sum_{j \in J} \lambda_j = \lambda,\)
\(0 \le \lambda_j < \mu_j, \quad j \in J. \quad (6.74)\)

我们使用拉格朗日乘数来消除总到达率上的等式约束，从而得到以下拉格朗日最大化问题：

\(\max_{(\lambda, \lambda_j, \mu_j)} \quad U(\lambda) - \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j)) + \alpha(\sum_{j \in J} \lambda_j - \lambda) \quad (6.75)\)
\(\text{s.t.} \quad 0 \le \lambda_j \le \mu_j, \quad j \in J.\)

将拉格朗日目标函数重写为等价形式，

\(U(\lambda) - \alpha \lambda + \sum_{j \in J} [\lambda_j (\alpha - G_j(\lambda_j, \mu_j)) - c_j(\mu_j)] ,\)

揭示了对于任何固定的 \(\alpha\) 值，它在 \(\lambda\) 和 \((\lambda_j, \mu_j), j \in J\) 中是可分的。

对于整个系统，目标函数 \(U(\lambda) - \lambda \alpha\) 是单设施到达率优化问题（参见第 2 章）的目标函数，具有效用函数 \(U(\lambda)\) 和常数等待成本函数 \(G(\lambda) \equiv \alpha\)。该问题的必要（且充分）最优性条件为

\(U'(\lambda) \le \alpha, \quad \lambda \ge 0,\)
\(U'(\lambda) = \alpha, \quad \text{if } \lambda > 0 .\)

每个设施 \(j \in J\) 的目标函数是具有线性效用函数 \(\alpha \lambda_j\) 的单设施社会优化问题（具有可变到达率和服务率）的目标函数。该问题的必要最优性条件为

\(\alpha \le G_j(\lambda_j, \mu_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j, \mu_j), \quad \lambda_j \ge 0, \quad j \in J,\)
\(\alpha = G_j(\lambda_j, \mu_j) + \lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j, \mu_j), \quad \text{if } \lambda_j > 0, \quad j \in J,\)
\(c_j'(\mu_j) = -\lambda_j \frac{\partial}{\partial \mu_j} G_j(\lambda_j, \mu_j), \quad j \in J .\)

