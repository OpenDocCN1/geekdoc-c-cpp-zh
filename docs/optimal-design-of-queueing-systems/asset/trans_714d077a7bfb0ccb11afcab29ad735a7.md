

定理 7.7 对于足够小的 \(\lambda > 0\)，合作设施最优到达率分配为

\(\lambda_1 = \lambda ; \lambda_r = 0 , r \neq 1 .\)

此外，该分配可以通过在任一设施 \(j \in J\) 上收取通行费 \(\delta_j = U'(\lambda) - \bar{G}_j(\lambda)\)，而在其他各设施上收取零通行费来实现。

证明 只需证明该分配在足够小的 \(\lambda\) 时满足上述 \(KKT\) 条件。对于该特定分配，当满足

\(\alpha = \bar{G}_1(\lambda) + \lambda \bar{G}'_1(\lambda) ,\)

\(\alpha < \bar{G}_r(0) , r \neq 1\)

时，这些条件成立。

由于 \(\bar{G}_1(\lambda) + \lambda \bar{G}'_1(\lambda)\) 是 \(\lambda\) 的连续函数，对于足够小的 \(\lambda\)，有

\(\alpha = \bar{G}_1(\lambda) + \lambda \bar{G}'_1(\lambda) < \bar{G}_r(0) , r \neq 1 ,\)

因此 \(KKT\) 条件得到满足。\(\blacksquare\)

作为该定理的推论，有

**推论 7.8** 假设当 \(\lambda \to 0\) 时 \(U''(\lambda) \to \infty\)。那么，当 \(\lambda \to 0\) 时，合作设施最优解的目标函数无界。最优解包括将总到达率 \(\lambda\) 分配给路由 1（即无流量总等待成本 \(\bar{G}_r(0)\) 最小的路由 \(r\)），然后令 \(\lambda \to 0\)。

## 7.5.2 竞争设施

假设现在每个设施都有一个独立的运营商，该运营商设定该设施的通行费，其目标是最大化该设施的总利润。同样假设设施运营成本固定，因此最大化设施 \(j\) 的利润等同于最大化其收入，

\(\nu_j \delta_j ,\)

即由使用该设施的客户支付的通行费所得。

假设（如常规）到达的客户是个体优化者，任何特定的通行费取值集合 \(\delta_j, j \in J\) 都会导致路由到达率 \(\lambda_r, r \in R\) 和设施流量 \(\nu_j, j \in J\)，这些取值满足均衡条件 (7.2)-(7.5)。每个（竞争的）收益最大化设施运营商都寻求在其设施上找到一个通行费取值，以最大化其收入，并将均衡条件作为约束。我们寻求通行费的纳什均衡解，即一组 \(\delta_j, j \in J\) 的取值，使得在每个设施 \(j\) 上，\(\delta_j\) 在该设施上最大化收入 \(\nu_j \delta_j\)，并假设 \(\delta_k, k \neq j\) 不变。换句话说，没有设施运营商能够通过单方面改变其通行费取值而获益（即在其设施上获得更大收入）。

聚焦于特定设施 $j$，通行费集合 $\{\delta_k, k \in J\}$ 如果满足以下条件，则相对于该设施满足纳什均衡特征：$\delta_j$ 最大化 \(\nu_j \delta_j\)，并将上述 i.o. 均衡条件作为约束（其中 \(\delta_k, k \neq j\) 固定）。也就是说，\(\delta_j\) 在以下问题中取得最大值：

$$
\begin{aligned}
\max_{\{\pi, \lambda, \delta_r, r \in R, \nu_k, k \in J\}} & \quad \nu_j \delta_j \\
(\mathbf{F}_j) \quad \text{s.t.} \quad & \lambda_r \left( \sum_{k: k \in r} (\delta_k + G_k(\nu_k)) - \pi \right) = 0, \quad r \in R, \\
& \sum_{k: k \in r} (\delta_k + G_k(\nu_k)) \geq \pi, \quad r \in R, \\
& \sum_{r: k \in r} \lambda_r = \nu_k, \quad k \in J, \\
& \sum_{r \in R} \lambda_r = \lambda, \\
& U'(\lambda) = \pi, \\
& \lambda_r \geq 0, \quad r \in R.
\end{aligned}
$$

其中 \(\delta_k, k \neq j\) 固定。与其继续分析此问题的一般形式，不如仅考虑一个特例，以说明一般网络中某些在并行设施情况下不存在的特性。

### 7.5.2.1 竞争设施：串列队列

单类网络的一个有趣特例是只有一条路由，且该路由包含所有设施 \(j \in J\)。尽管我们的网络模型不区分路由上设施的顺序，我们将此称为串列队列的情况。同样，为保持阐述简单，我们假设到达率 \(\lambda\) 为正。

在总到达率 \(\lambda\) 可变且效用函数为 \(U(\lambda)\) 的情况下，设施 \(j\) 的优化问题可写为：

$$
\begin{aligned}
\max_{\{\delta, \lambda\}} & \quad \lambda \delta_j \\
(\mathbf{F}_j) \quad \text{s.t.} \quad & U'(\lambda) = \sum_{k \in J} (\delta_k + G_k(\lambda)), \\
& \lambda \geq 0,
\end{aligned}
$$

其中 \(\delta_k, k \neq j\) 固定。通行费集合 \(\{\delta_k, k \in J\}\) 构成竞争设施运营商的纳什均衡，当且仅当它们连同总到达率同时满足所有 \(j \in J\) 的优化问题 \((\mathbf{F}_j)\)。

对于每个 \(j \in J\) 且给定 \(\delta_k, k \neq j\)，定义

$$
\bar{G}_j(\lambda) := G_j(\lambda) + \sum_{k \neq j} (\delta_k + G_k(\lambda)) .
$$

则问题 (F_j) 可等价地写为

max_{\{\lambda \ge 0\}} U'(\lambda) - \lambda \tilde{G}_j(\lambda)

其中 \(\delta_k, k \neq j\) 固定且 \(\delta_j = U'(\lambda) - \tilde{G}_j(\lambda)\)。该问题与单个设施的设施优化问题形式相同（参见第2章第2.1.3节）。对于该问题，\(\lambda > 0\) 最优的 KKT 条件为

\(U'(\lambda) + \lambda U''(\lambda) = \tilde{G}_j(\lambda) + \lambda \tilde{G}'_j(\lambda)\)

为了使 \(\lambda\) 和 \(\delta_j, j \in J\) 构成竞争设施运营商的纳什均衡，该条件必须对所有设施 \(j \in J\) 同时成立。特别是，该方程右边必须等于某个与 \(j\) 无关的常数 \(\alpha\)。这意味着

\(\alpha = \sum_{k \neq j} \delta_k + \sum_{k \in J} (G_k(\lambda) + \lambda G'_k(\lambda)), j \in J\)

因此 \(\sum_{k \neq j} \delta_k\) 也必须与 \(j\) 无关。只有当所有设施 \(k \in J\) 的设施通行费 \(\delta_k\) 相同时，这才可能成立。

令 \(\xi := \sum_{k \in J} \delta_k\)，则每个 \(\delta_k = \xi/n\)，其中 \(n\) 为设施总数。因此，串列队列的竞争设施优化问题可以先求解单设施问题，

max_{\{\lambda \ge 0\}} U'(\lambda) - \lambda \tilde{G}(\lambda)

其中 \(\tilde{G}(\lambda) := \sum_{k \in J} G_k(\lambda)\)，然后设定 \(\xi = U'(\lambda) - \tilde{G}(\lambda)\) 和 \(\delta_k = \xi/n, k \in J\)。由此可见，在这种情况下，竞争设施最优解也是合作问题的最优解。（逆命题不成立，因为任何满足 \(\sum_{k \in J} \delta_k = \xi\) 的设施通行费集合 \(\delta_k, k \in J\) 对合作问题都是最优的。）

## 7.6 尾注

## 第 6.1.2.1 节

关于单类网络中最优到达率和路由的早期研究大多由道路交通流理论的研究人员完成。Wardrop [196] 指出了在此背景下社会优化与个体优化的区别。确实，在道路交通流理论中，个体最优的流量分配（交通分配）通常被称为 Wardrop 均衡。一本有影响力的早期参考文献是 Beckmann, McGuire 和 Winsten [17] 的著作。Dafermos 及其同事在一系列以 [50] 开头的论文中开发了社会最优和个体最优流量分配的数值计算算法。有关道路交通网络数学理论的全面论述，参见 Sheffi [178]。电信领域的研究人员认识到，网络中流量分配的一般模型也可应用于通信网络。Bertsekas 和 Gallager [20] 是该领域早期研究的一本优秀全面参考书。有关更近期的参考文献，强调定价，参见 Courcoubetis 和 Weber [44]。有关电信领域博弈模型的全面调查，参见 Altman 等人 [6]。

## 第 7.4.1 节

Braess 的原始论文（德语）是 [28]。关于 Braess 悖论及其影响的英文讨论，参见，例如，Murchland [149]、Frank [67]、Dafermos 和 Nagourney [49] 以及 Cohen 和 Kelly [40]。第 7.4.1 节中的示例网络基于 Correa 等人 [41] 提出的网络。

第 7.4.3 节中的示例表明，社会最优分配的边际成本可能小于个体最优分配的平均成本，据我所知，这是新的。

## 第 7.4.5 节

最早找到个体最优分配与社会最优分配成本差异的界限（且与网络拓扑无关，并且显然最早提出“价格无政府状态”这一术语）的论文由 Roughgarden 和 Tardos 撰写（参见，例如，[163]、[166]、[164]、[165]）。利用变分不等式 (7.28) 推导价格无政府状态不等式 (7.29) 的简单方法取自 Correa 等人 [41]。关于在交通网络分析中使用变分不等式的优秀参考文献是 Nagourney [150]。

Stidham [190] 将并行排队设施的分析扩展到排队网络，并将个体最优成本与社会最优成本之比的重交通行为与 Roughgarden 和 Tardos 的价格无政府状态方法推导的界限进行了比较。

### 第 7.5.2.1 节

Veltman 和 Hassin [195] 考虑了本节讨论模型的一个变体。他们使用“互补产品”这一术语来描述其模型，反映了这样一种性质：一个设施价格的上升往往会减少而非增加另一个设施的需求。

