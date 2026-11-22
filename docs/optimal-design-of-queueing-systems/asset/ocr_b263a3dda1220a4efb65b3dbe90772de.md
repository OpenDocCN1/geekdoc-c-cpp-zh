One can easily verify that, if \(\{\lambda_j, \mu_j, j \in J\}\) achieve the minimum in the Lagrangian problem for given \(\alpha\) and \(\sum_{j \in J} \lambda_j = \lambda\), then \(\{\lambda_j, \mu_j, j \in J\}\) are optimal for the original problem. Rewriting the Lagrangian objective function in equivalent form (omitting the constant term, \(\alpha\)),

\(\sum_{j \in J} [\lambda_j (G_j(\lambda_j, \mu_j) - \alpha) + c_j(\mu_j)],\)

reveals that it is separable in \(\{\lambda_j, \mu_j\}, j \in J\), for any fixed value of \(\alpha\). Thus, we can minimize the objective function separately with respect to the arrival and service rate, \((\lambda_j, \mu_j)\), at each facility \(j \in J\), subject to \(0 \le \lambda_j \le \lambda\).

The Lagrangian minimization problem for each facility \(j\) is equivalent to a single-facility social optimization problem with variable arrival and service rates, with a linear utility function, \(\alpha \lambda_j\), in which the objective function (to be maximized) is

\(B_j(\lambda_j, \mu_j; \alpha) := \alpha \lambda_j - \lambda_j G_j(\lambda_j, \mu_j) + c_j(\mu_j).\)

Even under our default assumptions that \(H_j(\lambda_j, \mu_j) = \lambda_j G_j(\lambda_j, \mu_j)\) is convex in \(\lambda_j\) and convex in \(\mu_j\) and \(c_j(\mu_j)\) is convex in \(\mu_j\), we know that \(B_j(\lambda_j, \mu_j; \alpha)\) need not be jointly convex in \(\lambda_j\) and \(\mu_j\). Indeed, when \(c_j(\mu_j)\) is linear (or, more generally, concave) the optimal solution may lie at an extreme point of the feasible region for \((\lambda_j, \mu_j)\). We analyzed this problem in the previous section, with an upper bound on \(\mu_j\) rather than on \(\lambda_j\). Essentially the same analysis applies here, except that the upper bound on \(\mu_j\) is now implicit rather than explicit.

As in the previous section, we shall make Assumptions 1 and 2. Let \(\mu_{j0}\) be the unique solution to \(\alpha = G_j(0, \mu_j)\). Let \(\mu_{j1}\) be the unique solution to

\(\alpha = \left( \frac{1}{\mu_j} \right) f'_j(\lambda_j / \mu_j).\)

For \(\mu_{j0} < \mu_j < \mu_{j1}\), let \(\tilde{\lambda}_j(\mu_j)\) be the unique solution to

\(\alpha = \left( \frac{1}{\mu_j} \right) f'_j(\lambda_j / \mu_j).\)

Let \(\lambda_j(\mu_j)\) be the value of \(\lambda_j\) that maximizes \(B_j(\lambda_j, \mu_j; \alpha)\) over \(0 \le \lambda_j \le \lambda\). Then

\(\lambda_j(\mu_j) := \begin{cases} = 0, & 0 \le \mu_j \le \mu_{j0} \\ := \tilde{\lambda}_j(\mu_j), & \mu_{j0} < \mu_j < \mu_{j1} \\ := \lambda, & \mu_{j1} \le \mu_j \le \infty. \end{cases}\)

Now let \(\mu_j(\lambda)\) denote the value of \(\mu_j\) that maximizes \(B_j(\lambda_j, \mu_j; \alpha)\) over \(\mu_j > \lambda\). Let \(\psi_j(\mu_j) := B_j(\lambda_j(\mu_j), \mu_j; \alpha), 0 \le \mu_j < \infty\). It follows from the analysis of the case of a linear utility function in the previous section that \(\psi_j(\mu_j)\) is convex in \(\mu_j \in [0, \mu_{j1}]\) and therefore the maximum of \(\psi_j(\mu_j)\) over this range occurs either at \(\mu_j = 0\) or \(\mu_j = \mu_j(\lambda)\).

Thus we have proved the following lemma.