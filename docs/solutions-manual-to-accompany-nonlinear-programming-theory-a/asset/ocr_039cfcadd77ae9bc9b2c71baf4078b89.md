$d_j = 0 \quad \text{otherwise.}$

b. Assume that $\nabla_j \neq 0$ for at least one $j$ (else $d=0$ is optimal). The direction-finding problem is given by:

Minimize $\sum_{j=1}^n \nabla_j d_j$
subject to
$d_j \le 0$ for $j$ such that $x_j = b_j$ (1)
$d_j \ge 0$ for $j$ such that $x_j = a_j$ (2)
$\sum_{j=1}^n d_j^2 \le 1$. (3)

It can be easily verified that the vector $d^* \equiv [d_j^*, j=1,...,n]$, where

$d_j^* = \begin{cases} -\nabla_j / \left( \sum_{i \in I} \nabla_i^2 \right)^{1/2} & \text{if } j \in I \\ 0 & \text{if } j \notin I, \end{cases}$

and where $I = \{j : x_j > a_j \text{ and } \nabla_j \ge 0, \text{ or } x_j < b_j \text{ and } \nabla_j < 0\}$ is a feasible solution to this problem. In order to prove that $d^*$ is an optimal solution we first show that the vector $d^*$ is a KKT point for this problem. For this purpose, let $u_j$ for $j$ such that $x_j = b_j$ or $x_j = a_j$, and $w$ denote Lagrange multipliers associated with the constraints (1) - (3), respectively. The KKT system, aside from the primal feasibility restrictions (already verified above), is given by:

\(\nabla_j + u_j + 2wd_j = 0\) for $j$ such that $x_j = b_j$
\(\nabla_j - u_j + 2wd_j = 0\) for $j$ such that $x_j = a_j$
\(\nabla_j + 2wd_j = 0\) for $j$ such that $a_j < x_j < b_j$
\(u_j d_j = 0\) and \(u_j \ge 0\) for all $j$ such that $x_j = a_j$ or $x_j = b_j$
\(w \left( \sum_{j=1}^n d_j^2 - 1 \right) = 0, w \ge 0.\)