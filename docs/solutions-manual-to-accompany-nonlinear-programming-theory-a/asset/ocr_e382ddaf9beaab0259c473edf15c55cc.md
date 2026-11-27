$u^t(B^{-1}b - B^{-1}N\bar{x}_N) = 0, x_N^t w = 0.$

Let $\bar{u}$ and $\bar{w}$ denote the Lagrange multipliers for the above system at $\bar{x}_N = \bar{x}_N$. Since $\bar{x}_B = B^{-1}b - B^{-1}N\bar{x}_N > 0$, we necessarily have $\bar{u} = 0$. Therefore, at $\bar{x}_N$, we have $\bar{w} = \nabla_N f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) -(B^{-1}N)^t \nabla_B f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N)$, so that the KKT system reduces to the following:

$\nabla_N f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) - (B^{-1}N)^t \nabla_B f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) \ge 0; \bar{x}_N^t [\nabla_N f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) - (B^{-1}N)^t \nabla_B f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N)] = 0,$

or more concisely, $r_N \ge 0$ and $\bar{x}_N^t r_N = 0$, where $r_N = \nabla_N f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) - (B^{-1}N)^t \nabla_B f(B^{-1}b - B^{-1}N\bar{x}_N, \bar{x}_N) \ge 0$.

The foregoing necessary and sufficient conditions for $\bar{x}_N$ to be a KKT point for P($x_N$) are equivalent to $r_j \ge 0$ for $j \in J_o$, and $r_j = 0$ for $j \in J_+$, which in turn are identical to the stopping rule used in the reduced gradient method (Theorem 10.6.1). Hence, this gives necessary and sufficient conditions for $(\bar{x}_B, \bar{x}_N)$ to be a KKT point for the original problem.