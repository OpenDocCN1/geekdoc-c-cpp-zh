# **Lemma 6.13** Under Assumptions 1 and 2, for any $\alpha \ge 0$ the optimal pair, \((\lambda_j(\alpha), \mu_j(\alpha))\) for the Lagrangian maximization problem for facility $j$,

```
$$\max_{\{\lambda_j, \mu_j\}} B_j(\lambda_j, \mu_j; \alpha) := \alpha \lambda_j - \lambda_j G_j(\lambda_j, \mu_j) - c_j(\mu_j)\\ s.t. \quad 0 \le \lambda_j \le \lambda, \quad \mu_j > \lambda_j,\\ \text{is either } (0,0) \text{ or } (\lambda, \mu_j(\lambda)).$$
```

It remains to find a value of $\alpha$ for which the solutions to these Lagrangean problems together satisfy the constraint, $\sum_{j \in J} \lambda_j = \lambda$. From Lemma 6.13 we see that this will be the case if and only if, for some $j \in J$, we have $\lambda_j = \lambda$, with $\lambda_k = 0$, for $k \neq j$.

Thus we have the following theorem.

# **Theorem 6.14** Under Assumptions 1 and 2, the socially optimal allocation of arrival rates and service rates for the problem with a fixed total arrival rate assigns all traffic to one facility (facility dominance).

Which facility $j$ dominates depends, of course, on the value of $\lambda$. Because of the continuity of the functions involved, for each facility $j$ there is a (possibly empty) interval of values of $\lambda$ over which facility $j$ dominates. The set of all such intervals constitutes a partition of the interval $[0, \infty)$ of possible values for $\lambda$.

The following example illustrates this phenomenon.

# **Example:** M/M/1 Facilities with Linear Waiting and Service Costs.

Consider a system of $n$ parallel facilities, in which facility $j \in J = \{1, \dots, n\}$ operates as an $M/M/1$ queue in steady state, with variable arrival rate, $\lambda_j$, and variable service rate, $\mu_j$. The waiting cost per customer per unit time at facility $j$ is $h_j$, so that

```
$$G_j(\lambda_j, \mu_j) = \frac{h_j}{\mu_j - \lambda_j}, \quad 0 \le \lambda_j < \mu_j.$$
```

The service-cost function at each facility $j \in J$ is linear:

```
$$c_j(\mu_j) = c_j \cdot \mu_j, \quad \mu_j \ge 0.$$
```

We analyzed the single-facility version of this model in Section 1.3 of Chapter 1.

For this model, the Lagrangian maximization problem for facility $j$ takes the form

```
$$\max_{\{\lambda_j, \mu_j\}} B_j(\lambda_j, \mu_j; \alpha) := \alpha \cdot \lambda_j - \frac{\lambda_j h_j}{\mu_j - \lambda_j} - c_j \cdot \mu_j\\ s.t. \quad 0 \le \lambda_j \le \lambda, \quad \mu_j > \lambda_j.$$
```

For a given $\alpha$, we have

```
$$B_j(\lambda, \mu_j(\lambda); \alpha) = (\alpha - c_j)\lambda - 2\sqrt{\lambda h_j c_j},$$
```