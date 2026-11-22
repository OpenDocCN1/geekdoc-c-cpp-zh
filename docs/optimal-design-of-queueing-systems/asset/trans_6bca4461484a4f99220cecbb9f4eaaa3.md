

\( U_i^I(\lambda_i) = \sum_{j:j \in i} (G_{ij}(\nu_j) + \delta_j) \quad \text{如果 } \lambda_i > 0 \quad (8.43) \\
\nu_j = \sum_{i:j \in i} \lambda_i \quad (8.44) \\
\delta_j = \sum_{k:j \in k} \lambda_k G'_{kj}(\nu_j) \quad (8.45) \\
\lambda_i \ge 0 \quad i \in M \quad (8.46) \)

虽然固定路由模型的结构比一般模型更简单，但 KKT 条件仍可能不足以保证问题 (P) 目标函数的全局最大值。事实上，我们已经表明，总等待成本函数，

\(\sum_{i \in M} \lambda_i \sum_{j:j \in i} G_{ij}(\nu_j) ,\)

通常在 \(\lambda = (\lambda_i, i \in M)\) 中不是共同凸的，尽管其组分具有凸性性质，即使是在等待成本仅取决于设施总流量的单设施模型的特殊情况下也是如此（参见第 4 章第 4.4.3 节）。因此，问题 (P) 的目标函数在 \(\lambda\) 中可能不是共同凹的，一阶 KKT 条件可能不足以保证社会最优分配。

## 8.2.4 设施最优到达率

现在我们从收入最大化设施运营商的角度考虑系统，他们为 \(j \in J\) 的设施选择通行费 \(\delta_j\)，并为每个进入的 \(i \in M\) 类客户选择通行费 \(\xi_i\)。

我们再次只考虑合作设施的情况。

### 8.2.4.1 合作设施

与一般模型一样，合作设施的设施优化问题可以通过先求解一个到达率优化问题来解决。该问题现在采用以下形式：

(P')
\(\begin{aligned}
\max_{(\lambda_i, i \in M, \nu_j \in J)} \quad & \sum_{i \in M} \lambda_i U^I(\lambda_i) - \sum_{i \in M} \sum_{j:j \in i} G_{ij}(\nu_j) \\
\text{受限于} \quad & \nu_j = \sum_{i:j \in i} \lambda_i \quad j \in J \\
& \lambda_i \ge 0 \quad i \in M
\end{aligned}\)

令 \(\lambda^I = (\lambda_i^I, i \in M)\) 表示问题 (P') 的一个最优解。向量 \(\lambda^I\) 满足以下最优性的必要 KKT 条件：

\( U_i^I(\lambda_i) + \lambda_i U_i^{I'} \le \sum_{j:j \in i} \left( G_{ij}(\nu_j) + \sum_{k:j \in k} \lambda_k G'_{kj}(\nu_j) \right) ,\)

\( i \in M , \quad r \in R_i ,\)

\( U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) = \sum_{j: j \in \bar{r}} \left( G_{ij}(\nu_j) + \sum_{k: j \in \bar{k}} \lambda_k G'_{kj}(\nu_j) \right) ,\)

如果 \(\lambda_i > 0\) , \quad i \in M ,

\( \nu_j = \sum_{i: i \in \bar{j}} \lambda_i \quad j \in J ,\)

\( \lambda_i \ge 0 \quad i \in M .\)

设施最优通行费由以下给出

\( \xi_i^f = -\lambda_i^f U''(\lambda_i^f) \quad i \in M ,\)
\( \delta_j^f = \sum_{k: j \in \bar{k}} \lambda_k^f G'_{kj}(\nu_j^f) \quad j \in J .\)

再次，设施通行费与社会最优设施通行费一致，类通行费与单设施多类模型中的相同（参见第 6 章）。再次，KKT 条件可能有多个解，既因为总等待成本函数 \(\lambda_i \sum_{j: j \in \bar{i}} G_{ij}(\nu_j)\) 在 \(\lambda\) 中可能不是共同凸的，也因为 \(\lambda_i U''(\lambda_i)\) 在 \(\lambda_i\) 中可能不是凹的，\(i \in M\)。

## 8.3 固定路由：动态自适应算法

我们现在将注意力转向将动态自适应算法应用于具有固定路由的多类网络。这些算法从第 4 章的多类单设施模型的扩展是直接的。我们只考虑连续时间算法。

### 8.3.1 连续时间动态算法

假设到达率和通行费随连续时间演变。对于每个 \(i \in M\)，令 \(\lambda_i(t)\) 表示时间 \(t\)（\(t \ge 0\)）时类 \(i\) 的到达率。时间 \(t\) 的到达率向量为 \(\lambda(t) = (\lambda_i(t), i \in M)\)。令 \(\delta_j(t)\) 表示时间 \(t\) 时在设施 \(j\) 收取的通行费，\(j \in J\)。令 \(\xi(t)\) 表示时间 \(t\) 时向每个进入的类-\(i\) 客户收取的通行费，\(i \in M\)。令

\(\nu_j(t) = \sum_{i: j \in \bar{i}} \lambda_i(t) \quad t \ge 0 ,\)

时间 \(t\) 时设施 \(j\) 的总流量。令 \(\omega_i\) 为正常数。考虑微分方程组（\(i \in M\)），

\(\frac{d}{dt} \lambda_i(t) = \omega_i \left( U'_i(\lambda_i(t)) - [\xi_i(t) + \sum_{j: j \in \bar{i}} (G_{ij}(\nu_j(t)) + \delta_j(t))] \right) .\)

通常，如果 \(\lambda_i(t)\) 的当前值为零且微分方程右边为负，则理解为算法将流量保持为零，而不是进一步降低。

定义

\(\delta_i(t) := \xi_i(t) + \sum_{j \in \xi^i} \delta_j(t), t \ge 0, i \in M,\)

使得 \(\delta_i(t)\) 成为时间 \(t\) 时向进入的类-\(i\) 客户收取的总通行费。使用定义 (8.30)，我们有

\(\bar{G}_i(\lambda(t)) = \sum_{j \in \xi^i} G_{ij}(\lambda(t)); i \in M, t \ge 0.\)

也就是说，\(\bar{G}_i(\lambda(t))\) 是类-\(i\) 客户在时间 \(t\) 进入时发生的总等待成本。正如我们将立即看到的，我们可以直接将第 4 章第 4.3.1 节开发的连续时间动态算法的结果应用于具有固定路由的多类网络的这个算法，只需分别将 \(\delta_i(t)\) 和 \(G_i(\lambda(t))\) 替换为 \(\delta_i(t)\) 和 \(\bar{G}_i(\lambda(t))\) 即可。

与单设施情况一样，算法的具体行为取决于我们如何选择通行费——在这里，\(\delta_j(t), j \in J,\) 和 \(\xi_i(t), i \in M.\) 如果 \(\delta_j(t) = \delta_j, j \in J,\) 和 \(\xi_i(t) = \xi, i \in M\)（固定通行费），则算法收敛到与固定通行费 \(\delta_j, j \in J,\) 和 \(\xi, i \in M\) 相关的个体最优到达率向量 \(\mathbf{X}^*.\) 另一方面，如果我们选择等于类最优性、社会最优性或设施最优性的适当（随时间变化）值的通行费，则算法（不出所料）分别收敛到类最优、社会最优或设施最优的到达率向量。这些断言在以下四个节中得到证明。

### 8.3.1.1 固定通行费算法：个体最优性

考虑由微分方程 (8.51) 控制的动态系统，并假设在设施 \(j\) 处处理的每个任务收取的通行费为固定量 \(\delta_j, j \in J,\) 而每个进入的类 \(i\) 任务收取的通行费为固定量 \(\xi_i, i \in M.\) 微分方程组现在为

\(\frac{d}{dt}\lambda_i(t) = \omega_i \left( U'_i(\lambda_i(t)) - [\xi_i + \sum_{j \in \xi^i} (G_{ij}(\nu_j(t)) + \delta_j)] \right), i \in M, \quad (8.52)\)

其中 \(\nu_j(t) = \sum_{k: j \in \xi^k} \lambda_k(t), j \in J.\)

该系统的一个驻点 \(\lambda\)，其中每个微分方程 (8.51) 的右边等于零（或者如果 \(\lambda_i = 0\)，则小于或等于零），满足 (8.32)-(8.35)，因此当进入的类 \(i\) 客户被收取通行费 \(\delta_i = \xi_i + \sum_{j: j \in \xi^i} \delta_j, i \in M\) 时，它是个体优化客户的纳什均衡。

以下定理是第 4 章定理 4.4 的应用。

定理 8.5 在假设 1 下，动态算法 (8.52) 收敛

### 8.3.1.2 随时间变化通行费算法：类最优性

令 \(\delta_j, j \in J,\) 和 \(\xi_i, i \in M,\) 为给定的固定通行费。考虑由微分方程 (8.51) 控制的动态系统，并假设每个进入的类-\(i\) 任务收取固定通行费 \(\xi_i\)，而每个在设施 \(j\) 处理的类-\(i\) 任务收取随时间变化的通行费

\(\delta_j(t) = G'_{ij}(\nu_j(t)) + \delta_j, \quad i \in M, j \in J.\)

微分方程组现在为（\(i \in M\)）

\(\frac{d}{dt}\lambda_i(t) = \omega_i \left( U'_i(\lambda_i(t)) - \xi_i - \sum_{j \in J} [G'_{ij}(\nu_j(t)) + \delta_j] \right). \quad (8.53)\)

回顾，根据定理 4.2，在假设 2 和 3 下存在唯一的类最优解，它满足均衡条件 (8.37)-(8.40)。使用 \(\delta_i(t)\) 和 \(\hat{G}_i(\lambda(t))\) 的定义，我们可以应用第 4 章的定理 4.5 得出以下定理：

### 定理 8.6

在假设 2 和 3 下，动态算法 (8.51) 全局收敛到均衡条件 (8.37)-(8.40) 的唯一解，该解表征了类最优到达率向量 \(\lambda^*\)。

### 8.3.1.3 随时间变化通行费算法：社会最优性

考虑由微分方程 (8.51) 控制的动态系统，并假设现在在设施 \(j\) 处处理的每个任务收取随时间变化的通行费，

\(\delta_j(t) = \sum_{k \in J} \lambda_k(t) G'_{kj}(\nu_j(t)), \quad (8.54)\)

\(j \in J\)，而向每个进入的类 \(i\) 客户收取的通行费 \(\xi_i(t)\) 为零，\(i \in M\)。微分方程组现在为（\(i \in M\)）

\(\frac{d}{dt}\lambda_i(t) = \omega_i \left( U'_i(\lambda_i(t)) - \sum_{j \in J} [G_{ij}(\nu_j(t)) + \sum_{k \in J} \lambda_k(t) G'_{kj}(\nu_j(t))] \right). \quad (8.55)\)

其中 \(\nu_j(t) = \sum_{k \in J} \lambda_k(t)\)。

在这个版本的动态算法中，总类-\(i\) 通行费 \(\hat{\xi}_i(t) = \sum_{j \in J} \xi_{ij}(t)\) 是类-\(i\) 流量的整体外部效应：即 \(\lambda_i\) 边际增加导致所有设施 \(j \in i\) 所有类所有现有流量的总等待成本的边际增加。

在这种情况下，算法的稳定性分析与多类单设施模型中的社会最优性分析平行（参见第 4 章第 4.3.1.3 节）。使用定义 \(\bar{G}_i(\lambda) = \sum_{j \in J} \xi_{ij}(\nu_j)\) 作为总类-\(i\)

