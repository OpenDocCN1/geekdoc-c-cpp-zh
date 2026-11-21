# R Note:

The commands qqnorm and qqline can be used to create normal quantile plots:

```
x <- c(21.7, 22.6, 26.1, 28.3, 30, 31.2, 31.5, 33.5, 34.7, 36)
qqnorm(x)    # plot points
qqline(x)    # add straight line
qqnorm(NCBirths$Weight)
qqline(NCBirths$Weight)
```

The qqnorm command plots the quantiles of the standard normal on the x axis. The qqline command adds a straight line through the first and third quartiles of the data.

Recall that the distribution of the flight delay times for United Airlines is strongly right skewed (Figure 2.2). The normal quantile plots for these data and for the left-skewed distribution of average January temperatures in Washington state (Figure 2.3) are shown in Figure 2.10.

![](bbox=[0.12, 0.47, 0.88, 0.68])

FIGURE 2.10 (a) Normal quantile plot for average January temperatures in Washington state. (b) Normal quantile plot for flight delay times for United Airlines.

Remark Even for samples drawn from a normal distribution, the points on a normal quantile plot do not lie exactly on a straight line. See Exercise 14.

# 2.5 EMPIRICAL CUMULATIVE DISTRIBUTION FUNCTIONS

The empirical cumulative distribution function (ecdf) is an estimate of the underlying cumulative distribution function (page 363) for a sample. The empirical cdf, denoted