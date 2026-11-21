![](bbox=[0.11, 0.09, 0.88, 0.24])

FIGURE 11.2. Kernel density estimates. (a) A kernel density estimate using the first sample from Figure 11.1, with a normal kernel with standard deviation $s/\sqrt{n}$. (b) The corresponding cdf estimate. (c) A kernel twice as wide as the first one.

To generate random observations from the distribution, we draw an ordinary bootstrap sample and then add noise to each observation, independently, from a normal distribution with mean zero and variance $\sigma_K$; that is, $Y_i = X_i^* + V_i$, where $X_i^*$ denotes a bootstrap observation and $V_i$ denotes the “noise.”

# SMOOTHED BOOTSTRAP FOR A SINGLE POPULATION

Given a sample of size $n$ from a population,

+   1. Draw a resample of size $n$ with replacement from the sample.
+   2. Add independent random normal values with mean zero and variance $\sigma_K^2$ to each observation in the resample.
+   3. Proceed as for ordinary bootstrapping—calculate the statistic, repeat many times, and construct and use the bootstrap distribution.

The variance of the kernel smooth distribution is the variance of the empirical distribution plus the variance of the noise.

```
Var[Y] = Var[X* + V]
= \frac{1}{n} \sum_{i=1}^n (x_i - \bar{x})^2 + \sigma_K^2
= \frac{n-1}{n} s^2 + \sigma_K^2.
```

The choice

```
\sigma_K = s / \sqrt{n} (11.3)
```

makes Var[Y] = s^2. This is particularly useful for bootstrapping. One problem with bootstrapping using the empirical distribution is that the bootstrap distributions tend