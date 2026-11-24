```
print("f(x) = ", f(x))
print("f(2) = ", f(2))
print("f(f(f(f(x)))) = ", expand(f(f(f(f(x))))))
```

Solutions:
(a) f(2) = -3; (b) f(f(f(f(x)))) = -x * 8 + 4 * x * x * 6 - 4 * x * x * 4 + 1.

# 25. Differentiation: Given that \(f(x) = \frac{x}{\sqrt{2x-1}}\), determine \(\frac{df}{dx}|_{x=5}\).

```
from sympy import diff, sqrt, Symbol
x = Symbol("x")
df = diff(x / sqrt(2 * x - 1), x)
print("df/dx = ", df)
dfx = df.subs(x, 5)
print("Gradient at x = 5 is", dfx)
```

Solutions:
(a) \(\frac{df}{dx} = -x/(2 * x - 1) * (3/2) + 1/sqrt(2 * x - 1)\); (b) \(\frac{df}{dx}|_{x=5} = \frac{4}{27}\).

# 26. Trigonometric Functions:
(a) Plot the curve \(\sec(t) = \frac{1}{\cos(t)}\). See Figure 5.2.
(b) Solve the trigonometric equation, \(2 \cos(x) + 5 \sin(x) = 3\).

```
# Part (a).
import numpy as np
import matplotlib.pyplot as plt
t = np.linspace(-2 * np.pi, 2 * np.pi, 1000)
plt.axis([-2 * np.pi, 2 * np.pi, -10, 10])
plt.plot(t, 1 / np.cos(t))
plt.xlabel("t")
plt.ylabel("sec(t)")
plt.show()
```

```
# Part (b).
from sympy import *
x = Symbol("x")
solve(2 * cos(x) + 5 * sin(x) - 3)
```

Solutions:
(b) [2 * atan(1 - 2 * sqrt(5)/5), 2 * atan(2 * sqrt(5)/5 + 1)].

# 27. Algebra:
(a) Split \(\frac{(2x+3)}{(x-2)(x-3)(x-4)}\) into partial fractions;
(b) Determine the \(\mathcal{O}(x^{10})\) Taylor series expansion of \(\frac{1}{2-x}\), at \(x = 0\);