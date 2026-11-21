![](bbox=[0.305, 0.102, 0.725, 0.345])

# FIGURE 4.4 Density for the exponential distribution with \(\lambda = 1/15\).

4.75 and standard deviation (standard error) 1.299/\sqrt{2} = 0.9186 (both agreeing with Theorem A.5).

**Example 4.2** Let us simulate the sampling distribution for the mean of an exponential distribution with pdf \(f(x) = 1/15e^{-x/15}\) (\(\lambda = 1/15\)) (see Figure 4.4). Recall that the mean and the standard deviation are both \(1/\lambda = 15\).

We draw samples of size \(n = 100\) from this distribution. From Theorem A.5, the mean of the sampling distribution of \(\bar{x}\) is 15 and the standard error is \(15/\sqrt{100}\).

```
**R Note:**

The following commands draw 1000 random samples of size 100 from the exponential distribution with \(\lambda = 1/15\), compute the mean of each sample, and store this mean in the vector my.means.

```r
my.means <- numeric(1000)    # space for results (vector of 0's)
for (i in 1:1000)
{
  x <- rexp(100, rate = 1/15)  # draw random sample of size 100
  my.means[i] <- mean(x)       # compute mean, save in position i
}
hist(my.means)
dev.new()                      # open new graphics device
qqnorm(my.means)
qqline(my.means)
```
```