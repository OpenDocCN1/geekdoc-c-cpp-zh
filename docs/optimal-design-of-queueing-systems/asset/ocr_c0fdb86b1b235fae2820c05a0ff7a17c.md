Moreover, global convergence to the equilibrium is monotonic after the first step.

In light of this result, we shall henceforth focus attention on the case of an interior equilibrium, \(\pi_\mu^* \in (d, A)\). We make two assumptions to ensure that this is the case. In order to have \(\pi_\mu^* < a\), we require \(\delta + G_\mu(0) < a\). (That is, there is an incentive for at least some customers to join the facility.) This implies \(\delta < a\) and imposes a lower bound, \(\underline{\mu}\), on the allowable service rate, since \(G_\mu(\lambda)\) is decreasing in \(\mu\). (If the maximal service value \(a\) is infinite, then \(\underline{\mu} := 0\).) Likewise, in order to have \(\pi_\mu^* > d\), we require that \(\delta + G_\mu(A) > d\), so that the incentive is not so great that all potential arrivals decide to join. For \(\delta < d\) and \(\mu > A\), this requirement imposes an upper bound, \(\bar{\mu}\), on the allowable service capacity, since \(G_\mu(A)\) is decreasing in \(\mu\). Otherwise, this upper bound is not required, and we let \(\bar{\mu} = \infty\).

# **Theorem 3.2** There exists a \(\mu_g \ge 0\) such that, if \(\mu > \mu_g\), then \(\pi_\mu^*\) is a globally stable equilibrium under both static and adaptive expectations (\(\omega \in (0, 1)\)).

# **Remark 3** This is a sufficiency condition. It does not imply that the equilibrium is unstable when \(\mu < \mu_g\). It may still be stable but not globally so.

From now on we shall concern ourselves with local behavior of the algorithm (3.6) in a neighborhood of an interior equilibrium. It is well known that the equilibrium is locally stable (unstable) if \(|\frac{\partial}{\partial \pi} \Pi_\mu(\pi_\mu^*)| < 1\) (\(|\frac{\partial}{\partial \pi} \Pi_\mu(\pi_\mu^*)| > 1\)). The nonincreasing nature of \(\Pi_\mu(\pi)\) guarantees \(\frac{\partial}{\partial \pi} \Pi_\mu(\pi) < 1\) for all \(\pi\), yielding the following result.

# **Theorem 3.3** Let \(v := \frac{\partial}{\partial \pi} \Pi_\mu(\pi_\mu^*)\).

+   - If \(v > (\omega - 2)/\omega\), then the equilibrium \(\pi_\mu^*\) is stable.
+   - If \(v < (\omega - 2)/\omega\), then \(\pi_\mu^*\) is unstable.
+   - If \(v = (\omega - 2)/\omega\), then the test is inconclusive.

It is interesting to observe that the size of the stability region grows as the smoothing coefficient \(\omega\) decreases. For \(\omega = 1\) the stability region is at its smallest. In other words, stability under static expectations implies stability under adaptive expectations, but not vice versa. Therefore, an unstable equilibrium under static expectations may be stable under adaptive expectations.

We now turn our attention to the region of instability. The change from stability to instability occurs at parameter values \(\hat{\mu}\) - called bifurcation values - for which the stability test in Theorem 3.3 is inconclusive.

# **Remark 4** As indicated in Remark 3, the \(\mu_g\) found in Theorem 3.2 need not be a bifurcation value. This is not the case in the \(M/M/1\) example studied in Chapter 2 for \(\omega = 1\). In that model there is a single bifurcation value \(\hat{\mu}\), and the equilibrium is globally stable if and only if \(\mu > \hat{\mu}\).

The uncertainty about the equilibrium stability at these bifurcation values