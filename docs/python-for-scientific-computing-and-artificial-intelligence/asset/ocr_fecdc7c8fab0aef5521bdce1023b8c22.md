![](bbox=[0.3, 0.07, 0.7, 0.3])

```
plt.text(-1.5, -1.2, "$F_3$", {"color": "blue", "fontsize": 15})
plt.show()
```

+   20. Variable Acceleration: Plot a velocity-time graph using an array. See Figure 4.10.

```
import numpy as np
import matplotlib.pyplot as plt
pts = np.array([[0,1,2,3,3,3,2,1,3,6,10,15]])
fig = plt.figure()
plt.plot(pts)
plt.plot(pts)
plt.xlabel("time(s)")
plt.ylabel("velocity (m/s)")
plt.show()
```

# 21. Proof:

(a) For the natural numbers up to 100, investigate when $2n^2$, is close to a perfect square. This will give a good approximation to $\sqrt{2}$. Can you explain why?

![](bbox=[0.3, 0.7, 0.69, 0.91])