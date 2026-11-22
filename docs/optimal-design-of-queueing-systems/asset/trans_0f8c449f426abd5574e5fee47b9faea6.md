

## 3.5 连续时间动态算法：变体

与离散时间情况一样，我们可以通过选择（i）到达率或价格是否根据微分方程演变，以及（ii）微分方程右侧是否涉及到达率差异或价格差异，来构建连续时间动态算法的变体。为说明起见，我们将考虑其中一种变体，并将其他变体的分析留给读者。

考虑第3.3节离散时间模型第二种变体的连续时间类比，其中预测到达率 \(\hat{\lambda}^{(n)}\) 在离散阶段 \(n = 0, 1, \dots\) 通过对先前预测和实际到达率进行平滑来更新。控制差分方程为 (3.26)。在连续时间中，该差分方程由以下微分方程取代：

\(\frac{d}{dt}\lambda(t) = \omega \left( \Lambda \bar{F}(G(\lambda(t)) + \delta(t)) - \lambda(t) \right) .\) (3.42)

（我们在此及此后本节假设，效用函数由以速率 \(\Lambda\) 到达、随机回报服从分布函数 \(F(\cdot)\) 的潜在客户生成。）与离散时间情况一样，微分方程右侧括号内的量是时间 \(t\) 时实际到达率与预测到达率之差。如果该差为正（负），则时间 \(t\) 时预测到达率的增加率为正（负）。

要将此算法应用于个体优化情况，我们取 \(\delta(t) = \delta\)，其中 \(\delta\) 为给定的固定通行费。对于社会优化情况，我们取 \(\delta(t) = \lambda(t)G'(\lambda(t))\) —— 时间 \(t\) 的外部效应。

这种连续时间动态算法的变体是否收敛，如果收敛，是否收敛到适当的值（例如，个体优化情况下的唯一纳什均衡，社会优化情况下 \(\mathcal{U}(\lambda)\) 的唯一全局最大值）？对这两个问题的答案都是“是”，如下述论证所示。

利用恒等式 \(\lambda = \Lambda F(U'(\lambda))\)，我们可以将微分方程 (3.42) 改写为等价形式为

\(\frac{d}{dt}\lambda(t) = \omega \left( \Lambda \bar{F}(G(\lambda(t)) + \delta(t)) - \Lambda F(U'(\lambda(t))) \right) .\) (3.43)

由于 \(\bar{F}(\cdot)\) 严格递减且连续，可得

\(\frac{d}{dt}\lambda(t) \left\{ \begin{array}{c} > \\ = \\ < \end{array} \right. 0 \Leftrightarrow U'(\lambda(t)) - [G(\lambda(t)) + \delta(t)] \left\{ \begin{array}{c} > \\ = \\ < \end{array} \right. 0 .\)

现在考虑社会优化情况，其中 \(\delta(t) = \lambda(t)G'(\lambda(t))\)。（个体优化情况的论证类似。）回顾净效用函数，

\(\mathcal{U}(\lambda) = U(\lambda) - \lambda G(\lambda) ,\)

其一阶导数由以下给出

\(\mathcal{U}'(\lambda) = U'(\lambda) - G(\lambda) - \lambda G'(\lambda)\).

考虑 \(\mathcal{U}(\lambda(t))\)，其中 \(\lambda(t)\) 满足微分方程 (3.43)。我们有

\(\begin{aligned} \frac{d}{dt}\mathcal{U}(\lambda(t)) &= \mathcal{U}'(\lambda(t)) \cdot \frac{d}{dt}\lambda(t) \\ &= \left( U'(\lambda(t)) - [G(\lambda(t)) + \lambda(t)G'(\lambda(t))] \right) \cdot \left( \frac{d}{dt}\lambda(t) \right) \\ &= \left( U'(\lambda(t)) - [G(\lambda(t)) + \delta(t)] \right) \cdot \left( \frac{d}{dt}\lambda(t) \right) . \end{aligned}\)

但上述论证表明，该方程最后一行右侧第一个括号内的量分别为 \(>0, =0, <0\)，当且仅当第二个括号内的量为 \(>0, =0, <0\)。因此，该方程右侧对所有 \(t\) 都严格为正（即，\(\mathcal{U}(\lambda(t))\) 随时间严格递增），除非其等于零，在这种情况下 \(\lambda(t)\) 是一阶条件的解。由此可知，该算法收敛（净效用严格递增）到社会优化一阶条件的唯一解。

固定通行费 \(\delta\)（个体优化）情况下的论证使用变换后的净效用函数 \(\tilde{\mathcal{U}}(\cdot)\)（参见第3.4.2节），并沿类似思路进行。我们将填充细节留给读者。

## 3.6 尾注

### 第 3.2 节

如前所述，本节材料摘自 Rump 和 Stidham [170]，其中可找到结果的证明。关于指数平滑的背景，参见 Bails 和 Peppers [10]。自适应预期在 Carter 和 Maddock [31] 中有更详尽的讨论。这种客户行为模型比第2章和通信网络文献中大多数流量控制研究中的模型（参见 [97, 22, 30, 24, 25, 57, 56, 26, 58, 200, 119, 187, 70, 71]）更一般且更不近视，后者使用 \(\omega = 1\) 假设客户具有静态预期。关于经济学中经典供给驱动模型的讨论，参见，例如，Chiarella [39]。

### 第 3.2.1 节

遵循 Friedman 和 Landsberg [70]，如果假设线性等待成本和有限回报（\(a < \infty\)），则不难证明，只要容量足够，均衡在自适应预期下将全局稳定。然而，这些假设使得该结果相当薄弱，正如我们刚刚在定理3.1中确立的那样，一般来说容量 \(\mu > \underline{\mu}\) 就足够了。

对于这种特殊情况，Stidham [187] 和 Friedman 与 Landsberg [70] 研究了在静态预期下到达率 \(\lambda^{(n)} = \Lambda F(\hat{\pi}^{(n)})\) 的动态：$\tilde{\pi}_n = \pi^{(n-1)} = \pi + h W_p(\lambda^{(n-1)})$。在这种情况下，$\lambda^{(n)} = T_\mu(\lambda^{(n-1)})$，其中 $T_\mu(\Lambda) := \Lambda F(\pi + h W_p(\Lambda))$。Friedman 和 Landsberg [70] 表明存在一个 $\mu_g$，使得对于 $\mu > \mu_g$ 和所有 $\lambda \in (0, \Lambda F(0)]$，都有 $|(\partial/\partial \lambda) T_\mu(\lambda)| < 1$。这意味着 $T_\mu(\lambda)$ 是一个压缩映射，因此只要容量 \(\mu\) 足够，均衡到达率就是全局稳定的。（我们假设，对于所有 \(\lambda \ge 0\)，都存在一个 \(\mu\) 使得 \(h(\partial/\partial \lambda) W_p(\lambda) \le \varepsilon\)。）

参见 Sandfur [172] 了解均衡稳定（不稳定）的证明，条件是 $|\frac{\partial}{\partial \lambda} H_\mu(\pi_g^*)| < 1$（$|\frac{\partial}{\partial \lambda} H_\mu(\pi_g^*)| > 1$）。定理3.4的证明见 Sandfur [172]，定理4.6。定理3.5的证明见 Lorenz [133]。

关于混沌的正式定义，我们将读者引向 Devaney [53]、[133] 和 [172]，这些都是该主题的优秀入门读物。

排队系统中的混沌行为是文献中直到最近才被涉及的话题。Chase、Serrano 和 Ramadge [33] 分析了在满载下运行的多类确定性流体模型。他们考察了切换到达模型和切换服务器模型。对于前一种模型，在阈值策略下运行（当队列水平低于阈值时，将进入流量切换到队列），他们通过将切换时点嵌入的过程作为离散时间动态系统进行分析，表明混沌可能发生。Whitt [198] 研究了确定性多类排队网络，并表明各节点队列长度的演化表现出对初始条件敏感的行为——混沌系统的一个特征。本节的模型与这两篇论文都不同，因为它允许随机排队过程，但我们关注的是动态输入定价机制的稳定性或混沌，而非排队过程本身。然而，由于我们假设客户对拥塞的自适应响应基于平均等待，我们能够将多期定价问题表述为确定性动态系统。

Masuda 和 Whang [141] 研究了Jackson排队网络，并分析了具有自适应预期（指数平滑）的离散时间动态定价算法（以及其他自适应算法）的稳定性区域。他们的论文可以被视为将本节的 $M/M/1$ 模型扩展到排队网络。然而，他们没有考虑不稳定区域中混沌行为的可能性。

### 第 3.4.1 节

在动态系统理论的语言中（参见，例如，Perko [156]），由 (3.32)-(3.33) 定义的动态系统是一个梯度系统（参见 [156] 第176页的定义3），而 $\mathcal{U}$ 是相关的Lyapunov函数。Kelly 等人 [109] 为互联网模型引入了该算法的一个推广，该模型可被解释为多类排队网络。[109] 的算法可被视为互联网中使用的 $TCP/IP$ 协议的简化抽象（参见 Jacobsen [96]）。关于单类和多类排队网络的扩展，参见第7章和第8章。

