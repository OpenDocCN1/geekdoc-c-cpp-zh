

在 \(\delta_i = 0\) 的情况下，请注意，类 \(i\) 的优化问题采用与单类问题的社会优化问题相同的形式，该单类问题的（可变）到达率为 \(\lambda_i\)，效用函数为 \(U_i(\lambda_i)\)，等待成本函数为 \(G_i(\lambda_i)\)，其中

\(\tilde{G}_i(\lambda_i) := G_i(\lambda_i + \bar{\lambda}_i).\)

## 4.4.3 社会最优性

社会优化问题现在采用以下形式：

\(\max_{\{\lambda_i, \lambda_i \in M\}} \mathcal{U}(\lambda) := \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i G_i(\lambda)\)
\(\text{s.t.} \quad \sum_{i \in M} \lambda_i = \lambda; \lambda_i \ge 0, i \in M.\)

到达率的社会最优分配 \(\lambda^* = (\lambda_i^*, i \in M)\) 必须满足以下 KKT 条件，这些条件是该优化问题最优解所必需的：

\(U_i'(\lambda_i) \le G_i(\lambda) + \sum_{k \in M} \lambda_k G_k'(\lambda),\) (4.50)
\(U_i'(\lambda_i) = G_i(\lambda) + \sum_{k \in M} \lambda_k G_k'(\lambda), \text{ if } \lambda_i > 0,\) (4.51)

\(i \in M\), where

\(\lambda = \sum_{k \in M} \lambda_k.\)

将这些条件与个体最优解的条件进行比较，我们发现，如果对每个进入的客户（无论其类别如何）收取社会最优过路费，个体优化的客户可能会被诱导以社会最优的方式行为，

\(\delta^* := \sum_{k \in M} \lambda_k^* G_k'(\lambda^*).\)

其中 \(i \in M\)，且 \(\lambda^* = \sum_{k \in M} \lambda_k^*\)。通常，类 \(i\) 的社会最优过路费等于 \(\lambda_i\) 边际增加对所有类别当前流量相关的单位时间总等待成本的外部影响。但现在，由于等待成本仅取决于总到达率，这一外部影响——即社会最优过路费——与类别无关。

### 4.4.3.1 目标函数的非凹性

在我们对一般模型的讨论中，我们指出，尽管其组成部分具有凸性/凹性特性，但社会优化问题的目标函数在 \(\lambda = (\lambda_i, i \in M)\) 中可能不是共同凹的。因此，KKT 条件可能有多个解，其中一些是局部极大值、局部极小值或鞍点。在我们正在考虑的特殊情况下，即等待成本仅取决于总到达率的情况下，人们可能希望此问题不会出现。然而，正如我们将看到的，即使在这个更简单的模型中，单位时间总等待成本也通常不是在 \(\lambda\) 中共同凸的，即使每个类-\(i\) 等待成本函数 \(G_i(\lambda)\) 在 \(\lambda\) 中是凸的。因此，社会优化的目标函数可能无法共同凹。

为了了解可能发生的情况，请考虑一个包含两个类别的系统。（扩展到两个以上类别很简单。）在这种情况下，社会优化的目标函数采用以下形式，

\(\mathcal{U}(\lambda_1, \lambda_2) = U_1(\lambda_1) + U_2(\lambda_2) - f(\lambda_1, \lambda_2),\)

其中 \(f(\lambda_1, \lambda_2) := \lambda_1 G_1(\lambda_1 + \lambda_2) + \lambda_2 G_2(\lambda_1 + \lambda_2)\)。也就是说，\(f(\lambda_1, \lambda_2)\) 是作为两个流 \(\lambda_1\) 和 \(\lambda_2\) 的函数表示的单位时间总等待成本。

让我们假设 \(G_i(\lambda)\) 在 \(\lambda\) 中是凸的，并且当 \(\lambda \to \infty\) 时 \(G_i(\lambda) \to \infty\)，\(i = 1, 2\)（例如，在具有线性到达成本和 FIFO 排队规则的 \(M/GI/1\) 排队中就是这种情况）。那么，假设 5 和假设 6 均成立。我们已经表明，在这种情况下，个体优化和类优化问题都有唯一解，但，正如我们将立即看到的，社会优化问题可能没有。

作为假设的 \(G_i(\cdot)\)（\(i = 1, 2\)）的凸性的结果，组合等待成本函数 \(f(\lambda_1, \lambda_2)\) 在 \(\lambda_1\) 中是凸的，在 \(\lambda_2\) 中也是凸的。为了检查共同凸性，我们计算

\(\Delta := \left( \frac{\partial^2 f}{\partial \lambda_1^2} \right) \left( \frac{\partial^2 f}{\partial \lambda_2^2} \right) - \left( \frac{\partial^2 f}{\partial \lambda_1 \partial \lambda_2} \right)^2\)

并检查 \(\Delta\) 是否非负。现在

\(\frac{\partial^2 f}{\partial \lambda_1^2} = 2A + C, \quad \frac{\partial^2 f}{\partial \lambda_2^2} = 2B + C, \quad \frac{\partial^2 f}{\partial \lambda_1 \lambda_2} = A + B + C,\)

其中

\(A := G'_1(\lambda_1 + \lambda_2) ; \quad B := G'_2(\lambda_1 + \lambda_2) ; \quad C := \lambda_1 G''_1(\lambda_1 + \lambda_2) + \lambda_2 G''_2(\lambda_1 + \lambda_2) .\)

由此可得

\(\Delta = (2A + C)(2B + C) - (A + B + C)^2\)
\(= 4AB + 2(A + B)C + C^2 - (A + B)^2 - 2(A + B)C - C^2\)
\(= 4AB - A^2 - 2AB - B^2\)
\(= -(A - B)^2,\)

除非 \(A = B\)，即 \(G'_1(\lambda_1 + \lambda_2) = G'_2(\lambda_1 + \lambda_2)\)，否则上式严格为负。因此，\(f(\lambda_1, \lambda_2)\) 通常不是 \(\lambda_1\) 和 \(\lambda_2\) 的共同凸函数。

在等待成本为线性的系统的特殊情况下，我们有 \(G_i(\cdot) = b_i \cdot W(\cdot)\)，其中 \(W(\lambda)\) 是客户（无论其类别如何）在系统中的预期等待时间。在这种情况下，我们看到 \(\Delta = -((b_1 - b_2)W'(\lambda_1 + \lambda_2))^2,\)

除非 \(b_1 = b_2\)，即各类别对延迟的敏感度相同，否则上式严格为负。如果各类别具有异质性，即 \(b_1 \neq b_2\)，则在可行区域的 _每个_ 点上共同凸性条件均不成立（参见第 1 章第 1.4.2 节）。

请注意，我们所假设的唯一属性是：每个类别的每客户等待成本是流量之和的一个递增、凸且可微函数，并且每个类别的单位时间等待成本是流量（单位时间到达的客户数量）与每客户等待成本的乘积。所有这些属性在文献中都很弱且常见。假设每个 \( G_i(\cdot) \) 都是凸的，仅仅是假设每个类别的等待边际成本不会随着总流量的增加而减少。正如我们所观察到的，这一属性在我们的规范示例中成立：具有线性等待成本和 FIFO 排队规则的 \( M/GI/1 \) 排队。在排队论中，关系——单位时间等待成本 \(\equiv\)（到达率）\(\times\)（每客户等待成本）——是 \( H = \lambda G \) 的一个特例，后者是 \( L = \lambda W \) 的推广，在弱假设下成立。（参见 El-Taha 和 Stidham [60]，第 6 章。在线性等待成本的情况下，这直接从 \( L = \lambda W \) 本身得出。）

正如我们所指出的，等待成本函数的非凸性可能导致社会优化问题的目标函数无法共同凹。在线性效用函数的情况下，这种失败是直接且普遍的：社会最优性的目标函数始终是非凹的。由于它们在文献中受到广泛关注，并且会导致类别主导，我们将在下面的第 4.5 节详细研究线性效用函数。

通常，当社会最优性的目标函数不是共同凹的时，KKT（必要）条件可能不足以保证社会最优分配。这些条件可能有多个解，其中一些可能是鞍点或局部极小值，而不是局部极大值，更不用说全局极大值了。通常，目标函数的共同凹性取决于 \( U_i(\lambda_i) \) 函数“有多严格地凹”。第 4.6 节展示了具有共同凹性和不具有共同凹性的值函数示例，所有这些都在具有线性等待成本函数的 \( M/M/1 \) 排队的背景下。

## 4.4.4 设施最优性

现在从设施运营商的角度考虑系统，其目标是选择类别相关的过路费 \( \delta_i, i \in M \)，以最大化收入。

与一般模型一样，我们可以通过求解以下问题来找到设施最优到达率，其中 \( \lambda_i, i \in M \) 作为唯一的决策变量，

\[
\max_{\{\lambda_i \ge 0, i \in M\}} \sum_{i \in M} \lambda_i \left( U_i^c(\lambda_i) - G_i \sum_{k \in M} \lambda_k \right),
\]

