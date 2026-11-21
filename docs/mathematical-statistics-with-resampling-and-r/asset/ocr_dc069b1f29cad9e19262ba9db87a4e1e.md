(1/2)X3, a weighted average of X1, X2, X3. Then,

E[Y] = \frac{1}{6}E[X_1] + \frac{1}{3}E[X_2] + \frac{1}{2}E[X_3]

= \frac{1}{6}\mu + \frac{1}{3}\mu + \frac{1}{2}\mu = \mu.

Thus, Y is also an unbiased estimator of \mu.

We now have two unbiased estimators of \mu, the sample mean \bar{X} and Y. We will compare their variances. Recall that Var[\bar{X}] = \sigma^2/3 (Theorem A.5). On the other hand, since the X_i's are independent,

Var[Y] = Var[\frac{1}{6}X_1] + Var[\frac{1}{3}X_2] + Var[\frac{1}{2}X_3]

= \frac{1}{36}\sigma^2 + \frac{1}{9}\sigma^2 + \frac{1}{4}\sigma^2 = \frac{7}{18}\sigma^2.

Since Var[\bar{X}] < Var[Y], we see that \bar{X} is less variable than Y.

# **Definition 6.4** If \hat{\theta}_1 and \hat{\theta}_2 are both estimators of \theta and Var[\hat{\theta}_1] < Var[\hat{\theta}_2], then \hat{\theta}_1 is said to be more *efficient* than \hat{\theta}_2.

# **Example 6.13** We saw earlier that if X_1, X_2, ..., X_n are a random sample from the uniform distribution Unif[0, \beta], then (n+1)/n X_{max} and 2\bar{X} are two unbiased estimators of \beta.

We will run a simulation to see how these two estimators perform. We draw random samples of size 25 from Unif[0, 12]. For each sample, we compute 2\bar{X} and 25/24 \times max(X_1, X_2, ..., X_{25}) and record these values. We repeat this 1000 times.

We know that the true \beta is 12. Which estimator exhibits the smallest amount of variability?

```
**R Note:**
my.mean <- numeric(1000)
my.max <- numeric(1000)
for (i in 1:1000)
{
  x <- runif(25, 0, 12)  # sample n=25 from Unif[0, 12]
  my.mean[i] <- 2 * mean(x)
  my.max[i] <- 25/24 * max(x)
}
mean(my.mean)
sd(my.mean)
mean(my.max)
sd(my.max)
```