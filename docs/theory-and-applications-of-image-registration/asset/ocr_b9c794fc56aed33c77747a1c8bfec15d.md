or the $Y$-component of the corresponding point in the test image, $f_e$ and $f_i$, have the same form. Therefore, in the following, we will find single-valued function $F=f(x,y)$ that approximates/interpolates

$\{(x_i, y_i, F_i): i=1, \ldots, N\}.$

The $X$-component of the transformation is obtained by letting $F_i=X_i$ and the $Y$-component of the transformation is obtained by letting $F_i=Y_i$.

# 7.4.1 Surface Spline (SS) Interpolation

Given a set of points in the plane with associated data values as described by (7.14), the SS interpolating the points is defined by [5]

$f(x,y)=A_1+A_2x+A_3y+\sum_{i=1}^{N}B_ir_i^2\ln r_i^2,$

where $r_i^2=(x-x_i)^2+(y-y_i)^2+d^2$, and $d^2$ represents the stiffness of the surface. A SS is composed of a linear term and a weighted sum of radially symmetric (logarithmic) basis functions. In some literature, basis functions of form $r_i^2\ln r_i$ are used. Since $r_i^2\ln r_i^2=2r_i^2\ln r_i$, by renaming $2B_i$ by $B_i$ we obtain the same equation. $r_i^2\ln r_i^2$ is preferred to $r_i^2\ln r_i$ because it does not require the calculation of the square root of $r_i^2$.

SS also known as thin-plate spline describes the geometry of an elastic plate of infinite extent deforming under the imposition of vertical point loads at the data points: $\{(x_i, y_i): i=1, \ldots, N\}$. The plate deforms under the point loads and assumes height values $\{F_i: i=1, \ldots, N\}$ at the points. As the stiffness parameter $d^2$ is increased, a smoother surface is obtained. When values at the points change sharply, a more elastic plate (a smaller stiffness parameter) is required to avoid the creation of fluctuations and overshoots in the surface.

Equation (7.15) contains $N+3$ parameters. By substituting the coordinates of the $N$ points in (7.14) into (7.15), $N$ equations are obtained. Three more equations are obtained by imposing the following constraints:

$\sum_{i=1}^{N}B_i=0,$

$\sum_{i=1}^{N}x_iB_i=0,$

$\sum_{i=1}^{N}y_iB_i=0.$

Constraint (7.16) ensures that the sum of the loads applied to the plate is 0 so that the plate will not move up or down. Constraints (7.17) and (7.18) ensure that moments obtained from the point loads with respect to the $x$- and $y$-axes are zero so that the plate will not rotate under the loads.