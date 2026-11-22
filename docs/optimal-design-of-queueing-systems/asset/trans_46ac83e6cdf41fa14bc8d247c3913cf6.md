

![](img/704c4163085b3594b6cf3b05535f948a_263_0.png)

图 6.3 M/M/1 排队的等待成本函数

速率不变，但到达率对 \((\lambda_1, \lambda_2)\) 将在 \((\lambda, 0)\) 和 \((0, \lambda)\) 之间交替。

当然，在现实世界中，“微小”降低通行费的概念并无任何意义。但每个设施仍有动力将其通行费降低到最小可能的量。结果可能是总到达率随时间“缓慢攀升”，但增长速度在感兴趣的时间尺度上可能非常小且可忽略。我们的理想化模型捕捉了这种行为的极限情况。

此外，在现实的拥塞模型中，假设等待成本是恒定的似乎并无意义。然而，可以想象一种情况：对于足够小的 \(\lambda\)，等待成本是恒定的，并且直到到达率达到某个阈值才开始增加。（确实，存在一些经典排队模型，其中会出现这种属性，例如，一个 \(GI/GI/1\) 排队系统，其中到达间隔时间和服务时间的分布使得 \(P\{T \ge S\} = 1\)，对于参数 \(\lambda\) 的足够小值，其中 \(S\) 和 \(T\) 分别是通用服务时间和通用到达间隔时间。）此外，对于某些排队系统，等待成本函数起初增长非常缓慢（之后增长更快），并且对于相对较小的 \(\lambda\) 值可以很好地用常数近似。一个例子是具有线性等待成本的稳态 \(M/M/1\) 排队系统，其中

```
G_k(\lambda_k) = \frac{h_k}{\mu_k - \lambda_k}, \quad 0 \le \lambda_k < \mu_k .
```

（参见图 6.3。）

## 定理 6.12

假设当 \(\lambda \to 0\) 时 \(\lambda U'(\lambda) \to \infty\)。还假设存在一个 \(\bar{\lambda} > 0\)，使得 \(\lambda U'(\lambda)\) 在 \(\lambda \in (0, \bar{\lambda}]\) 上严格递减。设 \(n\) 为任意正整数。那么对于所有 \(\lambda > 0\)，存在一个 \(\lambda^0 \in (0, \lambda)\)，使得从 \(\lambda^0\) 开始的序列离散时间算法至少需要 \(n\) 次迭代才能达到 \(\lambda\)。

### 证明

设 \(\lambda^0 \in [0, \bar{\lambda}]\) 并令 \(\delta_0^2 := U'(\lambda^0) - G_2(\lambda^0)\)。设 \(\delta_1 := U'(\lambda^0) - G_1(0)\)。则

```
U'(\lambda^0) = \delta_0^2 + G_2(\lambda^0) = \delta_1 + G_1(0) ,
```

因此，\(\lambda_1 = 0\) 和 \(\lambda_2 = \lambda^0\)（其中 \(\lambda = \lambda_1 + \lambda_2\)）构成了对应于给定通行费对 \((\delta_1, \delta_0^2)\) 的个体最优均衡分配。

我们将把序列离散时间算法应用于此起始点，设施 1 在迭代 k=1 时选择新通行费 \(\delta_1\)，设施 2 在迭代 k=2 时选择新通行费 \(\delta_2\)，设施 1 在迭代 k=3 时选择新通行费 \(\delta_1\)，设施 2 在迭代 k=4 时选择新通行费 \(\delta_2\)，以此类推。

在迭代 k=1 时，设施 1 的问题形式如下

```
max_{(\lambda_1, \lambda_2)} \lambda_1(U'(\lambda) - G_1(\lambda_1))

s.t. U'(\lambda) \le \delta_0^2 + G_2(\lambda_2) ,
    U'(\lambda) = \delta_0^2 + G_2(\lambda_2) . \text{ if } \lambda_2 > 0 ,
    \lambda_1 + \lambda_2 = \lambda ,
    \lambda_1 \ge 0, \lambda_2 \ge 0 ,
```

其中 \(\delta_1 = U'(\lambda) - G_1(\lambda_1)\)，且 \(\delta_0^2\) 固定为 \(\delta_0^2 = U'(\lambda^0) - G_2(\lambda^0)\)。（请注意，设施 1 提高其通行费从来都不是最优的，因为在当前解中 \(\lambda_1 = 0\)。因此，我们只关注通行费的降低，或者说 \(\lambda_1\) 的正值。）设 \(\lambda^1\) 为（唯一的）解

```
U'(\lambda) = \delta_0^2 + G_2(0) ,
```

并注意到 \(\lambda^1 > \lambda^0\)。假设 \(\lambda^1 < \bar{\lambda}\)。那么设施 1 选择 \(\lambda_1 = \lambda > \lambda^1\) 是次优的，因为对于任何这样的选择，\(\lambda_2 = 0\)，且 \(\lambda U'(\lambda) - G_1(\lambda_1)\) 在 \(\lambda \in (0, \bar{\lambda}]\) 上严格递减。因此，不失一般性，假设 \(\lambda_1 = \lambda^1\)（其中 \(\lambda_2 = 0\)）最大化了上述问题中的目标函数。（如果不是，则 \(\lambda^1\) 提供了 \(\lambda\) 新值的上界，后续证明仍然适用，*作必要修改后*。）我们有

```
U'(\lambda^1) = \delta_1^1 + G_1(\lambda^1) = \delta_0^2 + G_2(0) .
```

因此，\(\lambda_1 = \lambda^1\) 和 \(\lambda_2 = 0\)（其中 \(\lambda = \lambda_1 + \lambda_2\)）构成了对应于给定通行费对 \((\delta_1^1, \delta_0^2)\) 的个体最优均衡分配。设 \(\eta_1 := G_1(\lambda^1) - G_1(0)\) 和 \(\epsilon_1 := \lambda^1 - \lambda^0\)。至此完成迭代 k=1。

对于迭代 \(k=2\)，设施 1 和设施 2 的角色互换。设施 2 的问题形式如下

```
\(\max_{(\lambda_1, \lambda_2, \lambda)} \quad \lambda_2(U'(\lambda) - G_2(\lambda_2))\)
\(\text{s.t.} \quad U'(\lambda) \le \delta_1^1 + G_1(\lambda_1) ,\)
\(\quad \quad U'(\lambda) = \delta_1^1 + G_1(\lambda_1) \text{ , if } \lambda_1 > 0 ,\)
\(\quad \quad \lambda_1 + \lambda_2 = \lambda ,\)
\(\quad \quad \lambda_1 \ge 0 , \lambda_2 \ge 0 ,\)
```

其中 \(\delta_2 = U'(\lambda) - G_2(\lambda_2)\)，且 \(\delta_1^1\) 固定为 \(\delta_1^1 = U'(\lambda^1) - G_1(\lambda^1)\)。设 \(\lambda^2\) 为（唯一的）解

```
\(U'(\lambda) = \delta_1^1 + G_1(0) ,\)
```

并注意到 \(\lambda^2 > \lambda^1\)。假设 \(\lambda^2 < \bar{\lambda}\)。同样，设施 2 选择 \(\lambda_2 = \lambda > \lambda^2\) 是次优的，因为对于任何这样的选择，\(\lambda_1 = 0\)，且 \(\lambda(U'(\lambda) - G_2(\lambda))\) 在 \(\lambda \in (0, \bar{\lambda})\) 上严格递减。因此，不失一般性，假设 \(\lambda_2 = \lambda^2\)（其中 \(\lambda_1 = 0\)）最大化了上述问题中的目标函数。我们有

```
\(U'(\lambda^2) = \delta_1^1 + G_1(0) = \delta_2^2 + G_2(\lambda^2) ,\)
```

因此，\(\lambda_1 = 0\) 和 \(\lambda_2 = \lambda^2\)（其中 \(\lambda = \lambda_1 + \lambda_2 = \lambda^2\)）构成了对应于给定通行费对 \((\delta_1^1, \delta_2^2)\) 的个体最优均衡分配。设 \(\eta_2 := G_2(\lambda^2) - G_2(0)\) 和 \(\epsilon_2 := \lambda^2 - \lambda^1\)。至此完成迭代 \(k=2\)。

此过程重复进行，直到达到迭代 \(n\)。图 6.4 说明了 \(n=4\) 时算法的迭代过程。

现在假设 \(n\) 是给定的正整数。上述分析表明，如果 \(\lambda^n \in (0, \bar{\lambda}]\)，则序列离散时间动态算法从 \(\lambda^0\) 开始在 \(n\) 步内达到 \(\lambda^n\)，前提是 \(\lambda^0 = \lambda^n - \sum_{k=1}^n \epsilon_k > 0\)。因此，我们需要检查对于给定的 \(n\) 是否 \(\sum_{k=1}^n \epsilon_k < \lambda^n\)。为此，设

```
\(s_k := \frac{U'(\lambda^{k-1}) - U'(\lambda^k)}{\lambda^k - \lambda^{k-1}} ,\)
```

并注意到

```
\(\epsilon_k := \frac{\eta_k}{s_k} \le \frac{G(\lambda^{k-1}) - G(0)}{s_k} ,\)
```

\(k = 1, ..., n\)，其中 \(G(\lambda) := \max \{G_1(\lambda), G_2(\lambda)\}, \lambda \ge 0\)。考虑特定的 \(k, 1 \le k \le n\)。根据均值定理可得

```
\(s_k = -U''(\tilde{\lambda}) ,\)
```

对于某个 \(\tilde{\lambda} \in [\lambda^{k-1}, \lambda^k]\)。但是，根据 \(\lambda U''(\lambda)\) 在 \(\lambda \in (0, \bar{\lambda}]\) 上严格递减的假设，可得

```
\(-U''(\tilde{\lambda}) > U'(\tilde{\lambda})/\tilde{\lambda} \ge U'(\lambda^k)/\lambda^k .\)
```

