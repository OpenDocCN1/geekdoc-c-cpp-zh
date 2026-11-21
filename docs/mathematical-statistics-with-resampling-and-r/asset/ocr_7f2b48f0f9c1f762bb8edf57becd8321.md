![](bbox=[0.13, 0.1, 0.87, 0.3])

FIGURE 7.8 Quantile-quantile plot of t statistics versus a t distribution when both samples are exponential and when the sample sizes are (a) n1 = 10, n2 = 10, (b) n1 = 10, n2 = 15, and (c) n1 = 10, n2 = 100. The degrees of freedom for the theoretical t quantiles are obtained using known variances in Welch’s approximation.

Solution The weights are shown in Figure 7.9. The distribution of weights is left skewed for both boys and girls. While this may make t intervals for the individual means inaccurate, the skewness largely cancels out when computing a t confidence interval for the difference in means if the sample sizes are similar.

The mean and standard deviation for the n1 = 848 boys are 3336.84 and 547.53, respectively, while for the n2 = 739 girls, they are, respectively, 3220.94 and 550.82 g. Thus, the mean difference weights is 115.90 with standard error 27.64. The degree of freedom is approximately 1552.91, so the corresponding 0.975 quantile is q0.975 = 1.96. The confidence interval is 115.90 ± 1.96 × 27.64 = (61.68, 170.12) g. Thus, we are 95% confident that boy babies born in Texas in 2004 were, on average, from 61.68 to 170.12 g heavier than girl babies.

In this example, separate 95% t confidence intervals for the mean weights are (3299.94, 3373.75) for the boys and (3181.16, 3260.72) for the girls. The intervals do not overlap, providing evidence that the mean weights are different between boys and girls.

Pooling the Variances If σ1^2 = σ2^2, then we can “pool the variances,” estimating the common variance using all the data. The pooled sample variance is

```
S_p^2 = \frac{(n_1 - 1)S_1^2 + (n_2 - 1)S_2^2}{n_1 + n_2 - 2}.
```

We have the following:

Theorem 7.1 Let X1, X2, ..., Xn1 ~ N(μ1, σ1^2) and Y1, Y2, ..., Yn2 ~ N(μ2, σ2^2) be two independent random samples with sample means and variances X̄, S1^2, Ȳ, S2^2, respectively.