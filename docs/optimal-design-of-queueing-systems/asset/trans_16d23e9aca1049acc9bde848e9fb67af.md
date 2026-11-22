

到达的客户是个体优化者，对设施 \(j \in J\) 选择特定的通行费 \(\delta_j\)，将得到一个到达率向量 \(\lambda = (\lambda_{ir}, i \in M, r \in R_i)\)，该向量满足个体最优分配的均衡条件 (8.2)-(8.6)。我们仅考虑合作设施的情况。

### 8.1.4.1 合作设施

假设单一运营商（或合作设施运营商集体）选择所有设施的通行费。对于这种情况，多类单设施排队系统（参见第 4 章第 4.2.4 节）的设施最优到达率分析可以简单地扩展到具有固定路由的多类排队网络。

因此，收益最大化的运营商寻求求解以下优化问题的 \(\delta_j, j \in J\) 和 \(\xi_i, i \in M\) 的值：

```
\max_{\{\xi_i, \lambda_{ir}, i \in M, r \in R_i, v_j, j \in J\}} \sum_{i \in M} \lambda_i \xi_i + \sum_{j \in J} v_j \delta_j
\text{s.t.}
\lambda_{ir} (U'_i(\lambda_i) - \xi_i - \sum_{j \in r} (\delta_j + G_{ij}(v_j)) = 0, \quad i \in M, r \in R_i ,
U'_i(\lambda_i) \le \xi_i + \sum_{j \in r} (\delta_j + G_{ij}(v_j)), \quad i \in M, r \in R_i ,
\lambda_i = \sum_{r \in R_i} \lambda_{ir}, \quad i \in M ,
v_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad j \in J ,
\lambda_{ir} \ge 0, \quad i \in M, r \in R_i .
```

对第一个等式约束的左侧关于 \(r \in R_i\) 和 \(i \in M\) 求和，并将该和（等于零）加到目标函数中并重新排列项，我们得到等价的表述，

```
(P)
\max ...
\text{s.t.}
\lambda_i = \sum_{r \in R_i} \lambda_{ir}, \quad i \in M ,
v_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad j \in J ,
\lambda_{ir} \ge 0, \quad i \in M, r \in R_i ,
```

其中

```
\xi_i + \sum_{j \in r} \delta_j \ge U'_i(\lambda_i) - \sum_{j \in r} G_{ij}(v_j), \quad i \in M, r \in R_i \quad (8.16)
= U'_i(\lambda_i) - \sum_{j \in r} G_{ij}(v_j) ,
```

如果 \(\lambda_{ir} > 0, i \in M, r \in R_i\) (8.17)

我们将立即给出一组满足这些条件的通行费，\(\xi_i, i \in M, \delta_j, j \in J\)。

与单设施模型（参见第 4 章）一样，问题 (F) 与社会优化问题形式相同，但将 \(U_i(\lambda_i)\) 替换为 \(\lambda_i U'(\lambda_i), i \in M\)。

令 \(\lambda' = (\lambda'_{ir}, i \in M, r \in R_i)\) 表示问题 (F) 的一个解。向量 \(\lambda'\) 满足以下最优性的必要 KKT 条件：

```
\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) \le \sum_{j \in r} \left( G_{ij}(\nu_j) + \sum_{k \in M} \sum_{s \in R_k : j \in s} \lambda_{ks} G'_{ks}(\nu_j) \right) ,\)
\(i \in M, r \in R_i,\) (8.18)
```

```
\(U'_i(\lambda_i) + \lambda_i U''_i(\lambda_i) = \sum_{j \in r} \left( G_{ij}(\nu_j) + \sum_{k \in M} \sum_{s \in R_k : j \in s} \lambda_{ks} G'_{ks}(\nu_j) \right) ,\)
\(\text{if } \lambda_{ir} > 0, i \in M, r \in R_i,\) (8.19)
```

```
\(\nu_j = \sum_{i \in M} \sum_{r \in R_i : j \in r} \lambda_{ir}, j \in J,\) (8.20)
\(\lambda_i = \sum_{r \in R_i} \lambda_{ir}, i \in M,\) (8.21)
\(\lambda_{ir} \ge 0, i \in M, r \in R_i.\) (8.22)
```

可以轻松验证，以下通行费满足条件 (8.16) 和 (8.17)：

```
\(\xi^f_i := -\lambda_i U''_i(\lambda_i), i \in M ;\)
\(\delta_j := \sum_{k \in M} \sum_{s \in R_k : j \in s} \lambda_{ks} G'_{ks}(\nu_j), j \in J .\)
```

请注意，设施通行费与社会最优设施通行费一致，类通行费与设施优化下的单设施多类模型相同（参见第 4 章）。

问题 (F) 的目标函数在 \(\lambda\) 中可能不是凹的，即使在 \(U_i(\lambda)\) 是凹的（有效）假设下也是如此，因为 \(\lambda_i U'_i(\lambda_i)\) 可能不是凹的。因此，在这种情况下，与社会最优问题相反，即使对于所有 \(i \in M\) 的类-\(i\) 单位时间等待成本 \(\sum_{r \in R_i} \lambda_{ir} \sum_{j \in J} G_{ij}(\nu_j)\) 在 \(\lambda\) 中是凹的，目标函数的凹性也可能失效。在这种情况下，KKT 条件可能有多个解。

### 8.1.5 社会最优与免费个体最优解的比较

在我们对单类排队网络的分析中，我们比较了社会最优和免费个体最优分配（参见第 7 章第 7.4 节）。结果中突出的是布雷斯悖论和无政府状态代价。我们用来说明布雷斯悖论的例子，当然在多类排队网络的背景下也是有效的，因为单类网络是多类网络的特例。

我们现在展示无政府状态代价的结果如何扩展到多类网络。

### 8.1.5.1 无政府状态代价

假设每个类 \(i \in M\) 的总到达率 \(\lambda_i\) 是固定的。与单类网络的情况一样，我们从固定类到达率 \(\lambda_i, i \in M\) 的社会优化问题作为约束最小化问题的表述开始：

```
\begin{aligned}
\min_{\{\lambda_{ir}, i \in M, r \in R_i, \nu_j, j \in J\}} & \sum_{i \in M} \sum_{r \in R_i} \lambda_{ir} \sum_{j \in J} G_{ij}(\nu_j) \\
\text{s.t.} & \sum_{r \in R_i} \lambda_{ir} = \lambda_i, \quad i \in M, \\
& \nu_j = \sum_{i \in M} \sum_{r \in R_i: j \in r} \lambda_{ir}, \\
& \lambda_{ir} \ge 0, \quad i \in M, \quad r \in R_i.
\end{aligned}
```

现在定义

```
\(\nu_{ij} := \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad i \in M, \quad j \in J. \quad (8.23)\)
```

因此，\(\nu_{ij}\) 是设施 \(j\) 的总类流量。（注意，如果没有路由 \(r \in R_i\) 使用设施 \(j\)，则 \(\nu_{ij} = 0\)。）使用此定义，我们可以将上述最小化问题重写为等价形式：

```
\begin{aligned}
\min_{\{\lambda_{ir}, i \in M, r \in R_i, \nu_{ij}, i \in M, j \in J\}} & \sum_{j \in J} \sum_{i \in M} \nu_{ij} G_{ij}(\nu_j) \\
\text{s.t.} & \sum_{r \in R_i} \lambda_{ir} = \lambda_i, \quad i \in M, \quad (8.24) \\
& \nu_{ij} = \sum_{r \in R_i: j \in r} \lambda_{ir}, \quad (8.25) \\
& \lambda_{ir} \ge 0, \quad i \in M, \quad r \in R_i, \quad (8.26)
\end{aligned}
```

其中 \(\nu_j = \sum_{i \in M} \nu_{ij}, j \in J\)。令 \(\nu := (\nu_{ij}, i \in M, j \in J)\)，并定义可行集 \(\mathcal{N}\) 为所有 \(\nu\) 的集合，使得存在 \(\lambda = (\lambda_{ir}, i \in M, r \in R_i)\)，使得 \(\nu\) 和 \(\lambda\) 满足约束 (8.24)、(8.25) 和 (8.26)。（注意此处与第 7 章第 7.4.5 节中 \(\nu\) 和 \(\lambda\) 定义的区别。）然后，社会优化问题可以用决策变量 \(\nu = (\nu_{ij}, i \in M, j \in J)\) 重写为

```
\(\min_{\{\nu \in \mathcal{N}\}} C(\nu) := \sum_{j \in J} \sum_{i \in M} \nu_{ij} G_{ij}(\nu_j),\)
```

其中 \(\nu_j = \sum_{i \in M} \nu_{ij}, j \in J\)。令 \(\nu^* = (\nu_{ij}^*, i \in M, j \in J)\) 表示该问题的解，即社会最优的类-设施流量率向量。

令 \(\nu^e = (\nu_{ij}^e, i \in M, j \in J)\) 表示与各类在各路由上的流量率的个体最优分配 \(\mathbf{X}^e = (X_{ir}^e, i \in M, r \in R_i)\) 对应的类-设施流量率向量。

**引理 8.3** 个体最优设施流量率向量 \(\nu^e\) 满足变分不等式，

\(\sum_{j \in J} \sum_{i \in M} (\nu_{ij}^e - \nu_{ij}) G_{ij}(\nu_{ij}^e) \le 0,\)

对所有 \(\nu = (\nu_{ij}, i \in M, j \in J) \in \mathcal{N}\) 成立。

**证明** 假设系统以个体最优路由流量率 \(\mathbf{X}^e\) 和相应的类-设施流量率 \(\nu^e\) 运行。那么每个类 \(i\) 的客户以概率选择路由 \(r\)，

\(p_{ir}^* := \lambda_{ir}^e / \lambda_i, i \in M, r \in R_i.\)

纳什均衡性质断言，没有任何单个客户有动机单方面偏离这些概率。这意味着，对于每个类 \(i \in M\)，所有 \(\lambda_{ir}^e > 0\) 的路由 \(r \in R_i\) 都是“最短路由”，即它们实现了单位流量的最小成本，

\(\min_{r \in R_i} \sum_{j \in J} G_{ij}(\nu_{ij}^e),\)

当设施 \(j\) 处类-\(i\) 流量的单位成本固定为 \(G_{ij}(\nu_{ij}^e)\) 时。因此，对于每个类 \(i \in M\)，假设每个设施 \(j\) 处类-\(i\) 流量的单位成本保持等于 \(G_{ij}(\nu_{ij}^e)\)，任何其他路由概率选择 \(\{p_{ir}, r \in R_i\}\)（因此也是流量 \(\{\lambda_{ir}, r \in R_i\}\)）都会导致类 \(i\) 更大的成本，因为它将使用非最短路由。因此，对于所有类-\(i\) 流量分配 \(\{\lambda_{ir}, r \in R_i\}\)，

\(\sum_{r \in R_i} \lambda_{ir} \sum_{j \in J} G_{ij}(\nu_{ij}^e) \ge \sum_{r \in R_i} \lambda_{ir}^e \sum_{j \in J} G_{ij}(\nu_{ij}^e).\)

对所有 \(i \in M\) 求和，我们有

\(\sum_{i \in M} \sum_{r \in R_i} \lambda_{ir} \sum_{j \in J} G_{ij}(\nu_{ij}^e) \ge \sum_{i \in M} \sum_{r \in R_i} \lambda_{ir}^e \sum_{j \in J} G_{ij}(\nu_{ij}^e),\)

或者，等价地，使用 (8.23)，

\(\sum_{j \in J} \sum_{i \in M} (\nu_{ij}^e - \nu_{ij}) G_{ij}(\nu_{ij}^e) \le 0.\)

根据引理 8.3，对于任何 \(\nu \in \mathcal{N}\)，

\(C(\nu^e) = \sum_{j \in J} \sum_{i \in M} \nu_{ij}^e G_{ij}(\nu_{ij}^e)\)

