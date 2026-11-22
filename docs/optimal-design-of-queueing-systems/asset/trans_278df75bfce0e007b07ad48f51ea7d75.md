

由一阶条件确定的驻点 (1.17) 不一定能产生全局最大净收益。为了获得更深入的了解，让我们在此驻点处评估 \(B(\lambda, \mu)\)。将 (1.17) 中的表达式代入 \(B(\lambda, \mu)\) 的公式并化简，我们得到（化简后）

\(\displaystyle B(\lambda, \mu) = -\frac{h \cdot c}{r - c} < 0 = B(0, 0).\)

所提解实际上产生了负净收益！因此它被点 (0, 0)（不采取任何行动）所支配，并且我们知道当 c < r 时，我们可以做得比那更好。

为了看好多少，让我们从略有不同的角度审视问题。按常规定义流量强度 \(\rho\) 为 \(\rho := \lambda / \mu\)，并将净收益重写为 \(\lambda\) 和 \(\rho\) 的函数：

\(\displaystyle \tilde{B}(\lambda, \rho) := r \cdot \lambda - \frac{h \cdot \rho}{1 - \rho} - \frac{c \cdot \lambda}{\rho}.\)

现在固定一个 \(\rho\) 的值，使得

\(\displaystyle \frac{c}{r} < \rho < 1.\)

那么我们有

\(\displaystyle \tilde{B}(\lambda, \rho) = \lambda \cdot (r - \frac{c}{\rho}) - \frac{h \cdot \rho}{1 - \rho}.\)

第二项是常数，第一项为正，并且通过选择足够大的 \(\lambda\) 可以使其任意大。因此，当 \(\lambda \to \infty\) 时 \(B(\lambda, \rho) \to \infty\)，因而该问题没有有限最优解。相反，通过明智地选择 \(\lambda\) 和 \(\mu\) 的大值，可以获得任意大的净收益。

当然，这些观察对我们模型的现实性提出了严肃的问题。我们将在以后（在第5章中）解决这些问题。与此同时，我们需要理解基于寻找一阶最优性条件解的方法哪里出了问题。

如我们所见，该模型中的净收益函数不是共同凹的，因为它包含一个与 \(L(\lambda, \mu)\) 成比例的拥塞成本项，\(L(\lambda, \mu)\) 是系统中预期稳态客户数量，且不是共同凸的。这个拥塞成本项可以写成

\(\displaystyle h \cdot L(\lambda, \mu) = \lambda(h \cdot W(\lambda, \mu)),\)

其中 \(W(\lambda, \mu)\) 是客户在系统中的预期稳态等待时间。换句话说，我们有一个单位时间的拥塞成本，形式如下

(no. customers arriving per unit time) \(\times\) (congestion cost per customer).

虽然每个客户的拥塞成本（在此例中，\(h/(\mu - \lambda)\)）是共同凸的，但乘以 \(\lambda\) 的结果是破坏了这种共同凸性。

正如我们在后面章节中将看到的，这种拥塞成本及其相关的非共同凸性并非异常，实际上在排队优化模型中很典型。因此，在应用基于一阶最优性方程的经典经济分析时必须非常小心。仅仅假设参数值使得可行域内部存在一个有限最优解（然后必须满足一阶条件，因为它们是内部极大值的必要条件）是不够的。我们在当前示例中已经看到，无论参数值如何，可能不存在这样的内部最优解。此外，可能存在一个容易识别的一阶条件解，人们倾向于将其视为最优，但实际上可能远非最优。

文献中包含大量这类错误的示例，数量令人惊讶。

## 1.4 双类系统的最优到达率

现在假设我们有一个M/M/1队列，其中有两类客户。服务率 \(\mu\) 是固定的，但两类客户的到达率（记为 \(\lambda_1\) 和 \(\lambda_2\)）是决策变量。客户按到达顺序服务，不论类别，因此系统中预期稳态等待时间对两类客户相同，并且是总到达率 \(\lambda := \lambda_1 + \lambda_2\) 的函数 \(W(\lambda)\)。回顾在M/M/1情况下，\(W(\lambda)\) 由以下给出

\(W(\lambda) = \frac{1}{\mu - \lambda}, \lambda < \mu; W(\lambda) = \infty, \lambda \ge \mu. \quad (1.18)\)

我们将假设一个类似于第1.2节的奖励/成本模型，但具有类依赖的奖励和等待成本率。具体来说，每进入一名类别 \(i\) 的客户有一个奖励 \(r_i\)，系统中每名类别 \(i\) 客户每单位时间有一个等待成本 \(h_i\)。目标是最大化单位时间的预期稳态净收益：

\(\max_{\{\lambda_1, \lambda_2\}} B(\lambda_1, \lambda_2) = r_1\lambda_1 + r_2\lambda_2 - (\lambda_1 h_1 + \lambda_2 h_2)W(\lambda)\)
\(\text{s.t. } \lambda_1 + \lambda_2 = \lambda\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0\)

如在第1.2节考虑的单类模型中，如果所有奖励和成本都归客户所有，则该优化问题的解 \((\lambda_1^*, \lambda_2^*)\) 将是 _社会最优的_，即最大化所有客户集体累积的总净收益。此外，如果类别 \(i\) 的潜在客户按照平均速率 \(\Lambda_i \ge \mu\) 的泊松过程到达，则可以通过以概率 \(a_i^* = \lambda_i^*/\Lambda_i\) 接纳每个类别-\(i\) 的到达来实现社会最优分配。

以下Karush-Kuhn-Tucker (KKT)一阶条件对于 \((\lambda_1, \lambda_2, \lambda)\) 在这个问题上是最优的是 _必要的_（例如，参见 Bazaraa et al. [16]）：

\( r_i = h_i W(\lambda) + \delta \text{ and } \lambda_i > 0 \quad (1.19) \)
\(\text{or } r_i \le h_i W(\lambda) + \delta \text{ and } \lambda_i = 0 \quad (1.20)\)

for \( i = 1, 2 \)，和

\(\lambda = \lambda_1 + \lambda_2 \quad (1.21)\)
\(\delta = (\lambda_1 h_1 + \lambda_2 h_2) W'(\lambda) \quad (1.22)\)

现在从个体优化的角度考虑这个系统。假设向每个进入的客户收取固定的任意过路费 \(\delta\)。每个类别 \(i\) 的客户将 \(W(\lambda)\) 视为给定，并选择加入的概率 \(a_i\) 以最大化

\( a_i \cdot (r_i - h_i W(\lambda) - \delta) + (1 - a_i) \cdot 0, a_i \in [0, 1] \)

换句话说，加入的类别-\(i\) 客户获得净收益 \(r_i - h_i W(\lambda)\)，减去为使用设施支付的过路费 \(\delta\)。放弃的客户不获得（也不支付）任何东西。那么很容易看出，满足方程 (1.19) 和 (1.20) 的到达率 \(\lambda_i = a_i \cdot \Lambda_i\) 对两类客户都是个体最优的。此外，对于给定的过路费 \(\delta\)，(1.19)、(1.20) 和 (1.21) 的解是一个纳什均衡。

如预期，方程 (1.22) 表明社会最优过路费就是 _外部效应_，按常规定义，它是由于流量 \(\lambda\) 边际增加而导致的总延迟成本的边际增加。通过收取这种社会最优过路费，系统运营商可以诱导个体优化的客户以社会最优的方式行事，从而使纳什均衡分配与社会最优分配 \( (\lambda_1^*, \lambda_2^*, \lambda^*) \) 重合（参见第1.2节）。

### 1.4.1 最优性条件的解：M/M/1情况

现在让我们使用M/M/1系统中 \(W(\lambda)\) 的显式表达式 (1.18) 来检查 $KKT$ 条件解的性质。寻找流量社会最优分配的问题采取以下形式

\(\max_{\{\lambda_1, \lambda_2\}} r_1 \lambda_1 - \frac{h_1 \lambda_1}{\mu - \lambda_1 - \lambda_2} + r_2 \lambda_2 - \frac{h_2 \lambda_2}{\mu - \lambda_1 - \lambda_2}\)
\(\text{s.t. } \lambda_1 + \lambda_2 < \mu\)
\(\lambda_1 \ge 0, \lambda_2 \ge 0\)

不失一般性，我们可以假设 \(\mu = 1\)。（等价地，以服务率 \(\mu\) 的分数为单位衡量流量。）令 \( a := r_1/h_1, b := r_2/h_2, c := h_1/h_2 \)。那么上述问题的等价形式为

\(\max_{\{\lambda_1, \lambda_2\}} c \left( a \lambda_1 - \frac{\lambda_1}{1 - \lambda_1 - \lambda_2} \right) + b \lambda_2 - \frac{\lambda_2}{1 - \lambda_1 - \lambda_2} \quad (1.23)\)
\(\text{s.t. } \lambda_1 + \lambda_2 < 1\)

