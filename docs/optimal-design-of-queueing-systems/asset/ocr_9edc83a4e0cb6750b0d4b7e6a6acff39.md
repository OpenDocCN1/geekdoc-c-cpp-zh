When the utility function is not linear, a different approach is called for. Let us return to Problem (F), in which the search for a facility-optimal pair, \((\lambda, \mu)\), in the range \(\mu > \mu_0\) is formulated as a nonlinear program (NLP). First note that, since \(U'(\lambda)\) is nonincreasing and \(G(\lambda, \mu)\) is nondecreasing in \(\lambda\) and nonincreasing in \(\mu\), we can replace the "=" in the constraint, \(U'(\lambda) - G(\lambda, \mu) = \delta\), with a "\(\ge\)" without loss of optimality. Thus we can replace Problem (F) with the following equivalent NLP:

(\mathbf{F}') \quad \max_{\{\lambda, \mu: \mu > \mu_0\}} \lambda \delta - c(\mu) \\
\text{s.t.} \quad U'(\lambda) - G(\lambda, \mu) \ge \delta, \\
\quad \quad \quad 0 \le \lambda < \mu.

(For any given values of \(\lambda\) and \(\mu\), a feasible solution to this problem in which the constraint is satisfied with a strict inequality can always be replaced with a feasible solution with a strictly larger value of \(\lambda\) and/or a strictly smaller value of \(\mu\), resulting in a strictly larger value of the objective function. Thus the \(\ge\) constraint will always be satisfied with equality in an optimal solution.)

# **Theorem 5.4** Suppose \(U'(\lambda)\) is concave in \(\lambda\), \(G(\lambda, \mu)\) is jointly convex in \((\lambda, \mu)\), and \(c(\mu)\) is convex in \(\mu\). Then Problem **(F)** has a unique global maximum pair, \((\lambda, \mu)\), which is the unique solution to the KKT conditions,

\delta + \alpha \left( U''(\lambda) - \frac{\partial}{\partial \lambda} G(\lambda, \mu) \right) = 0, \\
-c'(\mu) - \alpha \frac{\partial}{\partial \mu} G(\lambda, \mu) = 0, \\
U'(\lambda) - G(\lambda, \mu) - \delta = 0.

**Proof** Since both the objective function and the l.h.s. of the \(\ge\) constraint are jointly concave in \((\lambda, \mu)\), it follows that Problem **(F)'** has a unique global maximum which is the unique solution to the KKT conditions. The equivalence of Problems **(F)** and **(F)'** implies that the inequality KKT conditions are satisfied with equality and hence that the complementary slackness conditions hold.

# **Remark 3** Note that the results of this section apply to utility functions \(U(\lambda)\) for which \(U'(0) = \infty\). In particular, because \(\delta\) is fixed, they apply without the technical assumption that \(\lambda U'(\lambda) \to 0\) as \(\lambda \to 0\). This is in contrast to the facility optimization models of Chapter 2 (see, e.g., Sections 2.1.3 and 2.3.3), in which \(\delta\) was a decision variable. There we saw, for example, that if \(\lambda U'(\lambda) \to \infty\), the facility operator could earn an arbitrarily large profit by choosing an arrival rate arbitrarily close to zero (equivalently, choosing an arbitrarily large toll). Recall that the condition, \(\lambda U'(\lambda) \to \infty\), can occur only if the distribution of customer rewards, \(F(x) = P\{R \le x\}\), has a heavy tail.