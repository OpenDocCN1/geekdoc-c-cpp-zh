
\(\lambda \ge 0\)
\(\lambda(G(\lambda) + \lambda G'(\lambda) - U'(\lambda) - \lambda U''(\lambda)) = 0 .\)

(assuming the first and second derivatives of \(U(\lambda)\) exist). The optimality conditions can be written equivalently as

\(U'(\lambda-) \ge \pi(\lambda) \ge U(\lambda) ,\)

where, in the case of facility optimality,

\(\pi(\lambda) = -\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda) .\)

Thus, as we have observed, the facility optimal arrival rate \(\lambda^f\) can be induced by charging customers (who are individual optimizers) the toll,

\(\delta^f = -\lambda^f U''(\lambda^f) + \lambda^f G'(\lambda^f) .\)

We have shown (cf. Theorems 2.3 and 2.7) that an alternate characterization of the individually optimal arrival rate corresponding to a given toll, \(\delta\), is

\(\bar{F}^{-1} \left( \frac{\lambda}{\Lambda} \right) \ge \pi(\lambda) \ge \bar{F}^{-1} \left( \frac{\lambda}{\Lambda} \right) ,\)

or equivalently,

\(\lambda = \Lambda [\bar{F}(\tilde{\pi}) + p(\bar{F}(\tilde{\pi}-) - \bar{F}(\tilde{\pi}))]\)
\(\tilde{\pi} = \pi(\lambda)\)

for some \(0 \le p \le 1\), where \(\pi(\lambda) = \delta + G(\lambda)\). It follows that the facility optimal arrival rate, \(\lambda^f\), satisfies the following conditions:

\(\lambda = \Lambda [\bar{F}(\tilde{\pi}) + p(\bar{F}(\tilde{\pi}-) - \bar{F}(\tilde{\pi}))]\)
\(\tilde{\pi} = -\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda) .\)

In the case of a continuous reward distribution, \(F\), these conditions simplify to

\(\lambda = \Lambda \bar{F}(-\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda)) .\)

## 2.3.3.1 Heavy-Tailed Rewards

In Section 2.1.3 we noted that, when \(\lambda U'(\lambda) \to \kappa\) as \(\lambda \to 0\), where \(0 < \kappa \le \infty\), the facility optimal arrival rate may be \(\lambda^f = 0+\). That is, the maximum of \(\tilde{\mathcal{U}}(\lambda)\) may not be attained, but instead we have

\(\lim_{\lambda \to 0+} \tilde{\mathcal{U}}(\lambda) = \kappa .\)

In particular, when \(\lambda U'(\lambda) \to \kappa\) as \(\lambda \to \infty\), the problem has an unbounded objective function and an arbitrarily large profit can be earned by charging an arbitrarily large toll, resulting in an arbitrarily small arrival rate.

How might such a situation arise in the case of a \(GI/GI/1\) queue with a probabilistic joining rule? First observe that we can alternatively formulate the profit-maximizing facility operator's problem as one of choosing a full price, \(\pi\), to maximize the profit, \(\lambda(\pi - G(\lambda))\), where \(\lambda\) satisfies the equilibrium equation, \(U'(\lambda) = \pi\). (The corresponding toll is \(\bar{\iota} = \pi - G(\lambda)\).) In the case of a \(GI/GI/1\) queue with a probabilistic joining rule, we have \(U'(\lambda) = \bar{F}^{-1}(\lambda/\Lambda)\). Under the assumption that the reward distribution function, \(F(x)\), is continuous and strictly increasing, the equilibrium equation, \(U'(\lambda) = \pi\), is equivalent to

\(\lambda = \Lambda \bar{F}(\pi).\)

Therefore, the objective function for facility optimization may be rewritten as

\(\Lambda \bar{F}(\pi)(\pi - G(\Lambda \bar{F}(\pi))).\)

Thus we see that the condition that \(\lim_{\lambda \to 0} \lambda U'(\lambda) = \kappa\) is equivalent to

\(\lim_{x \to \infty} x \bar{F}(x) = \kappa.\) (2.26)

Note that, when \(\kappa > 0\), (2.26) implies that \(\bar{F}(x) \sim \kappa x^{-1}\) as \(x \to \infty\), which in turn implies that the reward distribution function, \(F\), has infinite mean.

A necessary (but not sufficient) condition for a distribution function \(F\) to satisfy (2.26) is that it be *heavy tailed*.

### Definition

Let \(\mathbf{X}\) be a nonnegative random variable with distribution function \(F(x) = P\{\mathbf{X} \le x\}\), \(x \ge 0\). The distribution \(F\) (or the random variable \(X\)) is said to have a *heavy tail* if

\(\mathrm{E}\left[e^{\nu \mathbf{X}}\right] = \int_0^\infty e^{\nu x} dF(x) = \infty,\)

for all \(\nu > 0\).

Since \(\int_x^\infty e^{\nu y} dF(y) \ge e^{\nu x} \bar{F}(x)\) for all \(x \ge 0\), we see that (2.26) implies that \(F\) has a heavy tail.

### Example 1

Consider a Pareto reward action, in which

\(\bar{F}(x) = \left(\frac{\kappa}{\kappa + x}\right)^\alpha, x \ge 0,\)

where \(\alpha > 0, \kappa > 0\). It is easy to verify that

\[
\lim_{x \to \infty} x \bar{F}(x) = \begin{cases} \infty, & \text{if } \alpha < 1 \\ \kappa, & \text{if } \alpha = 1 \\ 0, & \text{if } \alpha > 1 \end{cases}.
\]

Thus in particular we can conclude that \(\lambda U'(\lambda) \to \infty\) as \(\lambda \to 0\) when \(\alpha < 1\). Therefore, in this case the facility optimal value of \(\lambda\) is \(\lambda^f = 0+\). That is, the facility operator can obtain an arbitrarily large profit by selecting an arbitrarily small (but positive) arrival rate.

### Example 2

Consider a reward distribution \(F\) with a tail that is *regularly varying* at \(\infty\) of index \(-\alpha\) (denoted \(F \in \mathcal{R}_{-\alpha}\)); that is,

\(\lim_{x \to \infty} \frac{F(tx)}{F(x)} = t^{-\alpha}, t > 0,\)

where \(0 < \alpha < 1\). It can be shown that

\[
\lim_{x \to \infty} x \bar{F}(x) = \infty .
\]

It follows that \(\lambda U''(\lambda) \to \infty\) as \(\lambda \to 0\), so that again the facility optimal value of \(\lambda\) is \(\lambda^f = 0+\).

It is interesting to examine the behavior of the function, \(\lambda U'(\lambda)\), in more detail in the case of a Pareto reward distribution. Since \(F(x)\) is continuous and strictly decreasing in \(x \ge 0\), we have \(U'(\lambda) = \bar{F}^{-1}(\lambda/\Lambda)\) for all \(\lambda \in [0, \Lambda]\), where \(\Lambda\) is the arrival rate of potential customers. We can easily evaluate \(\bar{F}^{-1}(y)\) explicitly by solving the equation

\[
y = \bar{F}(x) = \left(\frac{\kappa}{\kappa + x}\right)^\alpha ,
\]

for \(x\) in terms of \(y\), obtaining

\[
x = \bar{F}^{-1}(y) = \kappa(y^{-\beta} - 1) ,
\]

where \(\beta := \alpha^{-1}\). Thus,

\[
\lambda U'(\lambda) = \kappa \lambda \left[ \left( \frac{\Lambda}{\lambda} \right)^\beta - 1 \right] .
\]

To check whether \(\lambda U'(\lambda)\) is nondecreasing and/or concave, we evaluate its first and second derivatives:

\[
\frac{d}{d\lambda} (\lambda U'(\lambda)) = U'(\lambda) + \lambda U''(\lambda)
\]
\[
= -\kappa \left[ (\beta - 1) \left( \frac{\Lambda}{\lambda} \right)^\beta + 1 \right]
\]
\[
\frac{d^2}{d\lambda^2} (\lambda U'(\lambda)) = \left( \frac{\kappa(\beta-1)\beta}{\Lambda} \right) \left( \frac{\Lambda}{\lambda} \right)^{\beta+1} .
\]

Thus we see that when \(\beta > 1\) (that is, when \(\alpha < 1\)), the function \(\lambda U'(\lambda)\) is neither nondecreasing nor concave. In fact, it is *strictly decreasing and strictly convex* over its entire domain, \(\lambda \in [0, \Lambda]\). Figure 2.10 illustrates the behavior of \(\lambda U'(\lambda)\) for the case of a Pareto reward distribution with \(\kappa = 1\) and \(\alpha = 1/2\), with \(\Lambda = 400\).

Since \(\lambda G(\lambda)\) is nondecreasing in \(\lambda\), it follows that the objective function,

\[
\tilde{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda) ,
\]

for facility optimization is strictly decreasing in \(\lambda \in [0, \Lambda]\) when \(\alpha < 1\). Thus, in this case, not only is \(\lambda^f = 0+\), but there are no local maxima of \(\tilde{\mathcal{U}}(\lambda)\) in \((0, \Lambda]\). Figure 2.11 displays the graph of \(\tilde{\mathcal{U}}(\lambda)\) in the case of a steady-state \(M/M/1\) queue with \(\Lambda = 400, \mu = 450\), a linear waiting cost with \(h = 500\), and a Pareto reward distribution with \(\kappa = 1\) and \(\alpha = 1/2\).

![](img/704c4163085b3594b6cf3b05535f948a_68_0.png)

Figure 2.10 Graph of \(\lambda U'(\lambda)\): Pareto Reward Distribution (\(\alpha < 1\))

![](img/704c4163085b3594b6cf3b05535f948a_68_1.png)

Figure 2.11 Graph of \(\tilde{\mathcal{U}}(\lambda)\): M/M/1 Queue with Pareto Reward Distribution (\(\alpha < 1\))

![](img/704c4163085b3594b6cf3b05535f948a_69_0.png)

Figure 2.12 Graph of \(\lambda U'(\lambda)\): Pareto Reward Distribution (\(\alpha > 1\))

On the other hand, when \(\beta < 1 (\alpha > 1)\):

- \(\lambda U'(\lambda)\) is concave and nondecreasing for \(0 \le \lambda \le \lambda_0\) ;
- \(\lambda U''(\lambda)\) is concave and nonincreasing for \(\lambda_0 \le \lambda \le \Lambda\) ;

where

\(\lambda_0 := \Lambda(1-\beta)^{1/\beta} = \Lambda \left(\frac{\alpha-1}{\alpha}\right)^\alpha .\)

Figure 2.12 illustrates the behavior of \(\lambda U'(\lambda)\) in the case of a Pareto reward distribution with \(\kappa = 50\) and \(\alpha = 2\), with \(\Lambda = 400\). In this case we have \(\lambda_0 = 100\).

Since \(H(\lambda) = \lambda G(\lambda)\) is convex (by assumption), the objective function, \(\tilde{\mathcal{U}}(\lambda) = \lambda U'(\lambda) - \lambda G(\lambda)\), is concave when \(\beta < 1 (\alpha > 1)\). Hence the facility optimal arrival rate, \(\lambda^f\), is the unique solution to the first-order optimality condition,

\(U'(\lambda) + \lambda U''(\lambda) = G(\lambda) + \lambda G'(\lambda) ,\)

which in this case reduces to

\(\kappa \left[ (1-\beta) \left(\frac{\lambda}{\Lambda}\right)^\beta - 1 \right] = G(\lambda) + \lambda G'(\lambda) .\)

Note that \(\tilde{\mathcal{U}}(\lambda)\) is decreasing for \(\lambda \ge \lambda_0\) and therefore \(\lambda^f \le \lambda_0\). An interesting implication of this property is that we have an upper bound on the facility optimal arrival rate which is completely independent of the waiting-cost function, \(G(\lambda)\). In particular, even in a system with no congestion effects or
