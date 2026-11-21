

### 定理 6.3（马尔可夫不等式）设 $X$ 为随机变量，$X \ge 0$。对任意 $c > 0$，

P(X \ge c) \le \frac{E[X]}{c}.

**证明** 设 $f$ 表示 $X$ 的概率密度函数，$\text{Im}(X)$ 表示 $X$ 的值域。令 $A = \{X \ge c\}$。则，

E[X] = \int_{t \in \text{Im}(X)} t f(t) dt \ge \int_{t \in A} t f(t) dt = \int_c^\infty t f(t) dt \ge c P(X \ge c).

### 提议 6.5（切比雪夫不等式）设 $X$ 为具有有限均值 $\mu$ 和方差 $\sigma^2$ 的随机变量。则，对任意 $k > 0$，

P(|X - \mu| \ge k) \le \frac{\sigma^2}{k^2}.

**证明** 我们对 $(X - \mu)^2$ 应用马尔可夫不等式，令 $c = k^2$：

P((X - \mu)^2 \ge k^2) \le \frac{E[(X - \mu)^2]}{k^2}.

但 $P((X - \mu)^2 \ge k^2) = P(|X - \mu| \ge k)$，故结果成立。

一致性与均方误差之间存在密切联系——若估计量的 MSE 趋于零，则该估计量是一致的。

### 提议 6.6 设 $\{\hat{\theta}_n\}$ 为 $\theta$ 的一组估计量序列。若

\lim_{n \to \infty} E[\hat{\theta}_n] = \theta \quad \text{and} \quad \lim_{n \to \infty} \text{Var}[\hat{\theta}_n] = 0,

则 $\hat{\theta}_n$ 是 $\theta$ 的一致估计量。

**证明** 回顾提议 6.4 得知

E[(\hat{\theta}_n - \theta)^2] = \text{Var}[\hat{\theta}_n] + \text{Bias}[\hat{\theta}_n]^2.

此外，切比雪夫不等式给出

P(|\hat{\theta}_n - \theta| \ge \epsilon) \le \frac{E[(\hat{\theta}_n - \theta)^2]}{\epsilon^2}.

将这两个结果结合起来得到

P(|\hat{\theta}_n - \theta| \ge \epsilon) \le \frac{\text{Var}[\hat{\theta}_n] + \text{Bias}[\hat{\theta}_n]^2}{\epsilon^2}.

因此，\(\lim_{n \to \infty} E[\hat{\theta}_n] = \theta\) 且 \(\lim_{n \to \infty} \text{Var}(\hat{\theta}_n) = 0\) 蕴含 \(\lim_{n \to \infty} P(|\hat{\theta}_n - \theta| \ge \epsilon) = 0\)。这等价于公式 6.17。

### 示例 6.17

回到示例 6.16，我们有 \(E[\bar{X}_n] = \mu\) 且 \(\text{Var}[\bar{X}_n] = 1/n\)。因此，根据提议 6.6，样本均值是 \(\mu\) 的一致估计量序列。

更一般地，设 \(X_1, X_2, ..., X_n\) 来自均值为 \(\mu\)、方差为 \(\sigma^2\) 的分布的独立同分布样本。若 \(\bar{X}_n\) 表示样本均值，则 \(E[\bar{X}] = \mu\) 且 \(\text{Var}[\bar{X}_n] = \sigma^2/n\)，因此再次根据提议 6.6，样本均值是 \(\mu\) 的一致估计量序列。

### 示例 6.18

设 \(X_1, X_2, ..., X_n\) 为柯西分布的随机样本（参见示例 6.7）。其均值及任何矩都不存在，这是一个事实，尽管我们仍可计算样本均值 \(\bar{X}_n\)。这个样本均值是 \(\theta\) 的一致估计量吗？结果表明，这个样本均值与单次观测具有相同的分布（Stuart and Ord (2009)）！因此，\(\bar{X}_n\) 不是 \(\theta\) 的一致估计量。

另一方面，样本中位数是 \(\theta\) 的一致估计量。我们通过模拟来说明这一点：我们从 \(\theta = 5\) 的柯西分布中抽取大小为 \(n\) 的随机样本，计算样本中位数，并绘制分布。取 \(\epsilon = 0.05\)，我们记录落在 \(\theta \pm \epsilon\) 以内的样本中位数的比例。图 6.7 给出了不同样本量下该模拟运行的结果。可以看出，随着样本量增加，落在 \(\theta \pm \epsilon\) 以内的样本中位数比例增大。对于 \(n = 250\)，只有 38.1% 的样本中位数落在此区间内。另一方面，对于 \(n = 5000\)，97.8% 的样本中位数在 \(\theta\) 的 \(\epsilon\) 范围内。

![](img/8b39554766b5ae2263c68dd2c62fa4d6_174_0.png)

**图 6.7** \(\theta = 5\) 的柯西分布样本中位数分布比较。对于 \(\epsilon = 0.05\)，落在 \(5 \pm 0.05\) 以内的中位数比例，对于样本量 250、500、1000、2000 和 5000，分别为 0.381、0.521、0.683、0.847 和 0.978。

## 6.3.5 变换不变性

在第 6.3.1 节（第 148 页）中，我们声称在估计 \(\sigma^2\) 时使用 \( S^2 \)，而在估计 \(\sigma\) 时使用 \( S/0.973 \)，似乎是错误的。这种差异很不美观。我们的下一个准则是：如果满足，则可防止此类差异。

如果一个估计程序对参数变换*不变*，则称其对参数变换*不变*，即它对参数的变换给出等价答案。

例如，指数分布（第 B.8 节）可以用速率参数 \( \lambda \) 或尺度参数 \( \rho = 1/\lambda \) 表示。

\( f(x) = \lambda e^{-\lambda x} = \frac{1}{\rho} e^{-x/\rho} \)

对于 \( x \ge 0\)。极大似然法和矩法在此参数变换下均不变，且 \(\hat{\rho} = 1/\hat{\lambda}\)。

### 提议 6.7 设 \( f(x; \theta) = g(x; \rho) \)，其中 \( f \) 和 \( g \) 是参数分别为 \( \theta \) 和 \( \rho \) 的离散或连续密度，且 \( \rho = h(\theta) \) 对某个可逆函数 \( h \) 成立。若 \( \hat{\theta} \) 和 \( \hat{\rho} \) 分别为 \( \theta \) 和 \( \rho \) 的极大似然估计量，则 \( \hat{\rho} = h(\hat{\theta}) \)。

*证明。* 设 \( L_t \) 表示 \(\theta\) 参数化下的似然函数，\( L_g \) 表示 \(\rho\) 参数化下的似然函数。有

\( L_t(\theta) = \prod f(x_i; \theta) = \prod g(x_i; \rho) = L_g(\rho) \)

当 \( \rho = h(\theta) \) 时。由于 \( L_t \) 在 \(\hat{\theta}\) 处取得最大值，该最大值 \( L_t(\hat{\theta}) \) 也必须是 \( L_g \) 的最大值。因此，

\( L_t(\hat{\theta}) = L_g(h(\hat{\theta})) = L_g(\hat{\rho}). \)

MLE 的不变性实际上对任意函数 \( g \) 成立。例如，若 \(\hat{\theta}\) 是参数 \(\theta\) 的 MLE，则 \(\cos(\hat{\theta})\) 是参数 \(\cos(\theta)\) 的 MLE。

不变性特性在广泛的应用中很有用。例如，对于指数分布，有时使用速率参数 \(\lambda\) 更方便，而有时使用尺度参数 \(\rho = 1/\lambda\) 更有用（参见第 B.8 节）。

对于正态分布，我们可以使用 \(\sigma\) 或 \(\sigma^2\)。这种情况比较微妙——它涉及将 \(\sigma^2\) 视为与 \(\sigma\) 不同的参数。令 \(\rho = \sigma^2\)，然后我们可以用 \(\rho\) 和 \(\sqrt{\rho}\) 重写正态密度，以替代 \(\sigma^2\) 和 \(\sigma\)。如果我们对 \(\rho\) 最大化似然函数，这将给出与对 \(\sigma\) 最大化等价的答案，且 \(\hat{\rho} = \hat{\sigma}^2\)。

同样，若 \( p \) 是二项分布的概率且 \(\hat{p}\) 是其 MLE（参见练习 1），则 \(\sqrt{p(1-p)}\) 的 MLE 为 \(\sqrt{\hat{p}(1-\hat{p})}\)（当 \( p < 0.5 \) 时）。

矩估计量在参数变换下也具有不变性。

## 6.4 练习

- 1. 设 $X$ 为二项随机变量，$X \sim \text{Binom}(n, \rho)$。证明 $\rho$ 的极大似然估计量为 $\hat{\rho} = X/n$。
- 2. 证明提议 6.2。
- 3. 假设从 pdf 为 $f(x; \theta) = (\theta/(2\sqrt{x}))e^{-\theta/\sqrt{x}}$、$x > 0$ 的分布中抽取了一个随机样本 $X_1 = 5, X_2 = 9, X_3 = 9, X_4 = 10$。使用极大似然法求 $\theta$ 的估计量。
- 4. 设 $X_1 = x_1, X_2 = x_2, \dots, X_n = x_n$ 为来自 pdf 为 $f(x; \theta) = (x^2 e^{-x/\theta} / (6\theta^4))$、$x \ge 0$ 的分布的随机样本。计算 $\theta$ 的极大似然估计量。
- 5. 回顾定理 6.1，其中我们为随机样本 $X_1, X_2, \dots, X_n \sim N(\mu, \sigma^2)$ 求得了 $\mu$ 和 $\sigma$ 的极大似然估计量。
  - (a) 假设相反，$\mu$ 未知但 $\sigma$ 已知。求 $\mu$ 的极大似然估计量。
  - (b) 现在假设 $\sigma$ 未知且 $\mu$ 已知。求 $\sigma$ 的极大似然估计量。
- 6. 设 $X_1 = x_1, X_2 = x_2, \dots, X_n = x_n$ 为来自 pdf 为 $f(x; \theta) = e^{x-\theta}$、$x > \theta > 0$ 的分布的随机样本。
  - (a) 证明 $\theta$ 的极大似然估计量不存在。
  - (b) 如果将 $x$ 的定义域改为 $x \ge \theta > 0$ 会怎样？
- 7. 设 $X_1, X_2, \dots, X_n$ 为来自 pdf 为 $f(x; \theta) = e^{-x^2/(1-e^{-\theta})}$、$0 < x < \theta$ 的分布的随机样本。求 $\theta$ 的极大似然估计量。
- 8. 麦克斯韦-玻尔兹曼分布用于建模气体中粒子的速度。其 pdf 为 $f(x; \theta) = \sqrt{2/\pi} x^2 e^{-x^2/(2\theta^2)} / \theta^3$。若 $X_1, X_2, \dots, X_n$ 为来自此分布的随机样本，求 $\theta$ 的极大似然估计量。
- 9. Katie 的钱包里有 $N$ 把钥匙，其中一把能打开她家的门。当她在漫长的一天结束后回到家时，她把手伸进钱包，随机抓一把钥匙并尝试打开门。如果失败，她将钥匙放回钱包，然后再随机抽另一把钥匙。假设在 5 天内，她在第 8、12、7、6 和 12 次尝试时打开了前门。求 $N$ 的极大似然估计量，即她钱包里钥匙的数量。（假设钥匙相似，因此每把被选中的机会相同。）
- 10. 假设某镇女孩的体重 $X$（磅）服从分布 $N(\mu, 15^2)$，而男孩的体重 $Y$ 服从分布 $N(13\theta, 20^2)$。随机选取的一名女孩和一名男孩的体重分别为 $x = 95$、$y = 130$ 磅。求 $\mu$ 的极大似然估计量。
- 11. 设 $X_1, X_2, \dots, X_n \stackrel{\text{i.i.d.}}{\sim} \text{Exp}(\theta)$ 且 $Y_1, Y_2, \dots, Y_m \stackrel{\text{i.i.d.}}{\sim} \text{Exp}(2\lambda)$，并假设 $X_i$ 与 $Y_j$ 相互独立。求 $\lambda$ 的极大似然估计量。
- 12. 设 $X_1, X_2, \dots, X_n$ 表示来自伽马分布 $\text{Gamma}(r, \lambda)$ 的随机样本。假设 $r$ 和 $\lambda$ 未知。写出求 $r$ 和 $\lambda$ 的极大似然估计量时需要同时求解的方程。

