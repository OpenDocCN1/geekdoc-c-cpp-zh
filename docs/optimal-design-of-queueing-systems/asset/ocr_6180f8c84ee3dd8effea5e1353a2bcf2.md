the period in question. We make the same assumptions about each \(G_j(\lambda_j, \mu_j)\) as we made for the single-facility model in Chapter 5; we repeat them here for convenient reference.

For all \(j \in J\), we assume that \(G_j(\lambda_j, \mu_j)\) is well defined and finite and differentiable in \((\lambda_j, \mu_j)\), \(0 \le \lambda_j < \mu_j\), with \(G_j(\lambda_j, \mu_j) = \infty\) for \(\lambda_j \ge \mu_j \ge 0\). We also assume that:

+   (i) for each fixed \(\mu_j > 0\), \(G_j(\lambda_j, \mu_j)\) is strictly increasing in \(\lambda_j\), \(0 \le \lambda_j < \mu_j\), and \(G(\lambda_j, \mu_j) \to \infty\) as \(\lambda_j \uparrow \mu_j\);
+   (ii) for each fixed \(\lambda_j \ge 0\), \(G_j(\lambda_j, \mu_j)\) is strictly decreasing in \(\mu_j\), \(\mu_j > \lambda_j\), and \(G_j(\lambda_j, \mu_j) \to \infty\) as \(\mu_j \downarrow \lambda_j\).

There maybe also an admission fee (or toll) \(\delta_j\) which is charged to each customer who joins facility \(j, j \in J\).

Finally, for each facility \(j \in J\) there is a service-cost rate, \(c_j(\mu_j)\), which measures the average cost per unit time associated with operating the facility at rate \(\mu_j\). Our default assumption is that \(c_j(\cdot)\) is a nondecreasing, convex, and differentiable function of \(\mu_j \in B_j\), with \(c_j(0) = 0\) and \(c_j(\mu_j) \to \infty\) as \(\mu_j \to \infty, j \in J\). (In Section 6.3.2.1, however, we also consider the case of *concave* service-cost functions.)

As usual, the solution to the decision problem depends on who is making the decision and what criterion is being used. The decision may be made by the individual customers, each concerned only with its own net utility (*individual optimality*), by an agent for the customers as a whole, who might be interested in maximizing the aggregate net utility to all customers (*social optimality*), or by a system operator at each facility \(j\) interested in maximizing profit at that facility (*facility optimality*).

As in the case of a single facility, the tolls may be either fixed or variable. The analysis of the model with fixed tolls is a direct extension of the analysis of the corresponding single-facility model and is left to the reader. For the remainder of this section we shall assume that the tolls (as well as the arrival rates and service rates) are decision variables.

# 6.3.1 Individual Optimality

For given values of the tolls, \(\delta_j\), and the service rates, \(\mu_j\), we can apply the analysis of Section 6.1.1. Recall that the individually optimal allocation of flows, \(\{\lambda_j^* \in J\}\), uniquely satisfies conditions (6.2)-(6.7). We rewrite these conditions below, with \(G_j(\lambda_j)\) now written as \(G_j(\lambda_j, \mu_j)\), to indicate the dependence on the service rate:

```
U'(\lambda) \le \pi, \qquad (6.68)
\lambda(\pi - U'(\lambda)) = 0, \qquad (6.69)
\sum_{j \in J} \lambda_j = \lambda, \qquad (6.70)
G_j(\lambda_j, \mu_j) + \delta_j \ge \pi, j \in J, \qquad (6.71)
```