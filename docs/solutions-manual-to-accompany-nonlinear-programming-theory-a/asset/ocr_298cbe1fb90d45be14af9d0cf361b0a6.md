$d^k \to \overline{d} = [1, 1, -1, -1]^t$. However, in the limit at $\overline{x}$, we have that $\overline{d}$ is not a feasible direction since $\overline{x}_4 = 0$ and $\overline{d}_4 = -1$. In fact, for $\overline{x}$, the algorithm would use the same basis as above and compute the same r-vector, but since $\overline{x}_4 = 0$ and $r_4 > 0$, it would select
$d_N = [1 \quad 0]^t, x_4^t$, and so $d_B = [-1 \quad 0]^t$, thus yielding the direction
$d = [1, 0, -1, 0]^t \neq \overline{d}$. Hence, the given direction-finding map is not closed.

**10.52** Since $Bx_B + Nx_N = b$, we obtain $x_B = B^{-1}b - B^{-1}Nx_N$. To guarantee that all variables take on nonnegative values only, we need to require that $B^{-1}b - B^{-1}Nx_N \ge 0$ and $x_N \ge 0$. Furthermore, by substituting $B^{-1}b - B^{-1}Nx_N$ for $x_B$ into the objective function we obtain an equivalent problem $P(x_N)$ in the nonbasic variable space.

+   a. At the current solution $\overline{x}_N$, letting $J_{nb} \equiv \{j : x_j \text{ is nonbasic}\}$, $J_0 \equiv \{j \in J_{nb} : \overline{x}_j = 0\}$, and $J_+ \equiv \{j \in J_{nb} : \overline{x}_j > 0\}$, we have (noting that $\overline{x}_B > 0$), the set of binding constraints are given by $x_j \ge 0$ for $j \in J_0$. Further, by the chain rule for differentiation, we obtain

```
\(\nabla F(x_N)' = -\nabla_B f(B^{-1}b - B^{-1}Nx_N, x_N)' B^{-1}N\)
\(+\nabla_N f(B^{-1}b - B^{-1}Nx_N, x_N)'\).
```

From the above equation it follows that $\nabla F(x_N) = r_N$ in the reduced gradient method.

+   b. The KKT system for $P(x_N)$ is given as follows:

```
$-(B^{-1}N)'\nabla_B f(B^{-1}b - B^{-1}Nx_N, x_N)$
\(+\nabla_N f(B^{-1}b - B^{-1}Nx_N, x_N) + (B^{-1}N)'u - w = 0;\)
\(B^{-1}b - B^{-1}Nx_N \ge 0;\)
\(x_N \ge 0, u \ge 0, w \ge 0,\)
```