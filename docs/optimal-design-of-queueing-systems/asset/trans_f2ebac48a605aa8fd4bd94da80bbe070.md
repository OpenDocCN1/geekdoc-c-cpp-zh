

\pi = \delta_j + G_j(\lambda_j), \text{ if } \lambda_j > 0, j \in J,
\sum_{j \in J} \lambda_j = \lambda,
\lambda_j \ge 0, j \in J.

让我们先考虑 n = 2 的情况。为了使阐述简单，我们假设在最优解中两个设施的到达率均为正。在此情况下，我们可以将问题写为

\max_{\{\pi, \lambda_j, \delta_j=1,2\}} \lambda_1 \delta_1 + \lambda_2 \delta_2
\text{s.t.} \quad \pi = \delta_1 + G_1(\lambda_1),
\pi = \delta_2 + G_2(\lambda_2),
\lambda_1 + \lambda_2 = \lambda,
\lambda_1 \ge 0, \lambda_2 \ge 0.

利用等式约束消去变量 $\pi$ 和 $\lambda_2$，我们得到以下等价表述：

\max_{\{\lambda_1, \delta_j=1,2\}} \lambda_1(\delta_1 - \delta_2) + \lambda \delta_2
\text{s.t.} \quad \delta_1 - \delta_2 = G_2(\lambda - \lambda_1) - G_1(\lambda_1),
\lambda_1 \ge 0.

将 $\delta_1 - \delta_2$ 代入目标函数，得到以下仅以 $\lambda_1$ 和 $\delta_2$ 作为决策变量的表述：

\max_{\{\lambda_1, \delta_2\}} \lambda_1(G_2(\lambda - \lambda_1) - G_1(\lambda_1)) + \lambda \delta_2
\text{s.t.} \quad \lambda_1 \ge 0.

对 $\lambda_1$ 对目标函数求导，得到一阶最优性条件，

G_2(\lambda - \lambda_1) - G_1(\lambda_1) + \lambda_1(-G'_2(\lambda - \lambda_1) - G'_1(\lambda_1)) = 0,

该条件必须由内部最大值满足，$0 < \lambda_1 < \lambda$。（注意，该方程可能有多个解，因为目标函数在 $\lambda_1$ 上不一定是凹的（甚至不一定是单峰的）。）对于给定的 $\delta_2$ 值，设施1应收取的对应通行费 $\delta_1$ 由以下公式给出：

\delta_1 = \delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1). \quad (6.40)

注意，该方程暗示 $\delta_1 > \delta_2$，因为在给定极大化问题的最优解中，$G_2(\lambda - \lambda_1) > G_1(\lambda_1)$。

不过，请回顾，该问题在设施1和2之间是对称的，因此我们也完全可以消去 $\lambda_1$，得到仅以 $\lambda_2$ 和 $\delta_1$ 作为决策变量的等价表述：

\max_{\{\lambda_2, \delta_1\}} \lambda_2(G_1(\lambda - \lambda_2) - G_2(\lambda_2)) + \lambda \delta_1
\text{s.t.} \quad \lambda_2 \ge 0.

对 $\lambda_2$ 对该目标函数求导，得到一阶最优性条件，

G_1(\lambda - \lambda_2) - G_2(\lambda_2) + \lambda_2(-G'_1(\lambda - \lambda_2) - G'_2(\lambda_2)) = 0,

该条件必须由内部最大值满足，$0 < \lambda_2 < \lambda$。对于给定的 $\delta_1$ 值，设施2应收取的对应通行费 $\delta_2$ 由以下公式给出：

\delta_2 = \delta_1 + G_1(\lambda - \lambda_2) - G_2(\lambda_2). \quad (6.41)

但是，根据对称性，在给定极大化问题的最优解中，$G_1(\lambda - \lambda_2) > G_2(\lambda_2)$。因此，$\delta_2 > \delta_1$，这与我们之前得出的 $\delta_1 > \delta_2$ 的结论相矛盾。

我们必须得出结论：不存在一组值 $\lambda_j, \delta_j, j=1,2$，能同时满足 $\lambda_1$ 和 $\lambda_2$ 的两个一阶最优性条件。这里出了什么问题？再次审视问题第一个重构中的目标函数，我们发现还有一个被忽略的项 $\lambda \delta_2$。由于 $\delta_2$ 是决策变量（除 $\lambda_1$ 之外），因此无论 $\lambda_1$ 取何值，通过选择足够大的 $\delta_2$ 值，目标函数都可以变得任意大。（对称地，在第二个重构中，无论 $\lambda_2$ 取何值，通过选择足够大的 $\delta_1$ 值，目标函数也可以变得任意大。）

这告诉我们，在固定 $\lambda$ 的合作设施优化问题中，目标函数实际上是无界的：设施运营商可以通过收取足够高的通行费获得任意大的利润。

请回顾，我们在单个设施的情况中观察到了类似现象，其中到达率固定，而通行费（除服务率外）是可变的。（参见第5章第5.3.3节。）对于任何固定的服务率值，我们在那里观察到，设施运营商可以通过将通行费设为任意大的值来获得任意大的利润。

### 注释 9

得出这一结论的另一种方法是，想象一个动态的、顺序的通行费设定过程，沿用第3章提出的动态系统模型思路。假设服务器1和2轮流调整其通行费，使用上述的一阶最优性条件。也就是说，对于给定的 $\delta_2$ 值，服务器1采用其“最佳回应”并收取通行费

\delta_1 = \delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1) > \delta_2.

然后服务器2调整其通行费，同样遵循其“最佳回应”，得到

\delta_2 = \delta_1 + G_1(\lambda - \lambda_2) - G_2(\lambda_2) > \delta_1.

这一过程无限延续下去，导致一系列严格递增的通行费，趋向于无穷大。重要的是要记住，服务器虽然按顺序行动，但仍在合作。也就是说，每个服务器都在设定其到达率和通行费，以符合最大化所有收取通行费总值的目标。

我们将看到（在第6.1.3.5节），这一结果——即设施通过合作可以获得任意大的利润这一事实——如果设施之间存在竞争，即每个设施只关心最大化自身利润，则不成立。此外，当总到达率 $\lambda$ 不是固定的，而是由最大化一个凹效用函数 $U(\lambda)$ 决定时，这一结果也不普遍成立。稍加思考应该能让读者相信，确实，假设总到达率固定是特殊的，甚至可以说是独特的。这一假设要求需求完全 *无弹性*：无论通行费和/或等待成本多大，系统上的总需求保持不变。从这个角度看，设施通过合作就能“得逞”收取高额通行费，也不足为奇了。

现在，带着这些认识，让我们将注意力转向设施数量超过两个（$n > 2$）的问题。使用与将总到达率可变的问题表述为问题（**问题 P**）相同的分析，我们可以将总到达率固定的问题重新表述为求解以下极大化问题，

\max_{(\pi, \lambda_j, j \in J)} \lambda \pi - \sum_{j \in J} \lambda_j G_j(\lambda_j)
\text{s.t. } \sum_{j \in J} \lambda_j = \lambda,
\quad \lambda_j \ge 0, \quad j \in J,

然后选择 $\delta_j$，使得对所有 $j \in J$ 都满足 (6.38) 和 (6.39)。现在我们看到，无论 $\lambda_j, j \in J$ 取何值，通过选择足够大的 $\pi$ 值，目标函数都可以变得任意大。因此，上面对 n = 2 得到的结果推广到 n > 2。

### 注释 10

事实上，固定总到达率的设施优化问题的无界性在注释1（第6.1.1.1节）中已有预示，在那里我们考虑了个体优化问题。我们在那里观察到，当总到达率固定时，向每个设施的通行费添加相同的常数不会影响各设施的个体最优到达率。根据这一观察，给定 *任意* 一组通行费 $\delta_j, j \in J$（以及相关的个体最优到达率 $\lambda_j, j \in J$，满足 $\sum_{j \in J} \lambda_j = \lambda$），通过向每个通行费添加正常数 $K$，我们可以使设施 $j$ 的收入增加 $\lambda_j K$，总收入增加 $\lambda K$。因此，对于固定总到达率 $\lambda$ 的合作设施优化问题，不可能存在一组有限的最优解 $\delta_j, j \in J$。

现在假设，出于某种原因，我们不能自由选择任意大的 $\pi$ 值。假设相反，我们给定一个固定的 $\pi$ 值，然后希望找到 $\lambda_j, j \in J$ 的值（等价地，通行费 $\delta_j, j \in J$ 的值），以最大化合作服务器收到的总收入。那么根据上述表述（其中 $\pi$ 现在固定，

