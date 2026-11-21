
```r
times.diff.mean[i] <- mean(Basic.sample) - mean(Ext.sample)
}
hist(times.diff.mean,
     main = "Bootstrap distribution of difference in means")
abline(v = mean(times.Basic) - mean(times.Ext), col = 'blue',
       lty = 2)

dev.new()             # Open new graphics device
qqnorm(times.diff.mean)
qqline(times.diff.mean)

We find the numeric summaries:

> mean(times.Basic) - mean(times.Ext)
[1] 2.34
> mean(times.diff.mean)
[1] 2.344409
> sd(times.diff.mean)
[1] 0.747343
> quantile(times.diff.mean, c(0.025, 0.975))
  2.5%     97.5%
0.89    3.80
> mean(times.diff.mean) - (mean(times.Basic) -
+ mean(times.Ext)) # bias
[1] 0.004409
We will discuss bias in Section 5.6.
```

The 95% bootstrap percentile confidence interval for the difference in means (basic—extended) is (0.89, 3.80). Thus, we are 95% confident that commercial times on basic channels are, on average, between 0.89 and 3.80 min longer than on extended channels (per half-hour time periods).

We can also conduct a permutation test of the hypothesis that the mean commercial times for the two cable options are the same versus the hypothesis that mean times are not. Figure 5.9 shows the permutation distribution for the difference in mean advertisement time between basic and extended TV channels.

Recall that in permutation testing, we sample without replacement from the pooled data. The permutation distribution corresponds to sampling in a way that is consistent with the null hypothesis that the population means are the same. Thus, the permutation distribution is centered at 0. But in bootstrapping, we sample *with* replacement from the individual sample. However, the bootstrap has no restriction in regard to any null hypothesis, so its distribution is centered at the original difference in means.

The permutation distribution is used for a single purpose: calculate a P-value to see how extreme an observed statistic is if the null hypothesis is true. The bootstrap is used for estimating standard errors and for answering some other questions we will raise below.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_132_0.png)

FIGURE 5.9 Histogram and normal quantile plot of the permutation distribution for the difference in mean advertisement time in basic versus extended TV channels. The vertical line in the histogram marks the observed mean difference.

The permutation test for this example results in a P-value of 0.0055; thus, we conclude that the mean commercial times are not the same between the two types of cable TV channels.

### Example 5.5

We return again to the Verizon example in Section 3.3. The distribution of the original data is shown in Figure 3.4, the permutation distribution for the difference in means is shown in Figure 3.5, and a permutation test of the difference in medians and trimmed means shown in Figure 3.6. The bootstrap distribution for the larger ILEC data set (n = 1664) is shown in Figure 5.10. The distribution is centered around the sample mean of 8.4, has a relatively narrow spread primarily due to the large sample size, with a bootstrap SE of

![](img/8b39554766b5ae2263c68dd2c62fa4d6_132_1.png)

FIGURE 5.10 Bootstrap distribution for the sample mean of the Verizon ILEC data set, n = 1664. The vertical line is at the observed mean.

0.36 and a 95% bootstrap percentile interval of (7.7, 9.1). The distribution is roughly symmetric, with little skewness.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_133_0.png)

![](img/8b39554766b5ae2263c68dd2c62fa4d6_133_1.png)

FIGURE 5.11 Bootstrap distribution for the sample mean of the Verizon CLEC data set, n = 23. The vertical line is at the observed mean.

The bootstrap distribution for the smaller CLEC data set (n = 23) is shown in Figure 5.11. The distribution is centered around the sample mean of 16.5, has a much larger spread due to the small sample size, with a bootstrap SE of 3.98 and a 95% bootstrap percentile interval of (10.1, 25.6). The distribution is very skewed.

The bootstrap distribution of the difference in means is shown in Figure 5.12. Note the strong skewness in the distribution. The mean of the bootstrap distribution is -8.1457 with a standard error of 4.0648. A 95% bootstrap percentile confidence interval for the difference in means (ILEC-CLEC) is given by (-17.1838, -1.6114) and so we would say that with 95% confidence, the repair times for ILEC customers are, on average, 1.61-17.18 h shorter than the repair times for CLEC customers.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_133_2.png)

![](img/8b39554766b5ae2263c68dd2c62fa4d6_133_3.png)

FIGURE 5.12 Bootstrap distribution for the difference in means. The vertical line in the histogram is at the observed mean difference.

TABLE 5.5 Partial View of Price Data in File Cameras

| Item | J & R | B & H |
| :--- | :--- | :--- |
| Canon PowerShot A3000 | 129.99 | 149.99 |
| Canon PowerShot A495 | 99.88 | 96.95 |
| Casio EX-FC150 | 241.88 | 241.19 |
| Kodak EasyShare C142 | 74.94 | 79.59 |
| ... | ... | ... |

### 5.4.1 The Two Independent Populations Assumption

Savvy consumers will often compare prices at different stores before making a purchase. Are some stores really better bargains consistently than others? We compiled the prices of a sample of point-and-shoot digital cameras from two electronic stores with an online presence, J & R and B & H (Table 5.5). The mean price of the cameras was $155.42 at J & R and $152.62 at B & H. Does this imply cameras are more expensive at J & R, or could the difference in mean price ($2.81) be chance variation?

Now, it may be tempting to proceed as in the TV commercials or Verizon repair times Examples, looking at the prices as coming from two populations, B & H and J & R. But note that the data are *not independent*! For each camera priced at B & H, we matched it with a price for the *same camera* at J & R. Thus, the data are called *matched pairs* or *paired data*.

In this case, for each camera, we compute the difference in price between the two stores (J & R price – B & H price). We then have one variable—the price difference—and we are back to the one-sample setting given on page 101. The price differences are shown in Figure 5.13.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_134_0.png)

FIGURE 5.13 (a) Distribution of price differences. (b) Bootstrap distribution of price differences. The vertical line is at the observed mean price difference of $2.81.

Performing a one sample bootstrap with \(10^5\) resamples, we find a 95% bootstrap percentile interval for the mean price difference to be \((-4.91, 10.62)\). Since 0 is contained in the interval, we cannot conclude that the mean prices for digital point-and-shoot cameras differ between the two stores.

## 5.5 OTHER STATISTICS

As with permutation testing, when bootstrapping, we are not limited to simple statistics like the sample mean. Once we have drawn a bootstrap sample, we can calculate any statistic for that sample.

For example, instead of a sample mean, we can use more robust statistics that are less sensitive to extreme observations. Figure 5.14 shows the bootstrap distribution for the difference in trimmed means, in this case 25% trimmed means, also known as the *midmean*, the mean of the middle 50% of observations. Compared to the bootstrap difference in ordinary means (Figure 5.12), this distribution has a much smaller spread.

The bootstrap procedure may be used with a wide variety of statistics—means, medians, trimmed means, correlation coefficients, and so on—using the same procedure. This is a major advantage of the bootstrap. It allows statistical inferences such as confidence intervals to be calculated even for statistics for which there are no easy formulas. It offers hope of reforming statistical practice—away from simple but nonrobust estimators like a sample mean or least-squares regression (Chapter 9), in favor of robust alternatives.

### Example 5.6

In the Verizon data, rather than looking at the difference in means, suppose we look at the ratio of means. The sample ratio is 0.51, so for ILEC customers, repair times are about half of that for CLEC customers.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_135_0.png)

FIGURE 5.14 Bootstrap distribution for the difference in 25% trimmed means for the Verizon data.
