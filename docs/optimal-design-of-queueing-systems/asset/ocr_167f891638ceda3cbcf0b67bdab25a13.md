(equivalently, charging an arbitrarily large toll) and sending all traffic to the facility \( j \) with the smallest zero-flow waiting cost \( G_j(0) \).

Using similar arguments, we can extend this result to an arbitrary single-class network of queues. Once again we shall find it convenient to work with a formulation of the facility optimization problem in terms of the arrival rates, \( \lambda_r, r \in R \), as the decision variables. We shall begin with the relaxed version, Problem \( (\mathbf{F}') \), which we rewrite here for convenience:

\(\max_{\{\lambda, \lambda_r, r \in R, \nu_j, j \in J\}} \quad \lambda U'(\lambda) - \sum_{r \in R} \lambda_r \sum_{j \in J^r} G_j(\nu_j)\)
\( (\mathbf{F}') \quad \text{s.t.} \quad \sum_{r \in R} \lambda_r = \lambda,\)
\(\sum_{r: j \in J^r} \lambda_r = \nu_j,\)
\(\lambda_r \ge 0, \quad r \in R.\)

Recall that in general an optimal solution to Problem \( (\mathbf{F}') \) can be implemented by charging appropriate route tolls, \( \xi_r, r \in R \), but not necessarily by charging facility tolls, \( \delta_j, j \in J \). For the result we seek, however, both implementations are feasible, as we shall demonstrate.

Consider a fixed, arbitrary \( \lambda \). Since \( \lambda \) is fixed, the optimal \( \lambda_j, j \in J \), corresponding to this value of \( \lambda \) will solve the following minimization problem:

\(\min_{\{\lambda_r, r \in R\}} \quad \sum_{r \in R} \lambda_r \sum_{j \in J^r} G_j(\nu_j)\)
\(\text{s.t.} \quad \sum_{r \in R} \lambda_r = \lambda,\)
\(\sum_{r: j \in J^r} \lambda_r = \nu_j,\)
\(\lambda_r \ge 0, \quad r \in R.\)

The necessary and sufficient KKT conditions for this problem are:

\(\alpha \le \sum_{j \in J^r} (G_j(\nu_j) + \lambda_r G'_j(\nu_j)) + \sum_{s \neq r} \sum_{j \in J^r \cap J^s} G'_j(\nu_j), r \in R,\)
\(\alpha = \sum_{j \in J^r} (G_j(\nu_j) + \lambda_r G'_j(\nu_j)) + \sum_{s \neq r} \sum_{j \in J^r \cap J^s} G'_j(\nu_j), \text{if } \lambda_r > 0, r \in R,\)
\(\lambda = \sum_{r \in R} \lambda_r; \nu_j = \sum_{r: j \in J^r} \lambda_r, j \in J; \lambda_r \ge 0, r \in R.\)

Let \( G_r(0) := \sum_{j \in J^r} G_j(0), r \in R \). Assume the routes are ordered so that

\(\tilde{G}_1(0) < \tilde{G}_r(0), r \neq 1.\)

(For simplicity we assume strict inequality.)