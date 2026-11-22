

当然，同样的观察也适用于设施 2 的优化问题，其中 \(\delta_1\) 固定，*mutatis mutandis*。（请注意，即使每个优化问题都有唯一解，仍可能存在多个纳什均衡。）

从动态角度来看竞争性设施优化问题具有启发性。鉴于设施 2 收取的通行费为 \(\delta_2\)，设施 1 的“最佳回应”是选择通行费 \(\delta_1\) 和相应的到达率 \(\lambda_1\) 以最大化其收入。这可以通过求解问题 (6.49) 以获得最优 \(\lambda_1\)，然后令 \(\delta_1\) 等于 \(\lambda_1(G'_1(\lambda_1) + G'_2(\lambda - \lambda_1))\) 来实现。然后，设施 2 对此 \(\delta_1\) 值的最佳回应是通过求解对称优化问题得到 \(\lambda_2\)，并令 \(\delta_2\) 等于 \(\lambda_2(G'_2(\lambda_2) + G'_1(\lambda - \lambda_2))\)。如果得到的 \(\delta_2\) 值等于起始值，则 \((\delta_1, \delta_2)\) 构成竞争性设施优化问题的纳什均衡。如果不相等，原则上可以将此过程作为离散时间动态系统算法的基础，沿第 3 章讨论的思路，分析其收敛性。我们将此作为练习留给读者。

## 示例：具有线性等待成本的 M/M/1 设施。

假设两个设施均为稳态运行的 M/M/1 排队系统，且具有线性等待成本函数：

\(G_j(\lambda_j) = \frac{h_j}{\mu_j - \lambda_j}, \quad j=1,2.\)

我们假设 \(\mu_j > \lambda, j=1,2\)，因此将所有流量分配给任一设施是可行的。首先，我们表明在这种情况下，转换后的替代效用函数 \(\tilde{U}_j(\lambda_j) = \lambda_j U'_j(\lambda_j)\) 是单调递增且凹的，因此每个设施的“最佳回应”最优性条件存在唯一解。仅需考虑设施 1。我们有

\(U'_1(\lambda_1) = \delta_2 + G_2(\lambda - \lambda_1)\)
\(= \delta_2 + \frac{h_2}{\mu_2 - \lambda + \lambda_1},\)

因此

\(\tilde{U}'_1(\lambda_1) = U'_1(\lambda_1) + \lambda_1 U''_1(\lambda_1)\)
\(= \delta_2 + \frac{h_2}{\mu_2 - \lambda + \lambda_1} - \frac{\lambda_1 h_2}{(\mu_2 - \lambda + \lambda_1)^2}\)
\(= \delta_2 + \frac{h_2(\mu_2 - \lambda)}{(\mu_2 - \lambda + \lambda_1)^2} \ge 0.\)

因此 \(\tilde{U}_1(\cdot)\) 是单调递增的。而且，

\[
\begin{aligned}
\tilde{U}''_1(\lambda_1) &= 2U''_1(\lambda_1) + \lambda_1 U'''_1(\lambda_1) \\
&= \frac{-2h_2}{(\mu_2 - \lambda + \lambda_1)^2} + \frac{2h_2 \lambda_1}{(\mu_2 - \lambda + \lambda_1)^3} \\
&= \frac{-2h_2(\mu_2 - \lambda)}{(\mu_2 - \lambda + \lambda_1)^2} \le 0 .
\end{aligned}
\]

因此 \(\tilde{U}_1(\cdot)\) 是凹的。因此，设施 1 对设施 2 的通行费 \(\delta_2\) 的最佳回应是一阶最优性条件的唯一解，在此情况下该条件简化为：

\(\frac{h_1}{(\mu_1 - \lambda_1)^2} - \frac{h_2}{(\mu_2 - \lambda + \lambda_1)^2} = \delta_2 .\)

对称地，设施 2 对设施 1 的通行费 \(\delta_1\) 的最佳回应也同样成立，*mutatis mutandis*。

现在考虑条件 (6.48)，为了使 \((\lambda_1, \lambda_2)\) 成为竞争性设施优化问题的纳什均衡，必须满足该条件。该条件可以重写为对称形式（受 \(\lambda_1 + \lambda_2 = \lambda\) 限制）：

\(G_1(\lambda_1) + (\lambda_1 - \lambda_2)G'_1(\lambda_1) = G_2(\lambda_2) + (\lambda_2 - \lambda_1)G'_2(\lambda_2)\)

对于本示例，该方程变为：

\(\frac{h_1}{\mu_1 - \lambda_1} + \frac{(\lambda_1 - \lambda_2)h_1}{(\mu_1 - \lambda_1)^2} = \frac{h_2}{\mu_2 - \lambda_2} + \frac{(\lambda_2 - \lambda_1)h_2}{(\mu_2 - \lambda_2)^2}\)

令 \(x_1 := \mu_1 - \lambda_1\)，\(x_2 := \mu_2 - \lambda_2\)，\(\mu := \mu_1 + \mu_2\)，\(c := \mu - \lambda\)，且 \(b := \mu_2 - \mu_1\)。不失一般性，假设 \(b \ge 0\)（\(\mu_2 \ge \mu_1\)）。代换并进行代数简化后，我们得到以下等价方程：

\(h_1 \cdot x_2^2(x_2 - b) = h_2 \cdot x_1^2(x_1 + b)\)
\(x_1 + x_2 = c\)

将第一个方程中的 \(x_2\) 替换为 \(c - x_1\) 得到：

\(h_1 \cdot (c - x_1)^2(c - x_1 - b) = h_2 \cdot x_1^2(x_1 + b) .\)

该方程右侧在 \(x_1 \in (0, c)\) 上为正且严格递增。左侧在 \(x_1 \in (0, c - b)\) 上为正，在 \(x_1 \in (c - b, c)\) 上为负；在 \(x_1 \in (0, c - 2b/3)\) 上严格递减，在 \(x_1 \in (c - 2b/3, c)\) 上严格递增。因此，该方程在 \((0, c)\) 内有唯一解，且该解位于区间 \((0, c - b)\) 内。

图 6.2 说明了这一结果。参数为 \(\mu_1 = 400\)，\(\mu_2 = 600\)，\(\lambda = 500\)，\(h_1 = 0.00002\)，\(h_2 = 0.0001\)。（因此，\(c = 500\)，\(b = 200\)。）

现在让我们将注意力转向超过两个设施（\(n > 2\)）的问题，其中设施 \(j\) 的优化问题有以下表述（其中 \(\delta_k, k \neq j\) 固定）：

**(F_j)**
\(\max_{(\delta_j, \lambda_k: k \in J, k \neq j)} \lambda_j \delta_j\)
s.t.
\(\pi = \delta_k + G_k(\lambda_k) , k \in J ,\)
\(\sum_{k \in J} \lambda_k = \lambda .\)

![](img/704c4163085b3594b6cf3b05535f948a_258_0.png)

图 6.2 两个竞争性 M/M/1 设施的纳什均衡

现在，将拉格朗日乘数 \(\beta_k, k \in J\) 附加到涉及 \(\pi\) 的约束上，将拉格朗日乘数 \(\alpha\) 附加到最后一个约束上，并构造拉格朗日函数：

\(L(\delta_j; \lambda_k, k \in J; \pi) = \lambda_j \delta_j - \sum_{k \in J} \beta_k (\pi - \delta_k - G_k(\lambda_k)) - \alpha \left( \sum_{k \in J} \lambda_k - \lambda \right)\)

对决策变量 \(\delta_j, \lambda_k, k \in J\) 和 \(\pi\) 对拉格朗日函数求导，得到以下一阶最优性条件：

\[
\begin{aligned}
\frac{\partial L}{\partial \delta_j} &= \lambda_j + \beta_j = 0, \\
\frac{\partial L}{\partial \lambda_j} &= \delta_j + \beta_j G'_j(\lambda_j) - \alpha = 0, \\
\frac{\partial L}{\partial \lambda_k} &= \beta_k G'_k(\lambda_k) - \alpha = 0, \quad k \neq j, \\
\frac{\partial L}{\partial \pi} &= - \sum_{k \in J} \beta_k = 0.
\end{aligned}
\]

联合并简化，我们得到

\[
\begin{aligned}
\delta_j &= \lambda_j G'_j(\lambda_j) + \alpha, \quad (6.50) \\
\alpha &= \beta_k G'_k(\lambda_k), \quad k \neq j, \quad (6.51) \\
\lambda_j &= \sum_{k \neq j} \beta_k. \quad (6.52)
\end{aligned}
\]

结合约束

\(\lambda = \sum_{k \in J} \lambda_k ,\)
\(\delta_k = \pi - G_k(\lambda_k) , k \in J ,\)

这些方程构成了 *KKT* 条件，这是原问题最优解所必需的。

请注意，作为这些方程的结果，

\(\delta_j = \lambda_j G'_j(\lambda_j) + \beta_k G'_k(\lambda_k) , k \neq j .\)

该方程推广了 \(n=2\) 情况下 \(\delta_j\) 的方程，以及当 \(n=2\) 时 \(\beta_k = \lambda_j\) 的事实（当 \(j=1, k=2\)，以及当 \(j=2, k=1\) 时）。

### 6.1.3.7 竞争设施：可变总到达率

回顾，在总到达率 \(\lambda\) 可变且效用函数为 \(U(\lambda)\) 的情况下，每个设施 \(j\) 的优化问题可以写成：

**(F_j)**
\(\max_{(\delta_j, \lambda_k, k \in J, \pi)} \lambda_j (\pi - G_j(\lambda_j))\)
s.t. \(\pi = \delta_k + G_k(\lambda_k) , k \in J ,\)
\(\sum_{k \in J} \lambda_k = \lambda ,\)
\(U'(\lambda) = \pi ,\)

其中 \(\delta_k, k \neq j\) 固定。（同样，为简化起见，我们假设所有到达率均为正。）通行费集合 \(\{\delta_k, k \in J\}\) 构成竞争设施运营商的纳什均衡，如果连同一组到达率 \(\lambda_j, j \in J\)、总到达率 \(\lambda\) 和全价 \(\pi\)，它们同时对所有 \(j \in J\) 满足优化问题 \((\mathbf{F}_j)\)。

现在，将拉格朗日乘数 \(\beta_k, k \in J\) 附加到涉及 \(\pi\) 的约束上，将拉格朗日乘数 \(\alpha\) 和 \(\beta\) 附加到最后两个约束上，并构造拉格朗日函数：

\(L(\delta_j, \lambda_k, k \in J, \pi) := \lambda_j \delta_j - \sum_{k \in J} \beta_k (\pi - \delta_k - G_k(\lambda_k))\)
\(- \alpha \left( \sum_{k \in J} \lambda_k - \lambda \right) - \beta (U'(\lambda) - \pi) .\)

对决策变量 \(\delta_j, \lambda_k, k \in J\)、\(\lambda\) 和 \(\pi\) 对拉格朗日函数求导，得到以下一阶最优性条件：

\(\frac{\partial L}{\partial \delta_j} = \lambda_j + \beta_j = 0 ,\)
\(\frac{\partial L}{\partial \lambda_j} = \delta_j + \beta_j G'_j(\lambda_j) - \alpha = 0 ,\)

