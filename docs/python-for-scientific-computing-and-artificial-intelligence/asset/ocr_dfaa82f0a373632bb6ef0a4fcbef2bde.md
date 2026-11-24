# Solutions:

[\frac{2}{3} + \frac{\sqrt{79}}{3}, -\frac{\sqrt{79}}{3}].

# 3. Simultaneous Equations and Inequalities:

(a) Solve the simultaneous equations: 2x + y = 4 and x^2 - y = 4.

(b) Solve the inequality: x^2 - 4x + 1 >= x - 3.

```
from sympy import *
x , y = symbols("x y")
solve((2 * x + y - 4 , x**2 - y - 4) , x , y)
solve((x**2 - 4 * x + 1 >= x - 3) , x)
```

# Solutions:

(a) [(-4, 12], (2, 0)]; (b) {4 <= x /\ x < \infty} \/ \sqrt{x} <= 1 /\ -\infty < x}.

4. Coordinate Geometry: Plot the circle x^2 + y^2 - 2x - 2y - 23 = 0 and the tangent line 4x - 3y - 26 = 0 on one graph. See Figure 4.1.

```
import numpy as np
import matplotlib.pyplot as plt
# Set the dimensions of the figure.
fig = plt.figure(figsize = (6, 6))
x, y = np.mgrid[-6:8:100j, -6:8:100j]
z = x**2 + y**2 - 2 * x - 2 * y
# You can plot multiple contours if desired.
plt.contour(x, y, z, levels = [23])
x = np.linspace(2, 8, 100)
y = (4 * x - 26) / 3
plt.plot(x, y)
plt.xlabel("x")
plt.ylabel("y")
plt.show()
```

5. Trigonometry: Plot the functions y = 2sin(3t) and y = 3cos(2t - \pi) on one graph. See Figure 4.2.

```
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(-2 * np.pi, 2 * np.pi, 100)
# LaTeX code in labels.
plt.plot(t, 2 * np.sin(3 * t), label = "$2\sin(3t)$")
plt.plot(t, 3 * np.cos(2 * t - np.pi), label = "$3\cos(2t-\pi)$")
legend = plt.legend()
plt.show()
```