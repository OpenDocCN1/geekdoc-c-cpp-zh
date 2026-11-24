![](bbox=[0.3, 0.08, 0.66, 0.25])

Figure 5.7 The normal probability density function.

evidence of a change in the mean diameter of mats produced by the machine.

Now, the null-hypothesis is, \( H_0 : \mu = 9 \),

The alternative hypothesis is, \( H_1 : \mu \neq 9 \). (Two-tailed test)

See below. Since \( P(X < = 8.95) = 0.0339 > 0.025 \), accept \( H_0 \).

There is not enough evidence to suggest there has been a change in the mean diameter of the mats.

```
import matplotlib.pyplot as plt
import numpy as np
import scipy.stats as stats
import math

mu , variance = 9 , 0.15**2 / 30
sigma = math.sqrt(variance)
x = np.linspace(mu - 3*sigma, mu + 3*sigma, 100)
plt.plot(x, stats.norm.pdf(x, mu, sigma))
plt.show()
sol = stats.norm.cdf(8.95, loc=mu, scale=sigma)
print("P(X<=8.95)=", sol)
```

**Solution:**

\( P(X \le 8.95) = 0.0339 \).

# **38. Kinematics (SUVAT):** Recall the SUVAT equations:

\(\underline{v} = \underline{u} + \underline{a}t,\)

\(\underline{v}^2 = \underline{u}^2 + 2\underline{a}.\underline{s},\)