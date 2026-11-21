we have

$$1 - \alpha = P \left( -q < \frac{\bar{X} - \mu}{\sigma/\sqrt{n}} < q \right) = P \left( \bar{X} - q \cdot \frac{\sigma}{\sqrt{n}} < \mu < \bar{X} + q \cdot \frac{\sigma}{\sqrt{n}} \right).$$

In summary,

# Z CONFIDENCE INTERVAL FOR NORMAL MEAN WITH KNOWN STANDARD DEVIATION

If \(X_i \sim N(\mu, \sigma^2), i = 1, \dots, n\), with known \(\sigma\), then a \((1-\alpha) \times 100\%\) confidence interval for \(\mu\) is given by

\(\left( \bar{X} - q \cdot \frac{\sigma}{\sqrt{n}}, \bar{X} + q \cdot \frac{\sigma}{\sqrt{n}} \right).\) (7.7)

where \(q\) denotes the \((1-\alpha/2)\) quantile of \(N(0, 1)\).

# Example 7.3

Suppose the sample 3.4, 2.9, 2.8, 5.1, 6.3, 3.9 is drawn from the normal distribution with unknown mean \(\mu\) and known \(\sigma = 2.5\). Find a 90% confidence interval for \(\mu\).

# Solution

The mean of the six numbers is 4.067. Here, \(1 - \alpha = 0.90\), so \(\alpha/2 = 0.05\). Thus, the 95th quantile is \(q = q_{0.95} = 1.645\) (i.e., \(P(Z < 1.645) = 0.95\)). The 90% confidence interval is

\(\left( 4.067 - 1.645 \frac{2.5}{\sqrt{6}}, 4.067 + 1.645 \frac{2.5}{\sqrt{6}} \right).\)

We are 90% confident that the population mean lies in the interval (2.389, 5.746).

The term \(q(\sigma/\sqrt{n})\) is called the margin of error (we abbreviate this as ME).

# MARGIN OF ERROR

The margin of error for a symmetric confidence interval is the distance from the estimate to either end. The confidence interval is of the following form: estimate \(\pm\) ME.

# Example 7.4

Suppose researchers want to estimate the mean weight of girls in Sodor. They assume that the distribution of weights is normal with unknown mean \(\mu\), but known standard deviation \(\sigma = 24.6\). How many girls should they sample if they want, with 95% confidence, their margin of error to be at most 5 pounds?