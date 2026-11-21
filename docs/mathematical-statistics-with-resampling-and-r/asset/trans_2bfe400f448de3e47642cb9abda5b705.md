

![](img/8b39554766b5ae2263c68dd2c62fa4d6_64_0.png)

**图 3.6** Verizon 数据的修复时间。(a) 中位数差异的置换分布。(b) 25% 截断均值差异的置换分布。

可能不那么重要，然而样本均值将修复时间为 100 小时时多出的 10 小时与修复时间为 1 小时时多出的 10 小时视为相同。其次，最后记录的修复时间可能只是一个错误；例如，修复时间为 10 小时必定是个错误。第三，更稳健的统计量可能对检测分布中的真实差异更敏感——均值对大观测值非常敏感，以至于对中等观测值关注较少，而对中等观测值更敏感的统计量可以检测出在中等观测值中显现的总体间差异。

Here is the R code for permutation tests using medians and trimmed means.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_64_1.png)

**图 3.7** Verizon 数据的修复时间。(a) 超过 10 小时的修复比例差异。(b) 方差比（ILEC/CLEC）。

```
# R Note for Verizon, Continued

observed <- median(Time.ILEC) - median(Time.CLEC)
N <- 10^4-1
result <- numeric(N)
for (i in 1:N) {
  index <- sample(1687, size = 1664, replace = FALSE)
  result[i] <- median(Time[index]) - median(Time[-index])
}
(sum(result <= observed) + 1)/(N + 1) # P-value
```

To obtain the results for the trimmed mean, you will add the option trim=.25 to the mean command. Substitute the following in the above:

```
observed <- (mean(Time.ILEC, trim = .25) -
mean(Time.CLEC, trim = .25))
result[i] <- (mean(Time[index], trim = .25) -
mean(Time[-index], trim = .25))
```

It seems apparent that these more robust statistics are more sensitive to a possible difference between the two populations; the tests are significant with estimated P-values of 0.002 and 0.001, respectively. The figures also suggest that the observed statistics are well within the range of normal chance variation.

One caveat is in order—it is wrong to try many different tests, possibly with minor variations, until you obtain a statistically significant outcome. If you try enough different things, eventually one will come out significant, whether or not there is a real difference. To guard against this, you can apply a Sidak correction or Bonferroni correction (see Section 8.3.2).

One can also apply permutation tests to questions other than comparing the centers of two populations. For example, we might consider the difference between the two populations in the proportion of repair times that exceed 10 h or the ratio of variances of the two populations. Using the R code below, it appears that the proportions do differ (p = 0.0008, one-sided), while the variances do not (p = 0.258, two-sided). The permutation distributions are very different (see Figure 3.7), but this does not affect the validity of the method.

```
# R Note for Verizon, Continued

We will first create two vectors that will contain the repair times for the ILEC and CLEC customers, respectively. The command mean(Time.ILEC > 10) computes the proportion of times the ILEC times are greater than 10.

> observed <- mean(Time.ILEC > 10) - mean(Time.CLEC > 10)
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
observed <- var(Time.ILEC)/var(Time.CLEC)
result[1] <- var(Time[index]) / var(Time[-index])
```

## 3.3.4 假设

Under what conditions can we use the permutation test? First, the permutation test makes no distributional assumption on the two populations under consideration. That is, there is no requirement that samples are drawn from a normal distribution, for example.

In fact, permutation testing does not even require that the data be drawn by random sampling from two populations. A study for the treatment of a rare disease could include all patients with the disease in the world. In this case, it does require that subjects be assigned to the two groups randomly.

In the usual case that the two groups are samples from two populations, pooling the data does require that the two *populations* have the same distribution when the null hypothesis is true. They must have the same mean, spread, and shape. This does not mean that the two *samples* must have the same mean, spread, and shape. There will always be some chance variation in the data.

In practice, the permutation test is usually robust when the two populations have different distributions. The major exception is when the two populations have different spreads and the sample sizes are dissimilar.

This exception is rarely a concern in practice, unless you have other information (besides the data) that the spreads are different. For example, one of us consulted for a large pharmaceutical company testing a new procedure for measuring a certain quantity; the new procedure was substantially cheaper, but not as accurate. The loss of accuracy was acceptable, provided that the mean measurements matched. This is a case where permutation testing would be doubtful, because it would pool data from different distributions. Even then, it would usually work fine if the sample sizes were equal.

Example 3.6 We investigate the extreme case in more detail. Suppose population A is normal with mean 0 and variance $\sigma_A^2 = 10^2$, and population B is normal with mean 0 and variance $\sigma_B^2 = 1$. Draw a sample of size $n_A = 10^2$ from population A and a sample of size $n_B = 10^2$ from population B. Thus, we have that the null hypothesis is true with both populations having mean 0. Let the test statistic be $T = \bar{X}_A$. When drawing the original sample, $T$ has variance $\sigma_A^2/n_A = 10^4$ (by Theorem A.5). What is the probability that this statistic $T$ is greater than, say, 5? By standardizing, we find

```
$$P(T \ge 5) = P \left( \frac{T}{100} \ge \frac{5}{100} \right) = P(Z \ge 0.05) = 0.48.$$
```

Thus, with its huge variance of $10^4$, there is nearly a 50% chance of $T$ being greater than 5.

When we pool the two samples, it turns out that the variance of the distribution of $T$ is around $(n_A \sigma_A^2 + n_B \sigma_B^2)/(n_A + n_B) \approx 101$ (plus or minus random variation). Thus, when we perform the permutation test, the resampled $T$'s have variance around $101/n_A \approx 1.01$, or equivalently, a standard deviation about $1.005$ (again, by Theorem A.5). So almost none of the permutation $T$'s will be larger than 5:

```
$$P(T \ge 5) = P \left( \frac{T}{1.005} \ge \frac{5}{1.005} \right) = P(T \ge 4.975) = 0.$$
```

Thus, there is nearly a 50% chance of reporting a $P$-value near 0 and erroneously concluding that the means are not the same.

## 3.4 CONTINGENCY TABLES

We now turn to a class of problems that appears at first glance to be very different. Yet the core ideas are the same.

As a start, we address the question of why the two-sample permutation test above is called *permutation testing*. It seems like all we are doing is splitting the data into two samples, with no hint of a permutation. Well, imagine storing the data in a table with two columns and $m + n$ rows; the first column contains labels, for example, $m$ copies of "M" and $n$ copies of "F", while the second contains the numerical data. We may permute the rows of either column, randomly; this is equivalent to splitting the data into two groups randomly.

Table 3.3 illustrates such a permutation of one of the columns in the *beerwings* data.

The idea of permuting the rows of one column generalizes to other situations, including, in this section, the analysis of contingency tables.

In the General Social Survey Case Study in Section 1.6, one question asked to the participant was whether he or she favored or opposed the death penalty for murder. A $5 \times 2$ contingency table summarizing the responses by education is given in Table 3.4.

We see that a larger percentage of those who had a degree from a junior college favor the death penalty compared to those with a bachelors degree, 81.6% versus 65%. There are other large differences between education groups. Can these differences

2. There are only 1307 respondents here compared to the total 2765 originally interviewed because many people chose not to respond to the death penalty question. They have been removed from this analysis.

