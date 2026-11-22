

每个进入系统的作业必须分配给 \( r \in R \) 中的一条路由。令 \( \lambda_r \) 表示分配给路由 \( r, r \in R \) 的流量。流量 \( \lambda_r, r \in R \) 是决策变量，需满足总流量必须等于 \( \lambda \) 的约束：

```
\(\sum_{r \in R} \lambda_r = \lambda\)
```

与我们之前的许多模型一样，我们假设在每个设施中，每个作业的平均等待成本是该设施处流量（到达率）的函数。每个设施 \( j \) 处的流量 \( \nu_j \) 是所有使用该设施的路由上的流量之和：

```
\(\nu_j = \sum_{r: j \in r} \lambda_r , \quad j \in J .\)
```

令 \( G_j(\nu_j) \) 表示设施 \( j \) 中作业的平均等待成本。我们对每个函数 \( G_j(\nu_j) \) 作出与单设施模型中对 \( G(\lambda) \) 所作相同的假设：即 \( G_j(\nu_j) \) 的值域为 \( [0, \infty] \)，且在 \( \nu_j, 0 \le \nu_j < \infty \) 范围内严格递增且可微。

令 \( H_j(\nu_j) = \nu_j G_j(\nu_j) \) 为设施 \( j, j \in J \) 处的单位时间平均等待成本。我们假设 \( H_j(\nu_j) \) 在 \( \nu_j \ge 0, j \in J \) 范围内是凸的。

给定各设施的流量 \( \nu_j \)，沿特定路由行驶的作业所承担的总等待成本是该路径上各设施产生的等待成本之和：

```
\(\sum_{j \in r} G_j(\nu_j) , \quad r \in R .\)
```

还可能存在对每个使用设施 \( j, j \in J \) 的客户收取的过路费 \( \delta_j \)。在这种情况下，分配给路由 \( r \) 的作业的总成本（全价）由下式给出：

```
\(\sum_{j \in r} (\delta_j + G_j(\nu_j)) .\)
```

与之前用于选择到达率的模型一样，决策问题的解取决于谁在做决策以及使用什么标准。决策可以由单个客户做出，每个客户只关心自身的净效用（*个体最优*），也可以由代表所有客户的代理人做出，该代理人可能有兴趣最大化所有客户的总净效用（*社会最优*），或者由有兴趣最大化利润的系统运营商做出（*设施最优*）。

## 7.2 个体最优到达率和路由

通常，所有最优性标准的自然起点是个体最优（均衡）到达率的概念。在这种情况下（粗略地说），到达率的选择使得每单位时间的边际效用与每条已使用路由上的全价相平衡。

再次，将总到达率 \(\lambda\) 的决策与每条路由 \(r\) 上的流量 \(\lambda_r\) 的决策分开是有用的。与单设施模型（第2章）和并行设施模型（第6章）一样，总到达率是通过将边际效用等于每单位流量的价格来确定的。令 \(\pi\) 表示价格。那么，整个系统的均衡到达率 \(\lambda^*\) 是下式的唯一解：

```
\(U'(\lambda) = \pi, \quad (7.1)\)
```

在区间 \([0, \infty)\) 内，前提是存在这样的解。当且仅当 \(U'(0) \ge \pi\) 时才存在此情况。如果 \(U'(0) < \pi\)，则 \(\lambda^* = 0\)。

下一步是计算全价 \(\pi\)，并在过程中确定每条路由 \(r \in R\) 上的均衡到达率 \(\lambda_r^*\)。当然，如果 \(\lambda^* = 0\)，则对所有 \(r \in R\) 均有 \(\lambda_r^* = 0\)。假设 \(\lambda^* > 0\)，在此情况下 \(U'(\lambda^*) = \pi\)。考虑加入系统的边际用户的行为。在均衡状态下，这样的用户将选择全价最低的路由，这意味着

```
\(\pi = \min_{r \in R} \sum_{j \in r} (\delta_j + G_j(\nu_j))\)
```

如果相反，全价较大的路由接收到正流量，那么这样的解不能是均衡，因为存在将部分流量转移到实现最低价格的路由的动机。因此，\(\lambda_r^* > 0\) 仅当 \(\sum_{j: j \in r} (\delta_j + G_j(\nu_j)) = \pi\) 时成立。

我们可以将这些观察结果总结如下。流量分配 \((\lambda_r, r \in R)\) 是个体最优的（记作 \((\lambda_r^*, r \in R)\)），当且仅当它满足以下方程和不等式组：

```
\(U'(\lambda) \le \pi, \quad (7.2)\)
\(\lambda(\pi - U'(\lambda)) = 0, \quad (7.3)\)
\(\sum_{r \in R} \lambda_r = \lambda, \quad (7.4)\)
```

```
\(\sum_{j: j \in r} (\delta_j + G_j(\nu_j)) \ge \pi, r \in R, \quad (7.5)\)
```

```
\(\lambda_r \left( \sum_{j: j \in r} (\delta_j + G_j(\nu_j)) - \pi \right) = 0, r \in R, \quad (7.6)\)
```

```
\(\sum_{r: j \in r} \lambda_r = \nu_j, j \in J, \quad (7.7)\)
\(\lambda_r \ge 0, r \in R. \quad (7.8)\)
```

该问题的表述本质上与并行设施模型相同，只是现在每个设施被替换为一条路由，该路由可能由多个设施组成。此外，不同路由可能共享同一设施这一事实会导致相互作用，使得问题的求解更加困难，解的性质也更加复杂。

使用与并行设施类似的论证，我们可以建立个体最优分配的均衡条件具有唯一解。与第6章第6.1.1节一样，我们可以证明均衡条件是具有凹目标函数和线性约束的相关极大化问题的（必要且充分）最优性条件。该极大化问题如下：

```
max \( U(\lambda) - \sum_{j \in J} \int_0^{\nu_j} (\delta_j + G_j(\eta)) d\eta \)
s.t. \(\sum_{r \in R} \lambda_r = \lambda,\)
\(\sum_{r: j \in r} \lambda_r = \nu_j,\)
\(\lambda_r \ge 0, r \in R.\)
```

由于目标函数在 \((\lambda, \nu_j, j \in J)\) 中是共同凹的，且约束为线性，因此 $KKT$ 条件是该问题全局最大值的必要且充分条件。这些条件具有唯一解，并且容易验证它们与个体最优解的均衡条件 (6.2)-(6.7) 相同。

## 7.3 社会最优到达率和路由

现在让我们从社会优化的角度考虑这个问题。目标是为每条路由 \(r \in R\) 选择系统到达率 \(\lambda\) 和流量 \(\lambda_r\)，以最大化单位时间的稳态预期净收益（效用减去等待成本）。因此，问题采用以下形式：

```
max \( U(\lambda) - \sum_{r \in R} \lambda_r \sum_{j \in r} G_j(\nu_j) \)
s.t. \(\sum_{r \in R} \lambda_r = \lambda,\)
\(\sum_{r: j \in r} \lambda_r = \nu_j,\)
\(\lambda_r \ge 0, r \in R.\)
```

我们将使用拉格朗日乘数来消除对总到达率的约束。拉格朗日问题如下：

```
max \( U(\lambda) - \sum_{r \in R} \lambda_r \sum_{j \in r} G_j(\nu_j) - \alpha \left( \sum_{r \in R} \lambda_r - \lambda \right) \)
s.t. \(\sum_{r: j \in r} \lambda_r = \nu_j, j \in J,\)
\(\lambda_r \ge 0, r \in R,\)
\(\lambda \ge 0.\)
```

解由 \(\alpha\) 参数化，可以将其解释为每单位到达率每单位时间的隐含成本。将目标函数改写为等价形式，

```
\( U(\lambda) - \alpha\lambda + \sum_{r \in R} \lambda_r \left( \alpha - \sum_{j \in r} G_j(\nu_j) \right) \)
```

可以看出，对于任何固定的 \(\alpha\) 值，它在 \(\lambda\) 和 \(\lambda_j, j=1, \dots, m\) 中是可分的。因此，我们可以分别对整个系统的到达率 \(\lambda\) 和每个设施 \(j\) 的到达率 \(\lambda_j\) 分别最大化目标函数。如果所得解满足连接约束

```
\(\sum_{r \in R} \lambda_r = \lambda,\)
```

则它对原问题最优。

对于整个系统，原问题采用单设施到达率优化问题的形式（参见第2章），效用函数为 \(U(\lambda)\)，常数等待成本函数为 \(G(\lambda) \equiv \alpha\)。即，

```
max \( U(\lambda) - \alpha\lambda \)
s.t. \(\lambda \ge 0.\)
```

我们知道如何求解这个问题，读者可参阅第2章了解详情。例如，如果 \(U(\cdot)\) 可微，则我们知道 \(\lambda\) 最大化 \(U(\lambda) - \alpha\lambda\) 当且仅当以下情况之一成立：

- (i) \(\lambda > 0\) 且 \(U'(\lambda) = \alpha\)，或
- (ii) \(\lambda = 0\) 且 \(U'(0) \le \alpha\) 。

对于每个 \(r \in R\)，拉格朗日问题中 \(\lambda_r\) 的最优值具有以下特征（连同定义约束 \(\nu_j = \sum_{k: j \in k} \lambda_k, j \in J\)）：

```
\(\alpha \le \sum_{j: j \in r} \left( G_j(\nu_j) + \nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j) \right), \lambda_r \ge 0,\)
\(\alpha = \sum_{j: j \in r} \left( G_j(\nu_j) + \nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j) \right), \text{if } \lambda_r > 0.\)
```

如上所述，如果选择 \(\alpha\) 使得约束 \(\sum_{r \in R} \lambda_r = \lambda\) 得到满足，则这些条件的解 \(\lambda, \lambda_r, r \in R\) 对原问题最优。

因此，我们看到社会最优分配（记作 \((\lambda^*, \lambda_r^*, r \in R)\)）由以下必要且充分的 KKT 最优性条件表征：

```
\( U'(\lambda) \le \alpha, \quad (7.9) \)
\(\lambda(\alpha - U'(\lambda)) = 0, \quad (7.10) \)
\(\sum_{r \in R} \lambda_r = \lambda, \quad (7.11)\)
```

