```
from sympy import *
import numpy as np
u = np.array([1, 3])
v = np.array([3, -5])
w = 2 * u + 3 * v
print('*w =', w)
print('*v =', v)
d = np.linalg.norm(u - v)
print('norm(u-v) =', d)
```

Solutions:
(a) w = [11; -9]; (b) norm(u - v) = 8.246211251235321.

# 12. Exponentials and Logarithms:

+   (a) Determine e^10 and log10(22026.4658).
+   (b) Solve the equation 7^(x-3) = 4.

```
import numpy as np
from sympy import *
exp10 = np.exp(10)
print('*exp(10) =', exp10)
log10 = np.log(22026.4658)
print('*log(22026.4658) =', log10)
x = Symbol('x')
sol = solve(7**(x-3) - 4)
print("The solution to ", "7**(x-3)=4 is", sol)
```

Solutions:
(a) e^10 = 22026.465794806718, log(22026.4658) ≈ 10.0; (b) x = log(1372)/log(7).

# 13. Data Collection:

+   (a) Select a list of 10 random numbers from a list of the first 25 natural numbers.
+   (b) Select a list of 10 random numbers from a list of the first 100 even natural numbers.

```
import math, random, statistics
a = list(range(1, 26))
data1 = random.sample(a, 10)
print('d1 =', data1)
b = list(range(2, 102, 2))
data2 = random.sample(b, 10)
print('d2 =', data2)
```