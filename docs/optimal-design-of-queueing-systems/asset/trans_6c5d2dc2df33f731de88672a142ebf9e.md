
现在假设 $\pi_i = \pi_i(\lambda)$ 对于 $\lambda = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m)$，其中 $\lambda_i$ 对每个类 $i \in M$ 满足这些条件。此时系统处于均衡状态：任何单方面行动的个体优化客户都没有动机偏离其当前行为。在这种情况下，$\lambda = (\lambda_i, i \in M)$ 对每个类 $i \in M$ 满足以下条件：

$$
U'_i(\lambda_i) \le \pi_i(\lambda) \qquad (4.14)
$$

$$
U'_i(\lambda_i) = \pi_i(\lambda) \text{, if } \lambda_i > 0 \qquad (4.15)
$$

这些是必须由个体最优到达率向量满足的均衡条件，我们将其表示为

$$
\lambda^e = (\lambda_i^e; i \in M) .
$$

等价的均衡条件如下：

$$
\pi_i(\lambda) - U'_i(\lambda_i) \ge 0, \text{ for all } i \in M ,
$$

$$
\lambda_i \ge 0, \text{ for all } i \in M ,
$$

$$
\lambda_i(\pi_i(\lambda) - U'_i(\lambda_i)) = 0 , \text{ for all } i \in M .
$$

注意，等式约束采用互补松弛条件的形式。这种均衡条件的形式将有助于比较个体优化与社会优化及设施优化。

## 4.2.1.1 个体最优解的存在性与唯一性

现在让我们关注 $\pi_i(\lambda) = G_i(\lambda) + \delta_i, i \in M$ 的情况。个体最优到达率向量 $\lambda^e$ 满足的均衡条件现在变为

$$
U'_i(\lambda_i) \le G_i(\lambda) + \delta_i \qquad (4.16)
$$

$$
U'_i(\lambda_i) = G_i(\lambda) + \delta_i , \text{ if } \lambda_i > 0 \qquad (4.17)
$$

对所有 $i \in M$ 成立。在温和的技术假设下，我们可以证明这些均衡条件存在唯一解。

### 假设 1

存在一个紧致多面凸集 $\bar{A} \subseteq A := \prod_{i \in M} A_i$，使得

- 1. 对所有 $i \in M$ 和 $\lambda \in \bar{A}$，$G_i(\lambda) < \infty$；
- 2. 对所有 $i \in M$，对所有 $\lambda \in A - \bar{A}$，$U'_i(\lambda_i) < G_i(\lambda) + \delta_i$。

### 定理 4.1
在假设 1 下，均衡条件 (4.16)、(4.17) 存在唯一解，该解刻画了个体最优到达率向量 $\lambda^e$。

本定理的证明推迟到下一节，因为它依赖于构建一个与个体优化问题等价的类优化问题。

## 4.2.2 类最优到达率

我们现在从每个类的管理者角度考虑该问题。类 $i$ 的类管理者关注的是类 $i$ 作业单位时间获得的净收益 $B_i(\lambda)$ 的最大化，其中

$$
B_i(\lambda) := U_i(\lambda_i) - \lambda_i(G_i(\lambda) + \delta_i) . \quad (4.18)
$$

给定其他参与者的固定策略（即固定的到达率值 $\lambda_k, k \neq i$），类 $i$ 管理者的最优策略因此是选择一个 $\lambda_i$ 值，使得

$$
\lambda_i = \arg \max_{\lambda_i (\ge 0)} B_i(\lambda_1, \dots, \lambda_i, \dots, \lambda_m) =: \Gamma_i(\lambda) .
$$

（注意 $\Gamma_i(\lambda)$ 仅通过 $k \neq i$ 依赖于 $\lambda = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m)$。）令 $\lambda^* = (\lambda_1^*, \dots, \lambda_m^*)$ 表示这个 $m$ 人博弈的纳什均衡，即没有参与者有动机单方面偏离其当前策略的向量 $\lambda$。因此，

$$
\lambda_i^* = \Gamma_i(\lambda^*) , \quad i \in M .
$$

因此，纳什均衡 $\lambda^*$ 是不动点方程

$$
\lambda = \Gamma(\lambda) ,
$$

的解，其中 $\Gamma(\lambda) := (\Gamma_1(\lambda), \dots, \Gamma_m(\lambda))$ 。

对每个 $i \in M$，以下 $KKT$ 条件是 $\lambda_i$ 最大化 $B_i(\lambda)$ 的必要条件，其中 $\lambda_k$ 对 $k \neq i$ 固定：

$$
U_i'(\lambda_i) \le G_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} G_i(\lambda) + \delta_i , \quad (4.19)
$$

$$
U_i'(\lambda_i) = G_i(\lambda) + \lambda_i \frac{\partial}{\partial \lambda_i} G_i(\lambda) + \delta_i , \quad \text{if } \lambda_i > 0 . \quad (4.20)
$$

因此，为了使分配 $\lambda = (\lambda_i, i \in M)$ 成为类最优，(4.19) 和 (4.20) 必须对所有 $i \in M$ 同时成立。

## 4.2.2.1 类最优解的存在性与唯一性

在温和的技术假设下，我们可以证明 $KKT$ 条件 (4.19) 和 (4.20) 存在唯一解，因此算子 $\Gamma(\cdot)$ 存在唯一不动点——即唯一的类最优解。

### 假设 2
存在一个紧致凸集 $\tilde{A} \subseteq A = \prod_{i \in M} A_i$，使得

- 1. 对所有 $i \in M$ 和 $\lambda \in \tilde{A}$，$G_i(\lambda) < \infty$；
- 2. 对所有 $\lambda \in A$，存在一个 $\lambda' = (\lambda'_k, k \in M) \in \tilde{A}$，使得对所有 $i \in M$ 都有 $B_i(\lambda') \ge B_i(\lambda)$。

对所有 $i \in M$ 和所有 $\lambda$，令 $H_i(\lambda) := \lambda G_i(\lambda)$ 。

### 假设 3
对所有 $i \in M$，$H_i(\boldsymbol{\lambda})$ 是 $\lambda_i$ 的凸函数，对于每组固定的 $\lambda_k, k \neq i$ 的值，使得 $\boldsymbol{\lambda} = (\lambda_k, k \in M) \in \bar{A}$。

假设 2 确保在不损失最优性的前提下，寻找类最优解可以限制在紧致凸集 $\bar{A}$ 中（其中净收益回报函数 $B_i(\boldsymbol{\lambda})$ 都是有限值的）。因此，类优化问题的均衡解是一个点 $\boldsymbol{\lambda}^* \in \bar{A}$，使得

$$
B_i(\boldsymbol{\lambda}^*) = \max_{\{\lambda_i\}} \{ B_i(\lambda_1^*, \dots, \lambda_i, \dots, \lambda_m^*) | (\lambda_1^*, \dots, \lambda_i, \dots, \lambda_m^*) \in \bar{A} \} , \quad i \in M . \quad (4.21)
$$

假设 3 确保 $B_i(\boldsymbol{\lambda})$ 在 $\boldsymbol{\lambda}$ 中是连续的，在 $\lambda_i$ 中是凹的，对于每组固定的 $\lambda_j, j \neq i$ 的值，使得 $\boldsymbol{\lambda} = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m) \in \bar{A}$。

## 4.2.2.2 示例：具有线性等待成本和 FIFO 队列纪律的 M/GI/1 排队系统

在此示例中，我们有

$$
G_i(\boldsymbol{\lambda}) = h_i W_i(\boldsymbol{\lambda})
$$

$$
= h_i \left( \frac{1}{\mu_i} + \frac{\sum_{k \in M} \lambda_k \beta_k / \mu_k^2}{1 - \sum_{k \in M} \lambda_k / \mu_k} \right)
$$

（参见第 4.1.1.1 节中的公式 (4.3)）。

### 练习 1
证明在这种情况下，$G_i(\boldsymbol{\lambda})$ 关于 $\lambda_i$ 是凸的且单调非递减的，对于每组固定的 $\lambda_k, k \neq i$ 的值，并且因此假设 3 成立。

### 练习 2
假设对所有 $i \in M$，当 $\lambda_i \to \infty$ 时 $U_i(\lambda_i) \to 0$。证明假设 2 成立。

在假设 2 和 3 下，受约束的净收益优化问题集 (4.21) 满足凹 $m$ 人非合作博弈的一般假设（参见 Rosen [161]）。[161] 的定理 1 然后确立了类优化问题均衡解的存在性。

仍需证明均衡点是唯一的。由于博弈中每个参与者的策略空间现在可能通过约束 $\boldsymbol{\lambda} \in \bar{A}$ 依赖于其他参与者的策略，因此所有参与者的同时策略空间 $\bar{A}$ 是 Rosen 所称的 _耦合约束集_。在具有耦合约束集的凹 $m$ 人博弈的一般情况下，满足 $KKT$ 条件的非负乘数通常是不相关的。乘数可以归一化，从而产生更受限制的 _归一化均衡_ 概念，该概念取决于归一化权重（参见 Rosen [161]）。一般来说，只能证明每组给定权重对应的归一化均衡点的唯一性。

为了避免对均衡点唯一性的这一限制，我们需要稍微加强假设 2。
