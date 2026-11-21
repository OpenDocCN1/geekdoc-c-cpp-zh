Lagrange multipliers $\overline{u}^-$, $v^+$, and $\overline{v}^-$ all take on positive values. Now, consider the following sets:

$I^+ = \{i \in I : \overline{u}_i^- > 0\} \text{ and } I^0 = \{i \in I : \overline{u}_i^- = 0\},$

and notice that $\overline{u}_i^- > 0$ only if $i \in I^+$ and is zero otherwise.

The cone $C_\mu$ for Problem EPP as per Theorem 4.4.2 is the cone of all nonzero vectors $[d_x^T \ d_y^T \ d_z^T]$ such that

$\nabla g_i(\overline{x}')^T d_x - e_i^T d_y = 0 \quad \text{for } i \in I^+,$\n$-e_i^T d_y = 0 \quad \text{for } i = 1, ..., m,$\n$\nabla h_i(\overline{x}')^T d_x - e_i^T d_z = 0 \quad \text{for } i = 1, ..., \ell,$\n$-\nabla h_i(\overline{x}')^T d_x - e_i^T d_z = 0 \quad \text{for } i = 1, ..., \ell,$\n$\nabla g_i(\overline{x}')^T d_x - e_i^T d_y \le 0 \quad \text{for } i \in I^0,$

where $e_i$ is the $i$th unit vector. Since $e_i^T d_y = 0$ for $i = 1, ..., m$, we necessarily obtain $d_y = 0$, and furthermore, the last and the first of the above conditions reduce to $\nabla g_i(\overline{x}')^T d_x = 0$ for $i \in I^+$ and $\nabla g_i(\overline{x}')^T d_x \le 0$ for $i \in I^0$, respectively. Moreover, the third and fourth conditions yield $d_z = 0$ (upon summing these), and $\nabla h_i(\overline{x}')^T d_x = 0$ for $i = 1, ..., \ell$. Hence, the cone $C_\mu$ is the cone of all nonzero vectors $[d^T \ 0^T \ 0^T]$ such that

$\nabla g_i(\overline{x}')^T d = 0 \text{ for } i \in I^+, \nabla g_i(\overline{x}')^T d \le 0 \text{ for } i \in I^0, \text{ and } \nabla h_i(\overline{x}')^T d = 0 \text{ for } i = 1, ..., \ell.$

Next, consider the Hessian matrix of the restricted Lagrange function $L(x, y, z)$ for Problem EPP, where by (4.25), we have

$L(x, y, z) = f(x) + \mu (\sum_{i=1}^m y_i + \sum_{i=1}^\ell z_i) + \sum_{i \in I} \overline{u}_i^- (g_i(x) - y_i) - \sum_{i=1}^m \overline{u}_i^- y_i$