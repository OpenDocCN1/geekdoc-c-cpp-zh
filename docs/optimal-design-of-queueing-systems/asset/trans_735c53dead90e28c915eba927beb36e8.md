

该系统与时间单位无关。一个例子是GI/GI/1队列，其间到达时间服从分布X（E[X] = 1），服务时间服从分布Y（E[Y] = 1）。

此类系统另一个重要——或许令人惊讶——的性质是，\(H(\lambda, \mu)\)在\((\lambda, \mu)\)中从来不是共凸的，即使\(f(\rho)\)在\(\rho\)中是凸的，并且尽管\(\lambda/\mu\)在\(\lambda\)中是凸的且在\(\mu\)中也是凸的。这一事实（如下文Lemma 5.1所证明）使得当通行费和到达率（以及服务率）均为决策变量时，社会最优解的分析变得复杂（参见第5.5节），因为必要的KKT条件可能有多个解。

### Lemma 5.1
假设\(H(\lambda, \mu) = f(\lambda/\mu)\)，其中\(f(\rho)\)在\(\rho\)上可微、凸且严格递增，\(\rho \in [0, 1)\)。那么\(H(\lambda, \mu)\)在\(\lambda\)上可微、凸且严格递增，在\(\mu\)上可微、凸且严格递减。然而，\(H(\lambda, \mu)\)在\((\lambda, \mu)\)中不是共凸的。

### Proof
令\(g(\lambda, \mu) := \lambda/\mu, 0 \le \lambda < \mu\)。则\(H(\lambda, \mu) = f(g(\lambda, \mu))\)，我们有：

$$
\frac{\partial H}{\partial \lambda} = f' \cdot \frac{\partial g}{\partial \lambda}; \quad \frac{\partial^2 H}{\partial \lambda^2} = f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \lambda^2};
$$
$$
\frac{\partial H}{\partial \mu} = f' \cdot \frac{\partial g}{\partial \mu}; \quad \frac{\partial^2 H}{\partial \mu^2} = f'' \cdot \left( \frac{\partial g}{\partial \mu} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \mu^2};
$$
$$
\frac{\partial^2 H}{\partial \lambda \partial \mu} = f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right) \left( \frac{\partial g}{\partial \mu} \right) + f' \cdot \frac{\partial^2 g}{\partial \lambda \partial \mu}
$$

其中

$$
\frac{\partial g}{\partial \lambda} = \frac{1}{\mu} \ge 0, \quad \frac{\partial^2 g}{\partial \lambda^2} = 0
$$
$$
\frac{\partial g}{\partial \mu} = -\frac{\lambda}{\mu^2} \le 0, \quad \frac{\partial^2 g}{\partial \mu^2} = \frac{2\lambda}{\mu^3} \ge 0,
$$
$$
\frac{\partial^2 g}{\partial \lambda \partial \mu} = -\frac{1}{\mu^2}.
$$

因此，\(g(\lambda, \mu) = \lambda/\mu\)在\(\lambda\)中是凸的，在\(\mu\)中也是凸的，但在\((\lambda, \mu)\)中不是共凸的，因为

$$
\left( \frac{\partial^2 g}{\partial \lambda^2} \right) \left( \frac{\partial^2 g}{\partial \mu^2} \right) - \left( \frac{\partial^2 g}{\partial \lambda \partial \mu} \right)^2 = -\frac{1}{\mu^4} < 0. \tag{5.1}
$$

此外，

$$
\frac{\partial H}{\partial \lambda} > 0, \quad \frac{\partial^2 H}{\partial \lambda^2} \ge 0,
$$
$$
\frac{\partial H}{\partial \mu} < 0 \quad \frac{\partial^2 H}{\partial \mu^2} \ge 0.
$$

因此，\(H(\lambda, \mu)\)在\(\lambda\)中严格递增且凸，在\(\mu\)中严格递减且凸。此外，

$$
\Delta := \left( \frac{\partial^2 H}{\partial \lambda^2} \right) \left( \frac{\partial^2 H}{\partial \mu^2} \right) - \left( \frac{\partial^2 H}{\partial \lambda \partial \mu} \right)^2
= \left( f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \lambda^2} \right) \left( f'' \cdot \left( \frac{\partial g}{\partial \mu} \right)^2 + f' \cdot \frac{\partial^2 g}{\partial \mu^2} \right)
- \left( f'' \cdot \left( \frac{\partial g}{\partial \lambda} \right) \left( \frac{\partial g}{\partial \mu} \right) + f' \cdot \frac{\partial^2 g}{\partial \lambda \partial \mu} \right)^2
= (f'' \cdot f') \left[ \left( \frac{\partial g}{\partial \lambda} \right)^2 \frac{\partial^2 g}{\partial \mu^2} - 2 \left( \frac{\partial g}{\partial \mu} \right) \left( \frac{\partial g}{\partial \lambda} \right) \frac{\partial^2 g}{\partial \lambda \partial \mu} + \frac{\partial^2 g}{\partial \lambda^2} \left( \frac{\partial g}{\partial \mu} \right)^2 \right] +
(f')^2 \left[ \left( \frac{\partial^2 g}{\partial \lambda^2} \right) \left( \frac{\partial^2 g}{\partial \mu^2} \right) - \left( \frac{\partial^2 g}{\partial \lambda \partial \mu} \right)^2 \right] .
$$

括号内的第一项等于零，而第二项等于\(-1/\mu^2 < 0\)（参见(5.1)）。因此，\(H(\lambda, \mu)\)在所有点\((\lambda, \mu), 0 \le \lambda < \mu\)处均不满足共凸性条件。

请注意，正是函数\(g(\lambda, \mu) = \lambda/\mu\)不共凸导致\(H(\lambda, \mu)\)不共凸，无论函数\(f(\rho)\)的性质如何。

## 5.2 固定通行费和固定到达率的模型

本节研究的模型是入门章节第1.1节中引入模型的推广。到达率\(\lambda\)和通行费\(\delta\)均固定（\(\lambda > 0, \delta \ge 0\)），服务率\(\mu\)是决策变量。和往常一样，决策问题的解取决于谁在做决策以及考虑了哪些成本和收益。由于到达率\(\lambda\)固定，所有客户每单位时间获得的总效用\(U(\lambda)\)也固定。因此，相关的经济因素是服务成本率\(c(\mu)\)和等待成本\(G(\lambda, \mu)\)。

### 5.2.1 个体最优性

由于到达率和通行费固定，个体最优性准则在当前情境下不相关。（不过，稍后我们将讨论，固定到达率和固定通行费的情况如何通过适当选择效用函数\(U(\lambda)\)，作为固定通行费和可变到达率且客户个体优化的问题的特例出现。参见第5.4.1节。）

### 5.2.2 社会最优性

当决策准则为社会最优性时，待最小化的目标函数由以下给出

\( C(\mu) := c(\mu) + \lambda G(\lambda, \mu), \mu \ge 0 . \)

也就是说，当选择服务率\(\mu\)时，\(C(\mu)\)衡量每单位时间的预期稳态总成本。在我们的基本凸性和可微性假设下，可知\(C(\mu)\)在\(\mu > \lambda\)处是凸且可微的，并且当\(\mu \downarrow \lambda\)和\(\mu \uparrow \infty\)时，\(C(\mu) \rightarrow \infty\)。因此，一阶最优条件\(C'(\mu) = 0\)是\(\mu\)社会最优的必要且充分条件。换句话说，社会最优服务率\(\mu^*\)是方程在\((\lambda, \infty)\)中的唯一解，到方程

\( C'(\mu) = c'(\mu) + \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) = 0 . \quad (5.2) \)

### 5.2.2.1 示例：简单线性成本模型

再次考虑第1章第1.1节中引入的简单线性成本模型，其中我们有一个固定到达率\(\lambda\)和可变服务率\(\mu\)的M/M/1队列。在此模型中，服务成本率关于服务率是线性的，

\( c(\mu) = c \cdot \mu, \mu \ge 0 ,\)

每位客户的等待成本关于在系统中花费的时间是线性的，因此

\( G(\lambda, \mu) = \frac{h}{\mu - \lambda}, 0 \le \lambda < \mu . \)

那么

\( C(\mu) = c \cdot \mu + h \cdot \left( \frac{\lambda}{\mu - \lambda} \right) ,\)

优化问题采用以下形式：

\( \min_{\mu > \lambda} C(\mu) = \min_{\mu > \lambda} \left\{ c \cdot \mu + h \cdot \left( \frac{\lambda}{\mu - \lambda} \right) \right\} . \quad (5.3) \)

在此情况下，方程(5.2)采用以下形式，

\( C'(\mu) = c - h \left( \frac{\lambda}{(\mu - \lambda)^2} \right) = 0 . \quad (5.4) \)

这给出了服务率唯一社会最优值\(\mu^*\)的以下表达式：

\( \mu^* = \lambda + \sqrt{\frac{\lambda h}{c}} . \quad (5.5) \)

### 5.2.3 设施最优性

当决策准则为设施最优性时，决策者（设施运营商）希望最大化以下目标函数：

\(\lambda\delta - c(\mu) \).

由于\(\lambda\)和\(\delta\)均固定，设施获得的总收入\(\lambda\delta\)也固定。因此，设施运营商没有动力提高服务率\(\mu\)。事实上，设施运营商可以通过降低\(\mu\)来增加净收入，前提是满足可行性约束\(\mu > \lambda\)。因此，不存在可达到的最优\(\mu\)值。相反，目标函数被\(\lambda\delta\)从上方界定，决策者可以通过选择任意接近\(\lambda\)的\(\mu\)来任意逼近这个上界。

显然，这并不是一个特别有趣或现实的模型，因为它会导致反直觉的行为——这种行为可能导致任意大的等待成本\(\lambda G(\lambda, \mu)\)，因为当\(\mu \downarrow \lambda\)时，\(G(\lambda, \mu) \rightarrow \infty\)。

## 5.3 可变通行费和固定到达率的模型

本节研究的模型具有固定到达率\(\lambda > 0\)和可变通行费\(\delta \ge 0\)。和往常一样，服务率\(\mu\)是决策变量。再次强调，决策问题的解取决于谁在做决策以及考虑了哪些成本和收益。与上一节的模型一样，由于到达率\(\lambda\)固定，所有客户每单位时间获得的总效用\(U(\lambda)\)也固定。因此，相关的经济因素是服务成本率\(c(\mu)\)和等待成本\(G(\lambda, \mu)\)。

### 5.3.1 个体最优性

由于到达率固定，个体最优性准则再次不相关。

### 5.3.2 社会最优性

当决策准则为社会最优性时，待最小化的目标函数由以下给出

\(C(\mu) := c(\mu) + \lambda G(\lambda, \mu) \).

通行费不出现在此目标函数中，因此与社会最优性无关。（有人可能会认为，在这种情况下，决策者应将通行费设为零，因为收取正通行费对所有客户的总体没有经济利益。）因此，上一节的分析仍然适用，社会最优服务率\(\mu^*\)是方程在\((\lambda, \infty)\)中的唯一解，到方程

\(C'(\mu) = c'(\mu) + \lambda \frac{\partial}{\partial \mu} G(\lambda, \mu) = 0 \).

