

| $u_1$ | 0 | 1 | 0 | -1 | 0 | 1 | 0 | 3 | 0 | 2 |
|---|---|---|---|---|---|---|---|---|---|---|
| $z_0$ | 0 | -1 | 0 | 0 | 0 | 0 | 0 | -1 | 1 | 1 |
| $x_1$ | 1 | -1 | 0 | 0 | 2 | 0 | -1 | -1 | 0 | 3 |
| $x_2$ | 0 | -1 | 1 | 0 | 1 | 0 | 0 | -1 | 0 | 3 |

At this point, since \( u_2 \) just left the basis at the previous iteration, we enter \( y_2 \) and achieve ray termination. By Theorem 11.2.4 (with \( H \equiv 0 \)), since the primal is feasible (verified by Phase 1 or graphically in this case), we conclude that the primal is unbounded.

## 11.5 Let P and PKKT denote the following given problems:

**P:** Minimize \( f(x) = c'x + \frac{1}{2}x'Hx \)
subject to \( Ax = b \)
\( x \ge 0 \),

and

**PKKT:** Minimize \( g(x, u, v) = c'x - b'u \)
subject to \( Ax = b \)
\( Hx + A'u - v = -c \)
\( v'x = 0 \)
\( x \ge 0, v \ge 0, u \) unrestricted.

- a. From the KKT system formulation for Problem P we can assert that \( (x, u, v) \) is a feasible solution for Problem PKKT if and only if \( x \) is a KKT point for Problem P. Furthermore, if a triple \( (x, u, v) \) is feasible for PKKT, then we necessarily have \( u'Ax = u'b \), and \( x'Hx + x'A'u = -x'c \), which yields \( x'Hx = -(c'x + b'u) \). Therefore, for any such \( (x, u, v) \), the objective function \( f(x) \) can be rewritten as \( f(x) = c'x - \frac{1}{2}(c'x + b'u) = \frac{1}{2}(c'x - b'u) = \frac{1}{2}g(x, u, v) \). Therefore, an optimal solution for Problem PKKT is a KKT point for Problem P having the smallest value of the function \( f(x) \).

Furthermore, since the KKT conditions are necessary for Problem P, we can pose the global optimization of Problem P as finding a KKT solution having the least objective value. But this is precisely what Problem PKKT accomplishes. Hence, for any symmetric matrix $H$, Problem PKKT determines a global optimum for Problem P.

- b. Evident from Part (a). Also, based on Dorn's duality (see Chapter 6), this is like minimizing the difference between the primal and dual objective values over the primal and dual space, in addition to complementary slackness, based on the dual problem written as $\min \{ \frac{1}{2}x'Hx + u'b : Hx + A'u - v = -c, v \ge 0, u \text{ unrestricted} \}$.

- c. For the given problem, we have the following:

```
**P:** Minimize $f(x) =$
$-(x_1 - 2)^2 - (x_2 - 2)^2 = -x_1^2 - x_2^2 + 4x_1 + 4x_2 - 8$
subject to
$-2x_1 + x_2 + x_3 = 4$
$3x_1 + 2x_2 + x_4 = 12$
$3x_1 - 2x_2 + x_5 = 6$
$(x_1, x_2, x_3, x_4, x_5) \ge 0$
```

and (with the objective written as $\frac{1}{2}g \equiv f$), we have,

```
**PKKT:** Minimize $\frac{1}{2}[4x_1 + 4x_2 - 4u_1 - 12u_2 - 6u_3] - 8$
subject to
$-2x_1 + x_2 + x_3 = 4$
$3x_1 + 2x_2 + x_4 = 12$
$3x_1 - 2x_2 + x_5 = 6$
$-2x_1 - 2u_1 + 3u_2 + 3u_3 - v_1 = -4$
$-2x_2 + u_1 + 2u_2 - 2u_3 - v_2 = -4$
$x_1 v_1 = x_2 v_2 = x_3 u_1 = x_4 u_2 = x_5 u_3 = 0$
$(x, u, v) \ge 0.$
```

As per Exercise 11.4, we can solve PKKT using a branch-and-bound algorithm based on the dichotomy that one or the other of each complementary pair of variables is zero. However, in this case, viewing the problem in the $(x_1, x_2)$-space and noting that the objective function of Problem P is concave, we must have an extreme point optimum. Graphically, the optimum to Problem P is given by $(x_1^*, x_2^*) = (\frac{4}{7}, \frac{36}{7}), \text{ with } (x_3^*, x_4^*, x_5^*) = (0, 0, \frac{102}{7}), (v_1^*, v_2^*) = (0, 0), \text{ and } (u_1^*, u_2^*, u_3^*) = (\frac{172}{49}, \frac{68}{49}, 0), \text{ with objective value (in P and PKKT) being equal to } \frac{-584}{49}.$

## 11.12 a.

Let $1_p$ denote a $p \times 1$ vector of ones. An equilibrium pair $(\overline{x}, \overline{y})$ for a bimatrix game with loss matrices A and B can be characterized as follows:

- \overline{x} solves P1: Minimize $x^T A \overline{y}$
  subject to $-1_m^T x \ge -1 \leftarrow v_1$ (1)
  $1_m^T x \ge 1 \leftarrow v_2$ (2)
  $x \ge 0$

- \overline{y} solves P2: Minimize $\overline{x}^T B y$
  subject to $-1_n^T y \ge -1 \leftarrow v_3$ (3)
  $1_n^T y \ge 1 \leftarrow v_4$ (4)
  $y \ge 0$

where $(v_1, v_2)$ and $(v_3, v_4)$ are dual variables associated with the constraints of P1 and P2, respectively, and where the respective dual problems are given as follows:

- D1: Maximize $v_2 - v_1$
  subject to $-1_m v_1 + 1_m v_2 \le A^T \overline{y}$ (5)
  $(v_1, v_2) \ge 0$

- D2: Maximize $v_4 - v_3$
  subject to $-1_n v_3 + 1_n v_4 \le B^T \overline{x}$ (6)
  $(v_3, v_4) \ge 0$

Writing the primal-dual feasibility and complementary slackness necessary and sufficient optimality conditions for the above pair of primal and dual problems, and denoting surplus variables $s_1, s_2, s_3,$ and $s_4$ for the constraints (1) – (4), respectively, and slack variables $w_1$ and $w_2$ for the constraints (5) and (6), respectively, we have that \((\bar{x}, \bar{y})\) is an equilibrium pair if and only if there exist nonnegative variables \(v_1, v_2, v_3, v_4, s_1, s_2, s_3, s_4, w_1,\) and \(w_2\) such that

```
-A\bar{y} - 1_m v_1 + 1_m v_2 + w_1 = 0
-B'\bar{x} - 1_n v_3 + 1_n v_4 + w_2 = 0
1_m' \bar{x} + s_1 = 1
-1_m' \bar{x} + s_2 = -1
1_n' \bar{y} + s_3 = 1
-1_n' \bar{y} + s_4 = -1
\bar{x} \ge 0, \bar{y} \ge 0, (s_1, s_2, s_3, s_4) \ge 0,
(v_1, v_2, v_3, v_4) \ge 0, w_1 \ge 0, w_2 \ge 0,
s_1 v_1 = s_2 v_2 = s_3 v_3 = s_4 v_4 = \bar{x}' w_1 = \bar{y}' w_2 = 0,
```

where \(\bar{x} \in R^n, \bar{y} \in R^n, w_1 \in R^m, w_2 \in R^n, \{s'_1, s'_2, s'_3, s'_4, v'_1, v'_2, v'_3, v'_4\} \subseteq R,\) and where \(A\) and \(B\) are \(m \times n\) matrices. The above system represents a linear complementarity problem of the type

```
w - Mz = q, w \ge 0, z \ge 0, \text{and } w'z \ge 0, (7)
```

where \(w' = [w'_1 w'_2 s'_1 s'_2 s'_3 s'_4], z' = [\bar{x}' \bar{y}' v_1 v_2 v_3 v_4], q' = [0' 0' 1 -1 1 -1], \text{and}\)

```
M = \left[ \begin{array}{cccccc}
0 & A & 1_m & -1_m & 0 & 0 \\
B' & 0 & 0 & 0 & 1_n & -1_n \\
-1_m' & 0 & 0 & 0 & 0 & 0 \\
1_m' & 0 & 0 & 0 & 0 & 0 \\
0 & -1_n' & 0 & 0 & 0 & 0 \\
0 & 1_n' & 0 & 0 & 0 & 0
\end{array} \right]
```

and where 0 denotes a zero matrix of appropriate order.

- b. For any \( z' = [\bar{x}' \bar{y}' v_1 v_2 v_3 v_4] \) we have \( z'Mz = \bar{x}'A\bar{y} + \int_m \bar{v}(v_1 - v_2) + \bar{x}'B\bar{y} + \int_n \bar{v}(v_3 - v_4) + \int_m \bar{v}(v_1 - v_1) + \int_n \bar{v}(v_4 - v_3) = \bar{x}'(A + B)\bar{y} \). Hence, the matrix \( M \) is copositive if the matrix \( A + B \) is nonnegative. However, even then, the matrix \( M \) is not necessarily copositive plus. To see this, note that \( (M + M')z = [\bar{x}'(A' + B') \bar{x}'(A + B) 0 0 0] \). Hence, \( (M + M')z \neq 0 \) if and only if \( [\bar{x}'(A' + B'), \bar{x}'(A + B)] \neq 0 \). However, for example, consider the following matrix \( A + B \):
\( A + B = \begin{bmatrix} 2 & 4 \\ 0 & 10 \end{bmatrix} \). Here for \( \bar{x}' = [0 1] \) and \( \bar{y}' = [1 0] \), we have \( z'Mz = \bar{x}'(A + B)\bar{y} = 0 \), with \( z \ge 0 \) (for any \( (v_1', v_2', v_3', v_4') \ge 0 \)), but \( \bar{x}'(A + B) = [0 10] \) and \( \bar{y}'(A' + B') = [2 0] \), i.e., \( [M + M']z \neq 0 \), which means that the matrix \( M \) in this example is not copositive plus. Nonetheless, for every bimatrix game, there exists an equilibrium pair as proven in Game Theory by Guillermo Owen (Academic Press, Second Edition, 1982).

- c. For the given matrices \( A \) and \( B \), the equilibrium-finding pairs of LPs P1 and P2 from Part (a) are given as follows:

\( (\bar{x}_1, \bar{x}_2) \) solves P1:
Minimize \( x_1(3\bar{y}_1 + 2\bar{y}_2 + 3\bar{y}_3) + x_2(\bar{y}_1 + 3\bar{y}_2 + 4\bar{y}_3) \)
subject to \( x_1 + x_2 = 1 \leftarrow u_1 \)
\( (x_1, x_2) \ge 0 \).

\( (\bar{y}_1, \bar{y}_2, \bar{y}_3) \) solves P2:
Minimize \( (2\bar{x}_1 + 3\bar{x}_2)y_1 + (4\bar{x}_1 + 2\bar{x}_2)y_2 + (3\bar{x}_1 + \bar{x}_2)y_3 \)
subject to \( y_1 + y_2 + y_3 = 1 \leftarrow u_2 \)
\( (y_1, y_2, y_3) \ge 0 \).

The duals D1 and D2 to Problems P1 and P2 are respectively given as follows:

D1: Maximize \( u_1 \)
subject to \( u_1 \le 3\bar{y}_1 + 2\bar{y}_2 + 3\bar{y}_3 \leftarrow x_1 \)
\( u_1 \le \bar{y}_1 + 3\bar{y}_2 + 4\bar{y}_3 \leftarrow x_2 \)

