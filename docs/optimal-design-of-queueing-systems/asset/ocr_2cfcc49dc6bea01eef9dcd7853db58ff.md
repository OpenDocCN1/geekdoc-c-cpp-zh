Case 2 \(c'(\mu_0) < \delta < \lim_{\mu \to \infty} c'(\mu)\). In this case, there exists a value of \(\mu\), \(\mu_0 < \mu < \infty\), such that \(c'(\mu) = \delta\). (We may resolve ties by taking the smallest value of \(\mu\) such that \(c'(\mu) = \delta\). Because the utility function, \(U(\lambda(\mu))\), and the waiting cost function, \(G(\lambda(\mu), \mu)\), are both constant in \(\mu\), all values of \(\mu\) satisfying this equation yield the same value of the objective function for social optimality.) If the value of the objective function at this value of \(\mu\) is positive, then this value of \(\mu\) is optimal. Otherwise, \(\mu^* = 0\) and hence \(\lambda^* = 0\) as well.

Case 3. \(\lim_{\mu \to \infty} c'(\mu) \le \delta\). In this case,
\(\psi'(\mu) = \frac{\partial}{\partial \lambda} G(\lambda(\mu), \mu)(\delta - c'(\mu)) \ge 0, \text{ for all } \mu \ge 0,\)
and hence the objective function, \(\psi(\mu)\), for social optimality is nondecreasing for all \(\mu \ge 0\). If \(c'(\mu) = \delta\) for all sufficiently large \(\mu\), then let \(\mu_1\) be the smallest value of \(\mu\) such that \(c'(\mu) = \delta\). On the other hand, if \(c'(\mu) < \delta\), for all \(\mu_0 < \mu < \infty\), then let \(\mu_1 := \infty\). If \(\psi(\mu_1) > 0\), then \(\mu^* = \mu_1\). Otherwise, \(\mu^* = 0\) and hence \(\lambda^* = 0\) as well.

Figure 5.2 illustrates Case 2, with \(c(\mu) = 0.01\mu^2\), \(\delta = 1\), \(h/(r-\delta) = 20\).

![](bbox=[0.15, 0.46, 0.8, 0.74])

Figure 5.2 M/M/1 Queue: Graph of \(\psi(\mu)\)

Finally, we note that in the case of a linear service cost, \(c(\mu) = c \cdot \mu\), we have (for \(\mu > \mu_0\))
\(\psi(\mu) = (\delta - c)\mu - \frac{\delta h}{r - \delta}.\)
Thus, there are just two cases. For \(c \ge \delta\), \(\psi(\mu)\) is nonincreasing for \(\mu > \mu_0\), so