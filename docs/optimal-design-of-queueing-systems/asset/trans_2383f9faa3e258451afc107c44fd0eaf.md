

优化将在 $(\lambda(\bar{\mu}), \bar{\mu})$ 处取负值。我们在第 1 章第 1.3 节中见过这种现象的示例。

上述结果适用于线性效用函数中奖励参数 $r$ 的所有值，但它们需要假设 2 和 3。我们现在表明，在弱假设下，极点解 $(0, 0)$ 对于足够小的 $r$ 始终是最优的。

**假设 4** 服务成本 $c(\mu)$ 满足以下渐近条件：

\(\liminf_{\mu \to \infty} \frac{c(\mu)}{\mu} > 0 . \quad (5.41)\)

假设 4 表示 $c(\mu)$ 渐近地至少线性增长。当 $c(\mu)$ 为凸时，此假设平凡成立。当 $c(\mu)$ 为凹时，它可能成立，但不一定成立。请注意，对 $\mu$ 的有界上界 $\bar{\mu}$ 的情况可以通过对 $\mu > \bar{\mu}$ 设置 $c(\mu) = \infty$ 来处理，这意味着当 $\bar{\mu} < \infty$ 时，假设 4 自动满足。

**定理 5.9** 假设假设 4 成立。则存在 $r_0 > 0$，使得对于 $0 \le r \le r_0$，线性效用函数问题（由 (5.39) 给出）的社会最优到达率和服务率为 \(\lambda^* = \mu^* = 0\)，其中效用函数为 \(U(\lambda) = r \cdot \lambda\)。

**证明** 将参数 $r$ 视为自变量，令 $\mu_0(r)$ 表示以下方程的唯一解：

$r = G(0, \mu) .$

令 $\lambda(\mu)$ 表示与服务率 $\mu$ 对应的社会最优 $\lambda$ 值。则 $\lambda(\mu)$ 是最优性条件的唯一解：

$r \le G(\lambda, \mu) + \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu) ,$
$r = G(\lambda, \mu) + \lambda \frac{\partial}{\partial \lambda} G(\lambda, \mu) \quad \text{if } \lambda > 0 .$

由于 $G(0, \mu)$ 在 $\mu$ 中严格递减，因此对于 $0 \le \mu < \mu_0(r)$ 有 $\lambda(\mu) = 0$。此外，由于 $\lim_{\mu \to \infty} G(0, \mu) = 0$，我们有

\(\mu_0(r) \to \infty , \quad \text{as } r \to 0 .\)

令 \(\psi(\mu) := \max_{0 \le \lambda < \mu} \{ r \cdot \lambda - \lambda G(\lambda, \mu) - c(\mu) \} = r \cdot \lambda(\mu) - \lambda(\mu) G(\lambda(\mu), \mu) - c(\mu) .\)

对于 $0 \le \mu < \mu_0(r)$，有 $\psi(\mu) = -c(\mu) \le 0$，而对于 $\mu \ge \mu_0(r)$，

\(\psi(\mu) \le r \cdot \mu - c(\mu) .\)

但假设 4 意味着存在一个 $\underline{\mu}$，使得对于所有足够小的 $r$，当 $\mu \ge \underline{\mu}$ 时有 $c(\mu) \ge r \cdot \mu$。现在令 $r_0$ 足够小，使得该条件成立且 \(\mu_0(r_0) \ge \underline{\mu}\)。那么，对于所有 \(0 \le r \le r_0\)，当 \(\mu > 0\) 时都有 \(\psi(\mu) \le 0\)，因此 \(\mu^* = 0\)，进而 \(\lambda^* = \lambda(\mu^*) = 0\)。

## 5.5.3 设施最优性

现在从希望最大化利润的设施运营商角度考虑该问题。入场费 \(\delta\) 和服务率 \(\mu\) 均为决策变量，到达率由个体优化客户的均衡条件确定。设施以单位时间收取的费用 \(\lambda\delta\) 的形式获得毛收入，并以单位时间 \(c(\mu)\) 的速率产生服务成本。因此，服务设施的利润为 \(\lambda\delta - c(\mu)\)。

给定 \(\delta\) 和 \(\mu \ge 0$，到达率 \(\lambda\) 是由方程 (5.6) 和 (5.7) 唯一确定的个体最优均衡到达率，我们在此为方便重写如下：

```
\(\delta + G(\lambda, \mu) - U'(\lambda) \ge 0\) ,
\(\delta + G(\lambda, \mu) - U'(\lambda) = 0\) , if \(\lambda > 0\) .
```

因此，利润最大化问题采用以下形式：

```
max \(\{\lambda, \mu, \delta\} \quad \mathcal{U}(\lambda, \mu, \delta) := \lambda\delta - c(\mu)\)
s.t. \(\delta + G(\lambda, \mu) - U'(\lambda) \ge 0\) ,
\(\delta + G(\lambda, \mu) - U'(\lambda) = 0\) , if \(\lambda > 0\) ,
\(\mu \ge 0\) , \(0 \le \lambda < \mu\) .
```

令 \(\mu_0 := \inf \{ \mu \ge 0 : U'(0) - G(0, \mu) > 0 \}\)。对于 \(0 \le \mu \le \mu_0\) 和任意 \(\lambda > 0\)，由约束条件可得 \(\delta = U'(\lambda) - G(\lambda, \mu) < U'(0) - G(0, \mu) \le 0\)。因此 \(\lambda \delta < 0\)，对于这样的可行解，有 \(\mathcal{U}(\lambda, \mu, \delta) \le \mathcal{U}(0, \mu, \delta^*) = -c(\mu) < 0 = \mathcal{U}(0, \delta', 0)\)，其中 \(\delta' \ge U'(0) - G(0, \mu)\)。因此，在 \(0 < \mu \le \mu_0\) 范围内，利润最大化的服务率为 \(\mu = 0\)（此时 \(\lambda = 0\)，通行费为 \(\delta'\)）。

接下来需要刻画 \(\mu > \mu_0\) 且 \(\lambda > 0\) 范围内的设施最优解。在此情况下，个体最优均衡约束当且仅当 \(\delta = U'(\lambda) - G(\lambda, \mu)\) 时成立。因此，在此范围内，利润最大化问题采用以下形式：

```
max \(\{\lambda, \mu, \delta\} \quad \mathcal{U}(\lambda, \mu, \delta) = \lambda\delta - c(\mu)\)
s.t. \(U'(\lambda) - G(\lambda, \mu) = \delta\) ,
\(\mu \ge \mu_0\) , \(0 < \lambda < \mu\) .
```

将 \(\delta\) 代入目标函数，得到 \(\mu\) 限制在 \((\mu_0, \infty)\) 时问题的以下等价形式：

```
\(\max_{(\lambda, \mu, \delta)} \lambda U''(\lambda) - \lambda G(\lambda, \mu) - c(\mu)\)
\(\text{s.t. } U'(\lambda) - G(\lambda, \mu) = \delta,\)
\(\mu > \mu_0, \quad 0 < \lambda < \mu.\)
```

由此可见，利润最大化问题采用与社会优化问题完全相同的形式，只是将效用函数 \(U(\lambda)\) 替换为 \(\lambda U''(\lambda)\)。（此时等式约束仅作为通行费 \(\delta\) 的定义。）

我们将设施优化问题的完整分析留给读者，采用上述用于社会优化问题的方法。我们在此指出，设施优化问题不仅面临与社会优化问题相关的所有困难（这些困难由目标函数成本部分 \(\lambda G(\lambda, \mu) + c(\mu)\) 的可能非凸性引起），还面临由 \(\lambda U''(\lambda)\) 的可能非凹性引起的额外复杂性。后者的复杂性在第 2 章中已详细讨论。

不过，值得一提的一点是，\(\lambda \to 0\) 时 \(\lambda U''(\lambda)\) 的行为对设施优化目标函数行为的影响，

```
\(\tilde{\mathcal{U}}(\lambda, \mu) := \lambda U''(\lambda) - \lambda G(\lambda, \mu) - c(\mu).\)
```

对于任何固定的 \(\mu\) 值，\(\lambda\) 值最大化 \(\tilde{\mathcal{U}}(\lambda, \mu)\) 当且仅当它最大化 \(\lambda U''(\lambda) - \lambda G(\lambda, \mu)\)。该问题在第 2 章第 2.1.3 节中已讨论。如果 \(\lambda \to 0\) 时 \(\lambda U''(\lambda) \to 0\)，则寻找最大化值 \(\lambda\) 的过程可以局限于 \(\lambda\) 可行区域的内部，即 \((0, \mu)\)。在此情况下，\(\lambda\) 必须满足一阶必要条件，

```
\(U'(\lambda) + \lambda U''(\lambda) - G(\lambda, \mu) - \lambda G'(\lambda, \mu) = 0.\) (5.42)
```

如上所述，如果 \(\lambda U''(\lambda)\) 不是凹的，则该方程可能有多个解，其中一些是局部极大值或极小值，且只有一个可以是全局最大值。

假设 \(\lambda \to 0\) 时 \(\lambda U''(\lambda) \to \kappa\)，其中 \(0 < \kappa < \infty\)。在此情况下，\(\tilde{\mathcal{U}}(\lambda, \mu)\) 在 \(\lambda = 0\) 处不连续，因为（按惯例）\(\tilde{\mathcal{U}}(0, \mu) = -c(\mu)\)，而 \(\tilde{\mathcal{U}}(0+, \mu) = \kappa - c(\mu) > \tilde{\mathcal{U}}(0, \mu)\)。对于特定的 \(\mu > 0\)，我们必须将 \(\tilde{\mathcal{U}}(0+, \mu)\) 与满足最优性条件 (5.42) 的每个正值 \(\lambda\) 处的 \(\tilde{\mathcal{U}}(\lambda, \mu)\) 进行比较。（再次参见第 2 章第 2.1.3 节。）

最后，假设 \(\lambda \to 0\) 时 \(\lambda U''(\lambda) \to \infty\)。那么，对于任何 \(\mu > 0\)，利润最大化的设施服务运营商可以通过选择任意小的到达率 \(\lambda\)（或等价地，收取任意大的通行费 \(\delta\)）来实现任意大的利润。由于只要 \(\mu > \lambda\)，无论 \(\mu\) 的值如何都可以这样做，因此存在一系列 \(\lambda\) 和 \(\mu\) 的值，其中 \(0 < \lambda < \mu\)，趋近于零，沿着该序列设施运营商可以获得越来越大的利润，且在极限时利润等于 \(\infty\)。

