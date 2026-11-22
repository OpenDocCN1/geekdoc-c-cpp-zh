

和 \(\hat{\lambda}^*\)，分别。然后，由于 \(U'(\cdot)\) 是非递增的，且 \(\alpha(\lambda)\) 和 \(\bar{\alpha}(\lambda)\) 都是递增的，可得 \(\lambda^* > \hat{\lambda}^*\)。

也就是说，当零成本链路 5 被添加到网络中时，社会最优到达率会下降：向网络添加容量实际上会导致在社会最优流量分配下，获得系统服务的客户更少。

由于本示例中等待成本函数的特殊性质，社会最优分配的边际成本只是个体最优分配平均成本的重新缩放副本：\(\bar{\alpha}(\lambda) = \bar{\pi}(2\lambda)\)。注意，对于所有 \(\lambda \ge 0\)，\(\bar{\alpha}(\lambda) \ge \bar{\pi}(\lambda)\)，除了 \(\lambda = 0\) 和 \(\lambda = 1\) 外，对所有 \(\lambda\) 都成立严格不等式，在这两点处 \(\bar{\alpha}(\lambda) = \bar{\pi}(\lambda)\)。

因此，本示例并非对“民间定理”的反例，该定理认为社会最优解的边际成本始终不小于个体最优解的平均成本，尽管它很接近，因为两者在 \(\lambda = 1\) 处相等。

下一小节使用了我们用来说明 Braess 悖论的网络的一个变体。在本示例中，社会最优解的边际成本实际上严格小于个体最优解的平均成本。对于可变总到达率 \(\lambda\) 和凹效用函数 \(U(\lambda)\) 的情况，这一结果导致了对民间定理的一个反例，该定理认为社会最优到达率永远不会大于个体最优到达率。

### 7.4.3 具有 \(\alpha(\lambda) < \bar{\alpha}(\lambda)\) 的示例

我们使用与说明 Braess 悖论时所用的相同的四节点图，且存在链路 5。然而，某些链路上的成本函数不同。（参见图 7.3。）具体而言，我们继续假设链路 2 和 3 具有相同的恒定等待成本函数，\(G_2(\nu) = G_3(\nu) = a \cdot \nu, \nu \ge 0\)，

其中 \(a > 0\)。链路 5 上的成本函数现在是一个线性函数，\(G_5(\nu) = d \cdot \nu, \nu \ge 0\)，

其中 \(d > 0\)。链路 1 和 4 再次具有相同的成本函数，但现在 \(G_1(\nu) = G_4(\nu) = f(\nu)\)，

其中 \(f(\cdot)\) 是一个递增的非负函数。目前我们不对 \(f(\cdot)\) 作进一步假设。我们用 \(\tilde{f}(\nu)\) 表示这两条链路上的边际成本。即，\(\tilde{f}(\nu) = f(\nu) + \nu f'(\nu)\)。

因此，五条链路上的边际成本由 \(\tilde{G}_1(\nu) = \tilde{f}(\nu)\) 给出，

![](img/704c4163085b3594b6cf3b05535f948a_305_0.png)

图 7.3 具有 \(\alpha(\lambda) < \pi(\lambda)\) 的示例网络

```
\tilde{G}_2(\nu) = a, \\
\tilde{G}_3(\nu) = a, \\
\tilde{G}_4(\nu) = \tilde{f}(\nu) , \\
\tilde{G}_5(\nu) = 2d\nu .
```

在我们的反例中，我们希望个体最优分配按以下方式将其流量分配给三条路由：\(\lambda_1 = \lambda_2 = \epsilon, \lambda_3 = \lambda - 2\epsilon\)，其中 \(0 < \epsilon < \lambda/2\)。由此可得

```
\nu_1 = \lambda_1 + \lambda_3 = \lambda - \epsilon , \\
\nu_2 = \epsilon , \\
\nu_3 = \epsilon , \\
\nu_4 = \lambda_2 + \lambda_3 = \lambda - \epsilon , \\
\nu_5 = \lambda_3 = \lambda - 2\epsilon .
```

该分配为个体最优的必要且充分条件是：

```
\pi = f(\lambda - \epsilon) + a , \\
\pi = a + f(\lambda - \epsilon) , \\
\pi = 2f(\lambda - \epsilon) + d(\lambda - 2\epsilon) .
```

这些条件成立当且仅当

\(f(\lambda - \epsilon) = a - d\lambda + 2d\epsilon . \qquad (7.18)\)

我们还希望社会最优分配按以下方式将其流量分配给三条路由：\(\lambda_1 = \lambda_2 = \delta, \lambda_3 = \lambda - 2\delta\)，其中 \(0 < \delta < \lambda/2\)。由此可得

\(\nu_1 = \lambda_1 + \lambda_3 = \lambda - \delta ,\)
\(\nu_2 = \delta ,\)
\(\nu_3 = \delta ,\)
\(\nu_4 = \lambda_2 + \lambda_3 = \lambda - \delta ,\)
\(\nu_5 = \lambda_3 = \lambda - 2\delta .\)

该分配为社会最优的必要且充分条件是：

\(\alpha = \tilde{f}(\lambda - \delta) + a ,\)
\(\alpha = a + \tilde{f}(\lambda - \delta) ,\)
\(\alpha = 2\tilde{f}(\lambda - \delta) + 2d(\lambda - 2\delta) .\)

这些条件成立当且仅当

\(\tilde{f}(\lambda - \delta) = a - d\lambda - d(\lambda - 4\delta) .\) (7.19)

在本示例中，我们希望 \(\alpha < \pi\)，这成立当且仅当

\(\tilde{f}(\lambda - \delta) < f(\lambda - \epsilon) .\) (7.20)

由于对于所有 \(\lambda \ge 0\) 都有 \(\tilde{f}(\lambda) \ge f(\lambda)\)，我们可以看出，该不等式的一个必要条件是 \(\delta > \epsilon\)。也就是说，社会最优分配必须在路由 1 和 2 上发送比个体最优分配更多的流量。

因此，只需找到一个函数 \(f(\cdot)\) 和 \(a, d, \lambda, \epsilon\) 及 \(\delta\) 的正值，使其满足 (7.18)、(7.19) 和 (7.20)。显然，一个必要条件是 \(4\delta - 2\epsilon < \lambda\)。

我们现在表明，两个必要条件，

\(4\delta - 2\epsilon < \lambda ,\) (7.21)

和

\(\epsilon < \delta ,\) (7.22)

对于任何给定的满足 (7.20) 的函数 \(f(\lambda)\)，也是存在满足 (7.18) 和 (7.19) 的 \(a, d, \lambda, \epsilon\) 和 \(\delta\) 的正值的充分条件。为此，假设我们给定了 \(\lambda, \delta\) 和 \(\epsilon\) 的值，使得 (7.21)、(7.22) 和 (7.20) 成立。那么，只需证明存在满足以下两个线性方程的正值 \(a\) 和 \(d\)：

\(a - (2\lambda - 2\epsilon)d = f(\lambda - \epsilon) ,\)
\(a - 2(\lambda - 2\delta)d = \tilde{f}(\lambda - \delta) .\)

求解这些方程的解析解很容易，在此过程中我们建设性地证明了（唯一）解的存在：

\(d = (\lambda - 4\delta + 2\epsilon)^{-1}(f(\lambda - \epsilon) - \tilde{f}(\lambda - \delta)) > 0 ,\)
\(a = (\lambda - 4\delta + 2\epsilon)^{-1}(2(\lambda - 2\delta)f(\lambda - \epsilon) - \lambda\tilde{f}(\lambda - \delta)) > 0 .\)

我们还剩下一个最终问题：对于函数 \( f(\cdot) \) 和到达率 \( \lambda \) 的什么条件，才存在满足 (7.21)、(7.22) 和 (7.20) 的 \(\delta\) 和 \(\epsilon\) 值？我们刚刚表明，这些是我们的网络展示所期望的示例（即 \(\alpha(\lambda) < \pi(\lambda)\)）的必要且充分条件。稍加思考就会发现，这成立当且仅当

存在一个 \(\lambda > 0\) 使得 \(\hat{f}(3\lambda/4) < f(\lambda)\)。 (7.23)

该条件对等待成本函数 \( f(\cdot) \) 的形状施加了明确的限制。特别是，请注意，线性函数不满足该条件。然而，有许多现实的等待成本函数确实满足该条件。一个例子是 \( M/M/1 \) 排队的等待成本函数。

**示例 1。** 假设 \( f(\cdot) \) 由以下给出

\( f(\lambda) = \begin{cases} \frac{1}{\mu - \lambda}, & 0 \le \lambda < \mu, \\ \infty, & \lambda \ge \mu, \end{cases} \)

其中 \(\mu\) 是正常数。则

\( \hat{f}(\lambda) = \begin{cases} \frac{\mu}{(\mu - \lambda)^2}, & 0 \le \lambda < \mu, \\ \infty, & \lambda \ge \mu, \end{cases} \)

因此

\( \hat{f}(3\lambda/4) < f(\lambda) \Leftrightarrow \mu(\mu - \lambda) < (\mu - 3\lambda/4)^2 \Leftrightarrow \mu^2 - \lambda\mu < \mu^2 - 3\lambda\mu/2 - 9(\lambda/4)^2/16 \Leftrightarrow \lambda > 8/9 \)。

因此，对于本示例，条件 (7.23) 成立。事实上，它对所有 \(\lambda > 8/9\) 都成立。

**示例 2。** 假设存在一个常数 \(\mu, 0 < \mu < \infty\)，使得

\( f(\lambda) < \infty, 0 \le \lambda < \mu \rightarrow \infty, \text{ as } \lambda \uparrow \mu = \infty, \lambda \ge \mu \)。

设 \(\delta\) 和 \(\epsilon < \delta\) 为正常数，使得 \(4\delta - 2\epsilon < \mu\)。那么存在一个 \(\lambda_0 < \mu\)，使得对于所有 \(\lambda > \lambda_0\)，不等式 (7.21) 和 (7.22) 都成立。具体来说，令 \(\lambda = \lambda_1\) 为以下方程的解

\( f(\lambda - \epsilon) = \hat{f}(\mu - \delta) \),

并取

\( \lambda_0 := \max\{4\delta - 2\epsilon, \lambda_1\} \). (7.24)

那么 \(\lambda > \lambda_0\) 意味着 \(\lambda > 4\delta - 2\epsilon\)，因此 (7.21) 成立，并且

\( f(\lambda - \epsilon) > \hat{f}(\mu - \delta) > \hat{f}(\lambda - \delta) \),

因此 (7.22) 成立。

