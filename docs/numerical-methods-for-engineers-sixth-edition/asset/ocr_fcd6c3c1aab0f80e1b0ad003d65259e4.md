# Box PT5.1 A Little Statistics

Most engineers take several courses to become proficient at statistics. Because you may not have taken such a course yet, you would like to mention a few ideas that might make this present section more coherent.

As we have stated, the "game" of inferential statistics assumes that the random variable you are sampling, y, has a true mean (\(\mu\)) and variance (\(\sigma^2\)). Further, in the present discussion, we also assume that it has a particular distribution: the normal distribution. The variance of this normal distribution has a finite value that specifies the "spread" of the normal distribution. If the variance is large, the distribution is broad. Conversely, if the variance is small, the distribution is narrow. Thus, the true variance quantifies the intrinsic uncertainty of the random variable.

In the game of statistics, we take a limited number of measurements of this quantity called a sample. From this sample, we can compute an estimated mean (\(\bar{y}\)) and variance (\(\hat{\sigma}^2\)). The more measurements we take, the better the estimates approximate the true values. That is, as \(n \to \infty\), \(\bar{y} \to \mu\) and \(\hat{\sigma}^2 \to \sigma^2\).

Suppose that we take \(n\) samples and compute an estimated mean \(\bar{y}_1\). Then, we take another \(n\) samples and compute another, \(\bar{y}_2\). We can keep repeating this process until we have generated a sample of means: \(\bar{y}_1, \bar{y}_2, \bar{y}_3, \dots, \bar{y}_m\), where \(m\) is large. We can then develop a histogram of these means and determine a "distribution of the means," as well as a "mean of the means" and a "standard deviation of the means." Now the question arises: does this new distribution of means and its statistics behave in a predictable fashion?

There is an extremely important theorem known as the Central Limit Theorem that speaks directly to this question. It can be stated as

Let \(y_1, y_2, \dots, y_n\) be a random sample of size \(n\) from a distribution with mean \(\mu\) and variance \(\sigma^2\). Then, for large \(n\), \(\bar{y}\) is approximately normal with mean \(\mu\) and variance \(\sigma^2/n\). Furthermore, for large \(n\), the random variable \((\bar{y} - \mu)/(\sigma/\sqrt{n})\) is approximately standard normal.

Thus, the theorem states the remarkable result that the distribution of means will always be normally distributed regardless of the underlying distribution of the random variables! It also yields the expected result that given a sufficiently large sample, the mean of the means should converge on the true population mean \(\mu\).

Further, the theorem says that as the sample size gets larger, the variance of the means should approach zero. This makes sense, because if \(n\) is small, our individual estimates of the mean should be poor and the variance of the means should be large. As \(n\) increases, our estimates of the mean will improve and hence their spread should shrink. The Central Limit Theorem neatly defines exactly how this shrinkage relates to both the true variance and the sample size, that is, as \(\sigma^2/n\).

Finally, the theorem states the important result that we have given as Eq. (PT5.6). As is shown in this section, this result is the basis for constructing confidence intervals for the mean.

should be \(1 - \alpha\). Therefore, the statement can be made that

```
\frac{\bar{y} - \mu}{\sigma/\sqrt{n}} < -z_{\alpha/2} \quad \text{or} \quad \frac{\bar{y} - \mu}{\sigma/\sqrt{n}} > z_{\alpha/2}
```

with a probability of \(\alpha\).

The quantity \(z_{\alpha/2}\) is a standard normal random variable. This is the distance measured along the normalized axis above and below the mean that encompasses \(1 - \alpha\) probability (Fig. PT5.3b). Values of \(z_{\alpha/2}\) are tabulated in statistics books (for example, Milton and Arnold, 2002). They can also be calculated using functions on software packages like Excel, MATLAB, and Mathcad. As an example, for \(\alpha = 0.05\) (in other words, defining an interval encompassing 95%), \(z_{\alpha/2}\) is equal to about 1.96. This means that an interval around the mean of width \(\pm 1.96\) times the standard deviation will encompass approximately 95% of the distribution.

These results can be rearranged to yield

```
L \le \mu \le U
```