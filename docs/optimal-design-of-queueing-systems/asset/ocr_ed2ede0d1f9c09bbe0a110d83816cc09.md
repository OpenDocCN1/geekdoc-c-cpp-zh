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

\(\lambda = \Lambda F(-\lambda U''(\lambda) + G(\lambda) + \lambda G'(\lambda)) .\)

# 2.3.3.1 Heavy-Tailed Rewards

In Section 2.1.3 we noted that, when \(\lambda U'(\lambda) \to \kappa\) as \(\lambda \to 0\), where \(0 < \kappa \le \infty\), the facility optimal arrival rate may be \(\lambda^f = 0+\). That is, the maximum of \(\tilde{\mathcal{U}}(\lambda)\) may not be attained, but instead we have

\(\lim_{\lambda \to 0+} \tilde{\mathcal{U}}(\lambda) = \kappa .\)

In particular, when \(\lambda U'(\lambda) \to \kappa\) as \(\lambda \to \infty\), the problem has an unbounded objective function and an arbitrarily large profit can be earned by charging an arbitrarily large toll, resulting in an arbitrarily small arrival rate.

How might such a situation arise in the case of a \(GI/GI/1\) queue with a probabilistic joining rule? First observe that we can alternatively formulate the profit-maximizing facility operator's problem as one of choosing a full price, \(\pi\),