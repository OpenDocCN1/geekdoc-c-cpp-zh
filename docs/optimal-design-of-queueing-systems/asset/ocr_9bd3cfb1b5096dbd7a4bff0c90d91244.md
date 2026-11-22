Now suppose $\pi_i = \pi_i(\lambda)$ for $\lambda = (\lambda_1, \dots, \lambda_i, \dots, \lambda_m)$, where $\lambda_i$ satisfies these conditions for each class $i \in M$. Then the system is in equilibrium: no individually optimizing customer acting unilaterally will have any incentive to deviate from its current action. In this case $\lambda = (\lambda_i, i \in M)$ satisfies the following conditions for each class $i \in M$:

```
$U'_i(\lambda_i) \le \pi_i(\lambda) \qquad (4.14)$
$U'_i(\lambda_i) = \pi_i(\lambda) \text{, if } \lambda_i > 0 \qquad (4.15)$
```

These are the equilibrium conditions which must be satisfied by an individually optimal vector of arrival rates, which we shall denote by

```
$\lambda^e = (\lambda_i^e; i \in M) .$
```

Equivalent equilibrium conditions are the following:

```
$\pi_i(\lambda) - U'_i(\lambda_i) \ge 0, \text{ for all } i \in M ,$
$\lambda_i \ge 0, \text{ for all } i \in M ,$
$\lambda_i(\pi_i(\lambda) - U'_i(\lambda_i)) = 0 , \text{ for all } i \in M .$
```

Note that the equality constraints take the form of complementary-slackness conditions. This form of the equilibrium conditions will facilitate comparison of individual optimization with social and facility optimization.

# 4.2.1.1 Existence and Uniqueness of Individually Optimal Solution

Now let us focus on the case where $\pi_i(\lambda) = G_i(\lambda) + \delta_i, i \in M$. The equilibrium conditions satisfied by the vector $\lambda^e$ of individually optimal arrival rates now become

```
$U'_i(\lambda_i) \le G_i(\lambda) + \delta_i \qquad (4.16)$
$U'_i(\lambda_i) = G_i(\lambda) + \delta_i , \text{ if } \lambda_i > 0 \qquad (4.17)$
```

for all $i \in M$. Under a mild technical assumption, we can show that there exists a unique solution to these equilibrium conditions.

# Assumption 1

There exists a compact polyhedral convex set, $\bar{A} \subseteq A := \prod_{i \in M} A_i$, such that

+   1. $G_i(\lambda) < \infty$ for all $i \in M$ and $\lambda \in \bar{A}$;
+   2. for all $i \in M, U'_i(\lambda_i) < G_i(\lambda) + \delta_i$ for all $\lambda \in A - \bar{A}.$

# Theorem 4.1 Under Assumption 1 there exists a unique solution to the equilibrium conditions (4.16), (4.17), which characterize the vector $\lambda^e$ of individually optimal arrival rates.

The proof of this theorem is deferred until the next section, since it depends on constructing a class optimization problem that is equivalent to the individual optimization problem.