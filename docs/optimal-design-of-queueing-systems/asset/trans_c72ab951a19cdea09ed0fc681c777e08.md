
where \(\lambda_i^*\) 是仅当类 \(i\) 接收正流量时分配给类 \(i\) 的最优流量。因此我们看到，沿直线 \(\lambda_1 + \lambda_2 = \lambda\) 的所有流量分配，当 \(\lambda\) 满足 (4.76) 时，都受到两个最优单类分配的支配。我们将在下文使用此结果。

**备注 2** 当然，我们的示例是特殊的，因为类效用函数 \(U_i(\lambda_i)\) 是线性的。如前所述，如果 \(U_i(\lambda_i)\) 是“足够严格凹的”，这可能会覆盖等待成本的非凸性并使内部点最优。但即便如此，人们也必须警惕一阶条件的多个解，其中一些解将是目标函数的驻点或局部最大值。我们将在下文第 4.6 节中给出几个具有非线性效用函数的示例。

仍有一个问题：如果存在，一阶条件的内部点解有何意义？由于涉及的所有函数都是可微的，我们知道一阶条件对于内部点在社会上最优是*必要*的。但目标函数的非凹性意味着它们可能不充分。

对于我们的示例，结果表明，一阶条件不仅不充分，而且这些条件的内部点解的净效用总不大于*每个*最优单类分配 \((\lambda_1^*, 0)\) 和 \((0, \lambda_2^*)\) 的净效用。要看清这一点，请写出内部点最优的一阶必要条件：

```
\frac{\partial}{\partial \lambda_1} \mathcal{U}(\lambda_1, \lambda_2) = r_1 - G_1(\lambda_1 + \lambda_2) - [\lambda_1 G'_1(\lambda_1 + \lambda_2) + \lambda_2 G'_2(\lambda_1 + \lambda_2)]
= 0 ;
\frac{\partial}{\partial \lambda_2} \mathcal{U}(\lambda_1, \lambda_2) = r_2 - G_2(\lambda_1 + \lambda_2) - [\lambda_1 G'_1(\lambda_1 + \lambda_2) + \lambda_2 G'_2(\lambda_1 + \lambda_2)]
= 0 .
```

设 \((\tilde{\lambda}_1, \tilde{\lambda}_2)\) 为这些条件的一个解，并假设 \(\tilde{\lambda}_1 > 0\)、\(\tilde{\lambda}_2 > 0\) 且 \(\tilde{\lambda}_1 + \tilde{\lambda}_2 < 1\)。由此可得：

```
r_1 - G_1(\tilde{\lambda}_1 + \tilde{\lambda}_2) = r_2 - G_2(\tilde{\lambda}_1 + \tilde{\lambda}_2) ,
```

因此，一阶条件的内部解必须位于直线 \(\tilde{\lambda}_1 + \tilde{\lambda}_2 = \tilde{\lambda}\) 上，其中 \(\tilde{\lambda}\) 满足方程

```
r_1 - G_1(\tilde{\lambda}) = r_2 - G_2(\tilde{\lambda}) .
```

也就是说，一阶条件的内部解必须位于由 (4.76) 定义的直线上，其中 \(\lambda = \tilde{\lambda}\)。因此（参见上文讨论）

```
\mathcal{U}(\tilde{\lambda}_1, \tilde{\lambda}_2) \le \mathcal{U}(\lambda_1^*, 0) ,
\mathcal{U}(\tilde{\lambda}_1, \tilde{\lambda}_2) \le \mathcal{U}(0, \lambda_2^*) .
```

也就是说，一阶条件的任何内部解都受到*两个*最优单类分配的支配。换句话说，无论哪个类，系统通过将所有流量分配给单一类所获得的净效用，都大于使用满足一阶条件的内部分配！

最后一个观察涉及外部效应、拥堵费和均衡解。请注意，向每个进入的客户（无论其类别）收取费用 $\delta$，其中

```
$\delta = \tilde{\lambda}_1 G'_1(\tilde{\lambda}_1 + \tilde{\lambda}_2) + \tilde{\lambda}_2 G'_2(\tilde{\lambda}_1 + \tilde{\lambda}_2)$ ,
```

这使得 \((\tilde{\lambda}_1, \tilde{\lambda}_2)\) 成为个体优化客户的纳什均衡：没有客户有动机偏离其进入或不进入的选择，假设没有其他客户做出改变。（这是真的，因为每个流量 \(\lambda_i\) 都满足相应的一阶条件，而一阶条件对于 \(\lambda_i\) 在其他变量固定时达到目标函数的最大值是充分的，这是由于目标函数在 \(\lambda_i\) 中的凹性。）因此，我们看到，即使收取“正确”的费用（即等于外部效应的费用），系统也不能确定个体优化的客户会被引导至社会最优的流量分配。相反，生成的分配，即使是纳什均衡，也可能受到两个最优单类分配的支配。

因此，当各类别对拥堵的敏感性不同时，我们有一个边际成本分配陷阱的戏剧性示例。

## 4.5.4 设施最优到达率

对于有兴趣通过收取费用来最大化其收入的设施运营商来说，问题现在采取以下形式（经过通常的变换：参见第 4.4.4 节）：

```
max_{(\lambda_i, i \in M)} \sum_{i \in M} \lambda_i (r_i - G_i(\lambda))
s.t. \sum_{k \in M} \lambda_k = \lambda
\lambda_i \ge 0, \ i \in M .
```

此优化问题与社会优化问题相同。因此，在类效用函数为线性的情况下，设施最优和社会最优的到达率及费用一致。

我们也可以从第 4.2.4 节的观察中推导出这种等价性，即具有类效用函数 \(U_i(\lambda_i)\) 的设施优化问题等价于具有类效用函数 \(U_i(\lambda_i) := \lambda_i U'_i(\lambda_i)\) 的社会优化问题。当 \(U_i(\lambda_i) = r_i \cdot \lambda_i\) 时，我们有 \(U_i(\lambda_i) = \lambda_i \cdot r_i = U_i(\lambda_i)\)。

## 4.5.5 推广：类依赖服务率

我们现在研究我们一直用来说明结果的 M/GI/1 模型的一个推广。我们考虑一个具有 FIFO 排队规则、线性等待成本和类依赖服务率的 M/GI/1 排队系统。尽管在此模型中，平均等待时间不再仅取决于总到达率，但等待成本函数的形式在类效用函数为线性时仍会导致类支配。我们将通过上面用于等效服务率情况的论证的一个变体来证明这一点（参见第 4.5.3 节）。

回顾，此模型中类 \(i\) 的等待成本函数采用以下形式（参见第 4.1.1 节中的方程 (4.3)）：

```
\( G_i(\lambda) = h_i W_i(\lambda) \)
\( = h_i \left( \frac{1}{\mu_i} + D(\lambda) \right) \) (4.77)
where
\( D(\lambda) = \frac{\sum_{k \in M} \lambda_k \mu_k / \mu_k^2}{1 - \sum_{k \in M} \lambda_k / \mu_k} . \) (4.78)
```

### 4.5.5.1 个体最优到达率

我们将证明，对于此模型的个体优化问题总是存在一个类支配解。事实上，只要 \(G_i(\lambda)\) 由公式 (4.77) 给出且不依赖于 \(D(\lambda)\) 的特定形式，我们的论证就成立。关键属性是 \(D(\lambda)\) 是类独立的（这是我们假设排队规则为 FIFO 的结果）。

当效用函数采用线性形式 (4.55) 且等待成本函数由 (4.77) 给出时，分配 \(\lambda = (\lambda_i, i \in M)\) 将是个体优化客户的纳什均衡，当且仅当

```
\( r_i \le h_i / \mu_i + h_i D(\lambda) + \delta_i \)
\( r_i = h_i / \mu_i + h_i D(\lambda) + \delta_i \ , \text{if } \lambda_i > 0 \ , \)
```

因此，为了在两个类（例如 \(i = 1\) 和 \(i = 2\)）中获得正到达率，我们必须有

```
\( r_1 = h_1 / \mu_1 + h_1 D(\lambda) + \delta_1 \ , \) (4.79)
\( r_2 = h_2 / \mu_2 + h_2 D(\lambda) + \delta_2 \ . \) (4.80)
```

在什么情况下，我们可以期望存在一个到达向量 \(\lambda\)，使得 (4.79) 和 (4.80) 都成立？首先请注意，对于任意满足以下条件的 \(\lambda\)

```
\( h_i D(\lambda) \le r_i - h_i / \mu_i \ , \ i = 1, 2 \ , \)
```

如果我们可以自由选择费用 \(\delta_1\) 和 \(\delta_2\)，并且允许它们是类依赖的，那么我们可以选择它们，使得对于该 \(\lambda\) 值，(4.79) 和 (4.80) 都成立。（设置 \(\delta_1 = r_1 - h_1 / \mu_1 - h_1 D(\lambda)\) 和 \(\delta_2 = r_2 - h_2 / \mu_2 - h_2 D(\lambda)\)。）

另一方面，如果 \(\delta_1\) 和 \(\delta_2\) 已给出，为了使 (4.56) 和 (4.57) 都成立，我们必须能够找到一个 \(\lambda\) 值，使得

```
\( D(\lambda) = (r_1 - h_1 / \mu_1 - \delta_1) / h_1 \ , \)
\( D(\lambda) = (r_2 - h_2 / \mu_2 - \delta_2) / h_2 \ , \)
```
