

**练习 4** 证明对于当前模型，假设 1 成立，适用于非抢占式和抢占-恢复式队列规则。

因此，作为定理 4.1 的推论，我们有以下定理。

**定理 4.8** (4.95)、(4.96) 存在唯一解，因此对于线性等待成本的 M/GI/1 模型，存在唯一的个体最优到达率向量 \(\lambda^*\)，适用于非抢占式和抢占-恢复式队列规则。

## 4.7.2 类最优到达率

我们现在从每个类别的管理者角度考虑这个问题。类别 \(i\) 的管理者关注于最大化类别 \(i\) 作业每单位时间获得的净收益 \(B_i(\lambda_i)\)。在此情况下，\(B_i(\lambda)\) 由以下给出

\(B_i(\lambda_i) = U_i(\lambda_i) - \lambda_i(h_i(W_i(\lambda) + \delta_i)). \quad (4.97)\)

给定固定的到达率 \(\lambda_k, k \neq i\)，类别 \(i\) 管理者的最优策略因此是选择一个 \(\lambda_i\) 的值，使得

\(\lambda_i = \arg \max_{\{\lambda_i \ge 0\}} B_i(\lambda_1, \dots, \lambda_i, \dots, \lambda_m) \ . \quad (4.98)\)

类优化问题的纳什均衡 \(\lambda^*\) 是一个向量 \(\lambda = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m)\)，它同时对每个 \(i \in M\) 满足 (4.98)。

对于每个 \(i \in M\)，以下 *KKT* 条件是 \(\lambda_i\) 最大化 \(B_i(\lambda)\) 的必要条件，其中 \(k \neq i\) 时 \(\lambda_k\) 固定：

\(U'_i(\lambda_i) \le h_i \left( W_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} W_i(\lambda) \right) + \delta_i \ ; \quad (4.99)\)

\(U'_i(\lambda_i) = h_i \left( W_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} W_i(\lambda) \right) + \delta_i \ , \text{if } \lambda_i > 0 \ . \quad (4.100)\)

因此，为了使分配 \(\lambda = (\lambda_i, i \in M)\) 为类最优，(4.99) 和 (4.100) 必须对所有 \(i \in M\) 同时成立。

## 4.7.2.1 类最优解的存在性与唯一性

要证明 *KKT* 条件 (4.99) 和 (4.100) 存在唯一解，因此存在唯一的类最优解，只需证明假设 3 和 假设 4 成立。我们将此作为练习留给读者。

**练习 5** 证明在这种情况下，对于每组固定的 \(\lambda_k, k \neq i\) 的值，\(G_i(\lambda)\) 在 \(\lambda_i\) 上是凸且非递减的，适用于非抢占式和抢占-恢复式队列规则，并且因此假设 3 成立。

**练习 6** 假设对于所有 \(i \in M\)，当 \(\lambda_i \to \infty\) 时 \(U_i(\lambda_i) \to 0\)。证明假设 4 成立，适用于非抢占式和抢占-恢复式队列规则。（提示：取

\(\hat{A} = \{ \lambda : \lambda_k \ge 0, k \in M ; \sum_{k \in M} \lambda_k / \mu_k \le 1 \} .\)

通过对 \(i = 1, 2, ..., m\) 进行归纳，证明任何可行的 \(\lambda\) 都可以被 \(\lambda' \in \hat{A}\) 替换，使得 \(\sum_{k=1}^i \lambda_k / \mu_k < 1\) 且 \(B_i(\lambda') \le B_i(\lambda)\)。

因此，作为定理 4.2 的推论，我们有以下定理。

**定理 4.9** (4.99) 和 (4.100) 存在唯一解，因此对于线性等待成本的 M/GI/1 模型，存在唯一的类最优分配 \(\lambda^*\)，适用于非抢占式和抢占-恢复式队列规则。

## 4.7.2.2 抢占-恢复式规则的进一步结果

为简化后续讨论，我们假设对于所有 \(i \in M\)，\(\delta_i = 0\)。（否则，定义一个新的效用函数 \(\tilde{U}_i(\lambda_i) := U_i(\lambda_i) - \lambda_i \delta_i\)，并使用 \(\tilde{U}_i\) 代替 \(U_i\)。）具有抢占-恢复优先级的 M/GI/1 模型的一个显著特征是，类别 \(i\) 的等待时间仅取决于类别 \(k = 1, 2, ..., i\) 的到达率。因此，可以通过按顺序 \(k = 1, 2, ..., m\) 求解一系列单类优化问题来找到类最优解。

要理解这一点，从类别 1 开始，注意类别 1 的管理者寻求选择 \(\lambda_1\) 以最大化

\(\begin{aligned} B_1(\lambda) &= U_1(\lambda_1) - \lambda_1 h_1 W_1(\lambda) \\ &= U_1(\lambda_1) - \lambda_1 h_1 \left( \frac{\lambda_1 \beta_1 / \mu_1^2}{1 - \lambda_1 / \mu_1} + \frac{1}{\mu_1} \right) , \end{aligned}\)

其中 \(\lambda = (\lambda_i, i \in M)\)，且 \(\lambda_2, ..., \lambda_m\) 固定。但是，从上述表达式可以看出，在这种情况下 \(B_1(\lambda)\) 与 \(\lambda_2, ..., \lambda_m\) 无关，并采用了仅包含类别 1 客户的单类 M/GI/1 队列社会优化问题中的净收益形式。（参见第 2 章。）因此，\(\lambda_1^*\) 是该问题的最优到达率值。

现在，在 \(\lambda_1 = \lambda_1^*\) 时，类别 2 的管理者寻求最大化

\(\begin{aligned} B_2(\lambda) &= U_2(\lambda_2) - \lambda_2 h_2 W_2(\lambda) \\ &= U_2(\lambda_2) - \lambda_2 h_2 \left( \frac{\lambda_1 \beta_1 / \mu_1^2 + \lambda_2 \beta_2 / \mu_2^2}{(1 - \lambda_1 / \mu_1)(1 - \lambda_1 / \mu_1 - \lambda_2 / \mu_2)} + \frac{1/\mu_2}{1 - \lambda_1 / \mu_1} \right) \\ &= U_2(\lambda_2) - \lambda_2 \left( \frac{h_2}{1 - \lambda_1 / \mu_1} \right) \left( \frac{\lambda_1 \beta_1 / \mu_1^2 + \lambda_2 \beta_2 / \mu_2^2}{1 - \lambda_1 / \mu_1 - \lambda_2 / \mu_2} + \frac{1}{\mu_2} \right) , \end{aligned}\)

其中 \(\lambda = (\lambda_1, \lambda_2, ..., \lambda_m)\)，且 \(\lambda_3, ..., \lambda_m\) 固定。这里 \(B_2(\lambda)\) 的表达式与 \(\lambda_3, ..., \lambda_m\) 无关。因此，类别 2 的管理者面临一个单变量优化问题，而不是一系列此类问题，每个固定值集合 \(\lambda_k, k \neq i\) 对应一个问题。

按照这种方式继续，我们看到每个类别 \(i\) 的管理者可以将 \(\lambda_k, k = 1, \dots, i-1\) 的值视为给定，并等于每个相关类别的类最优值，忽略 \(i+1, \dots, m\)，选择 \(\lambda_i\) 以最大化

\(B_i(\lambda) = U_i(\lambda_i) - \lambda_i h_i W_i(\lambda)\)
\(= U_i(\lambda_i) - \lambda_i h_i \left( \frac{\sum_{k=1}^{i-1} \lambda_k \beta_k / \mu_k^2}{(1 - \sum_{k=1}^{i-1} \lambda_k / \mu_k)(1 - \sum_{k=1}^{i} \lambda_k / \mu_k)} + \frac{1/\mu_i}{1 - \sum_{k=1}^{i} \lambda_k / \mu_k} \right),\)

## 4.7.3 社会最优到达率

通常，类别的社会最优到达率分配 \(\lambda^* = (\lambda_i^*, i \in M)\) 被定义为最大化所有类别总净收益的分配。因此，可以通过求解以下优化问题来找到它：

\(\max_{\{\lambda_i, i \in M\}} U(\lambda) := \sum_{i \in M} U_i(\lambda_i) - \sum_{i \in M} \lambda_i h_i W_i(\lambda)\)
\(\text{s.t.} \quad \lambda_i \ge 0, \quad i \in M.\)

这里，如果稳定性条件 (4.93) 成立，非抢占情况下 \(W_i(\lambda)\) 由 (4.92) 给出，抢占情况下由 (4.94) 给出，否则 \(W_i(\lambda) = \infty\)。

社会最优到达率分配 \(\lambda^* = (\lambda_i^*, i \in M)\) 满足以下 \(KKT\) 条件，这些是上述最大化问题的必要解：

\(U'_i(\lambda_i) \le h_i \left( W_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} W_k(\lambda) \right), \quad (4.101)\)

\(U'_i(\lambda_i) = h_i \left( W_i(\lambda) + \sum_{k \in M} \lambda_k \frac{\partial}{\partial \lambda_i} W_k(\lambda) \right), \text{ if } \lambda_i > 0. \quad (4.102)\)

我们的下一个任务是探讨 \(KKT\) 条件何时既是社会最优目标函数全局最大值的充分条件也是必要条件的问题。与 \(FIFO\) 规则模型一样，这里的一个关键问题是社会最优的目标函数 \(U(\lambda)\) 是否在到达率 \(\lambda = (\lambda_i, i \in M)\) 上共同凹。如果是，那么社会最优到达率向量 \(\lambda^* = (\lambda_1^*, \dots, \lambda_m^*)\) 是 \(KKT\) 一阶最优性条件的唯一解。

由于我们假设效用函数 \(U_i(\lambda_i)\) 都是凹的，因此 \(U(\lambda)\) 在 \(\lambda\) 上共同凹的一个充分条件是总等待成本 \(\sum_{i \in M} \lambda_i h_i W_i(\lambda)\) 在 \(\lambda\) 上共同凸。正如我们将看到的，这是否成立取决于优先级规则的具体结构，

