

![](img/704c4163085b3594b6cf3b05535f948a_300_0.png)

图 7.2 布雷斯悖论的第二个示例网络

\(\pi \le G_3(\nu_3) + G_4(\nu_4) = 1 + \nu_4 = 1 + \lambda, \quad \pi = G_1(\nu_1) + G_5(\nu_5) + G_4(\nu_4) = \nu_1 + 0 + \nu_4 = \lambda + 0 + \lambda = 2\lambda.\)

当且仅当 \(0 \le \lambda \le 1\) 时，这些条件成立。

### 情况 2：\(1 \le \lambda \le 2\)

此情况下的个体最优分配为 \(\lambda_1 = \lambda_2 = \lambda - 1, \lambda_3 = 2 - \lambda\)，平均成本 \(\bar{\pi}(\lambda) = 2\)。要了解这一点，请注意

- \(\nu_1 = \lambda_1 + \lambda_3 = 1,\)
- \(\nu_2 = \lambda_1 = \lambda - 1,\)
- \(\nu_3 = \lambda_2 = \lambda - 1,\)
- \(\nu_4 = \lambda_2 + \lambda_3 = 1,\)
- \(\nu_5 = \lambda_3 = 2 - \lambda.\)

该分配为个体最优所需的必要且充分条件如下所示已得到满足：

\(\pi = G_1(\nu_1) + G_2(\nu_2) = \nu_1 + 1 = 1 + 1 = 2,\)
\(\pi = G_3(\nu_3) + G_4(\nu_4) = 1 + \nu_4 = 1 + 1 = 2,\)
\(\pi = G_1(\nu_1) + G_5(\nu_5) + G_4(\nu_4) = \nu_1 + 0 + \nu_4 = 1 + 0 + 1 = 2.\)

### 情况 3：\(\lambda \ge 2\)

此情况下的个体最优分配为 \(\lambda_1 = \lambda_2 = \lambda/2, \lambda_3 = 0\)。平均成本为 \(\bar{\pi}(\lambda) = \lambda/2 + 1\)。（请注意，此分配与没有链路 5 的网络的个体最优分配一致。）要了解这一点，请注意，该分配为个体最优所需的必要且充分条件为：

```
\pi = G_1(\nu_1) + G_2(\nu_2) = \nu_1 + 1 = \lambda/2 + 1 ,
\pi = G_3(\nu_3) + G_4(\nu_4) = 1 + \nu_4 = \lambda/2 + 1 ,
\pi \le G_1(\nu_1) + G_5(\nu_5) + G_4(\nu_4) = \nu_1 + 0 + \nu_4 = \lambda/2 + 0 + \lambda/2 = \lambda .
```

当且仅当 \(\lambda \ge 2\) 时，这些条件成立。

现在让我们比较包含链路 5 的网络中个体最优分配的平均成本 \(\bar{\pi}(\lambda)\) 与原始网络中个体最优分配的平均成本 \(\pi(\lambda)\)。我们看到

```
\bar{\pi}(\lambda) < \pi(\lambda) , \text{for } 0 \le \lambda < 2/3 ,
\bar{\pi}(\lambda) = \pi(\lambda) , \text{for } \lambda = 2/3 ,
\bar{\pi}(\lambda) > \pi(\lambda) , \text{for } 2/3 < \lambda < 2 ,
\bar{\pi}(\lambda) = \pi(\lambda) , \text{for } \lambda \ge 2 .
```

特别是，对于 \(2/3 < \lambda < 2\)，包含链路 5 的平均成本超过原始网络的平均成本，最大百分比差异（以及最大百分比差异）出现在 \(\lambda = 1\) 处，此时 \(\pi(\lambda) = 3/2\) 且 \(\bar{\pi}(\lambda) = 2\)（相差 33 1/3 %）。

因此，正如所承诺的，我们给出了一个示例：向网络添加一条零成本链路会导致每个用户在个体最优分配下遍历网络的总成本严格增加。‡ 如上所述，因此该示例是对（直觉上）断言的反例，即在任何链路（设施）上增加成本不能降低每个用户在个体最优分配下遍历网络的平均成本。（回想一下，在由单个设施或并行设施组成的系统的特殊情况下，该断言是成立的。）

新网络的社会最优分配如何？特别是，其边际成本是否超过个体最优分配的平均成本？

社会最优分配现在也取决于 \(\lambda\)，我们考虑三种情况。

### 情况 1：\(0 \le \lambda \le 1/2\)

此情况下的社会最优分配将所有 \(\lambda\) 单位的流量分配给路由 3，即 \(\lambda_1 = \lambda_2 = 0\)，\(\lambda_3 = \lambda\)。边际成本为 \(\bar{\alpha}(\lambda) = 2\lambda + 0 + 2\lambda = 4\lambda\)。要了解这一点，请注意，该分配为社会最优所需的必要且充分条件为：

```
\alpha \le 2\nu_1 + 1 = 2\lambda + 1 ,
\alpha \le 1 + 2\nu_4 = 1 + 2\lambda ,
\alpha = 2\nu_1 + 0 + 2\nu_4 = 2\lambda + 0 + 2\lambda = 4\lambda .
```

‡ 布雷斯的原始示例略有不同，且更复杂。我们的示例取自 Correa et al. [45]。

当且仅当 \(0 \le \lambda \le 1/2\) 时，这些条件成立。

### 情况 2：\(1/2 \le \lambda \le 1\)

此情况下的社会最优分配为 \(\lambda_1 = \lambda_2 = \lambda - 1/2, \lambda_3 = 1 - \lambda\)，边际成本 \(\tilde{\alpha}(\lambda) = 2\)。要了解这一点，请注意

```
\nu_1 = \lambda_1 + \lambda_3 = 1/2 ,
\nu_2 = \lambda_1 = \lambda - 1/2 ,
\nu_3 = \lambda_2 = \lambda - 1/2 ,
\nu_4 = \lambda_2 + \lambda_3 = 1/2 ,
\nu_5 = \lambda_3 = 1 - \lambda .
```

该分配为个体最优所需的必要且充分条件如下所示已得到满足：

```
\alpha = 2\nu_1 + 1 = 1 + 1 = 2 ,
\alpha = 1 + 2\nu_4 = 1 + 1 = 2 ,
\alpha = 2\nu_1 + 0 + 2\nu_4 = 1 + 0 + 1 = 2 .
```

### 情况 3：\(\lambda \ge 1\)

此情况下的社会最优分配为：\(\lambda_1 = \lambda_2 = \lambda/2, \lambda_3 = 0\)。边际成本为 \(\tilde{\alpha}(\lambda) = \lambda + 1\)。（请注意，此分配与没有链路 5 的网络的个体最优分配一致。）要了解这一点，请注意，该分配为个体最优所需的必要且充分条件为：

```
\alpha = 2\nu_1 + 1 = \lambda + 1 ,
\alpha = 1 + 2\nu_4 = 1 + \lambda ,
\alpha \le 2\nu_1 + 0 + 2\nu_4 = \lambda + 0 + \lambda = 2\lambda .
```

当且仅当 \(\lambda \ge 1\) 时，这些条件成立。

现在让我们比较包含链路 5 的网络中社会最优分配的边际成本 \(\tilde{\alpha}(\lambda)\) 与原始网络中社会最优分配的边际成本 \(\alpha(\lambda)\)。我们看到

```
\tilde{\alpha}(\lambda) < \alpha(\lambda) , \text{ for } 0 \le \lambda < 1/3 ,
\tilde{\alpha}(\lambda) = \alpha(\lambda) , \text{ for } \lambda = 1/3 ,
\tilde{\alpha}(\lambda) > \alpha(\lambda) , \text{ for } 1/3 < \lambda < 1 ,
\tilde{\alpha}(\lambda) = \alpha(\lambda) , \text{ for } \lambda \ge 1 .
```

特别是，对于 \(1/3 < \lambda < 1\)，包含链路 5 的边际成本超过原始网络的边际成本，最大差异（以及最大百分比差异）出现在 \(\lambda = 1/2\) 处，此时 \(\alpha(\lambda) = 3/2\) 且 \(\tilde{\alpha}(\lambda) = 2\)（相差 33 1/3 %）。

因此，我们给出了一个示例：向网络添加一条零成本链路会导致每个用户在社会最优分配下遍历网络的边际成本严格增加。这一结果与个体最优流量分配的结果相似，同样违反直觉。也就是说，我们给出了对（直觉上）断言的反例，即在任何链路（设施）上增加边际成本不能降低每个用户在社会最优分配下遍历网络的边际成本。（回想一下，在由单个设施或并行设施组成的系统的特殊情况下，该断言是成立的，就像个体最优分配一样。参见第 2 章和第 6 章。）

## 7.4.2 对可变速率模型中最优到达率的影响

这种令人惊讶的行为对具有可变总到达率 \(\lambda\) 和凹效用函数 \(U(\lambda)\) 的问题有影响。回想一下，对于这个问题，个体最优到达率 \(\lambda^*\) 满足方程

```
\(U'(\lambda) = \pi ,\)
```

其中 \(\pi\) 是入场的全价。对于原始网络，\(\pi = \pi(\lambda)\)，而对于添加了链路 5 的网络，\(\pi = \tilde{\pi}(\lambda)\)。现在假设两个方程

```
\(U'(\lambda) = \pi(\lambda) ,\)
```

和

```
\(U'(\lambda) = \tilde{\pi}(\lambda) ,\)
```

的解都出现在区间 \((2/3, 2)\) 中，在此区间内 \(\tilde{\pi}(\lambda) > \pi(\lambda)\)。分别称这些解为 \(\lambda^*\) 和 \(\tilde{\lambda}^*\)。那么，由于 \(U'(\cdot)\) 是非递增的，且 \(\pi(\lambda)\) 和 \(\tilde{\pi}(\lambda)\) 都是递增的，可得

```
\(\lambda^* > \tilde{\lambda}^* .\)
```

也就是说，当向网络添加零成本链路 5 时，个体最优到达率会下降：向网络增加容量实际上会导致在个体最优流量分配下获得系统服务的客户减少。

现在考虑社会最优到达率 \(\lambda^*\)，它满足方程

```
\(U'(\lambda) = \alpha ,\)
```

其中 \(\alpha\) 是入场的边际成本。对于原始网络，\(\alpha = \alpha(\lambda)\)，而对于添加了链路 5 的网络，\(\alpha = \tilde{\alpha}(\lambda)\)。现在假设两个方程

```
\(U'(\lambda) = \alpha(\lambda) ,\)
```

和

```
\(U'(\lambda) = \tilde{\alpha}(\lambda) ,\)
```

的解都出现在区间 \((1/3, 1)\) 中，在此区间内 \(\tilde{\alpha}(\lambda) > \alpha(\lambda)\)。称这些解为 \(\lambda^*\)

