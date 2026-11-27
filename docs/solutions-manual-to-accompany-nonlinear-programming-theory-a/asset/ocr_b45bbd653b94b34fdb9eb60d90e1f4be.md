```
\frac{-5x_2}{(2x_1 + x_2 + 6)^2} + 2u_1 - u_2 - u_3 = 0
\frac{5x_1 + 15}{(2x_1 + x_2 + 6)^2} + u_1 + 2u_2 - u_4 = 0
2x_1 + x_2 \le 12
-x_1 + 2x_2 \le 4
x_1 \ge 0, x_2 \ge 0, u_i \ge 0 \text{ for } i = 1, 2, 3, 4
u_1(2x_1 + x_2 - 12) = 0, u_2(-x_1 + 2x_2 - 4) = 0, u_4 x_1 = 0, u_4 x_2 = 0.
```

Substituting (6, 0) for \((x_1, x_2)\) into this KKT system yields the following unique values for the Lagrangian multipliers: \(u_1 = u_2 = u_3 = 0\), and \(u_4 = 5/6\). Since \(u_i \ge 0, \forall i = 1, 2, 3, 4\), we conclude that (6, 0) is indeed a KKT point, and therefore, by Part (a), it solves the given problem. Hence, by the above argument, any point on the line segment joining \((0, 0)\) and \((6, 0)\) is an optimal solution.

# 4.9 Note that \(c \neq 0\), as given.

+   a. Let \(f(d) = -c'd\), and \(g(d) = d'd - 1\). The KKT system for the given problem is as follows:

```
-c + 2du = 0
d'd \le 1
u(d'd - 1) = 0
u \ge 0.
```

\(d = \bar{d} \equiv c/\|c\|\) and \(u = \bar{u} \equiv \|c\|/2\) yields a solution to this system. Hence, \(\bar{d}\) is a KKT point. Moreover, \(\bar{d}\) is an optimal solution, because it is a KKT point and sufficiency conditions for optimality are met since \(f(d)\) is a linear function, hence it is pseudoconvex, and \(g(d)\) is a convex function, hence it is quasiconvex. Furthermore, \(\bar{d}\) is the unique global optimal solution since the KKT system provides necessary and sufficient conditions for optimality in this case, and \(\bar{d} = c/\|c\|, \bar{u} = \|c\|/2\) is its unique solution. To support this statement, notice that if \(u > 0\), then \(d'd = 1\), which together with the first equation results in \(d = c/\|c\|\) and \(u = \|c\|/2\). If \(u = 0\), then the first equation is inconsistent regardless of \(d\) since \(c \neq 0\).