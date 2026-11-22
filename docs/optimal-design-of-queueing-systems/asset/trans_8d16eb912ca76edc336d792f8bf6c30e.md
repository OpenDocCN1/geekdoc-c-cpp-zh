

## 5.4.2.1 线性效用函数

考虑线性效用函数的情况：\( U(\lambda) = r \cdot \lambda \)。为避免平凡情况，假设 \( r > \delta \)。在此情况下，\( \mu_0 \) 是方程
\( G(0, \mu) = r - \delta. \)
的唯一解。

首先考虑范围 \( \mu \in (\mu_0, \infty) \) 上的最优解。在此情况下 \( U''(\lambda) = 0 \) 且
\(\lambda'(\mu) = f(\lambda(\mu), \mu) = \left( \begin{matrix} -\frac{\partial}{\partial \mu} G(\lambda(\mu), \mu) \\ \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) \end{matrix} \right).\)

因此条件 (5.12) 意味着
\(\delta \lambda'(\mu) = c'(\mu). \) (5.13)

此外，定义 \( \lambda(\mu) \) 的另一个必要条件 (5.11) 意味着
\( G(\lambda(\mu), \mu) = r - \delta. \) (5.14)

（注意此平衡条件在此情况下的有趣含义：每位客户的等待成本在 \( \mu \) 中是常数。）

暂时假设必要条件 (5.13) 和 (5.14) 也是充分条件。（目前我们将展示它们 *不* 充分的例子。）原则上，我们可以求解 (5.14) 以获得 \( \lambda(\mu) \) 的表达式，然后求导并将得到的 \( \lambda'(\mu) \) 表达式代入 (5.13) 并求解 \( \mu^* \)，即 \( \mu \) 的社会最优值。然后可以将此值代入 \( \lambda(\mu) \) 的表达式以找到 \( \lambda^* \)，即 \( \lambda \) 的社会最优值。

**示例** 我们现在在线性等待成本的 \( M/M/1 \) 排队系统的特殊情况下说明这种方法，其中
\( G(\lambda, \mu) = \frac{h}{\mu - \lambda}. \)

在这种情况下（仍然假设 \( \mu > \mu_0 \)），由 (5.14) 可得
\( \lambda(\mu) = \mu - \frac{h}{r - \delta}, \)
因此 \( \lambda'(\mu) = 1 \)。然后由 (5.13) 可知，内部解 \( \mu_0 < \mu^* < \infty \) 满足方程
\( c'(\mu) = \delta. \)

由于 \( c'(\mu) \) 是非递减的，我们有三种情况。

- **情况 1** \( c'(\mu_0) \ge \delta \)。在此情况下，
  \(\psi'(\mu) = \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu) (\delta - c'(\mu)) \le 0, \quad \text{对所有 } \mu > \mu_0,\)
  因此社会最优的目标函数 \( \psi(\mu) \) 对所有 \( \mu > \mu_0 \) 都是非递增的，所以 \( \mu^* = 0 \)（因此 \( \lambda^* = 0 \)）。

- **情况 2** \( c'(\mu_0) < \delta < \lim_{\mu \to \infty} c'(\mu) \)。在此情况下，存在一个 \( \mu \) 的值，\( \mu_0 < \mu < \infty \)，使得 \( c'(\mu) = \delta \)。（我们可以通过取使得 \( c'(\mu) = \delta \) 的最小 \( \mu \) 值来解决平局。因为效用函数 \( U(\lambda(\mu)) \) 和等待成本函数 \( G(\lambda(\mu), \mu) \) 在 \( \mu \) 中都是常数，所有满足该方程的 \( \mu \) 值都产生相同的社会最优目标函数值。）如果在此 \( \mu \) 值处的目标函数值为正，则该 \( \mu \) 值是最优的。否则，\( \mu^* = 0 \) 并且因此 \( \lambda^* = 0 \) 也是。

- **情况 3。** \( \lim_{\mu \to \infty} c'(\mu) \le \delta \)。在此情况下，
  \(\psi'(\mu) = \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu)(\delta - c'(\mu)) \ge 0, \text{ 对所有 } \mu \ge 0,\)
  因此社会最优的目标函数 \( \psi(\mu) \) 对所有 \( \mu \ge 0 \) 都是非递减的。如果对于所有足够大的 \( \mu \) 都有 \( c'(\mu) = \delta \)，则令 \( \mu_1 \) 为使得 \( c'(\mu) = \delta \) 的最小 \( \mu \) 值。另一方面，如果对于所有 \( \mu_0 < \mu < \infty \) 都有 \( c'(\mu) < \delta \)，则令 \( \mu_1 := \infty \)。如果 \( \psi(\mu_1) > 0 \)，则 \( \mu^* = \mu_1 \)。否则，\( \mu^* = 0 \) 并且因此 \( \lambda^* = 0 \) 也是。

图 5.2 说明了情况 2，其中 \( c(\mu) = 0.01\mu^2 \)，\( \delta = 1 \)，\( h/(r-\delta) = 20 \)。

![](img/704c4163085b3594b6cf3b05535f948a_202_0.png)

图 5.2 M/M/1 排队系统：\( \psi(\mu) \) 的图像

最后，我们注意到在线性服务成本 \( c(\mu) = c \cdot \mu \) 的情况下，我们有（对于 \( \mu > \mu_0 \)）
\( \psi(\mu) = (\delta - c)\mu - \frac{\delta h}{r - \delta}. \)

因此，只有两种情况。对于 \( c \ge \delta \)，\( \psi(\mu) \) 对 \( \mu > \mu_0 \) 是非递增的，所以 \( \mu^* = 0 \)（因此 \( \lambda^* = 0 \)）。对于 \( c < \delta \)，\( \psi(\mu) \) 对 \( \mu > \mu_0 \) 是严格线性递增的，所以 \( \mu^* = \infty \)（因此 \( \lambda^* = \infty \)）。请注意，绝不会存在内部最优解。

我们现在回到具有线性效用函数的一般模型。如所承诺，我们考虑必要条件 (5.13) 和 (5.14) 在何时对于一对 \( (\lambda(\mu), \mu) \) 来说是社会最优的充分条件。回顾在此情况下，社会最优的目标函数是
\( \psi(\mu) = \lambda(\mu)\delta - c(\mu). \)

因此，我们看到必要条件 (5.13) 将是充分的，如果 \( \lambda(\mu) \) 在 \( \mu > \mu_0 \) 中是凹的，其中 \( \lambda(\mu) \) 由另一个必要条件 (5.14) 唯一确定。（在此情况下，\( \psi(\mu) \) 将是凹的，因此将在 \( \mu > \mu_0 \) 上在 \( \psi'(\mu) = 0 \) 的点处达到其最大值，即 (5.13) 成立的地方。）

为了找到 \( \lambda(\mu) \) 凹的条件，我们将关注等待成本函数 \( G(\lambda, \mu) \) 满足以下假设的情况。

### 假设 1

等待成本函数 \( G(\lambda, \mu) \) 采用形式，
\( G(\lambda, \mu) = g(\lambda|\mu)/\mu, 0 \le \lambda < \mu, \)

其中 \( g(\rho) \) 是 \( \rho \) 的一个递增、连续和凸函数，\( 0 \le \rho \le 1 \)，且 \( g(0) \ge 0 \) 以及 \( \rho > 1 \) 时 \( g(\rho) = \infty \)。

当此假设满足时，单位时间的等待成本 \( H(\lambda, \mu) = \lambda G(\lambda, \mu) \) 仅通过比率 \( \lambda/\mu \) 依赖于 \( \lambda \) 和 \( \mu \)。即，
\( H(\lambda, \mu) = f(\lambda|\mu), \)

其中 \( f(\rho) \) 是 \( 0 \le \rho < 1 \) 的一个递增凸函数，且 \( f(0) = 0 \)。（我们有 \( f(\rho) = \rho g(\rho) \).）我们在本章早些时候观察到（参见第 5.1 节），这一性质对许多具有线性等待成本函数的排队系统成立，其中 \( \lambda \) 和 \( \mu \) 是比例因子，包括 \( M/M/1 \) 排队系统的示例。

**定理 5.3** 假设 \( G(\lambda, \mu) \) 满足假设 1，且 \( 1/g(\rho) \) 在 \( \rho \in [0, 1) \) 中是凹（凸）的。那么 \( \lambda(\mu) \) 在 \( \mu > \mu_0 = (r - \delta)^{-1}g(0) \) 中是凹（凸）的。

**证明** 首先注意，假设 1 意味着
\( \mu > \mu_0 \Leftrightarrow \frac{g(0)}{\mu} < r - \delta \Leftrightarrow \mu > \frac{g(0)}{r - \delta}, \)

因此 \( \mu_0 = (r - \delta)^{-1}g(0) \)。令 \( g^{-1}(x) \) 为 \( g(\rho) \) 的反函数，\( x \ge g(0) \)。由于 \( g(\rho) \) 是严格递增且连续的，\( g^{-1}(x) \) 等于使得 \( g(\rho) = x \) 的唯一 \( \rho \) 值，\( x \ge g(0) \)。对于 \( \mu > \mu_0 \)，\( \lambda(\mu) \) 等于使得 \( G(\lambda, \mu) = r - \delta \) 的唯一 \( \lambda \) 值，等价地，等于使得
\( g(\lambda/\mu) = (r - \delta)\mu. \)
的唯一 \( \lambda \) 值。

因此，
\( \lambda(\mu) = \mu g^{-1}((r - \delta)\mu), \)

对于 \( \mu > \mu_0 \)。由此可得
\( \lambda(\mu) = g^{-1}((r - \delta)\mu) + (r - \delta)\mu \cdot (g^{-1})'((r - \delta)\mu) \)
\( \lambda''(\mu) = (r - \delta) [2(g^{-1})'((r - \delta)\mu) + (r - \delta)\mu \cdot (g^{-1})''((r - \delta)\mu)] \)
\( = (r - \delta) [2(g^{-1})'(x) + x(g^{-1})''(x)] , \)

其中 \( x = (r - \delta)\mu > (r - \delta)\mu_0 = g(0) \)。现在
\( (g^{-1})'(x) = \frac{1}{g'(g^{-1}(x))} ; (g^{-1})''(x) = \frac{-g''(g^{-1}(x))}{(g'(g^{-1}(x)))^3}. \)

因此，
\( (r - \delta)^{-1} \lambda''(\mu) = \frac{2}{g'(g^{-1}(x))} - \frac{xg''(g^{-1}(x))}{(g'(g^{-1}(x)))^3} \)
\( = \frac{2(g'(g^{-1}(x)))^2 - xg''(g^{-1}(x))}{(g'(g^{-1}(x)))^3}. \)

由此可知，\( \lambda(\mu) \) 在 \( \mu > \mu_0 \) 中是凹的当且仅当
\( 2(g'(g^{-1}(x)))^2 \le xg''(g^{-1}(x)), \)

对于所有 \( x = (r - \delta)\mu > (r - \delta)\mu_0 = g(0) \)。但是，当 \( x \) 从 \( g(0) \) 变化到 \( \infty \) 时，\( g^{-1}(x) = \rho \)，其中 \( g(\rho) = x \) 且 \( \rho \) 从 0 变化到 1。因此，\( \lambda(\mu) \) 在 \( \mu > \mu_0 \) 中是凹的当且仅当
\( 2(g'(\rho))^2 \le g(\rho)g''(\rho) , \text{ 对所有 } \rho, 0 \le \rho < 1 \) (5.15)

对于所有 \( \rho, 0 \le \rho < 1 \)。但是，(5.15) 成立当且仅当 \( 1/g(\rho) \) 在 \( \rho \)，\( 0 \le \rho < 1 \) 中是凹的。证明 \( \lambda(\mu) \) 是凸的当且仅当 \( 1/g(\rho) \) 是凸的是对称的。\(\blacksquare\)

由于仿射函数既是凹的也是凸的，我们注意到 \( \lambda(\mu) \) 是 \( \mu \) 的仿射函数当且仅当 \( 1/g(\rho) \) 是 \( \rho \) 的仿射函数。回顾在具有线性等待成本函数的 \( M/M/1 \) 排队系统示例中也是这种情况，其中 \( g(\rho) = h/(1 - \rho) \) 和 \( 1/g(\rho) = (1 - \rho)/h \) 且
\( \lambda(\mu) = \mu - \frac{h}{r - \delta}. \)

当 \( \lambda(\mu) \) 不是凹的时候，社会最优 \( \mu \)，\( \mu > \mu_0 \) 的必要条件，即
\( \lambda'(\mu) = c'(\mu), \)

可能不充分。它可能有多个解，其中一些是局部（非全局）极大值，甚至是局部极小值。

**示例** 假设满足假设 1，其中 \( g(\rho) = a + b\rho, 0 \le \rho \le 1 \)，且 \( g(\rho) = \infty, \rho > 1 \)，其中 \( a > 0, b > 0 \)。假设 \( c(\mu) = c \cdot \mu^2, \mu \ge 0 \)。那么 \( \mu_0 = (r - \delta)^{-1}a \)。令 \( \mu_1 := (r - \delta)^{-1}(a + b) \)。对于 \( \mu \le \mu_0 \)，\( \lambda(\mu) = 0 \)

