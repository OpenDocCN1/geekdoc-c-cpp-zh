![](bbox=[0.495, 0.065, 0.785, 0.645])

FIGURE 18.14 A visual representation of a situation where the splines are superior to higher-order interpolating polynomials. The function to be fit undergoes an abrupt increase at x = 0. Parts (a) through (c) indicate that the abrupt change induces oscillations in interpolating polynomials because it is limited to third-order curves with smooth transitions, a linear spline (d) provides a much more acceptable approximation.

where $m_i$ is the slope of the straight line connecting the points:

$m_i = \frac{f(x_{i+1}) - f(x_i)}{x_{i+1} - x_i} \qquad (18.27)$

These equations can be used to evaluate the function at any point between $x_0$ and $x_b$ by first locating the interval within which the point lies. Then the appropriate equation is used