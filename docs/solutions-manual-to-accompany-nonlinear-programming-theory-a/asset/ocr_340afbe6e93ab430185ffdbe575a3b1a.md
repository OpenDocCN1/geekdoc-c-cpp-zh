The optimal solution is given by \((\bar{x}_1, \bar{x}_2, \bar{w}_{11}, \bar{w}_{12}, \bar{w}_{22}) = (8, 6, 192, 48, 72)\), with \(v[\text{LP}(\Omega^1)] = -216\). The solution \((\bar{x}_1, \bar{x}_2) = (8, 6)\) is a feasible solution to the original problem NQP with objective value \(-52\). Hence currently, \((x_1^*, x_2^*) = (8, 6)\), with \(v^* = -52\) and \(LB = -216\). As in Example 11.2.8, we branch on \(x_1\) at the value \(8 \in (0, 24)\) to obtain the following partitioning:

![](bbox=[0.35, 0.25, 0.65, 0.42])

# Formulation of LP(\(\Omega^2\)) :

Consider the following bound-and constraint-factor restrictions:

+   \(x_1 \ge 0\) (1a)
+   \(x_2 \ge 0\) (1b)
+   \(8 - x_1 \ge 0\) (1c)
+   \(24 + 3x_1 - 4x_2 \ge 0\) (1d)

Note that (1d) and (1c) imply that \(x_2 \le 12\) (hence, \(x_2 \le 15\) is implied), and that (1c) and \(x_2 \le 12\) imply that \(3x_1 + 8x_2 \le 24 + 96 = 120\). Hence for LP(\(\Omega^2\)), we only need to consider the \(\binom{4+1}{2} = 10\) pairwise products of (1a – d), including self-products. This yields the following formulation:

```
LP(\(\Omega^2\)) : Minimize \(-w_{11} - w_{22} + 24x_1 - 144\)
subject to \(w_{11} \ge 0\)
\(w_{12} \ge 0\)
\(8x_1 - w_{11} \ge 0\)
```