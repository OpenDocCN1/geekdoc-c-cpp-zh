# Theorem 6.9 For sufficiently small \(\lambda > 0\), the cooperative facility optimal allocation of arrival rates is: \(\lambda_1 = \lambda; \lambda_j = 0, j = 2, 3, ..., n.\)

Proof It suffices to show that this allocation satisfies the above KKT conditions for sufficiently small \(\lambda\). Since \(G_1(\lambda_1) + \lambda_1 G'(\lambda_1)\) is a continuous function of \(\lambda_1\), for sufficiently small \(\lambda\) we have \(\alpha = G_1(\lambda) + \lambda G'_1(\lambda) < G_j(0), j \neq 1\), so that \(\alpha = G_1(\lambda_1) + \lambda_1 G'_1(\lambda_1), \alpha < G_j(\lambda_j) + \lambda_j G'_j(\lambda_j), j \neq 1, \sum_{j \in J} \lambda_j = \lambda,\) with \(\lambda_1 = \lambda\) and \(\lambda_j = 0, j \neq 1\). Thus the KKT conditions are satisfied.

As a corollary of this theorem, we have: Corollary 6.10 Suppose \(\lambda U'(\lambda) \to \infty\) as \(\lambda \to 0\). Then the cooperative facility optimal solution has an unbounded objective function as \(\lambda \to 0\). The optimal solution consists in allocating the total arrival rate, \(\lambda\), to facility 1 (i.e., the facility with the minimal no-flow waiting cost, \(G_j(0)\)) and then letting \(\lambda \to 0\).

# 6.1.3.5 Competing Facilities

Suppose now that each facility has a separate operator, who sets the toll at that facility and whose goal is to maximize the total profit at that facility. Again we assume that the costs of operating the facilities are fixed, so that maximizing the profit at facility j is equivalent to maximizing the revenue, \(\lambda_j \delta_j,\) received from the tolls paid by the customers who use that facility.

Assuming (as usual) that the arriving customers are individual optimizers, any particular set of values \(\delta_j\) for the tolls will result in arrival rates \(\lambda_j\) that satisfy the equilibrium conditions, (6.2)-(6.7). As in the model with cooperating facilities, we shall focus on the case where the total arrival rate, \(\lambda\), is positive. Then the equilibrium conditions may be written in the following form:

\(U'(\lambda) = \pi, \sum_{j \in J} \lambda_j = \lambda, G_j(\lambda_j) + \delta_j \ge \pi, j \in J, \lambda_j(G_j(\lambda_j) + \delta_j - \pi) = 0, j \in J, \lambda_j \ge 0, j \in J.\)