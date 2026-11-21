
- 39. Let \( X_1, X_2, \dots, X_n \stackrel{\text{i.i.d.}}{\sim} \text{Unif}[0, \beta] \) and let \( \hat{\beta}_n = X_{\max} \). Show that the sequence \( \{\hat{\beta}_n\} \) is consistent for \( \beta \).

- 40. Let \( X_1, X_2, \dots, X_n \) be i.i.d. from a normal distribution with mean \( \mu \) and variance \( \sigma^2 \). Show that \( \hat{\sigma}_n^2 = (1/n) \sum_{i=1}^n (X_i - \bar{X})^2 \) is a consistent estimator of \( \sigma^2 \). Hint: Show Theorem B.16.

- 41. Let \( X_1, X_2, \dots, X_n \) be a random sample from the exponential distribution with parameter \( \lambda > 0 \). Determine whether or not \( \hat{\lambda} = \sum_{i=1}^n X_i \) is a consistent estimator of \( \lambda \).

## CLASSICAL INFERENCE: CONFIDENCE INTERVALS

In 2010, according to an AP-GfK Poll conducted on October 13–18, 59% of 846 likely voters responded that they felt things in this country were heading in the wrong direction (http://www.ap-gfkpoll.com/poll_archive.html). We learned in Chapter 6 that \(\hat{p} = 0.59\) is an unbiased point estimate of the true proportion \(p\) of those who think the country is headed in the wrong direction, but we do not have any indication of how far off \(\hat{p}\) is from the true \(p\). In Chapter 5, we used bootstrap percentile confidence intervals to give a range of plausible values for a parameter. In this chapter, we learn some other ways to obtain confidence intervals.

## 7.1 CONFIDENCE INTERVALS FOR MEANS

We begin with confidence intervals for a mean, or a difference in means. These are important in their own right and are instructive for other situations.

### 7.1.1 Confidence Intervals for a Mean, \(\sigma\) Known

Example 7.1 The Centers for Disease Control maintains growth charts for infants and children (http://www.cdc.gov/growthcharts/zscore.htm). For 13-year-old girls, the mean weight is 101 pounds with a standard deviation of 24.6 pounds. We assume that weights are normally distributed. The public health officials in Sodor are interested in the weights of the teens in their town: they suspect that the mean weight of their girls might be different from the mean weight in the growth chart but are willing to assume that the variation is the same. If they survey a random sample of 150 thirteen-year-old girls and find that their mean weight—an estimate of the population mean weight—is 95 pounds, how accurate will this estimate be?

We assume the 150 sample values are from a normal distribution, \(N(\mu, 24.6^2)\). Then the sampling distribution of mean weights is \(N(\mu, 24.6^2/150)\) by Corollary A.2. Let \(\bar{X}\) denote the mean of the 150 weights, so standardizing gives \(Z = (\bar{X} - \mu)/(24.6/\sqrt{150}) \sim N(0, 1)\). For the standard normal random variable Z, we have \(P(-1.96 < Z < 1.96) = 0.95\). Thus, we compute

\(0.95 = P \left( -1.96 < \frac{\bar{X} - \mu}{24.6/\sqrt{150}} < 1.96 \right) \tag{7.1}\)
\(= P \left( -1.96(24.6/\sqrt{150}) < \bar{X} - \mu < 1.96(24.6/\sqrt{150}) \right) \tag{7.2}\)
\(= P \left( -\bar{X} - 1.96(24.6/\sqrt{150}) < -\mu < -\bar{X} + 1.96(24.6/\sqrt{150}) \right) \tag{7.3}\)
\(= P \left( \bar{X} + 1.96(24.6/\sqrt{150}) > \mu > \bar{X} - 1.96(24.6/\sqrt{150}) \right) \tag{7.4}\)
\(= P \left( \bar{X} - 3.937 < \mu < \bar{X} + 3.937 \right). \tag{7.5}\)

The random interval \((\bar{X} - 3.937, \bar{X} + 3.937)\) has a probability of 0.95 of containing the mean \(\mu\). Now, once you have drawn your sample, the random variable \(\bar{X}\) is replaced by the (observed) sample mean weight of \(\bar{x} = 95\), and the interval \((91.1, 98.9)\) is no longer a random interval. We interpret this interval by stating that we are 95% confident that the population mean weight of 13-year-old girls in Sodor is between 91.1 and 98.9 pounds.

### Remark

- The trick of doing algebra on equations that are inside a probability is often handy.
- Be careful when reading an equation such as \(0.95 = P(\bar{X} - 3.937 < \mu < \bar{X} + 3.937)\). This does not mean that \(\mu\) is random, with a 95% probability of falling between two values. The parameter \(\mu\) is an unknown *constant*. Instead, it is the interval that is random, with a 95% probability of including \(\mu\).

In the previous example, we computed a confidence interval of \((91.1, 98.9)\). We should not attribute a probability to this interval: either the true mean is in this interval or it is not! The statement "we are 95% confident" means that if we repeated the same process of drawing samples and computing intervals many times, then in the long run, 95% of the intervals would include \(\mu\).

More generally, for a sample of size \(n\) drawn from a normal distribution with unknown \(\mu\) and known \(\sigma^2\), a 95% confidence interval for the mean \(\mu\) is

\(\left( \bar{X} - 1.96 \frac{\sigma}{\sqrt{n}}, \bar{X} + 1.96 \frac{\sigma}{\sqrt{n}} \right). \tag{7.6}\)

![](img/8b39554766b5ae2263c68dd2c62fa4d6_184_0.png)

**FIGURE 7.1** Random confidence intervals, \(X_i \sim N(25, 4^2), n = 30\). Notice that several miss the mean 25.

If we draw thousands of random samples from a normal distribution with parameters \(\mu, \sigma^2\) and compute the 95% confidence interval from each sample, then about 95% of the intervals would contain \(\mu\).

We illustrate this with a simulation by drawing random samples of size 30 from \(N(25, 4^2)\). For each sample, we construct the 95% confidence interval and check to see whether it contains \(\mu = 25\). We do this 1000 times and keep track of the number of times that the interval contains \(\mu\). For good measure, we will graph some of the random intervals (Figure 7.1).

```
R Note:
counter <- 0
plot(x = c(22, 28), y = c(1, 100), type = "n", xlab = "",
     ylab = "")      # set up a blank plot with specified ranges
for (i in 1:1000)
{
  x <- rnorm(30, 25, 4)   # draw a random sample of size 30
  L <- mean(x) - 1.96*4/sqrt(30) # lower limit
  U <- mean(x) + 1.96*4/sqrt(30) # upper limit
  if (L < 25 & 25 < U)    # check if 25 is in interval
    counter <- counter + 1  # if yes, increase counter by 1
  if (i <= 100)
    segments(L, i, U, i)    # plot first 100 intervals
}
abline(v = 25, col = "red")   # vertical line at mu
counter/1000    # proportion of times interval contains mu.
```

### Example 7.2

An engineer tests the gas mileage of a random sample of 30 of his company cars ready to be sold. The 95% confidence interval for the mean mileage of all the cars is (29.5, 33.4) miles per gallon. Evaluate the following statements:

- 1. We are 95% confident that the gas mileage for cars in this company is between 25.5 and 33.4 mpg.
- 2. 95% of all samples will give an average mileage between 29.5 and 33.4 mpg.
- 3. There is a 95% chance that the true mean is between 29.5 and 33.4 mpg.

### Solution

- 1. This is not correct: a confidence interval is for a population parameter, and in this case the mean, not for individuals.
- 2. This is not correct: each sample will give rise to a *different* confidence interval and 95% of these intervals will contain the true mean.
- 3. This is not correct: \(\mu\) is not random. The probability that it is between 29.5 and 33.4 is 0 or 1.

In our first example, we constructed a 95% confidence interval, but we can use other levels of confidence. More generally, let \(q\) denote the \((1 - \alpha/2)\) quantile that satisfies \(P(Z < q) = 1 - \alpha/2\) (see Figure 7.2). Then, by symmetry, \(P(-q < Z < q) = 1 - \alpha\). Let \(\bar{X}\) denote the mean of a random sample of size \(n\) from a normal distribution \(N(\mu, \sigma^2)\). Then, since \(\bar{X} \sim N(\mu, \sigma^2/n)\), by mimicking the algebra steps on page 168,

![](img/8b39554766b5ae2263c68dd2c62fa4d6_185_0.png)

FIGURE 7.2 Standard normal density with shaded area \(1 - \alpha\).

we have

$$1 - \alpha = P \left( -q < \frac{\bar{X} - \mu}{\sigma/\sqrt{n}} < q \right) = P \left( \bar{X} - q \cdot \frac{\sigma}{\sqrt{n}} < \mu < \bar{X} + q \cdot \frac{\sigma}{\sqrt{n}} \right).$$

### Z CONFIDENCE INTERVAL FOR NORMAL MEAN WITH KNOWN STANDARD DEVIATION

If \(X_i \sim N(\mu, \sigma^2), i = 1, \dots, n\), with known \(\sigma\), then a \((1-\alpha) \times 100\%\) confidence interval for \(\mu\) is given by

\(\left( \bar{X} - q \cdot \frac{\sigma}{\sqrt{n}}, \bar{X} + q \cdot \frac{\sigma}{\sqrt{n}} \right).\) (7.7)

where \(q\) denotes the \((1-\alpha/2)\) quantile of \(N(0, 1)\).

### Example 7.3

Suppose the sample 3.4, 2.9, 2.8, 5.1, 6.3, 3.9 is drawn from the normal distribution with unknown mean \(\mu\) and known \(\sigma = 2.5\). Find a 90% confidence interval for \(\mu\).

### Solution

The mean of the six numbers is 4.067. Here, \(1 - \alpha = 0.90\), so \(\alpha/2 = 0.05\). Thus, the 95th quantile is \(q = q_{0.95} = 1.645\) (i.e., \(P(Z < 1.645) = 0.95\)). The 90% confidence interval is

\(\left( 4.067 - 1.645 \frac{2.5}{\sqrt{6}}, 4.067 + 1.645 \frac{2.5}{\sqrt{6}} \right).\)

We are 90% confident that the population mean lies in the interval (2.389, 5.746).

The term \(q(\sigma/\sqrt{n})\) is called the margin of error (we abbreviate this as ME).

### MARGIN OF ERROR

The margin of error for a symmetric confidence interval is the distance from the estimate to either end. The confidence interval is of the following form: estimate \(\pm\) ME.

### Example 7.4

Suppose researchers want to estimate the mean weight of girls in Sodor. They assume that the distribution of weights is normal with unknown mean \(\mu\), but known standard deviation \(\sigma = 24.6\). How many girls should they sample if they want, with 95% confidence, their margin of error to be at most 5 pounds?
