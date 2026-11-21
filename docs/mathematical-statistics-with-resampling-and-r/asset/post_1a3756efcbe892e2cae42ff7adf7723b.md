
### R Note:

First create two vectors, one with the time information for the ILEC customers,
one for the CLEC customers.

```r
Time.ILEC <- subset(Verizon, select = Time, Group == "ILEC",
                    drop = T)
Time.CLEC <- subset(Verizon, select = Time, Group == "CLEC",
                    drop = T)

N <- 10^4
time.ratio.mean <- numeric(N)
for (i in 1:N) {
  ILEC.sample <- sample(Time.ILEC, 1664, replace = TRUE)
  CLEC.sample <- sample(Time.CLEC, 23, replace = TRUE)
  time.ratio.mean[i] <- mean(ILEC.sample)/mean(CLEC.sample)
}

hist(time.ratio.mean,
     main="Bootstrap distribution of ratio of means")
abline(v=mean(time.ratio.mean), col = "red", lty = 2)
abline(v=mean(Time.ILEC)/mean(Time.CLEC), col = "blue", lty = 4)

dev.new()      # open new graphics device
qqnorm(time.ratio.mean)
qqline(time.ratio.mean)
```

As in the difference of means example, the bootstrap distribution of the ratio of means exhibits skewness (Figure 5.15).

The 95% bootstrap percentile confidence interval for the ratio of means (ILEC/CLEC) is (0.3258, 0.8415), so with 95% confidence, the true mean repair

![](img/8b39554766b5ae2263c68dd2c62fa4d6_136_0.png)

times for ILEC customers is between 0.33 and 0.84 times less than that for CLEC customers.

### R Note (Verizon, Continued):

For the numeric summaries:

```
> mean(time.ratio.mean)
[1] 0.53878
> sd(time.ratio.mean)
[1] 0.1349371
> quantile(time.ratio.mean, c(0.025, 0.975))
2.5%    97.5%
0.3258330 0.8415138
> mean(time.ratio.mean) - mean(Time.ILEC)/mean(Time.CLEC) # bias
[1] 0.0322674
```

We will discuss bias in the next section.

## 5.6 BIAS

An estimator \(\hat{\theta}\) is biased if, on average, it tends to be too high or too low, relative to the true value of \(\theta\). Formally, this is defined using expected values:

Definition 5.2 The bias of an estimator \(\hat{\theta}\) is

Bias(\(\hat{\theta}\)) = E [\(\hat{\theta}\)] - \(\theta\).

The bootstrap estimate of bias is

Bias\(_{boot}(\hat{\theta}^*)\) = E [\(\hat{\theta}^*\)] - \(\hat{\theta}\),

the mean of the bootstrap distribution, minus the estimate from the original data.

### BIAS

A statistic used to estimate a parameter is *biased* when the mean of its sampling distribution is not equal to the true value of the parameter. The bias of a statistic \(\theta\) is Bias(\(\hat{\theta}\)) = E [\(\hat{\theta}\)] - \(\theta\).

A statistic is *unbiased* if its bias is zero.

The bootstrap method allows us to check for bias by seeing whether the bootstrap distribution of a statistic is centered at the statistic of the original random sample. The bootstrap estimate of bias is the mean of the bootstrap distribution minus the statistic for the original data, Bias\(_{boot}(\hat{\theta})\) = E[\(\hat{\theta}\)] - \(\hat{\theta}\).

We have already proven (Theorem A.5) that the sample mean is an unbiased estimator of the population mean $\mu$. In addition, the difference of sample means is also an unbiased estimator of the difference of population means. However, the ratio of sample means is not generally an unbiased estimator of the ratio of population means. The bootstrap distribution for the ratio of means has a long right tail, large observations that occur when the denominator is small. Consequently, the mean of the resample ratio of means is large, causing positive mean bias.

Let us compare the ratio of bias/SE for different examples. For the arsenic example (page 111), the ratio is only $0.2116/18.2576 = 0.0119$. For the TV example (page 115), the ratio is only $0.0044/0.7473 = 0.0059$, so the bias is less than 0.6% of the standard error. On the other hand, for the Verizon ratio of means (page 121), the ratio is $0.0293/0.1349 = 0.2172$, so the bias is about 22% of the standard error.

If the ratio of bias/SE exceeds $\pm 0.10$, then it is large enough to potentially have a substantial effect on the accuracy of confidence intervals. In applications where accuracy matters, there are other more accurate bootstrap confidence intervals rather than the relatively quick-and-dirty bootstrap percentile intervals. (As it turns out, bootstrap percentile intervals are actually reasonably accurate for the ratio of means.)

The next example also shows noticeable bias.

### Example 5.7

A major example of the association between blood pressure and cardiovascular disease found that 55 out of 3338 ($\hat{p}_1 = 0.0165$) men with high blood pressure died of cardiovascular disease during the study period, compared to 21 out of 2676 ($p_2 = 0.0078$) with low blood pressure. The estimated relative risk is $\hat{\theta} = \hat{p}_1 / \hat{p}_2 = 0.0165 / 0.0078 = 2.12$. Thus, we would say that the risk of cardiovascular disease for men with high blood pressure is 2.12 times greater than the risk for men with low blood pressure.

To bootstrap the relative risk, we draw samples of size $n_1 = 3338$ with replacement from the first group, independently draw samples of size $n_2 = 2676$ from the second group, and calculate the relative risk $\hat{\theta}^*$. In addition, we record the individual proportions $\hat{p}_1^*$ and $\hat{p}_2^*$. The bootstrap distribution for relative risk is shown in Figure 5.16.

It is highly skewed, with a long right tail caused by denominator values relatively close to zero. The standard error, from a sample of $10^4$ observations, is $0.6188$. The theoretical (exhaustive) bootstrap standard error is undefined because some of the $n_1^{n_1} n_2^{n_2}$ bootstrap samples have $\hat{\theta}^*$ undefined: this occurs when the denominator $\hat{p}_2^{n_2}$ is zero; this is rare enough to ignore.

The average of the resample relative risks is larger than the sample relative risk, indicating bias. The estimated bias is $2.2107 - 2.10 = 0.1107$, so the ratio of bias to the standard error is $0.1784$. While the biases does not appear large in the figure, this amount of bias can have a huge impact on formula-based confidence intervals. While the bootstrap percentile interval is fine, some common symmetric confidence intervals would miss by falling under the true value about twice as often as they should.

Figure 5.17 shows the joint bootstrap distribution of \(\hat{p}_1^*\) and \(\hat{p}_2^*\). Each point corresponds to one bootstrap resample, and the relative risk is the slope of the line between the origin and the point. The original data are at the intersection of horizontal and vertical lines. The 95% bootstrap confidence interval for the true relative risk is (1.3118, 3.6877). Thus, for one bootstrap sample, if the relative risk satisfies \(\hat{p}_1^*/\hat{p}_2^* < 1.3118\), then \(\hat{p}_1^* < 1.3118\hat{p}_2^*\). Similarly, if \(\hat{p}_1^*/\hat{p}_2^* > 3.6877\), then \(\hat{p}_1^* > 3.6877\hat{p}_2^*\). This is shown by the points outside the region bounded by the dashed lines of slopes 1.3118 and 3.6877.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_139_0.png)

### FIGURE 5.16 Bootstrap distribution of relative risk.

between the origin and the point. The original data are at the intersection of horizontal and vertical lines. The 95% bootstrap confidence interval for the true relative risk is (1.3118, 3.6877). Thus, for one bootstrap sample, if the relative risk satisfies \(\hat{p}_1^*/\hat{p}_2^* < 1.3118\), then \(\hat{p}_1^* < 1.3118\hat{p}_2^*\). Similarly, if \(\hat{p}_1^*/\hat{p}_2^* > 3.6877\), then \(\hat{p}_1^* > 3.6877\hat{p}_2^*\). This is shown by the points outside the region bounded by the dashed lines of slopes 1.3118 and 3.6877.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_139_1.png)

### FIGURE 5.17 Bootstrapped proportions of the high blood pressure group against the proportions of the low blood pressure group.

## 5.7 MONTE CARLO SAMPLING: THE “SECOND BOOTSTRAP PRINCIPLE”

The second bootstrap “principle” is that the bootstrap is implemented by random sampling. This is not actually a principle but an implementation detail.

The name Monte Carlo dates from the 1940s, when physicists and applied mathematicians working on the Manhattan Project at Los Alamos Laboratory in New Mexico encountered difficult integrals with no closed form solutions. Stanislaw Ulam and John von Neumann proposed using computer simulations to estimate these integrals. Their conceptual leap was in using a random method to solve a deterministic problem. Because of the use of randomness, they named the method after the casino in Monaco.

Given that we are drawing i.i.d. samples of size n from the observed data, there are at most n^n possible samples ( \binom{2n-1}{n} , if we disregard the order of observations), and ties in the data can further reduce the number of unique samples. In small samples, we could create all possible bootstrap samples, deterministically. In practice, n is usually too large for that to be feasible, so we use random sampling.

Let N be the number of bootstrap samples used, for example, N = 10^4. The resulting N resample statistic values represent a random sample of size N with replacement from the theoretical bootstrap distribution consisting of n^n values.

In some cases, we can calculate some aspects of the sampling distribution without simulation. When the statistic is the sample mean, for example, and for the ordinary one-sample bootstrap, the mean and standard deviation of the theoretical bootstrap distribution are x̄ and σ̄/√n, respectively, where σ̄^2 = 1/n Σ(xi - x̄)^2.

The use of Monte Carlo sampling adds additional unwanted variability that may be reduced by increasing the value of N. We discuss how large N should be in Section 5.9.

## 5.8 ACCURACY OF BOOTSTRAP DISTRIBUTIONS

How accurate is the bootstrap? This entails two questions:

- How accurate is the theoretical bootstrap?
- How accurately does the Monte Carlo implementation approximate the theoretical bootstrap?

| SOURCES OF VARIATION IN A BOOTSTRAP DISTRIBUTION |
| --- |
| Bootstrap distributions and conclusions based on them include two sources of random variation: |
| 1. The original sample is chosen at random from the population. |
| 2. Bootstrap resamples are chosen at random from the original sample. |

We begin this section with a series of pictures intended to illustrate both questions. We conclude this section with a discussion of cases where the theoretical bootstrap is
