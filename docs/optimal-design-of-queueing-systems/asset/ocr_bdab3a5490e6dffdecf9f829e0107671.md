cost per unit time per unit of arrival rate. Rewriting the objective function in equivalent form,

```
\( U(\lambda) - \alpha\lambda + \sum_{r \in R} \lambda_r \left( \alpha - \sum_{j \in r} G_j(\nu_j) \right) \)
```

reveals that it is separable in \(\lambda\) and \(\lambda_j, j=1, \dots, m\), for any fixed value of \(\alpha\). Thus we can maximize the objective function separately with respect to the arrival rate \(\lambda\) for the system as a whole and with respect to the arrival rate \(\lambda_j\) for each facility \(j\). If the resulting solution satisfies the linking constraint

```
\(\sum_{r \in R} \lambda_r = \lambda,\)
```

then it is optimal for the original problem.

For the system as a whole the original problem takes the form of a single-facility arrival-rate-optimization problem (cf. Chapter 2), with utility function \(U(\lambda)\) and constant waiting-cost function, \(G(\lambda) \equiv \alpha\). That is,

```
max \( U(\lambda) - \alpha\lambda \)
s.t. \(\lambda \ge 0.\)
```

We know how to solve this problem and the reader may consult Chapter 2 for the details. For example, if \(U(\cdot)\) is differentiable, then we know that \(\lambda\) maximizes \(U(\lambda) - \alpha\lambda\) if (and only if) either

+   (i) \(\lambda > 0\) and \(U'(\lambda) = \alpha\), or
+   (ii) \(\lambda = 0\) and \(U'(0) \le \alpha\) .

For each \(r \in R\), the optimal value of \(\lambda_r\) for the Lagrangean problem has the following characterization (together with the defining constraints, \(\nu_j = \sum_{k: j \in k} \lambda_k, j \in J\)):

```
\(\alpha \le \sum_{j: j \in r} \left( G_j(\nu_j) + \nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j) \right), \lambda_r \ge 0,\)
\(\alpha = \sum_{j: j \in r} \left( G_j(\nu_j) + \nu_j \frac{\partial}{\partial \nu_j} G_j(\nu_j) \right), \text{if } \lambda_r > 0.\)
```

As mentioned above, a solution \(\lambda, \lambda_r, r \in R\), to these conditions will be optimal for the original problem if \(\alpha\) is chosen so that the constraint, \(\sum_{r \in R} \lambda_r = \lambda\), is satisfied.

Thus we see that a socially optimal allocation, denoted \((\lambda^*, \lambda_r^*, r \in R)\), is characterized by the following necessary and sufficient KKT optimality conditions:

```
\( U'(\lambda) \le \alpha, \quad (7.9) \)
\(\lambda(\alpha - U'(\lambda)) = 0, \quad (7.10) \)
\(\sum_{r \in R} \lambda_r = \lambda, \quad (7.11)\)
```