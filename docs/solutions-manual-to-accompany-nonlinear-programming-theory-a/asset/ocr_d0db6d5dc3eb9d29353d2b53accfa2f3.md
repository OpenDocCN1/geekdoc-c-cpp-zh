$(x_1^*, x_2^*) = (\frac{4}{7}, \frac{36}{7}), \text{ with } (x_3^*, x_4^*, x_5^*) = (0, 0, \frac{102}{7}), (v_1^*, v_2^*) = (0, 0), \text{ and } (u_1^*, u_2^*, u_3^*) = (\frac{172}{49}, \frac{68}{49}, 0), \text{ with objective value (in P and PKKT) being equal to } \frac{-584}{49}.$

# 11.12 a.

Let $1_p$ denote a $p \times 1$ vector of ones. An equilibrium pair $(\bar{x}, \bar{y})$ for a bimatrix game with loss matrices A and B can be characterized as follows:

```
\bar{x} \text{ solves P1: Minimize } x^T A \bar{y}
\text{subject to } -1_m^T x \ge -1 \leftarrow v_1 \quad (1)
1_m^T x \ge 1 \leftarrow v_2 \quad (2)
x \ge 0
```

```
\bar{y} \text{ solves P2: Minimize } x^T B y
\text{subject to } -1_n^T y \ge -1 \leftarrow v_3 \quad (3)
1_n^T y \ge 1 \leftarrow v_4 \quad (4)
y \ge 0
```

where $(v_1^*, v_2)$ and $(v_3, v_4)$ are dual variables associated with the constraints of P1 and P2, respectively, and where the respective dual problems are given as follows:

```
D1: Maximize $v_2 - v_1$
subject to $-1_n v_1 + 1_m v_2 \le 4 \bar{A} \bar{y} \quad (5)$
$(v_1^*, v_2) \ge 0$
```

```
D2: Maximize $v_4 - v_3$
subject to $-1_n v_3 + 1_n v_4 \le B^T \bar{x} \quad (6)$
$(v_3, v_4) \ge 0$
```

Writing the primal-dual feasibility and complementary slackness necessary and sufficient optimality conditions for the above pair of primal and dual problems, and denoting surplus variables $s_1, s_2, s_3, \text{and } s_4$ for the constraints (1) - (4), respectively, and slack variables $w_1 \text{and } w_2$ for the constraints (5) and (6), respectively, we