# 7.5 Facility Optimal Arrival Rates and Routes

The modeling and analysis of facility optimal arrival rates and routes in a single-class network of queues is, for the most part, a straightforward extension of the case of parallel facilities, which we considered in Chapter 6. We shall consider both cooperating and competing facilities and concentrate on models, techniques, and results that illustrate what can change when one generalizes from parallel facilities to an arbitrary network.

# 7.5.1 Cooperating Facilities

Suppose a single operator (or a team of cooperating operators) sets the tolls, $\delta_j$, for all facilities $j \in J$. The goal is to maximize the total profit. We assume that the costs of operating the facilities are fixed. Then maximizing the total profit is equivalent to maximizing the total revenue,

```
$$\sum_{j \in J} \nu_j \delta_j,$$
```

received from the tolls paid by the entering customers.

Assuming (as usual) that the arriving customers are individual optimizers, any particular set of values $\delta_j, j \in J$, for the tolls will result in arrival rates, $\lambda_r, r \in R$, that satisfy the equilibrium conditions, (7.2)-(7.5). To keep the exposition simple, we focus on the case where the total arrival rate, $\lambda$, is positive. Then the equilibrium conditions may be written in the following form:

```
$$\begin{aligned} U'(\lambda) &= \pi , \\ \sum_{r \in R} \lambda_r &= \lambda , \\ \sum_{j: j \in r} (\delta_j + G_j(v_j)) \ge \pi , r \in R , \\ \lambda_r \left( \sum_{j: j \in r} (\delta_j + G_j(v_j)) - \pi \right) &= 0 , r \in R , \\ \sum_{r: j \in r} \lambda_r &= \nu_j , j \in J , \\ \lambda_r \ge 0 , r \in R . \end{aligned}$$
```

Thus, we have the following formulation of the facility optimization problem:

```
$$\begin{aligned} \max_{\{x, \lambda, \lambda_r, r \in R, \delta_j, j \in J\}} \sum_{j \in J} \nu_j \delta_j \\ \text{s.t. } \lambda_r \left( \sum_{j: j \in r} (\delta_j + G_j(v_j)) - \pi \right) &= 0 , r \in R , \end{aligned}$$
```