![](bbox=[0.33, 0.07, 0.67, 0.33])

Figure 5.10 Forces diagram on a slope.

```
plt.xlabel("Range")
plt.ylabel("Height")
plt.show()
```

42. Friction: See Figure 5.10. Show that the acceleration of the particle up the slope is 6.005454 ms$^{-2}$, given that the coefficient of friction, $\mu$ say, is $\mu = \frac{1}{4}$.

```
import numpy as np
# Resolve forces normal to slope.
R = 25 * 9.8 * np.cos(np.radians(25)) - 300 * np.sin(np.radians(15))
print("R =", R, "N")
# Since particle is moving.
F = (1 / 4) * R
print("F =", F, "N")
# Resolve forces parallel to slope.
a_num = 300 * np.cos(np.radians(15)) - F - 25 * 9.8 * \\
    np.sin(np.radians(25))
a = a_num / 25
print("a =", a, "m/s/s.")
```

# EXERCISES

# 5.1 Using Python:

+   (a) Show that \(\sec(x) \approx 1 + \frac{x^2}{2} + \frac{5x^4}{24}\).

+   (b) Given \(a = 2\) and \(r = 3\), determine the 50th term of the geometric sequence and the sum of the first 50 terms.