![](bbox=[0.285, 0.102, 0.715, 0.353])

# FIGURE 2.8 Density for N(3, 5^2) with P(X <= 4.27) = 0.6.

**Example 2.8** Let Z denote the standard normal distribution. Let p = 0.5. Then, the 0.5 quantile of Z is 0 since P(Z <= 0) = 0.5. That is, 0 is the 50th percentile of the standard normal distribution.

Let p = 0.25. Then, q0.25 = -0.6744 since P(Z <= -0.6744) = 0.25. That is, -0.6744 is the 25th percentile of the standard normal distribution.

**Example 2.9** Let X be a normal random variable, N(3, 5^2). Find the p = 0.6 quantile.

We want qp such that P(X <= qp) = 0.6. The desired value is qp = 4.3 (see Figure 2.8).

```
R Note:
Use the qnorm command to find normal quantiles:
> qnorm(.25) # standard normal
[1] -0.6744898
> qnorm(.6, 3, 5) # N(3,5^2)
[1] 4.266736
```

We can also formulate quantiles in terms of the cumulative distribution function F of a random variable X since

F(qp) = P(X <= qp) = p implies qp = F^-1(p).

**Example 2.10** Let X be an exponential random variable with lambda = 3. The cdf of X is given by F(x) = 1 - e^-3x. Since F^-1(y) = (-1/3)ln(1 - y), the pth quantile is given by qp = (-1/3)ln(1 - p).