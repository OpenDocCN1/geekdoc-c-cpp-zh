As a corollary of this theorem, we have

Corollary 6.17 Suppose Assumption 3 holds and \(\lambda U'(\lambda) \to \infty\) as \(\lambda \to 0\). Then the cooperative facility optimal solution has an unbounded objective function as \(\lambda \to 0\). The optimal solution consists in allocating the total arrival rate, \(\lambda\), to facility 1 (the facility \(j\) with the minimal \(\alpha_{0j}\)), that is, setting \(\lambda_1 = \lambda\) and \(\mu_1 = \mu_1(\lambda)\), and then letting \(\lambda \to 0\).

# 6.3.3.5 Competing Facilities

Suppose now that each facility has an operator who sets the service rate and the toll at that facility whose goal is to maximize the total profit at that facility,

\(\lambda_j \delta_j - c_j(\mu_j)\) ,

that is, the revenue received from the tolls paid by the customers who use that facility minus the service cost.

Assuming (as usual) that the arriving customers are individual optimizers, any particular set of values for the service rates, \(\mu_j\), and the tolls, \(\delta_j, j \in J\), will result in arrival rates \(\lambda_j\) that satisfy the equilibrium conditions,

\(U'(\lambda) \le \delta_j + G_j(\lambda_j, \mu_j), \lambda_j \ge 0, j \in J,\)
\(U'(\lambda) = \delta_j + G_j(\lambda_j, \mu_j) , \text{, if } \lambda_j > 0, j \in J,\)
\(\sum_{j \in J} \lambda_j = \lambda .\)

Each of the (competing) revenue-maximizing facility operators seeks to find values for the toll and service rate at its facility that maximize its profit, with the above equilibrium conditions as constraints. We seek a Nash equilibrium solution for the tolls, that is, a set of values for \((\mu_j, \delta_j), j \in J\), such that, at each facility \(j\), the pair \((\mu_j, \delta_j)\) maximizes the profit, \(\lambda_j \delta_j - c_j(\mu_j)\), at that facility, assuming that \((\mu_k, \delta_k), k \neq j\), do not change. In other words, no facility operator can benefit (i.e., achieve a larger revenue at its facility) by unilaterally changing the value of its service rate or toll.

Thus, the set of service rates and tolls \((\mu_k, \delta_k), k \in J\), satisfies the Nash-equilibrium characterization with respect to that facility, if the pair \((\mu_j, \delta_j)\), achieves the maximum in the following problem:

\((\pi, \lambda, \mu_j, \delta_j, k \in J) \quad \max \lambda_j \delta_j - c_j(\mu_j)\)
\((\mathbf{F}_j) \quad \text{s.t.}\)
\(\pi \le \delta_k + G_k(\lambda_k, \mu_k), k \in J,\)
\(\pi = \delta_k + G_k(\lambda_k, \mu_k) , \text{, if } \lambda_k > 0, k \in J,\)
\(\sum_{k \in J} \lambda_k = \lambda,\)
\(U'(\lambda) = \pi,\)
\(0 \le \lambda_k \le \mu_k, k \in J,\)

with \(\mu_k, \delta_k, k \neq j\), fixed.