Note that a feasible solution must be in the unit circle centered at the origin; hence no feasible solution can have its first coordinate greater than 1. Therefore, \(\bar{x}\) (which yields the objective value of -1) is the global optimal solution.

5.15 X is an open set, the functions of nonbinding constraints are continuous at \(\bar{x}\), and the functions whose indices are in the set \(J\) are pseudoconcave at \(\bar{x}\). Therefore, by the same arguments as those used in the proof of Lemma 4.2.4, any vector \(d\) that satisfies the inequalities \(\nabla g_i(\bar{x})' d \le 0\) for \(i \in J\), and \(\nabla g_i(\bar{x})' d < 0\) for \(i \in I - J\) is a feasible direction at \(\bar{x}\). Hence, if \(\bar{x}\) is a local minimum, then the following system has no solution:

```
\nabla f(\bar{x})' d < 0
\nabla g_i(\bar{x})' d < 0 \text{ for } i \in I - J
\nabla g_i(\bar{x})' d \le 0 \text{ for } i \in J.
```

Accordingly, consider the following pair of primal and dual programs P and D, where \(y_0 \in R\) is a dummy variable:

```
**P:** Maximize \(y_0\)
subject to
\(\nabla f(\bar{x})' d + y_0 \le 0\)
\(\nabla g_i(\bar{x})' d + y_0 \le 0, \forall i \in I - J\)
\(\nabla g_i(\bar{x})' d \le 0, \forall i \in J.\)
```

```
**D:** Minimize 0
subject to
\(u_0 \nabla f(\bar{x}) + \sum_{i \in I} u_i \nabla g_i(\bar{x}) = 0\) (1)
\(u_0 + \sum_{i \in I - J} u_i = 1\) (2)
\((u_0, u_i \text{ for } i \in I) \ge 0.\) (3)
```

Then, since the foregoing system has no solution, then we must have that P has an optimal value of zero (since if \(y_0 > 0\) for a feasible solution \((y_0, d)\), then P is unbounded, which means that D is feasible, i.e., (1) - (3) has a solution. If \(u_0 > 0\) in any such solution, then \(\bar{x}\) is a KKT point and we are done. Else, suppose that \(u_0 = 0\), which implies by (2) that \(I - J \neq \emptyset\). Furthermore, letting \(d\) belong to the given nonempty set in the