includes the boundary terms \(\bar{U}_0\) and \(\bar{U}_{J+1}\). In that case, we let \(\bar{\mathbb{I}}\) denote the identity matrix of size \((J+2) \times (J+2)\), and write

![](bbox=[0.155, 0.155, 0.845, 0.365])

The extended second member \(\bar{F}\) is constructed by taking into account the boundary conditions: \(\bar{F}_0 = 0, \bar{F}_{J+1} = 0\) and \(\bar{F}_j = F_j = f(x_j)\) for \(j \in \{1, ..., J\}\). We can easily take into account non-homogeneous Dirichlet data by modifying the extremes of the second member \(\bar{F}\). Precisely, using the Dirichlet conditions \(u(0) = \alpha\) and \(u(1) = \beta\), we write \(\bar{F}_0 = (\lambda - \frac{k}{h^2})\alpha, \bar{F}_{J+1} = (\lambda - \frac{k}{h^2})\beta)\) Note that the resulting matrix is no longer symmetric. One way of restoring symmetry is to introduce a penalty term

![](bbox=[0.155, 0.545, 0.845, 0.745])

where we also modify the extremes of the second member \(\bar{F}_0^* = \frac{1}{\epsilon}\bar{F}_0, \bar{F}_{J+1}^* = \frac{1}{\epsilon}\bar{F}_{J+1}\) for a parameter \(0 < \epsilon \ll 1\).

NOTE 2.3 (Neumann boundary conditions).- When we use Neumann boundary conditions, the matrix \(\mathbb{A}\) must be modified. For Neumann conditions and a constant coefficient \(k\), with a constant grid step \(h\), we obtain