

定理 6.7 如果 $\lambda_j^k \ge \lambda_j^l$，那么对于所有 $k > j$ 都有 $\lambda_k^k \ge \lambda_k^l$。也就是说，编号较低（更快）的服务器在社会最优分配下的到达率比在个人最优分配下更小；编号较高（更慢）的服务器的到达率更大。

**证明。** 假设 $k > j$。首先注意到 $\lambda_j^l = 0$ 且 $\lambda_j^k \ge \lambda_j^l$ 隐含 $\lambda_j^l = 0$，进而根据引理 6.6 得出 $\lambda_k^k = \lambda_k^l = 0$，因此定理成立。现在假设 $\lambda_j^k > 0$ 且 $\lambda_j^l \ge \lambda_k^l$。但是 $\lambda_k^k < \lambda_k^l$。我们将证明这会导致矛盾。首先我们观察到，引理 6.5 和 6.6 隐含 $\lambda_j^k, \lambda_j^l, \lambda_k^k,$ 和 $\lambda_k^l$ 均为正数。从 (6.23) 和 (6.25) 我们有

```
$h_j(W_j(\lambda_j^k) + \lambda_j^k W_j'(\lambda_j^k)) = \alpha^* = h_k(W_k(\lambda_k^k) + \lambda_k^k W_k'(\lambda_k^k))$ , (6.30)
$h_j W_j'(\lambda_j^k) = \alpha^* = h_k W_k'(\lambda_k^k)$ . (6.31)
```

定义

$f(\rho) := \beta\rho / (1 - \rho) , 0 \le \rho < 1$ . (6.32)

注意 $f(\rho)$ 在 $0 \le \rho < 1$ 上是非负的、可微的、严格递增的，且严格凸的。我们还需要 $f(\cdot)$ 的以下性质，它可通过对 (6.32) 求导轻易验证：

```
$\rho f'(\rho) / f(\rho)$ is strictly increasing in $0 \le \rho < 1$ . (6.33)
```

从 (6.26) 得出 $W_i(\lambda_i) = (1 + f(\rho_i)) / \mu_i$ 且 $W_i(\lambda_i) + \lambda_i W_i'(\lambda_i) = (1 + f(\rho_i) + \rho_i f'(\rho_i)) / \mu_i$，其中 $\rho_i = \lambda_i / \mu_i, i \in J$。因此我们可以将 (6.30) 和 (6.31) 重写为等价形式：

```
$(h_j \mu_j^{-1}) (1 + (f(\rho_j^k) + \rho_j^k f'(\rho_j^k))) = \alpha^* = (h_k \mu_k^{-1}) (1 + f(\rho_k^k) + \rho_k^k f'(\rho_k^k))$ (6.34)
$(h_j \mu_j^{-1}) (1 + f(\rho_j^l)) = \alpha^* = (h_k \mu_k^{-1}) (1 + f(\rho_k^l))$ . (6.35)
```

根据假设，$\rho_j^k \ge \rho_j^l$ 且 $\rho_k^k < \rho_k^l$。通过将 (6.35) 从 (6.34) 中减去，并利用 $f(\cdot)$ 严格递增且严格凸的事实，得出

```
$(h_j \mu_j^{-1}) \rho_j^k f'(\rho_j^k) \le \alpha^* - \alpha^* < (h_k \mu_k^{-1}) \rho_k^k f'(\rho_k^k)$ . (6.36)
```

但是 (6.35) 和 $h_j \mu_j^{-1} \le h_k \mu_k^{-1}$ 的事实隐含

```
$(h_j \mu_j^{-1}) f(\rho_j^l) \ge (h_k \mu_k^{-1}) f(\rho_k^l)$ . (6.37)
```

将 (6.36) 除以 (6.37) 得出

```
$\rho_j^k f'(\rho_j^k) / f(\rho_j^k) < \rho_k^k f'(\rho_k^k) / f(\rho_k^k)$ ,
```

由此，利用性质 (6.33)，得出 $\rho_j^k < \rho_k^k$，这与引理 6.6 矛盾。因此 $\rho_j^k \ge \rho_j^l$ 且 $\rho_k^k < \rho_k^l$ 不可能同时为真。我们得出 $\rho_j^k \ge \rho_j^l$ 意味着 $\rho_k^k \ge \rho_k^l$，这是期望的结果。

**备注 8** 注意由 (6.32) 定义的 $f(\rho)$ 等于平均延迟（排队等待时间），以平均服务时间为单位。定理 6.7 仅使用 $\rho f'(\rho) / f(\rho)$ 在 $\rho$ 上非递减这一事实；因此它扩展到任何具有此性质的排队系统。$\rho f'(\rho)/f(\rho)$ 非递减的充分条件是 $f(\rho)$ 是对数凸的。

我们在第 1 章第 1.5 节中研究了并行 M/M/1 设施系统的特例，并图形展示了三个设施示例的个人最优和社会最优到达率。图 1.7、1.9 和 1.10 说明了定理 6.7 预测的行为。

高交通量极限。按定义，社会最优分配的总成本 $C^* := \sum_j \lambda_j^* W_j(\lambda_j^*)$ 低于平衡分配的总成本 $C' := \sum_{j \in J} \lambda_j' W_j(\lambda_j')$。低多少？也就是说，关于比率 $C_e/C_s^*$ 的设施，我们可以说什么？

定理 6.8 假设每个设施在稳态下作为 M/M/1 排队系统运行。假设 $\mu_j = 1, j \in J$。令 $\mu := \sum_{j \in J} \mu_j$。那么

$$\lim_{\lambda \uparrow \mu} C_e/C_s = n\mu / (\sum_{j \in J} \sqrt{\mu_j})^2 \le n.$$

**证明**（参见下面的练习 1。）$\blacksquare$

注意 $C_e/C_s$ 在对称情况下达到其下界 1：$\mu_j = \mu/n, j=1,...,n$。（当然，在这种情况下，个人最优和社会最优分配在所有交通水平上重合：$\lambda_j^* = \lambda_j^* = \lambda/n$）。上界 $n$ 是最小上界，因为它是当 $\epsilon \to 0$ 时 $n\mu / (\sum_{j \in J} \sqrt{\mu_j})^2$ 的极限，适用于（非常不对称）的情况 $\mu_1 = \mu - (n-1)\epsilon, \mu_j = \epsilon, j=2,...,n$。

练习 1 证明定理 6.8。（提示：当 $\lambda \uparrow \mu$ 时，在个人最优和社会最优分配中，所有设施最终都会开放。）

## 6.1.3 设施最优到达率和通行费

与单设施排队系统的情况一样，人们也可以从设施运营者的角度考虑系统，其目标是设定通行费以最大化其收入。然而，现在我们有多个设施，每个设施可能有自己的运营者。或者可能有一个单一运营者管理（并为所有设施定价）所有设施。自然，得到的到达率取决于哪种情形占主导。我们将前一种情形称为竞争设施，将后一种情形称为合作设施。我们将只考虑合作设施的情况。

### 6.1.3.1 合作设施

假设一个单一运营者（或一组合作运营者）为所有设施 $j \in J$ 设定通行费 $\delta_j$。目标是最大化总利润。我们假设运营设施的成本是固定的。（后来（参见第 6.3.3 节）我们将考察服务率 $\mu_j$ 以及因此设施的运营成本是可变的模型。因此最大化总利润等同于最大化总收入，

```
$\sum_{j \in J} \lambda_j \delta_j$ ,
```

，由进入的客户支付的通行费所得。

假设（像通常一样）到达的客户是个人优化者，任何特定的通行费值 $\delta_j$ 集合都会导致满足平衡条件 (6.2)-(6.7) 的到达率 $\lambda_j$。为了使论述简单，让我们关注总到达率 $\lambda$ 为正的情况。那么平衡条件可以写成以下形式：

```
U'(\lambda) = \pi ,
\sum_{j \in J} \lambda_j = \lambda ,
G_j(\lambda_j) + \delta_j \ge \pi , j \in J
\vdots
\lambda_j(G_j(\lambda_j) + \delta_j - \pi) = 0 , j \in J ,
\lambda_j \ge 0 , j \in J .
```

因此，我们有设施优化问题的以下表述：

```
max_{(\pi, \lambda, \lambda_j, \delta_j, j \in J)} \sum_{j \in J} \lambda_j \delta_j
s.t. \lambda_j(G_j(\lambda_j) + \delta_j - \pi) = 0 , j \in J ,
\delta_j \ge \pi - G_j(\lambda_j) , j \in J ,
\sum_{j \in J} \lambda_j = \lambda ,
U'(\lambda) = \pi ,
\lambda_j \ge 0 , j \in J .
```

将第一组约束（互补松弛条件）对 $j \in J$ 求和，从目标函数中减去这个和（等于零），并简化，得到以下等价问题：

```
max_{(\pi, \lambda, \lambda_j, \delta_j, j \in J)} \sum_{j \in J} \lambda_j (\pi - G_j(\lambda_j))
s.t. \delta_j \ge \pi - G_j(\lambda_j) , j \in J ,
\delta_j = \pi - G_j(\lambda_j) , \text{if } \lambda_j > 0 , j \in J ,
\sum_{j \in J} \lambda_j = \lambda ,
U'(\lambda) = \pi ,
\lambda_j \ge 0 , j \in J .
```

由于通行费 $\delta_j, j \in J$ 不再出现在目标函数中，我们可以先求解以下问题，然后再选择 $\delta_j$，

```
\(\max_{\{\pi, \lambda_j, j \in J\}} \sum_{j \in J} \lambda_j (\pi - G_j(\lambda_j))\)
\(\text{s.t. } \sum_{j \in J} \lambda_j = \lambda,\)
\(U'(\lambda) = \pi,\)
\(\lambda_j \ge 0, j \in J,\)
```

使得

```
\(\delta_j \ge \pi - G_j(\lambda_j), j \in J, \quad (6.38)\)
\(\delta_j = \pi - G_j(\lambda_j), \text{if } \lambda_j > 0, \quad (6.39)\)
```

对于所有 $j \in J$。（注意 (6.38) 和 (6.39) 的解可能不唯一，因为当 $\lambda_j = 0$ 时，$\delta_j$ 可以是任何大于或等于 $\pi - G_j(\lambda_j)$ 的值。）

最后，使用约束 $\sum_{j \in J} \lambda_j = \lambda$，我们可以将最大化问题重写为等价形式：

```
\(\max_{\{\pi, \lambda_j, j \in J\}} \lambda \pi - \sum_{j \in J} \lambda_j G_j(\lambda_j)\)
\((\text{F}) \text{ s.t. } \sum_{j \in J} \lambda_j = \lambda,\)
\(U'(\lambda) = \pi,\)
\(\lambda_j \ge 0, j \in J.\)
```

将目标函数中的 $\pi$ 代入，我们看到问题 (F) 等价于一个社会优化问题，其中效用函数 $U(\lambda)$ 被 $\lambda U'(\lambda)$ 取代（参见第 2 章第 2.1.3 节中单设施设施优化问题的分析）。因此我们可以应用前一节的分析，但需牢记必要的 $KKT$ 条件可能没有唯一解，因为函数 $\lambda U'(\lambda)$ 可能不是凹的。（它也可能不是非递减的。）

我们将在下面的第 6.1.3.3 节中更多地讨论这个问题，但首先我们将考虑总到达率 $\lambda$ 固定的合作设施情况。

### 6.1.3.2 合作设施：固定总到达率

在本小节中，我们考虑总到达率 $\lambda$ 固定的合作设施最优解。问题采取以下形式：

```
\(\max_{\{\pi, \lambda_j, j \in J\}} \sum_{j \in J} \lambda_j \delta_j\)
\(\text{s.t. } \pi \le \delta_j + G_j(\lambda_j), j \in J,\)
```

