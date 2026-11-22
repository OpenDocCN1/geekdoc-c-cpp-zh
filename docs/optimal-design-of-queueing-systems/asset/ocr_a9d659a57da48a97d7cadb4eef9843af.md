The solutions to this equation (note that the solution need not be unique) are the candidates for an interior facility-optimal value of \(\lambda_1\). The facility-optimal value of \(\lambda_2\) can then be found using the equation, \(\lambda_1 + \lambda_2 = \lambda\).

# **Remark 11** Note that equations (6.46) and (6.47) can also be combined to yield the following interesting relationship between the facility-optimal tolls and arrival rates at the two facilities:

```
\(\frac{\delta_1}{\lambda_1} = \frac{\delta_2}{\lambda_2}.\)
```

Note also that the full price \(\pi\) for this problem satisfies the equations

```
\(\pi = G_1(\lambda_1) + \lambda_1 G'_1(\lambda_1) + \lambda_1 G'_2(\lambda_2),\)
\(\pi = G_2(\lambda_2) + \lambda_2 G'_2(\lambda_2) + \lambda_2 G'_1(\lambda_1).\)
```

The toll at facility 1 has two components: the external effect, \(\lambda_1 G'_1(\lambda_1)\), of a marginal increase in \(\lambda_1\) on waiting costs at that facility, and a second component, \(\lambda_1 G'_2(\lambda_2)\), which measures the increase in waiting costs at facility 2 caused by a marginal increase in \(\lambda_1\).

# **Remark 12** Let us look again at the optimization problem for facility 1 (given a fixed value of \(\delta_2\)) expressed in terms of the decision variable, \(\lambda_1\):

```
\(\max_{\{\lambda_1\}} \lambda_1(\delta_2 + G_2(\lambda - \lambda_1) - G_1(\lambda_1))\)
s.t. \(0 \le \lambda_1 \le \lambda.\)
(6.49)
```

Consider the following “surrogate” utility function for facility 1:

```
\(U_1(\lambda_1) := \int_0^{\lambda_1} (\delta_2 + G_2(\lambda - \nu_1) d\nu_1, 0 \le \lambda_1 \le \lambda.\)
```

Then

```
\(U'_1(\lambda_1) = \delta_2 + G_2(\lambda - \lambda_1), 0 \le \lambda_1 \le \lambda,\)
```

and the optimization problem (6.49) can be rewritten as:

```
\(\max_{\{\lambda_1\}} \lambda_1 U'_1(\lambda_1) - \lambda_1 G_1(\lambda_1)\)
s.t. \(0 \le \lambda_1 \le \lambda.\)
```

Since \(G_2(\cdot)\) is a nonnegative, nondecreasing, and continuous function, the function, \(U_1(\lambda_1)\), is nondecreasing, concave, and differentiable and thus satisfies the default assumptions for a utility function. We can therefore interpret the optimization problem for facility 1 as that of finding a facility optimal arrival rate for a single facility with utility function, \(U_1(\lambda_1)\), waiting-cost function, \(G_1(\lambda_1)\), and a maximal arrival rate, \(\lambda\). As we have remarked many times already, this problem is in turn equivalent to a social optimization problem with transformed utility function, \(\bar{U}_1(\lambda_1) := \lambda_1 U'_1(\lambda_1)\). In general, however, \(\bar{U}_1(\lambda_1)\) may be neither nondecreasing nor concave. If it is concave, then the solution to the optimization problem for facility 1, with \(\delta_2\) fixed, is unique. Of