![](bbox=[0.28, 0.1, 0.72, 0.35])

# FIGURE 7.10 Density for Gamma(5, 1). Shaded region represents an area of 0.95.

distribution with parameters \(n\) and \(\lambda\) by Theorem B.11, and \(\lambda(X_1 + X_2 + \cdots + X_n)\) has a gamma distribution with parameters \(n\) and 1.

Let \(q_1\) and \(q_2\) mark the 0.025 and 0.975 quantiles for Gamma(\(n\), 1) (see Figure 7.10). Then,

```
\(0.95 = P(q_1 < \lambda(X_1 + X_2 + \cdots + X_n) < q_2)\)
\(= P\left(\frac{q_1}{\sum_{i=1}^n X_i} < \lambda < \frac{q_2}{\sum_{i=1}^n X_i}\right).\)
```

Thus, the 95% confidence interval for \(\lambda\) is

```
\(\left( \frac{q_1}{\sum_{i=1}^n X_i}, \frac{q_2}{\sum_{i=1}^n X_i} \right).\)
```

For instance, suppose we observe 2, 2.5, 3, 4, 9. Then \(n = 5\), \(\sum_{i=1}^5 x_i = 20.5\), and the 0.025 and 0.975 quantiles for Gamma(5,1) are 1.6235 and 10.2415, respectively. Now, we are 95% confident that the parameter \(\lambda\) lies in the interval (1.6235/20.5, 10.2415/20.5) = (0.0792, 0.4996). The estimate of \(\lambda\) is \(\hat{\lambda} = 1/\bar{x} = 0.2444\), so the interval can be written as \((\hat{\lambda} - 0.165, \hat{\lambda} + 0.256)\). In particular, note that in contrast to the \(z\) and \(t\) confidence intervals, this interval is not symmetric about the estimate.

**Example 7.12** Let \(X\) be a single observation from the exponential distribution \(f_X(x) = \lambda e^{-\lambda x}\) for \(x > 0, \lambda > 0\). We will find a 95% confidence interval for \(\lambda\). By Proposition B.2, \(Y = \lambda X\) has a standard exponential distribution with pdf \(f_Y(y) = e^{-y}\)