![](bbox=[0.11, 0.08, 0.88, 0.48])

FIGURE 5.19 Bootstrap distributions for the mean, n = 9. The left column shows the population and five samples. The middle column shows the sampling distribution and bootstrap distributions from each sample. The right column shows five more bootstrap distributions from the first sample, with N = 1000 or N = 10^4.

confidence intervals, N = 1000 resamples is adequate. However, there is noticeable variability, particularly in the tails of the bootstrap distributions; so when accuracy matters, N = 10^4 or more samples should be used.

# 5.8.2 Sample Mean: Small Sample Size

Figure 5.19 is similar to Figure 5.18, but for a smaller sample size, n = 9 (and a different population). As before, the bootstrap distributions are centered at the corresponding sample means, but now the spreads and shapes of the bootstrap distributions vary substantially, because the spreads and shapes of the samples vary substantially. As a result, bootstrap confidence interval widths vary substantially (this is also true of nonbootstrap confidence intervals). As before, the Monte Carlo variation is small and may be reduced with more samples.

# 5.8.3 Sample Median

Now turn to Figure 5.20 where the statistic is the sample median. Here, the bootstrap distributions are poor approximations of the sampling distribution. In contrast, the sampling distribution is continuous, but the bootstrap distributions are discrete with the only possible values being values in the original sample (here n is odd). The