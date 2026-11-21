
**Remark** For \(\alpha\) near 0, \(Q_1^*\) is negative and \(Q_2^*\) is positive. So a positive number is subtracted from \(X\) to get the left endpoint, and a negative number is subtracted from \(X\) to get the right endpoint.

**Example 7.21** We return to the arsenic example. We have already seen \(n = 271\), \(\bar{x} = 125.32\), and \(s = 297.98\). So the \(95\%\) bootstrap \(t\) interval is \(\left(125.32 - Q_2^* \frac{297.98}{\sqrt{271}}, 125.32 - Q_1^* \frac{297.98}{\sqrt{271}}\right)\), where \(Q_1^*\) and \(Q_2^*\) are the \(0.025\) and \(0.975\) quantiles from the bootstrapped \(t\) statistics.

```
R Note:
The following script bootstraps the t statistics and stores it in the vector Tstar.
Arsenic <- Bangladesh$Arsenic
xbar <- mean(Arsenic)
N <- 10^4
n <- length(Arsenic)
Tstar <- numeric(N)
for (i in 1:N) {
  x <- sample(Arsenic, size = n, replace = T)
  Tstar[i] <- (mean(x) - xbar) / (sd(x)/sqrt(n))
}
For bootstrap t confidence intervals, we need the empirical quantiles.
> quantile(Tstar, c(.025, .975))
   2.5%   97.5%
-2.644125 1.631868
```

Thus, \(Q_1^* = -2.644125\) and \(Q_2^* = 1.631868\), so we compute

\(\left( 125.32 - 1.632 \frac{297.98}{\sqrt{271}}, 125.32 - (-2.644) \frac{297.98}{\sqrt{271}} \right) = (95.78, 173.18) \text{ \textmu g/DL.}\)

The \(95\%\) bootstrap percentile interval computed earlier (Section 5.3) is \((92.95, 164.44)\), while the formula \(t\) confidence interval is \((89.68, 160.956)\). The bootstrap \(t\) interval is stretched further to the right, reflecting the right-skewed distribution of the data. Because of the large sample size, we report the \(95\%\) bootstrap \(t\) confidence interval \((95.53, 173.04) \text{ \textmu g/DL.}\)

**Example 7.22** In Section 5.3, we found the \(95\%\) bootstrap percentile interval for the mean weight of all babies born in North Carolina in 2004 to be \((3419, 3478) \text{ g}\). The \(95\%\) \(t\) bootstrap confidence interval is \((3418.8, 3478.4) \text{ g}\), and the \(95\%\) formula confidence interval is \((3419.3, 3478.4)\). All three intervals are quite close, so we may use any one of them. A check of a normal quantile plot shows that the distribution of weights is approximately normal.

The bootstrap intervals for a difference in means follow the same idea.

## BOOTSTRAP t CONFIDENCE INTERVAL FOR \(\mu_1 - \mu_2\)

For each of many resamples, calculate the bootstrap statistic

\( T^* = \frac{\bar{X}_1^* - \bar{X}_2^* - (\bar{x}_1 - \bar{x}_2)}{\sqrt{S_1^{*2}/n_1 + S_2^{*2}/n_2}}. \)

Let \( Q_1^* \) and \( Q_2^* \) be the empirical \( \alpha/2 \) and \( (1 - \alpha/2) \) quantiles of the bootstrap \( t \) distribution, respectively. The bootstrap \( t \) confidence interval is

\( \left( \bar{x}_1 - \bar{x}_2 - Q_2^* \sqrt{s_1^2/n_1 + s_2^2/n_2}, \quad \bar{x}_1 - \bar{x}_2 - Q_1^* \sqrt{s_1^2/n_1 + s_2^2/n_2} \right). \)

Recall the Verizon example (page 117), where we considered the difference in means of two very skewed distributions of repair times for two very unbalanced samples (\( n_1 = 23 \) versus \( n_2 = 1664 \)). The 95% bootstrap \( t \) interval for the difference in means is \( (-22.1, -2.1) \). For comparison, the formula \( t \) interval is \( (-16.6, 0.4) \) and the bootstrap percentile interval is \( (-17.2, -1.6) \). The more accurate bootstrap \( t \) interval stretches farther in the negative direction, even more than the bootstrap percentile interval.

### R Note:

```
Time.ILEC <- subset(Verizon, select = Time,
                    subset = Group == "ILEC", drop = T)
Time.CLEC <- subset(Verizon, select = Time,
                    subset = Group == "CLEC", drop = T)
thetahat <- mean(Time.ILEC) - mean(Time.CLEC)
nx <- length(Time.ILEC) # nx=1664
ny <- length(Time.CLEC) # ny=23
SE <- sqrt(var(Time.ILEC)/nx + var(Time.CLEC)/ny)
N <- 10000
tstar <- numeric(N)
for (i in 1:N){
  bootx <- sample(Time.ILEC, nx, replace = TRUE)
  booty <- sample(Time.CLEC, ny, replace = TRUE)
  tstar[i] <- (mean(bootx) - mean(booty) - thetahat) /
              sqrt(var(bootx)/nx + var(booty)/ny)
}
```

To find the 95% bootstrap \( t \) confidence interval

```
> thetahat - quantile(tstar, c(.975, .025)) * SE
   97.5%    2.5%
-22.073888 -2.096639
> t.test(Time.ILEC, Time.CLEC)$conf # compare to t-test
[1] -16.5568985  0.3618588
[...]
```

The same basic procedure can also be used for confidence intervals for statistics other than one or two means—to compute a \( t \) statistic for each of many resamples, using the appropriate standard error for \(\hat{\theta}\), find the quantiles of that bootstrap \( t \) distribution and create an estimate of the form \((\hat{\theta} - Q_2^* \times SE, \hat{\theta} - Q_1^* \times SE)\).

### 7.5.1 Comparing Bootstrap \( t \) and Formula \( t \) Confidence Intervals

It is useful to compare the bootstrap distributions to classical statistical inferences. With classical \( t \) intervals of the form \(\bar{x} \pm s \times q / \sqrt{n}\), the confidence interval width varies substantially in small samples as the sample standard deviation \( s \) varies. Correspondingly, the classical standard error \( s / \sqrt{n} \) varies as \( s \) varies. The bootstrap is no different in this regard—bootstrap standard errors and widths of confidence intervals for the mean are proportional to \( s \).

Where the bootstrap differs from classical inference is in how it handles skewness. The bootstrap percentile interval and bootstrap \( t \) interval are in general asymmetrical, with asymmetry depending on the sample. These intervals estimate the skewness of a population from the skewness of the sample (see Section A.7 for the definition of skewness). In contrast, classical \( t \) intervals assume that the population has no underlying skewness (skewness is 0).

Which is preferred? Frankly, neither, but rather something in between. This is an area that needs attention from statistical researchers. Until then, we will recommend the formula \( t \) if \( n \le 10 \), and the bootstrap \( t \) otherwise—the reason being in large samples, we should put more trust in the data—in that case, the bootstrap \( t \) is preferred. In small samples, the classical procedure is probably better—if the sample size is small, then skewness cannot be estimated accurately from the sample, and it may be better to assume that there is no skewness (skewness is 0) in spite of the bias, rather than to use an estimate that has high variability. Something between classical intervals and the bootstrap procedures would be best—something that makes a trade-off between bias and variance and transitions smoothly from being like the formula \( t \) for small \( n \) and bootstrap \( t \) for large \( n \).

The bootstrap percentile makes less of a skewness correction than does the bootstrap \( t \). Hence, for smaller samples, it is less variable than the bootstrap \( t \). For larger samples, the bootstrap is preferred. In the long run, increasing the sample size by a factor of 10 reduces the coverage errors of the bootstrap \( t \) intervals by a factor of 10 but reduces the errors of symmetric formula intervals and the bootstrap percentile interval only by a factor of \(\sqrt{10}\).

For comparing two samples, if the sample sizes are equal or nearly equal, you may use the formula \( t \) for every sample size unless there is reason to believe that the skewness differs between the two populations. However, it is good to also do the bootstrap \( t \) interval for a check. If the sample sizes are unbalanced and skewed, then it is best to do a bootstrap \( t \) interval except for small samples.

## 7.6 EXERCISES

- 1. A researcher hired by a farming organization obtains a random sample of 50 cows in a state and finds a 95% confidence interval for the mean milk production for cows \(\mu\) to be (22, 30) kg/day. Critique the following interpretations:
  - (a) There is a 95% chance that a cow produces, on average, between 22 and 30 kg milk per day.
  - (b) We are 95% confident that \(\bar{x}\) is between 22 and 30 kg of milk per day.
  - (c) The mean milk production \(\mu\) for cows in the state will be 22–30 kg/day 95% of the time.
  - (d) We are 95% confident that cows in this state produce, on average, between 22 and 30 kg milk per day.
  - (e) In 95% of samples, the mean milk production will be between 22 to 30 kg/day.

- 2. For high school seniors in 2009 who took the SAT exam, the mean math SAT score was \(\mu = 515\) with a standard deviation of \(\sigma = 116\). From a random sample of 34 students at your university, you find the average SAT score to be 538. You forgot to compute the standard deviation, so you decide to assume that the standard deviation of scores at your university is the same as the national standard deviation of 116. Compute a 95% confidence interval for the mean SAT score at your university. (Assume that the university is large enough that we can ignore the fact that the mean of the 34 students is known.)

- 3. Suppose that 20 years ago, the mean cholesterol level of adult men in a certain town was 185 mg/dL with a standard deviation of 50 mg/dL.
  - (a) Suppose you obtain a sample of size 100 and find the mean cholesterol level to be \(\bar{x} = 210\). Assuming that \(\sigma\) has not changed, find a 90% confidence interval for the mean cholesterol level of the population (of adult men in this town).
  - (b) Suppose you decide to conduct a new study to determine the mean cholesterol levels of adult men in this town. Assuming that the standard deviation has not changed, how many people should you include in your sample if you want the margin of error to be at most 10 mg/dL, using 95% confidence?
  - (c) If you want to be 99% confident, then how large should your sample size be?

- 4. In R, the qt command computes quantiles of the t distribution.
  - (a) Find the quantile q used in a 90% t confidence interval for a sample of size n = 5, n = 15, n = 30, and n = 100. Compare to the corresponding quantile for the standard normal.
  - (b) For a fixed sample size n, say n = 15, find the quantile q used in a \((1 - \alpha) \times 100\%\) t confidence interval for 90% confidence, 95% confidence, 99% confidence. Which confidence level results in the narrowest interval and which the widest interval (assuming a fixed n)?

- 5. Suppose you draw a random sample of size n from a normal distribution with unknown mean \(\mu\) and known standard deviation \(\sigma\) and construct a 95% confidence interval for \(\mu\). If you want to halve the margin of error, how much larger would the sample size have to be?
