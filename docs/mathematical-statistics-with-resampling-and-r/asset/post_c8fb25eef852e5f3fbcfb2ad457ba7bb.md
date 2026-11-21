
is given by

0.6168 \pm 1.96\sqrt{\frac{0.6168(1-0.6168)}{214}} = 0.6168 \pm 0.0651 = (0.5517, 0.6819),

which gives almost the same result as Theorem 7.2.

**Remark** The above interval is similar to an interval that is often taught in introductory statistics courses, sometimes called the Wald confidence interval for a binomial proportion. Suppose that in Equation 7.16 we ignore the fact that the standard error \(\sqrt{p(1-p)/n}\) depends on \(p\) and simply substitute \(\hat{p}\) for \(p\). We obtain the interval \(\hat{p} \pm 1.96\sqrt{\hat{p}(1-\hat{p})/n}\). Many papers have been published recently cautioning against the use of this interval: it is not very accurate, particularly for \(\hat{p}\) near zero or one (Agresti and Coull (1998), Brown et al. (2001), Newcombe (1998b)), (Pan (2009)).

**Example 7.19** A political candidate prepares to conduct a survey to gauge voter support for his candidacy for senator. He would like a confidence interval with an error of at most 4%, with 95% confidence. How large should the sample size be for the survey?

**Solution** Since the interval given by Equation 7.19 is symmetric, the margin of error is \(1.96\sqrt{\hat{p}(1-\hat{p})/\tilde{n}}\). Thus, we want to solve for \(\tilde{n}\) in

1.96\sqrt{\frac{\hat{p}(1-\hat{p})}{\tilde{n}}} \leq 0.04.

Unfortunately, we do not know \(\hat{p}\)—if we did, the candidate would not need to conduct the survey! We will use \(\hat{p} = 0.5\) since this will maximize the expression under the radical sign (see Exercise 22).

1.96\sqrt{\frac{0.5(1-0.5)}{\tilde{n}}} \leq 0.04

\left(\frac{1.96(0.5)}{0.04}\right)^2 \leq \tilde{n}

596.25 \leq n.

Thus, he should survey at least 597 people. In some instances, based on prior knowledge, the analyst may substitute another estimate for \(\hat{p}\) (e.g., the proportion from a previous poll).

## 7.4.2 Confidence Interval for the Difference of Proportions

For the difference of two proportions, \(p_1 - p_2\), an interval extending the score interval can be constructed, though there is no closed form version (Wilson (1927)). Statistical software should be employed for constructing confidence intervals.

Example 7.20 From the 2002 General Social Survey (Case Study in Section 1.6), 475 out of 631 males favored the death penalty compared to 424 out of 677 females. Find a 95% confidence interval for the true difference in proportions (male - female). Let \(p_1\) and \(p_2\) denote the proportions of males and females who support the death penalty. We want a confidence interval for \(p_1 - p_2\) based on our sample estimates of \(\hat{p}_1 = 475/631 = 0.753\) and \(\hat{p}_2 = 424/677 = 0.626\). In R, the command `prop.test` computes the score confidence interval for the difference in proportions.

```
R Note:
> prop.test(c(475, 424), c(631, 677), correct = FALSE)$conf
[1] 0.07687197 0.17608995
...
```

Thus, we are 95% confident that between 7.7% and 17.6% more men than women favor the death penalty for murder.

**Remark** Agresti and Caffo (2000) derive an approximate interval for the difference in proportions,

\(\tilde{p}_1 - \tilde{p}_2 \pm q \sqrt{\frac{\tilde{p}_1(1-\tilde{p}_1)}{\tilde{n}_1} + \frac{\tilde{p}_2(1-\tilde{p}_2)}{\tilde{n}_2}}, \quad (7.20)\)

where \(\tilde{p}_i = (X_i + 1)/(n_i + 2)\) and \(\tilde{n}_i = n_i + 2\) for \(i = 1, 2\), and \(q\) is the \((1 - \alpha/2)\) quantile of \(N(0, 1)\).

Using the Agresti-Caffo equation on the previous death penalty survey example, we let \(\tilde{p}_1 = (475 + 1)/(631 + 2) = 0.7520\) and \(\tilde{p}_2 = (424 + 1)/(677 + 2) = 0.6259\). Then

\((0.7520 - 0.6259) \pm 1.96 \sqrt{\frac{0.7520 \times 0.248}{633} + \frac{0.6259 \times 0.3741}{679}}\)
\(= 0.1261 \pm 0.04912 = (0.07698, 0.1752).\)

With 95% confidence, between 7.7% and 17.5% more men than women favor the death penalty for murder.

## 7.5 BOOTSTRAP t CONFIDENCE INTERVALS

In Chapter 5, we introduced the bootstrap percentile confidence interval for giving a range of plausible values for a parameter. Another confidence interval is the bootstrap \(t\) interval that is based on estimating the actual distribution of the \(t\) statistic from the data, rather than just assuming that the \(t\) statistic has a Student's \(t\) distribution.

**FIGURE 7.13** (a) Plot of $S^*$ against $\bar{X}^*$. (b) A normal quantile plot of the bootstrap $T$ statistics. (c) A histogram of the bootstrap $T$ statistics.

Recall the Bangladesh arsenic levels data in Section 5.2.2 (page 110). The distribution of arsenic levels was right skewed (Figure 5.6). To use the formula derived earlier (Section 7.1.2) for the confidence interval of the mean $\mu$, we would have to assume that the statistic $T = (\bar{X} - \mu)/(S/\sqrt{n})$ follows a $t$ distribution. That seems unlikely for data this skewed. Instead, we bootstrap the $t$ statistic: for each of $10^5$ resamples, we compute the resample mean $\bar{X}^*$, resample standard deviation $S^*$, and then compute the resample $T$ statistic $T^* = (\bar{X}^* - \bar{X})/(S^*/\sqrt{n})$.

In Figure 7.13b, we can see that the bootstrap distribution for the $t$ statistic is left skewed; in fact, it is more left skewed than the bootstrap distribution of the mean is right skewed (Figure 5.7). The reason for this is the strong positive relationship between $\bar{X}^*$ and $S^*$ (Figure 7.13a). If a bootstrap resample contains a large number of the big values from the right tail of the original data, then $\bar{X}^*$ is large and hence $S^*$ is especially large (standard deviations are computed by squaring distances from the mean, so they are affected even more by large observations than a mean is). The large denominator thus keeps $T^*$ from being particularly large. Conversely, when there are relatively few of the big observations in the resample, then $\bar{X}^* - \bar{X}$ is negative and the denominator can be especially small, thus resulting in a $T$ ratio that is large negative (Figure 7.13c).

The 2.5% and 97.5% percentiles of the bootstrap $t$ distribution are $-2.644$ and $1.632$, compared to $\pm 1.97$ for the Student's $t$ distribution. This is a reflection of the skewed nature of the bootstrap $t$ distribution compared to the symmetric Student's $t$ distribution.

Before proceeding with the bootstrap \( t \), let us think about what skewness implies for the accuracy of the formula-based \( t \) confidence intervals (\( \bar{X} \pm q(S/\sqrt{n}) \)), where \( q \) is the \( (1 - \alpha/2) \) quantile. For right-skewed data, when \( \bar{X} < \mu \), typically \( S < \sigma \), so the confidence intervals tend to be narrow, and the interval falls below \( \mu \) more often than \( \alpha/2 \times 100\% \) of the time. This is bad. Conversely, when \( \bar{X} > \mu \), typically \( S > \sigma \), so the intervals tend to be wide and do not miss \( \mu \) often enough; this is also bad. Overall, the intervals tend to be to the left of where they should be and give a biased picture of where the mean is likely to be.

We return to the bootstrap \( t \) and consider samples from nonnormal populations. Let \( T = (\bar{X} - \mu) / (S / \sqrt{n}) \) and \( F \) be the cdf for the \( T \) statistic (the cdf of the sampling distribution). Let \( Q_1 \) and \( Q_2 \) denote the \( \alpha/2 \) and \( (1 - \alpha/2) \) quantiles of this distribution; that is, \( Q_1 = F^{-1}(\alpha/2) \) and \( Q_2 = F^{-1}(1 - \alpha/2) \). Then,

```
\(\begin{aligned} 1 - \alpha &= P(Q_1 < T < Q_2) = P \left( Q_1 < \frac{\bar{X} - \mu}{S / \sqrt{n}} < Q_2 \right) \\ &= P \left( Q_1 \frac{S}{\sqrt{n}} < \bar{X} - \mu < Q_2 \frac{S}{\sqrt{n}} \right) \\ &= P \left( -\bar{X} + Q_1 \frac{S}{\sqrt{n}} < -\mu < -\bar{X} + Q_2 \frac{S}{\sqrt{n}} \right) \\ &= P \left( \bar{X} - Q_2 \frac{S}{\sqrt{n}} < \mu < \bar{X} - Q_1 \frac{S}{\sqrt{n}} \right). \end{aligned}\)
```

This suggests the confidence interval

```
\(\left( \bar{X} - Q_2 \frac{S}{\sqrt{n}}, \bar{X} - Q_1 \frac{S}{\sqrt{n}} \right).\)
```

The quantiles \( Q_1 \) and \( Q_2 \) are unknown; but they can be estimated using quantiles of the bootstrap distribution of the \( t \) statistic:

```
\(T^* = \frac{\bar{X}^* - \bar{X}}{(S^* / \sqrt{n})}.\)
```

where \( \bar{X}^* \) and \( S^* \) are the mean and standard deviation of a bootstrap resample. We use the standard error formula for every bootstrap sample because the bootstrap statistic should mimic \( T = (\bar{X} - \mu) / (S / \sqrt{n}) \).

## BOOTSTRAP \( t \) CONFIDENCE INTERVAL FOR \( \mu \)

For each of many resamples, calculate the bootstrap \( t \) statistic, \( T^* = (\bar{X}^* - \bar{X}) / (S^* / \sqrt{n}) \). Let \( Q_1^* \) and \( Q_2^* \) be the empirical \( \alpha/2 \) and \( (1 - \alpha/2) \) quantiles, respectively (i.e., the interval between them contains \( (1 - \alpha) \times 100\% \) of all the bootstrap \( t \) statistics). The bootstrap \( t \) confidence interval is

```
\(\left( \bar{x} - Q_2^* \frac{s}{\sqrt{n}}, \bar{x} - Q_1^* \frac{s}{\sqrt{n}} \right).\)
```
