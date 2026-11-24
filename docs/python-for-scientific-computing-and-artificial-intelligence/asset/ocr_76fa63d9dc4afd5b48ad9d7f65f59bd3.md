$$s = ut + \frac{1}{2}at^2,$$
$$s = (u+v)t/2,$$
where $s$ is distance travelled, $u$ is initial velocity, $v$ is velocity, $a$ is acceleration and $t$ is time.

Given that, $u = 2j + 9j \text{ms}^{-1}, a = -9.8j \text{ms}^{-2}$ and $t = 0.2 \text{s}$, find the distance travelled.

```
import numpy as np
u = np.array([2, 9])
a = np.array([0, -9.8])
t = 0.2
s = u * t + a * t**2 / 2
print("Distance travelled = ", s, "m")
```

**Solution:**
(a) Distance travelled is [0.4 1.604]m.

# **39. Forces and Motion:** Determine the resultant force given, $F_A = -20j \text{ N}$ and $F_B = -16i - 16j \text{ N}$.

```
import numpy as np
FAx , FAy = 0 , -20
FBx = -16 * np.sin(np.radians(40.8))
FBy = -16 * np.cos(np.radians(40.8))
FR = np.array([FAx + FBx, FAy + FBy])
FR_norm = np.linalg.norm(FR)
FR_angle = np.degrees(np.arctan(FR[1] / FR[0]))
print("FR =", FR_norm, "N")
print("FR Angle =", FR_angle, "degrees.")
```

**Solution:**
$F_R = 33.777095 \text{ N}; F_R \text{ angle} = 71.96622 \text{ degrees}$.

# **40. Moments:** See Figure 5.7. Given that $F_1 = 5 \text{ N}, F_2 = 2 \text{ N}$, where would a force of $F_3 = 3 \text{ N}$, need to be placed to balance the beam?

```
import matplotlib.pyplot as plt
ax = plt.axes()
plt.plot([-10, 10], [0, 0])
plt.axis([-11, 11, -10, 10])
plt.plot([0], marker = "^d")
ax.arrow(-5, 0, 0, -4, head_width = 1, head_length = 1, fc = "k", ec = "k")
ax.arrow(2.5, 0, 0, -1, head_width = 1, head_length = 1, fc = "r", ec = "r")
```