This problem is in the same form as the social optimization problem (S), with the utility function \(U(\lambda)\) replaced by \(\tilde{U}(\lambda) = \lambda U''(\lambda)\). If \(\tilde{U}(\lambda)\) is concave and nondecreasing, then we can apply the techniques and results derived for the social optimization problem to this relaxed version of the facility optimization problem. If \(\tilde{U}(\lambda)\) is not concave and nondecreasing, then the same techniques and many of the results still apply, with the proviso that the KKT conditions may no longer have a unique solution (cf. Section 2.1.3 of Chapter 2 and Section 6.1.3 of Chapter 6).

It remains to examine the relationship between the relaxed version (F') and the original version (F) of the facility optimization problem. To this end let \(\xi_r := \sum_{j:j \in r} \delta_j, r \in R\). That is, \(\xi_r\) is the total toll paid by a customer who chooses route \(r\). Note that the first two sets of constraints in Problem (F) (the only place where the variables, \(\delta_j, j \in J\), appear) can be written equivalently as:

```
\(\xi_r \ge \pi - \sum_{j:j \in r} G_j(\nu_j), r \in R; \quad (7.36)\)
\(= \pi - \sum_{j:j \in r} G_j(\nu_j), \text{if } \lambda_r > 0, r \in R. \quad (7.37)\)
```

Thus, if we were free to choose the route tolls, \(\xi_r\), independently, we could solve Problem (F) by first solving the relaxed Problem (F') and then choosing the \(\xi_r\) to satisfy (7.36) and (7.37). (This is the approach we were able to use in the case of a single facility in Chapter 2 and in the case of parallel facilities in Chapter 6.) The optimal value of the objective function for both problems would therefore be the same.

But in fact we cannot choose the route tolls independently, since they must satisfy the constraints,

```
\(\xi_r = \sum_{j:j \in r} \delta_j, r \in R,\)
```

where \(\delta_j \ge 0, j \in J\). That is, there must exist a set of nonnegative facility tolls such that the total toll on each route equals the sum of the facility tolls at all the facilities on that route. Whether or not this is true depends on both the topology of the network and the values of the route tolls, which are determined (nonuniquely) by (7.36) and (7.37). Therefore, in general this requirement puts additional constraints on the feasible values of the route arrival rates, \(\lambda_r, r \in R\).

To summarize:

+   1. If tolls are charged for routes, then the facility-optimal route arrival rates, \(\lambda_r, r \in R\), may be found by solving Problem (F'). Optimal route tolls may then be found by setting \(\xi_r = U'(\lambda) - \sum_{j:j \in r} G_j(\nu_j), r \in R\). All nonnegative route arrival rates are feasible for Problem (F'), since the equality constraints only serve to define \(\lambda\) and \(\nu_j, j \in J\), in terms of the \(\lambda_r, r \in R\).

+   2. If tolls are charged at the facilities, then the facility-optimal route arrival