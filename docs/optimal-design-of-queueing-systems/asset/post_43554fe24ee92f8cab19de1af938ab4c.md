
\(\frac{\partial L}{\partial \lambda_k} = \beta_k G'_k(\lambda_k) - \alpha = 0, \quad k \neq j,\)
\(\frac{\partial L}{\partial \lambda} = \alpha - \beta U''(\lambda) = 0,\)
\(\frac{\partial L}{\partial \pi} = - \sum_{k \in J} \beta_k + \beta = 0.\)

Combining and simplifying, we obtain

\(\delta_j = \lambda_j G'_j(\lambda_j) + \alpha, \quad (6.53)\)
\(\alpha = \beta_k G'_k(\lambda_k), \quad k \neq j, \quad (6.54)\)
\(\alpha = (-\lambda_j + \sum_{k \neq j} \beta_k) U''(\lambda). \quad (6.55)\)

Together with the constraints

\(\lambda = \sum_{k \in J} \lambda_k,\)
\(\delta_k = \pi - G_k(\lambda_k), \quad k \in J,\)

these equations constitute the KKT conditions, which are necessary for an optimal solution to the original problem.

Note that, as a consequence of these equations,

\(\delta_j = \lambda_j G'_j(\lambda_j) + \beta_k G'_k(\lambda_k), \quad k \neq j.\)

This is formally the same equation as in the case of a fixed arrival rate \(\lambda\). The difference is that now \(\alpha\) - the common value of \(\beta_k G'_k(\lambda_k), k \neq j\) - must also satisfy the equation

\(\alpha = (-\lambda_j + \sum_{k \neq j} \beta_k) U''(\lambda),\)

whereas in the case of a fixed arrival rate \(\alpha\) was a parameter whose value was chosen so that the constraint, \(\sum_{k \in J} \lambda_k = \lambda\), was satisfied.

### 6.1.3.8 Linear Utility Function

Consider now the special case of a linear utility function, \(U(\lambda) = r \cdot \lambda\). In this case \(U''(\lambda) \equiv 0\). Thus \(\alpha = 0\) and the optimality conditions imply \(\delta_j = \lambda_j G'_j(\lambda_j)\). Hence the facility-optimal solution in the case of competing servers with a variable total arrival rate coincides with the socially optimal solution, just as we saw was the case in the single-facility model studied in Chapter 2. Moreover, the linear utility function renders the problem completely separable, so that each server can maximize its profit with no regard for what the other servers are doing.

### 6.1.3.9 Heavy-Tailed Rewards

In this section we again consider what happens if \(\lambda U'(\lambda) \to \infty\) as \(\lambda \to 0\), but now in the setting of competitive facilities.

In the case of cooperating facilities, we saw that the facility operators acting together can earn an arbitrarily large total revenue by charging an arbitrarily large toll (and, incidentally, directing all traffic to the facility with the smallest zero-flow waiting cost). The result is that a vanishingly small fraction of the customer demand is satisfied. A priori it is not clear if the same phenomenon can occur when the facilities compete. In fact, economic intuition suggests that competition among facilities should lead to a significantly larger fraction of the demand being satisfied, perhaps even to a solution that is close to being socially optimal. We shall see, however, that this is not necessarily the case.

Recall that a set of tolls, \(\{\delta_j, j \in J\}\), is a Nash equilibrium for competitive facility operators, if for each \(j \in J\), \(\delta_j\) achieves the maximum in the problem,

```
max_{\{\pi, \delta_j, \lambda_k, k \in J\}} \lambda_j \delta_j
(F_j) \quad s.t. \quad \pi \le \delta_k + G_k(\lambda_k), \quad k \in J,
\pi = \delta_k + G_k(\lambda_k), \quad \text{if } \lambda_k > 0, \quad k \in J,
\sum_{k \in J} \lambda_k = \lambda,
U'(\lambda) = \pi,
\lambda_k \ge 0, \quad k \in J,
```

with \(\delta_k, k \neq j\), fixed.

Let us focus first on the case of two facilities. The problem for facility 1 then takes the form,

```
max_{\{\lambda_1, \delta_1, \lambda_k, k=1,2\}} \lambda_1 \delta_1
s.t. \quad U'(\lambda) \le \delta_k + G_k(\lambda_k), \quad k=1,2,
U'(\lambda) = \delta_k + G_k(\lambda_k), \quad \text{if } \lambda_k > 0, \quad k=1,2,
\lambda_1 + \lambda_2 = \lambda,
\lambda_k \ge 0, \quad k=1,2,
```

with \(\delta_2\) fixed. Since a solution with \(\lambda_1 = 0\) is clearly suboptimal, we can use the equality: \(\delta_1 = U'(\lambda) - G_1(\lambda_1)\), to substitute for \(\delta_1\) in the objective function, leading to the equivalent problem,

```
max_{\{\lambda_k, k=1,2\}} \lambda_1 (U'(\lambda) - G_1(\lambda_1))
s.t. \quad U'(\lambda) \le \delta_2 + G_2(\lambda_2),
U'(\lambda) = \delta_2 + G_2(\lambda_2), \quad \text{if } \lambda_2 > 0,
\lambda_1 + \lambda_2 = \lambda,
\lambda_k \ge 0, \quad k=1,2,
```

with \(\delta_2\) fixed and \(\delta_1 = U'(\lambda) - G_1(\lambda_1)\). The problem for facility 2 is symmetric.

We begin by considering a special case which, at first glance, might seem of little practical interest: the case of constant waiting costs.

### Theorem 6.11

Assume $\lambda U'(\lambda) \uparrow \infty$ as $\lambda \downarrow 0$. Suppose the waiting cost at each facility is constant: $G_k(\lambda_k) = G_k(0)$, for all $\lambda_k \ge 0, k = 1, 2$. Then every pair of tolls, $(\delta_1, \delta_2)$, such that $\delta_1 - \delta_2 = G_2(0) - G_1(0)$ generates a Nash equilibrium for the competing facilities. As a consequence, there exist Nash equilibria with arbitrarily small total arrival rate in which at least one of the facilities earns an arbitrarily large profit.

### Proof

Consider an arbitrary pair of tolls, $(\delta_1, \delta_2)$, such that $\delta_1 - \delta_2 = G_2(0) - G_1(0)$. Let $\lambda, \lambda_1, \text{and } \lambda_2$ be a solution to the conditions,

$U'(\lambda) = \delta_1 + G_1(0), \qquad (6.56)$
$U'(\lambda) = \delta_2 + G_2(0), \qquad (6.57)$
$\lambda = \lambda_1 + \lambda_2, \qquad (6.58)$
$\lambda_k \ge 0, \qquad k = 1, 2. \qquad (6.59)$

Then we have an individually optimal equilibrium. Note that $\lambda$ is unique but $\lambda_1$ and $\lambda_2$ may be any nonnegative numbers summing to $\lambda$.

We need to show that neither facility has an incentive to deviate unilaterally from its choice of toll, assuming the other facility does not change its toll. Obviously, there is no incentive for either facility to increase its toll, as this would result in all the traffic going to the other facility. What about a decrease in the toll? Suppose facility 1 decreases its toll from $\delta_1$ to $\delta_1 - \epsilon_1$, for some $\epsilon_1 > 0$. As a result the total arrival rate will change to $\lambda + \epsilon$, for some $\epsilon > 0$, and all of the traffic will go to facility 1. The new individually optimal equilibrium will satisfy the conditions

$U'(\lambda + \epsilon) = \delta_1 + \epsilon_1 + G_1(0) < \delta_2 + G_2(0) = U'(\lambda),$

with $\lambda_1 = \lambda + \epsilon$ and $\lambda_2 = 0$. The additional profit earned by facility 1 will be

$(\lambda + \epsilon)[U'(\lambda + \epsilon) - G_1(0)] - \lambda_1(U'(\lambda) - G_1(0)) = (\lambda + \epsilon)U'(\lambda + \epsilon) - \lambda_1 U'(\lambda) - \epsilon G_1(0).$

But, since $(\lambda + \epsilon)[U'(\lambda + \epsilon)]$ is a decreasing function of $\epsilon$, this additional profit is maximized by letting $\epsilon \to 0$. Thus, facility 1 will want to choose a vanishingly small $\epsilon$ to accomplish the goal of capturing all of the traffic while maximizing its profit. The result is that in the limit the toll at facility 1 remains equal to $\delta_1$, but now facility 1 has arrival rate $\lambda_1 = \lambda$. The associated individually optimal equilibrium solution still satisfies the conditions (6.56)-(6.59), with the same values of $\delta_1, \delta_2$, and $\lambda$, but now with $\lambda_1 = \lambda$ and $\lambda_2 = 0$.

Of course, the same argument applies to facility 2: given a fixed value of $\delta_1$, it will maximize its profit by choosing a toll $\delta_2 - \epsilon_2$ and letting $\epsilon_2 \to 0$. The associated individually optimal equilibrium solution will have the same values of $\delta_1, \delta_2$, and $\lambda$, but now with $\lambda_1 = 0$ and $\lambda_2 = \lambda$. $\blacksquare$

Perhaps this behavior is best understood in the context of a best-reply discrete-time dynamic algorithm (cf. Chapter 3) in which the facilities alternate their choices of toll. The result will be that the tolls and the total arrival
