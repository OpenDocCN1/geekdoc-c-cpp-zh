instance, in the case of the projective transformation, we have
$X = \frac{a_1x + a_2y + a_3}{a_7x + a_8y + 1}$,

$Y = \frac{a_4x + a_5y + a_6}{a_7x + a_8y + 1}$,

or
$a_7xX + a_8yX + X = a_1x + a_2y + a_3$, (5.109)
$a_7xY + a_8yY + Y = a_4x + a_5y + a_6$, (5.110)

so the squared distance between the $i$th point and the transformation model will be
$r^2 = (a_7x_iX_i + a_8y_iX_i + X_i - a_1x_i - a_2y_i - a_3)^2$
$+(a_7x_iY_i + a_8y_iY_i + Y_i - a_4x_i - a_5y_i - a_6)^2$.

The linear parameters $a_1, \dots, a_8$ are estimated by minimizing the sum of such squared distances or residuals.

If $R$ is the sum of squared residuals, to find the parameters that minimize $R$, the gradient of $R$ with respect to each parameter is set to 0 and the obtained system of linear equations is solved. For example, a component of an affine transformation ($m=3$) is determined by solving
$\frac{\partial R}{\partial a_1} = -2\sum_{i=1}^{n}(F_i - a_1x_i - a_2y_i - a_3) = 0$,

$\frac{\partial R}{\partial a_2} = -2\sum_{i=1}^{n}(F_i - a_1x_i - a_2y_i - a_3) = 0$,

$\frac{\partial R}{\partial a_3} = -2\sum_{i=1}^{n}(F_i - a_1x_i - a_2y_i - a_3) = 0$, (5.112)

which can be written as
$\begin{pmatrix}\sum_{i=1}^{n} x_i^2 & \sum_{i=1}^{n} x_i y_i & \sum_{i=1}^{n} x_i\\ \sum_{i=1}^{n} x_i y_i & \sum_{i=1}^{n} y_i^2 & \sum_{i=1}^{n} y_i\\ \sum_{i=1}^{n} x_i & \sum_{i=1}^{n} y_i & n\end{pmatrix} \begin{pmatrix}a_1\\a_2\\a_3\end{pmatrix} = \begin{pmatrix}\sum_{i=1}^{n} x_i F_i\\ \sum_{i=1}^{n} y_i F_i\\ \sum_{i=1}^{n} F_i\end{pmatrix}$. (5.113)

In matrix form, this can be written as
$A^t\mathbf{X} = A^t\mathbf{b}$, (5.114)

where $A$ is an $n \times 3$ matrix with $A_{i1} = x_i, A_{i2} = y_i$, and $A_{i3} = 1$; $\mathbf{b}$ is an $n \times 1$ array with $\mathbf{b}_i = F_i$ and $\mathbf{X}$ is a $3 \times 1$ array of unknowns. Generally, when $f$ is a function of $m$ variables, $A_{ij}$ represents the partial derivative of $f$ with respect to the $j$th parameter when evaluated at the $i$th point.