where $x^+ := \max\{x, 0\}$. Note that in Case 1 we have $h/\mu \ge r$; that is, the expected waiting cost is at least as great as the reward even for a customer who enters service immediately. Hence it is intuitively clear that $\lambda^* = 0$: there is no economic incentive to admit any customer. If $r > h/\mu$, then it is optimal to allocate $\lambda$ so that the surplus capacity, $\mu - \lambda$, equals the square root of $\mu h / r$.

# 1.2.2 Extensions and Exercises

+   1. Constraints on the Arrival Rate. Suppose the feasible set of values for $\lambda$ is the interval, $[\underline{\lambda}, \overline{\lambda}]$, where $0 \le \underline{\lambda} < \overline{\lambda} \le \infty$. The problem now takes the form:
+   
+   $$ \max_{\{\lambda \in [\underline{\lambda}, \overline{\lambda}]\}} \{ \lambda - r - h L(\lambda) \} . $$ (1.10)
+   
+   Since \( B(\lambda) = -\infty \) for \( \lambda \ge \mu \), we can rewrite the problem in equivalent form as
+   
+   $$ \max_{\{\lambda \in [\underline{\lambda}, \min\{\lambda, \mu\}]\}} \left\{ \lambda - r - h \left( \frac{\lambda}{\mu - \lambda} \right) \right\} . $$ (1.11)
+   
+   (Note that the feasible region reduces to \( [\underline{\lambda}, \mu) \) when \( \underline{\lambda} \ge \mu \).) Characterize the optimal arrival rate, \( \lambda^* \), for this problem.

+   2. General Service-Time Distribution. Consider an M/GI/1 model, in which the generic service time \( S \) has mean \( E[S] = 1/\mu \) and second moment \( E[S^2] = 2\beta/\mu^2 \), where \( \beta \ge 1/2 \) is given. The Pollaczek-Khintchine formula yields
+   
+   $$ W(\lambda) = \frac{1}{\mu} + \frac{\lambda \beta}{\mu(\mu - \lambda)} . $$
+   
+   Set up the problem of determining the optimal arrival rate, \( \lambda^* \), with deterministic reward and linear waiting cost. Show that \( \lambda^* \) is again characterized by (1.8) and (1.9), and use this result to derive an explicit expression for \( \lambda^* \), in terms of the parameters, \( \mu \), \( \beta \), r and h.

# 1.2.3 An Upper Bound on the Optimal Arrival Rate

Note that

\( B(\lambda) = \lambda r - h \lambda W(\lambda) = \lambda(r - h W(\lambda)) , \) (1.12)

so that \( B(\lambda) > 0 \) for positive values of \( \lambda \) such that \( r > h W(\lambda) \) and \( B(\lambda) \le 0 \) for values of \( \lambda \) such that \( r \le h W(\lambda) \). If \( r \le h W(0) \) then \( r \le h W(\lambda) \) for all \( \lambda \in [0, \mu) \), since \( W(\cdot) \) is an increasing function. In this case \( \lambda^* = 0 \). Otherwise, we can restrict attention, without loss of optimality, to values of \( \lambda \) such that \( r > h W(\lambda) \). In the M/M/1 case, \( W(\lambda) = 1/(\mu - \lambda) \), so that \( r \le h W(0) \) if and only if \( r \le h/\mu \). Moreover, \( r = h W(\lambda) \) if and only if \( \lambda = \mu - h/r \). These observations motivate the following definition.