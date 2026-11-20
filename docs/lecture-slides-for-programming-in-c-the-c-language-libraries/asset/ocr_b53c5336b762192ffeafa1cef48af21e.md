![](bbox=[0.36, 0.1, 0.63, 0.35])

+   given four points $a = (a_x, a_y)$, $b = (b_x, b_y)$, $c = (c_x, c_y)$, and $d = (d_x, d_y)$ in $\mathbb{R}^2$, determine whether $d$ is inside, outside, or on the circle through $a$, $b$, and $c$

+   can be determined from sign of determinant of 3 x 3 matrix

+   project points $a$, $b$, $c$, and $d$ upwards (in third dimension) onto paraboloid $f(x, y) = x^2 + y^2$ to obtain four points (in $\mathbb{R}^3$) $a'$, $b'$, $c'$, and $d'$; then perform 3-dimensional orientation test on resulting four points

+   inCircle(a,b,c,d) = orient3d(a',b',c',d'), where $a' = (a_x, a_y, a_x^2 + a_y^2)$, $b' = (b_x, b_y, b_x^2 + b_y^2)$, $c' = (c_x, c_y, c_x^2 + c_y^2)$, and $d' = (d_x, d_y, d_x^2 + d_y^2)$

+   if inCircle(a,b,c,d) is positive, negative, or zero, then $d$ lies respectively inside, outside, or on the circle through $a$, $b$, and $c$