**Remark** For \(\alpha\) near 0, \(Q_1^*\) is negative and \(Q_2^*\) is positive. So a positive number is subtracted from \(X\) to get the left endpoint, and a negative number is subtracted from \(X\) to get the right endpoint.

**Example 7.21** We return to the arsenic example. We have already seen \(n = 271\), \(\bar{x} = 125.32\), and \(s = 297.98\). So the \(95\%\) bootstrap \(t\) interval is \(125.32 - Q_2^* (297.98/\sqrt{271}), 125.32 - Q_1^* (297.98/\sqrt{271})\), where \(Q_1^*\) and \(Q_2^*\) are the \(0.025\) and \(0.975\) quantiles from the bootstrapped \(t\) statistics.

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