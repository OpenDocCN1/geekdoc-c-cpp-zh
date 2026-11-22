As in the model with fixed arrival rate, we find that the facility-optimal tolls are given by

```
\(\delta_j = \pi - G_j(\lambda_j) = \pi - \alpha + \lambda_j G'_j(\lambda_j), \quad j \in J,\)
```

where we have used (6.43). Now, however, instead of being arbitrary, \(\pi\) must satisfy equation (6.44). Combining these two equations yields the following expression for the tolls:

```
\(\delta_j = \lambda(-U''(\lambda)) + \lambda_j G'_j(\lambda_j), \quad j \in J.\)
```

Recall that the socially optimal toll at facility \(j\) is just the external effect, \(\lambda_j G'_j(\lambda_j)\). Just as in the single-facility model of Chapter 2, we see that in the facility-optimal case the extra nonnegative term,

```
\(\lambda(-U''(\lambda)),\)
```

is added to each of the tolls.

What is the effect of this addition to the tolls on the optimal total arrival rate? In the case of social optimality, the full price \(\lambda\) associated with arrival rate \(\lambda\) is given by \(\alpha(\lambda)\), the value of \(\alpha\) that makes \(\sum_{j \in J} \lambda_j = \lambda\), where each \(\lambda_j\) is the solution of equation (6.43). In the case of facility optimality, the full price associated with arrival rate \(\lambda\) is given by \(\pi(\lambda) = \alpha(\lambda) + \lambda(-U''(\lambda)) \ge \alpha(\lambda)\). Hence the supply curve for facility optimality lies uniformly above the supply curve for social optimality, from which it follows that it intersects the demand curve (the graph of \(U'(\lambda)\)) at a smaller value of \(\lambda\). (See Figure 6.1.) That is,

```
\(\lambda^* \le \lambda^*.\)
```

# 6.1.3.4 Heavy-Tailed Rewards

What happens in the multi-facility setting if \(\lambda U'(\lambda) \to \infty\) as \(\lambda \to 0\)? Recall that this is the case if the reward distribution, \(F(x) = P\{R < x\}\), has a heavy tail and \(xF(x) \to \infty\) as \(x \to \infty\) (cf. Section 2.3.3 of Chapter 2). In the single-facility model of Chapter 2 we saw that in this case the facility operator can earn an arbitrarily large profit by choosing an arbitrarily small arrival rate (equivalently, charging an arbitrarily large toll).

Not surprisingly, the same is true in the multi-facility setting with cooperating facilities. It remains to examine how the arrival rate \(\lambda\) is allocated to the various facilities as \(\lambda \to 0\). We shall find it convenient to work with the formulation of the facility optimization problem in terms of the arrival rates, \(\lambda_j, j \in J\), as the decision variables, namely Problem (F), which we rewrite here for convenience:

```
\(\begin{aligned} \max_{(\pi, \lambda_j, j \in J)} \quad & \lambda \pi - \sum_{j \in J} \lambda_j G_j(\lambda_j) \\ \text{(F) s.t.} \quad & \sum_{j \in J} \lambda_j = \lambda, \\ & U'(\lambda) = \pi, \end{aligned}\)
```