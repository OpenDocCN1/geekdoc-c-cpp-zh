```
> observed
[1] -0.336852
```

Thus, about 33.7% fewer ILEC customers had repair times exceeding 10 h.

To run the simulation, reuse the code at the top of page 50 but with the following modification:

```
result[1] <- mean(Time[index]>10) - mean(Time[-index] > 10)
```

To perform the test for the variance, substitute

```
observed <- var(Time, ILEC)/var(Time, CLEC)
result[1] <- var(Time[index]) / var(Time[-index])
```

# 3.3.4 Assumptions

Under what conditions can we use the permutation test? First, the permutation test makes no distributional assumption on the two populations under consideration. That is, there is no requirement that samples are drawn from a normal distribution, for example.

In fact, permutation testing does not even require that the data be drawn by random sampling from two populations. A study for the treatment of a rare disease could include all patients with the disease in the world. In this case, it does require that subjects be assigned to the two groups randomly.

In the usual case that the two groups are samples from two populations, pooling the data does require that the two *populations* have the same distribution when the null hypothesis is true. They must have the same mean, spread, and shape. This does not mean that the two *samples* must have the same mean, spread, and shape. There will always be some chance variation in the data.

In practice, the permutation test is usually robust when the two populations have different distributions. The major exception is when the two populations have different spreads and the sample sizes are dissimilar.

This exception is rarely a concern in practice, unless you have other information (besides the data) that the spreads are different. For example, one of us consulted for a large pharmaceutical company testing a new procedure for measuring a certain quantity; the new procedure was substantially cheaper, but not as accurate. The loss of accuracy was acceptable, provided that the mean measurements matched. This is a case where permutation testing would be doubtful, because it would pool data from different distributions. Even then, it would usually work fine if the sample sizes were equal.

Example 3.6 We investigate the extreme case in more detail. Suppose population A is normal with mean 0 and variance $\sigma_A^2 = 10^2$, and population B is normal with mean 0 and variance $\sigma_B^2 = 1$. Draw a sample of size $n_A = 10^2$ from population A and a sample of size $n_B = 10^2$ from population B. Thus, we have that the null hypothesis is true with both populations having mean 0. Let the test statistic be $T = \bar{X}_A$. When