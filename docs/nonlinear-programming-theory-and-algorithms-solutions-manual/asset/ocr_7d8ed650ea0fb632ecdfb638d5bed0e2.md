$AA'v = Ad$.

Since \( A \) is of full row rank, the \( (m \times m) \) matrix \( AA' \) is nonsingular. Thus, \( v = (AA')^{-1} Ad \). Substituting this into (1), we get \( \hat{x} = \bar{x} + d - A'(AA')^{-1} Ad \).

**4.31** Let \( c' = \nabla_N f(\bar{x})' - \nabla_B f(\bar{x})' B^{-1} N \). The considered direction finding problem is a linear program in which the function \( c'd \) is to be minimized over the region \( \{d' : 0 \le d_j \le 1, j \in J'\} \), where \( J' \) is the set of indices for the nonbasic variables. It is easy to verify that \( c'\bar{d}_N \le 0 \) at optimality. In fact, an optimal solution to this problem is given by: \( \bar{d}_j = 0 \) if \( c_j \ge 0 \), and \( \bar{d}_j = 1 \) if \( c_j < 0, \forall j \in J \). To verify if \( \bar{d} \) is an improving direction, we need to examine if \( \nabla f(\bar{x})' \bar{d} < 0 \), where

\(\nabla f(\bar{x})' \bar{d} = [\nabla_B f(\bar{x})' \quad \nabla_N f(\bar{x})'] \begin{bmatrix} \bar{d}_B \\ \bar{d}_N \end{bmatrix} = [-\nabla_B f(\bar{x})' B^{-1} N + \nabla_N f(\bar{x})'] \bar{d}_N = c'\bar{d}_N.\)

Therefore, \( c'\bar{d}_N < 0 \) implies that \( \nabla f(\bar{x})' \bar{d} < 0 \). Hence, if \( \bar{d} \neq 0 \), then we must have \( \bar{d}_N \neq 0 \) (else \( \bar{d}_B = 0 \) as well), whence \( c'\bar{d}_N < 0 \) from above. This means that \( \bar{d} \) is an improving direction at \( \bar{x} \). Moreover, to show that \( \bar{d} \) is a feasible direction at \( \bar{x} \), first note that

\( A\bar{d} = [B \quad N] \begin{bmatrix} -B^{-1}N\bar{d}_N \\ \bar{d}_N \end{bmatrix} = -N\bar{d}_N + N\bar{d}_N = 0, \quad \text{and therefore,} \quad A(\bar{x} + \lambda\bar{d}) = b \text{ for all } \lambda \ge 0. \text{ Moreover,} \quad \bar{x} + \lambda\bar{d} = \begin{bmatrix} B^{-1}b - \lambda B^{-1}N\bar{d}_N \\ \lambda\bar{d}_N \end{bmatrix} \ge 0 \)

for \( \lambda > 0 \) and sufficiently small since \( B^{-1}b > 0 \) and \( \bar{d}_N \ge 0 \), which implies that \( \bar{x} + \lambda\bar{d} \ge 0 \) for all \( 0 \le \lambda \le \bar{\lambda} \), where \( \bar{\lambda} > 0 \). Thus, \( \bar{d} \) is a