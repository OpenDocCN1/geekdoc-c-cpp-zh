# 4.9.7 Singularity at Infinity and Inversion/Stereographic Projection

The singularity at infinity can be obtained via the stereographic projection (sections 19.2-19.3) or by inversion (4.495a) of a complex number (4.489b) ≡ (4.495b) relative to the origin (4.495a), implying (4.495d-g):

\(\bar{z} \equiv \frac{1}{z}, \quad z \equiv x + iy = re^{i\phi}, \quad \bar{z} \equiv \bar{x} + i\bar{y} = \bar{r}e^{i\bar{\phi}} :\) (4.495a-c)

\(\bar{x} + i\bar{y} = \frac{1}{x + iy} = \frac{x - iy}{x^2 + y^2} = \frac{x - iy}{r^2}, \quad x + iy = \frac{\bar{x} - i\bar{y}}{\bar{r}^2},\) (4.495d, e)

\(r = |z| = |\bar{z}|^{-1} = \bar{r}^{-1}, \quad \bar{\phi} = \arg(\bar{z}) = -\arg(z) = -\phi.\) (4.495f, g)

This leads to the direct (4.496a) inverse (4.496b] coordinate transformations (4.496c, d):

\(\{\bar{x}, \bar{y}\} = \bar{r}^{-2} \{x, -y\}, \quad \{x, y\} = \bar{r}^{-2} \{\bar{x}, -\bar{y}\}, \quad r\bar{r} = 1, \quad \phi + \bar{\phi} = 0,\) (4.496a-d)

and the corresponding direct (4.497a) [inverse (4.497b)] transformation matrices:

\(\frac{\partial(\bar{x}, \bar{y})}{\partial(x, y)} = \begin{bmatrix} \frac{\partial \bar{x}}{\partial x} & \frac{\partial \bar{x}}{\partial y} \\ \frac{\partial \bar{y}}{\partial x} & \frac{\partial \bar{y}}{\partial y} \end{bmatrix} = \bar{r}^{-4} \begin{bmatrix} y^2 - x^2 & -2xy \\ 2xy & y^2 - x^2 \end{bmatrix},\) (4.497a)

\(\frac{\partial(x, y)}{\partial(\bar{x}, \bar{y})} = \begin{bmatrix} \frac{\partial x}{\partial \bar{x}} & \frac{\partial x}{\partial \bar{y}} \\ \frac{\partial y}{\partial \bar{x}} & \frac{\partial y}{\partial \bar{y}} \end{bmatrix} = \bar{r}^{-4} \begin{bmatrix} \bar{y}^2 - \bar{x}^2 & -2\bar{x}\bar{y} \\ 2\bar{x}\bar{y} & \bar{y}^2 - \bar{x}^2 \end{bmatrix},\) (4.497b)

for example:

\(\frac{\partial r}{\partial x} = \frac{\partial}{\partial x} \left( (x^2 + y^2)^{1/2} \right) = |x^2 + y^2|^{-1/2} = \frac{x}{r},\) (4.497c)

\(\frac{\partial \bar{x}}{\partial x} = \frac{1}{r^2} - \frac{2x}{r^3} \frac{\partial r}{\partial x} = \frac{r^2 - 2x^2}{r^4} = \frac{y^2 - x^2}{r^4},\) (4.497d)

\(\frac{\partial \bar{x}}{\partial y} = -\frac{2x}{r^3} \frac{\partial r}{\partial y} = -\frac{2xy}{r^4}.\) (4.497e)