```
r2 <- - mean(y2) / mean(w2)   # ratio estimate for
P(theta > .6)
r2
stdev(y2 - r2 * w2) / (mean(w2) * sqrt(N))   # standard error
```

This reproduces Figure 11.11:

```
# Mixture of 90% normal and 10% uniform
theta3 <- c(rnorm(.9*N, mu, sigma), runif(1*N))
w3 <- likelihood(theta3) / (0.9 * dnorm(theta3, mu, sigma) + 0.1)
weight3 <- w3 / sum(w3)
out <- order(theta3)
plot(stepfun(theta3[out], c(0, cumsum(weight3[out]))),
xlab = substitute(theta), ylab = "cdf", main = "", xlim = 0.1)
```

```
dev.new()
plot(theta3, weight3, ylim = c(0, max(weight2)))   # check if weights
# blow up
```

To estimate a probability and standard error for the estimate based on stratified sampling:

```
y3 <- (theta3 > .6) * w3        # h(theta) = (theta > .6)
r3 <- mean(y3) / mean(w3)    # ratio estimate for P(theta > .6)
r3
sqrt(.9 * var(y3 - r3 * w3)[1:(.9*N)]) +
.1 * var(y3 - r3 * w3)[(.9*N+1):N])/(mean(w3) * sqrt(N))  # SE
```

# 11.8 EXERCISES

+   1. In Section 3.3, we performed a permutation test to determine if men and women consumed, on average, different amounts of hot wings.
+   (a) Do smoothed bootstraps for the mean consumption for men and the mean consumption for women. How do the distributions differ?
+   (b) Do a smoothed bootstrap for the difference in means.
+   (c) Do an ordinary bootstrap for the difference in means.
+   (d) How do the ordinary and smoothed bootstrap distributions differ?
+   2. Perform a smoothed bootstrap for the mean arsenic level from the Bangladesh data set (Example 5.3). Use a transformation to prevent the smooth from creating negative values.
+   3. Refer to Exercise 15 of Chapter 6 where, given the data, we used the method of moments to estimate lambda and r for the Gamma distribution. It turns out that r_hat = 22.88 and lambda = 3.138. Now perform a parametric bootstrap for the mean.
+   4. Refer to Exercise 17 of Chapter 6 where we modeled the time between successive earthquakes using the Weibull distribution. From the given data, we