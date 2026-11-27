Thus, from (1) and (2), the problem given in (11.74) is equivalent to Problem QP($x_k$), after dropping the constant term $c^T x_k + \frac{1}{2} x_k^T H x_k$ in (1) from the objective function. Therefore, if $d_k$ solves QP($x_k$), then $x_k + d_k$ solves the problem given in (11.74).

b. The necessary and sufficient KKT conditions for Problem QP($x_k$) imply at optimality that $c + H x_k + H d_k + \sum_{i \in W_k} A_i v_i^* = 0$, where $v_i^*$ for $i \in W_k$ are the optimal Lagrange multipliers associated with the constraints $A_i^T d = 0$ for $i \in W_k$. If $d_k = 0$, then $v_i^*$, $i \in W_k$, solve the system

$c + H x_k + \sum_{i \in E} A_i^* v_i^* + \sum_{i \in I_k} A_i^* v_i^* = 0.$ (3)

But the KKT system for the original problem QP at $x_k$ is given as follows (aside from the primal feasibility of $x_k$):

$c + H x_k + \sum_{i \in E} A_i^* v_i + \sum_{i \in I_k} A_i^* v_i = 0,$

$v_i \ge 0$ for all $i \in I_k$.

Therefore, if $v_i^* \ge 0$ for all $i \in I_k$, then (3) implies that $x_k$ is a KKT point for QP, and thus is optimal for this problem.

c. Consider the given feasible solution $x_k$. If the direction vector $d_k$ found as an optimal solution to Problem QP($x_k$) is not a zero vector, then a move in the direction $d_k$ is made. If $x_k + d_k$ is feasible, then readily the next iterate $x_{k+1} = x_k + d_k$ is a feasible solution. If $x_k + d_k$ is not a feasible solution, then we compute $x_{k+1} = x_k + \alpha_k d_k$, where $\alpha_k$ is the maximum step length along $d_k$ that maintains feasibility as computed via the equation given in the exercise. To verify this, note that $A_i^T x_k = b_i$ for all $i \in W_k$, and $A_i^T d_k = 0$ for all $i \in W_k$ since $d_k$ solves Problem QP($x_k$).