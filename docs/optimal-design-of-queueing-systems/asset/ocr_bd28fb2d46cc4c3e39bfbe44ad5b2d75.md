When all arrival rates are positive, we can use the constraint, \(\pi = \delta_j + G_j(\lambda_j)\), to substitute for \(\delta_j\) in the objective function. Then an equivalent formulation of the optimization problem for facility \(j\) is the following:

```
\(\begin{aligned}
\max_{\{\pi, \lambda, \mu_j, \delta_j, \lambda_k, k \in J\}} & \quad \lambda_j (\pi - G_j(\lambda_j, \mu_j)) \\
\text{s.t.} & \quad U'(\lambda) = \pi, \\
& \quad \pi = \delta_k + G_k(\lambda_k), \quad k \in J, \\
& \quad \sum_{k \in J} \lambda_k = \lambda,
\end{aligned}\)
(F_j)
```

with \(\delta_k, \mu_k, k \neq j\), fixed. In this case, the set \((\mu_j, \delta_j), j \in J\), constitutes a Nash equilibrium for the competing facility operators if, together with a set of arrival rates \(\lambda_j, j \in J\), total arrival rate \(\lambda\), and full price \(\pi\), they simultaneously solve the optimization problems (F_j) for all \(j \in J\).

We shall consider only the case of a fixed total arrival rate. The analysis of the case of a variable total arrival rate can be carried out by a combination of the techniques used for a fixed total arrival rate with those used in Section 6.1.3.7 for the case of fixed service rates and a variable total arrival rate. We leave this to the reader.

# 6.3.3.6 Competing Facilities: Fixed Total Arrival Rate

In this subsection we consider the competitive facility-optimal solution in the case of a fixed total arrival rate \(\lambda\). We focus on the case in which all facility arrival rates are positive.

We shall begin our analysis with the special case \(n=2\). In this case the optimization problem for facility 1 takes the form,

```
\(\begin{aligned}
\max_{\{\pi, \mu_1, \delta_1, \lambda_j, j=1,2\}} & \quad \lambda_1 \delta_1 - c_1(\lambda_1) \\
\text{s.t.} & \quad \pi = \delta_1 + G_1(\lambda_1, \mu_1), \\
& \quad \pi = \delta_2 + G_2(\lambda_2, \mu_2), \\
& \quad \lambda_1 + \lambda_2 = \lambda,
\end{aligned}\)
```

with \(\mu_2\) and \(\delta_2\) fixed. Using the equality constraints to eliminate the variables \(\pi\) and \(\lambda_2\), we obtain the following equivalent formulation:

```
\(\begin{aligned}
\max_{\{\lambda_1, \mu_1, \delta_1\}} & \quad \lambda_1 \delta_1 - c_1(\mu_1) \\
\text{s.t.} & \quad \delta_1 = \delta_2 + G_2(\lambda - \lambda_1, \mu_2) - G_1(\lambda_1, \mu_1), \\
& \quad 0 \le \lambda_1 \le \lambda.
\end{aligned}\)
```

Using the equality constraint to substitute for \(\delta_1\) in the objective function yields

```
\(\begin{aligned}
\max_{\{\lambda_1, \mu_1\}} & \quad \lambda_1 (\delta_2 + G_2(\lambda - \lambda_1, \mu_2) - G_1(\lambda_1, \mu_1)) - c_1(\mu_1) \\
\text{s.t.} & \quad \delta_1 = \delta_2 + G_2(\lambda - \lambda_1, \mu_1) - G_1(\lambda_1, \mu_1),
\end{aligned}\)
```