
较大，但呈下降趋势。另一方面，满足最优性条件（6.15）、（6.16）和（6.17）的 \(\lambda_j\) 值起初较小，但呈上升趋势，求和值 \(\sum_{j \in J} \lambda_j\) 亦然。因此，起初我们将有 \(\lambda > \sum_{j \in J} \lambda_j\)。然而，随着 \(\alpha\) 的增加，最终将达到 \(\lambda = \sum_{j \in J} \lambda_j\) 的值。此时，原问题的所有最优性条件都将得到满足。

## 6.1.2.1 社会最优与免费个体最优解的比较

请注意，社会最优的条件与竞争均衡的条件形式相同。将设施 \(j\) 的入场费 \(\delta_j\) 设置为等于外部效应 \(\lambda_j \frac{\partial}{\partial \lambda_j} G_j(\lambda_j)\)，可使个体最优与社会最优的分配重合：\(\lambda_j^* = \lambda_j^*, j \in J\)。此时，拉格朗日乘数 \(\alpha\) 等于进入系统的每个个体优化客户支付的全价 \(\pi\)。

与单设施模型一样，在个体最优情况下不收取通行费时，我们可以对社会最优与个体最优流量分配之间的关系做出一些强有力的论断。最强的论断涉及两种最优性准则下的总到达率之间的关系。以单设施模型为范例，我们预期社会最优分配中的总到达率将小于不收取通行费的个体最优分配中的总到达率。这确实被证明是正确的。然而，两种分配下特定设施的到达率之间的关系则更为复杂。

为了比较两种准则下的总到达率，再次分别考虑设定总到达率的问题和选择各设施到达率的问题比较方便。从两个问题的最优性条件可以看出，在两种情况下，总到达率都是通过将边际效用等同于价格参数来确定的。在社会最优情况下，方程为

\(U'(\lambda) = \alpha, \quad (6.18)\)

而在个体最优情况下，方程为

\(U'(\lambda) = \pi. \quad (6.19)\)

以下引理将帮助我们建立设施间流量分配问题与选择总到达率问题之间的联系。

**引理 6.1** \(\lambda^* \le \lambda^c\) 当且仅当 \(\alpha \ge \pi\)。\(\lambda^* < \lambda^c\) 当且仅当 \(\alpha > \pi\)。

**证明** 这是 \(U(\lambda)\) 的凹性及其定义方程（6.18）和（6.19）的直接结果。

当然，两个问题的区别在于两个参数 \(\alpha\) 和 \(\pi\) 的计算方式。考察两组最优性条件，我们可以看到

\(\alpha = \min_{\{j \in J\}} \{G_j(\lambda_j) + \lambda_j G'_j(\lambda_j)\}\)
s.t. \(\lambda_j(G_j(\lambda_j) + \lambda_j G'_j(\lambda_j) - \alpha) = 0, \ j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, \ j \in J,\)

而（在我们现在假设的 \(\delta_j = 0\) 对所有 \(j\) 成立的情况下）

\(\pi = \min_{\{j \in J\}} \{G_j(\lambda_j)\}\)
s.t. \(\lambda_j(G_j(\lambda_j) - \pi) = 0, \ j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda,\)
\(\lambda_j \ge 0, \ j \in J.\)

对于任何给定的 \(\lambda\) 值，这些表述分别告诉我们如何在社会最优和（免费）个体最优解下，将总到达率 \(\lambda\) 分配到各个设施。

### 备注 3

将固定的总到达量分配给并行设施本身是一个有趣的问题，我们将立即研究它（参见下文 6.1.2.2 节）。我们在第 1 章中介绍了这个问题的一个特例，其中每个设施都是一个 \(M/M/1\) 排队系统，且等待成本函数 \(G_j(\lambda_j)\) 在每个设施上都是相同的线性函数。因此，上述两种表述是该问题的自然推广。

我们现在的目标是证明 \(\alpha \ge \pi\)。请注意，两种表述仅在社会最优表述的目标函数和互补松弛条件中多出一项 \(\lambda_j G'_j(\lambda_j)\)（外部效应）方面有所不同。由于等待成本函数 \(G_j(\lambda_j)\) 是非递减的，这一项始终是非负的。这一观察使得 \(\alpha \ge \pi\) 在直觉上是合理的。

遵循上述直觉，让我们考虑两个固定总到达率 \(\lambda\) 的个体最优分配。第一个分配中的等待成本函数为 \(G_j(\lambda_j), j \in J\)。在第二个分配中，等待成本函数为 \(\tilde{G}_j(\lambda_j), j \in J\)。我们假设对于所有 \(\lambda_j \ge 0, j \in J\)，都有 \(\tilde{G}_j(\lambda_j) \ge G_j(\lambda_j)\)。令 \(\pi(\lambda)\) 表示等待成本函数为 \(G_j(\lambda_j), j \in J\) 的问题的入场全价。前一问题的全价 \(\pi(\lambda)\) 可通过求解以下数学规划问题（记为问题 (P)）来求得：

\(\pi = \min_{\{j \in J\}} \{G_j(\lambda_j)\}\)
(P) s.t. \(\lambda_j(G_j(\lambda_j) - \pi) = 0, \ j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda, \quad \lambda_j \ge 0, \ j \in J.\)

对于后一问题（记为问题 (\(\tilde{\mathbf{P}}\))），将 \(G_j(\lambda_j)\) 替换为 \(\tilde{G}_j(\lambda_j), j \in J\) 的相同数学规划问题可用于求解 \(\bar{\pi}(\lambda)\)。

### 定理 6.2 对于所有 \(\lambda > 0\)，\(\bar{\pi}(\lambda) \ge \pi(\lambda)\)。

**证明** 证明采用反证法。给定 \(\lambda > 0\)，令 \(\pi := \pi(\lambda)\) 且 \(\bar{\pi} := \bar{\pi}(\lambda)\)。假设 \(\bar{\pi} < \pi\)。令 \(\lambda_j\) 表示问题 (**P**) 解中设施 \(j\) 的到达率，令 \(\tilde{\lambda}_j\) 表示问题 (\(\tilde{\mathbf{P}}\)) 解中设施 \(j\) 的到达率。现在，对于所有 \(j \in J\)，\(\tilde{G}_j(\tilde{\lambda}_j) \ge \bar{\pi}\)，且对于 \(\tilde{\lambda}_j > 0\) 的 \(j\) 取等号。因此，对于所有 \(\tilde{\lambda}_j > 0\) 的 \(j\)，我们有

\(G_j(\tilde{\lambda}_j) = \bar{\pi} < \pi \le G_j(\lambda_j) \le \tilde{G}_j(\lambda_j).\)

由于 \(\tilde{G}_j\) 是非递减函数，可知对于所有 \(\tilde{\lambda}_j > 0\) 的 \(j\)，都有 \(\tilde{\lambda}_j < \lambda_j\)。特别是，这意味着如果 \(\tilde{\lambda}_j > 0\)，则 \(\lambda_j > 0\)，或等价地，\(\mathbf{1}\{\lambda_j > 0\} \ge \mathbf{1}\{\tilde{\lambda}_j > 0\}\)。也就是说，在假设 \(\bar{\pi} < \pi\) 下，在问题 (\(\tilde{\mathbf{P}}\)) 中具有正流量的设施在问题 (**P**) 中也具有正流量。因此，我们有

\(\begin{aligned} \sum_{j \in J} \lambda_j \mathbf{1}\{\tilde{\lambda}_j > 0\} &> \sum_{j \in J} \tilde{\lambda}_j \mathbf{1}\{\tilde{\lambda}_j > 0\} \\ &= \lambda \\ &= \sum_{j \in J} \lambda_j \mathbf{1}\{\lambda_j > 0\} \\ &\ge \sum_{j \in J} \lambda_j \mathbf{1}\{\tilde{\lambda}_j > 0\}, \end{aligned}\)

这产生了矛盾。因此，\(\bar{\pi} \ge \pi\)。

### 备注 4

定理 6.2 是一种单调性结果。它表明，在流量纳什均衡分配下，进入系统的入场全价随每个设施的等待成本函数单调递增。这是一个直觉上合理的属性。毕竟，所有用户都在试图找到系统中成本最低的路径。增加任何特定成本都会导致均衡解中用户所遵循路径的成本增加，这是合理的。然而，正如我们将在第 7 章第 7.4.1 节（布雷斯悖论）中看到，在更一般的网络中，这种单调性属性可能不成立，用户在路径之间进行选择，每条路径可能由一系列设施组成。在这种情况下，网络的拓扑结构可能导致不同客户之间的复杂交互，他们选择的路径可能共享也可能不共享特定设施。如果我们关注的是社会最优分配，那么单调性属性将平凡地成立。然而，客户是自我优化的这一事实，可能导致令人惊讶且不合直觉的行为。
