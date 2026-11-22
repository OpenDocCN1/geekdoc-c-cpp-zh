

流量导向一个设施（*设施主导*）。由于该属性对总到达率 \(\lambda\) 的任何固定值都成立，因此无论 \(U(\lambda)\) 是凹的还是非递减的，该属性都成立。

## 6.3.3.4 合作设施：重尾回报

与固定服务率的模型一样，我们关心在合作多设施环境中，当 \(\lambda \to 0\) 时 \(U'(\lambda) \to \infty\) 会发生什么。再次，我们期望设施运营商能够通过选择任意小的到达率（等价地，收取任意大的过路费）来获得任意大的利润。但我们也想知道，当 \(\lambda \to 0\) 时，每个设施的到达率和服务率如何变化。

我们将发现，使用到达率 \(\lambda_j\) 和服务率 \(\mu_j\)（\(j \in J\)）作为决策变量的设施优化问题公式很方便：

\[
\begin{aligned}
\max_{(\lambda, \mu_j: j \in J)} \quad & U'(\lambda) - \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j)) \\
\text{s.t.} \quad & \sum_{j \in J} \lambda_j = \lambda, \\
& 0 \le \lambda_j < \mu_j, \quad j \in J.
\end{aligned}
\]

现在考虑一个固定的任意 \(\lambda\)。由于 \(\lambda U'(\lambda)\) 是固定的，与该 \(\lambda\) 值对应的最优 \(\lambda_j, j \in J\) 将求解以下最小化问题：

\[
\begin{aligned}
\min_{(\lambda_j, \mu_j: j \in J)} \quad & \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j)) \\
\text{s.t.} \quad & \sum_{j \in J} \lambda_j = \lambda, \\
& 0 \le \lambda_j < \mu_j, \quad j \in J.
\end{aligned} \tag{6.91}
\]

同样，我们请读者参考第 6.3.2.2 节，其中我们表明（参见定理 6.14），如果假设 1 和 2 成立，那么到达率和服务率的最优分配会将所有流量分配给一个设施（*设施主导*）。特别是，对于所有足够小的 \(\lambda\)，同一个设施将接收所有流量。不失一般性，假设它是设施 1。因此，当 \(\lambda U'(\lambda) \to \infty\) 时，合作设施运营商可以通过将所有流量导向设施 1 并收取任意大的过路费来获得任意大的利润，符合上述结果。

本论证中使用的设施主导属性对所有到达率 \(\lambda\) 的值都成立，但它需要假设 1 和 2。如果我们只关心足够小的 \(\lambda\) 的设施主导，结果表明，我们可以在弱假设下建立这一结果，遵循与第 5 章第 5.5.2.3 节中使用的方法类似的方法。

### 假设 3

对于所有 \(j \in J\)，服务成本 \(c_j(\mu_j)\) 满足以下渐近条件：

\[
\liminf_{\mu_j \to \infty} \frac{c_j(\mu_j)}{\mu_j} > 0 . \tag{6.92}
\]

正如我们在第 5 章第 5.5.2.3 节中观察到的，假设 3 表示 \(c_j(\mu_j)\) 渐近地至少线性增长。

### 定理 6.16

假设假设 3 成立。那么存在 \(\lambda_0 > 0\)，使得对于 \(0 \le \lambda \le \lambda_0\)，由 (6.91) 给出的固定总到达率 \(\lambda\) 的问题的最优到达率和服务率表现出设施主导。也就是说，对于每个设施 \(j \in J\)，\(\lambda_j = \lambda, \mu_j = \mu_j(\lambda)\)，其中 \(\lambda_k = \mu_k = 0, k \neq j\)。

### 证明

为了求解问题 (6.91)，只需求解以下拉格朗日问题，其中拉格朗日乘数 \(\alpha\) 被选择使得 \(\sum_{j \in J} \lambda_j(\alpha) = \lambda\)：

\[
\begin{aligned}
\min_{(\lambda, \mu), j \in J} \quad & \sum_{j \in J} (\lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j) - \alpha \lambda_j) \\
\text{s.t.} \quad & 0 \le \lambda_j < \mu_j, \quad j \in J.
\end{aligned} \tag{6.93}
\]

（这里，\(\lambda_j(\alpha), \mu_j(\alpha), j \in J\)，表示作为参数 \(\alpha\) 的函数的拉格朗日问题 (6.93) 的最优到达率和服务率。）该问题的目标函数是可分的，因此可以分别为每个设施 \(j \in J\) 求解。特定设施 \(j\) 的问题可以写成

\[
\begin{aligned}
\max_{(\lambda, \mu_j)} \quad & \alpha \lambda_j - \lambda_j G_j(\lambda_j, \mu_j) - c_j(\mu_j) \\
\text{s.t.} \quad & 0 \le \lambda_j < \mu_j .
\end{aligned}
\]

请注意，该问题的最优到达率 \(\lambda_j(\alpha)\) 在 \(\alpha\) 中是非递减的。

我们在第 5 章第 5.5.2.3 节中分析了这个问题。从假设 3 和定理 5.9 可以得出，存在 \(\alpha_{0j} > 0\)，使得对于 \(0 \le \alpha \le \alpha_{0j}\)，该问题的社会最优到达率和服务率为 \(\lambda_j = 0\) 和 \(\mu_j = 0\)。现在让我们对设施进行排序，使得

\[
\alpha_{01} < \alpha_{02} < \dots < \alpha_{0n}.
\]

（为简单起见，我们假设严格不等式。允许等式所需的修改是简单直接的，我们留给读者。）那么，对于 \(\alpha_{01} < \alpha \le \alpha_{02}\)，拉格朗日问题 (6.93) 的最优解为

\[
\lambda_1 = \lambda_1(\alpha) > 0 \ , \quad \mu_1 = \mu_1(\alpha) > 0 \ ; \qquad \lambda_k = 0 \ , \quad \mu_k = 0, \ k \neq 1 \ .
\]

由于 \(\lambda_j(\alpha)\) 在 \(\alpha\) 中是非递减的，因此存在 \(\lambda_0 > 0\)，使得对于 \(0 \le \lambda \le \lambda_0\)，使得 \(\sum_{j \in J} \lambda_j(\alpha) = \lambda\) 的 \(\alpha\) 值位于 \((\alpha_{01}, \alpha_{02}]\) 中。因此，对于 \(0 \le \lambda \le \lambda_0\)，该问题的最优解具有 \(\lambda_1 = \lambda, \mu_1 = \mu_1(\lambda)\)，其中 \(\lambda_k = \mu_k = 0, k \neq 1\)。

作为该定理的推论，我们有

### 推论 6.17

假设假设 3 成立且 \(\lambda U'(\lambda) \to \infty\) 当 \(\lambda \to 0\)。那么合作设施最优解的目标函数在 \(\lambda \to 0\) 时无界。最优解包括将总到达率 \(\lambda\) 分配给设施 1（即 \(\alpha_{0j}\) 最小的设施 \(j\)），也就是设置 \(\lambda_1 = \lambda\) 和 \(\mu_1 = \mu_1(\lambda)\)，然后令 \(\lambda \to 0\)。

## 6.3.3.5 竞争设施

假设现在每个设施都有一个运营商，他设置该设施的服务率和过路费，其目标是最大化该设施的总利润，

\[
\lambda_j \delta_j - c_j(\mu_j) ,
\]

也就是说，使用该设施的客户支付的过路费收入减去服务成本。

像往常一样，假设到达的客户是个体优化者，任何特定的服务率 \(\mu_j\) 和过路费 \(\delta_j, j \in J\) 的值集合都会导致满足平衡条件的到达率 \(\lambda_j\)，

\[
U'(\lambda) \le \delta_j + G_j(\lambda_j, \mu_j), \lambda_j \ge 0, j \in J,
\]
\[
U'(\lambda) = \delta_j + G_j(\lambda_j, \mu_j) , \text{, if } \lambda_j > 0, j \in J,
\]
\[
\sum_{j \in J} \lambda_j = \lambda .
\]

每个（竞争的）收益最大化设施运营商都寻求在其设施上找到最大化其利润的过路费和服务率值，以上述平衡条件为约束。我们寻求过路费的纳什均衡解，即一组 \((\mu_j, \delta_j), j \in J\) 的值，使得在每个设施 \(j\) 上，对 \((\mu_j, \delta_j)\) 在该设施上最大化利润 \(\lambda_j \delta_j - c_j(\mu_j)\)，假设 \((\mu_k, \delta_k), k \neq j\) 不变。换句话说，没有设施运营商可以通过单方面更改其服务率或过路费的值而获益（即，在其设施上实现更大的收入）。

因此，服务率和过路费的集合 \((\mu_k, \delta_k), k \in J\)，相对于该设施满足纳什均衡特征，如果对 \((\mu_j, \delta_j)\) 在以下问题中取得最大值：

\[
\begin{aligned}
(\pi, \lambda, \mu_j, \delta_j, k \in J) \quad & \max \lambda_j \delta_j - c_j(\mu_j) \\
(\mathbf{F}_j) \quad & \text{s.t.} \\
& \pi \le \delta_k + G_k(\lambda_k, \mu_k), k \in J, \\
& \pi = \delta_k + G_k(\lambda_k, \mu_k) , \text{, if } \lambda_k > 0, k \in J, \\
& \sum_{k \in J} \lambda_k = \lambda, \\
& U'(\lambda) = \pi, \\
& 0 \le \lambda_k \le \mu_k, k \in J,
\end{aligned}
\]

其中 \(\mu_k, \delta_k, k \neq j\) 固定。

