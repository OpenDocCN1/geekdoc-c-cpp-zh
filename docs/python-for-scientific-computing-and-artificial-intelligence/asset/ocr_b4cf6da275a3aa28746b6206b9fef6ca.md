# 32. Vectors in 3D: Given \(\underline{u} = (1, -1, 4)\) and \(\underline{v} = (2, -1, 9)\), determine:

+   (a) \(5\underline{u} - 6\underline{v}\);
+   (b) \(\underline{u} \cdot \underline{v}\);
+   (c) \(\underline{u} \times \underline{v}\);
+   (d) the angle between \(\underline{u}\) and \(\underline{v}\).

```
import numpy as np
from math import acos
u = np.array([1, -1, 4])
v = np.array([2, -1, 9])
w = 5 * u - 6 * v
print("w = ", w)
print("dot(u,v)=", np.dot(u , v))
print("cross(u,v)=", np.cross(u , v))
theta = acos(np.dot(u,v)/np.linalg.norm(u) * np.linalg.norm(v)))
print("theta = ", theta, "radians")
```

Solutions: (a) [-7 1 -34]; (b) dot(u,v) = 39; (c) cross(u,v) = [-5 -1 1]; (d) \(\theta = 0.1325\) radians.

# 5.2 A-LEVEL MATHEMATICS (PART 2)

This second section covers more material from the second year A-Level syllabus by means of example.

# 33. Differential Equations: See Figure 5.5. Simple differential equations (ODEs) were introduced in Section 3.1. Here we show how to plot a solution curve to an initial value problem (IVP). Other ODEs will be solved later in the book.

The population of fish, \(P(t)\) say, in a large lake is modeled using the ODE:

\(\frac{dP}{dt} = P(1 - 0.001P),\)

where \(P(0) = 80 (\times 10^6)\). Plot a solution curve for \(0 \le t \le 10\) (years).

```
import numpy as np
from sympy import dsolve, Function, symbols
import matplotlib.pyplot as plt
P = Function("P")
t = symbols("t")
ODE = P(t).diff(t) - P(t) * (1 - 0.01 * P(t))
print("P(t) =", dsolve(ODE, ics = {P(0):80}))
```