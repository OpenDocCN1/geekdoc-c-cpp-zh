

### 11.7.2 贝叶斯应用中的重要性采样

Now turn back to Bayesian applications. For importance sampling in a Bayesian context, we consider the posterior density for some parameter \(\theta\),

\(p(\theta|x) = \frac{\pi(\theta)L(\theta)}{\int \pi(\theta)L(\theta)d\theta}.\)

where \(L(\theta)\) is the likelihood. The target distribution is \(p(\theta|x)\). To compute the expected value of any function \(h\) of \(\theta\), we estimate

\(\text{E}[h(\theta)|x] = \frac{\int h(\theta)\pi(\theta)L(\theta)d\theta}{\int \pi(\theta)L(\theta)d\theta} (11.25)\)
\(= \frac{\int h(\theta)w(\theta)g(\theta)d\theta}{\int w(\theta)g(\theta)d\theta}. (11.26)\)

where

\(w(\theta) = \frac{\pi(\theta)L(\theta)}{g(\theta)}.\)

This \(w\) is not equal to the ratio of the target divided by the design distribution, \(p(\theta|x)/g(\theta)\), because it is missing a normalizing constant; that constant cancels out.

We can view Equation 11.25 as a ratio of two classical importance sampling estimates or as a single ratio importance sampling estimate. In either case we draw \(\theta_1, \theta_2, \dots, \theta_N\) from \(g\) and obtain the weighted empirical distribution with weights \(w_i / \sum_{j=1}^N w_j\). The corresponding estimate of the mean of \(h(\theta)\) is

\(\hat{\text{E}}[h(\theta)|x] = \bar{Y}/\bar{w},\)

where \(Y = hw\).

### Example 11.9

Return to Example 10.3 (Jon Stewart), to the "Bayesian A" analysis with a flat (uniform) prior, n = 200 and x = 110. Suppose that we did not know about conjugate families and we use importance sampling with observations drawn from the uniform distribution. In this case, the prior \(\pi(\theta)\) and design distribution g are both uniform and the posterior and w are both proportional to the likelihood \(L(\theta) = \theta^{110}(1-\theta)^{90}\). The likelihood is quite close to 0 outside a narrow range around 110/200 (Figure 11.9a). Figure 11.9b shows the corresponding weighted empirical cdf. Most of the observations are almost wasted, with weights almost zero. We use a small N = 180 in this example, so the jumps in the empirical cdf are visible, but in practice N would be much larger, say N = 10^5.

We should be able to find a better design distribution than the uniform, one that is shaped more like the posterior, resulting in more even weights. The shape of L in Figure 11.9a appears approximately normal, and the posterior has the same shape as L here.

Furthermore, in practice, posterior distributions are often approximately normal when sample sizes are large, so we will consider a normal distribution. We will find

![](img/8b39554766b5ae2263c68dd2c62fa4d6_371_0.png)

FIGURE 11.9 Importance sampling for the Jon Stewart example, n = 200 and x = 110, where the prior and design distributions are uniform. (a) The likelihood L. (b) The importance sampling weighted empirical cdf.

the location and value of the maximum of L and its second derivative at the maximum. We will pick the normal mean to match the maximum and standard deviation so that \(g' / g = L' / L\) at the maximum. For the latter, it is easier to work with logs; we set \(\log(g(\theta)) = \log(L(\theta))\). (In general, we would work with the product \(\pi(\theta)L(\theta)\) rather than L; here they are the same.) This procedure of matching derivatives to choose the normal variance is the Laplace method (Carlin and Louis 2009). The second derivative of the log of a normal density is \(-1 / \sigma^2\).

In this simple example, we can find the derivatives of \(\log(L)\) using calculus. The maximum occurs at \(\theta = 110/200\), and the second derivative of the log-likelihood at this value is \(-200(110/110 + 1/90)\). In practice, we usually need to find the maximum numerically, for example, using the `optimize` function in `R`, and then evaluate the second derivative numerically.

The resulting weighted empirical cdf is shown in Figure 11.10a. Compare this with Figure 11.9a—in the middle there are many more steps, and they are smaller. This succeeded in sampling more in the important region in the middle. Figure 11.10b shows a plot of the weights; it is always a good idea to look at the weights, especially to ensure that the weights are not blowing up in the tails of the distribution. This appears not to be the case, the weights are nearly constant.

The normal design distribution does sometimes produce observations outside the range of (0, 1). This does not invalidate the analysis, but it is a waste of effort; any observation that occur here get a weight of zero. In this example, there are so few of them that we would not worry about it. In general, it is alright if \(g(x) > 0\) where \(f(x) = 0\), but not the reverse.

The normal design appears to work well here, but is often risky; the normal distribution drops to zero very quickly outside the \(\pm 3\) standard deviations; if the target distribution does not drop as quickly, there could be huge weights in the tails. In

![](img/8b39554766b5ae2263c68dd2c62fa4d6_372_0.png)

FIGURE 11.10 Weighted empirical cdf from importance sampling for the Jon Stewart example, using a normal design distribution. (a) The weighted cdf. (b) The corresponding weights.

practice, people often prevent this using a translated scaled $t$ distribution or using a mixture distribution. Here, we will demonstrate using a mixture of 90% from the same normal distribution as before and 10% from a uniform distribution.

The resulting weighted empirical cdf is shown in Figure 11.11a. Compared to the pure normal, this has more observations in the tails, each receiving small weight. Figure 11.11b shows the weights; here they are smaller in the tails, which tends to be safe.

![](img/8b39554766b5ae2263c68dd2c62fa4d6_372_1.png)

FIGURE 11.11 Weighted empirical cdf from importance sampling for the Jon Stewart example, prior distribution is uniform, with $n = 200$ and $x = 110$. (a) Based on a normal design distribution. (b) Based on a mixture of normal and uniform.

### R Note:

These commands reproduce Figure 11.9.

```
likelihood <- function(theta) theta^110 * (1-theta)^90
loglikelihood <- function(theta) 110 * log(theta) + 90 * log(1-theta)
N <- 180
theta <- sort(runif(N)) # Sampling from a uniform distribution
w <- likelihood(theta)
curve(likelihood(x))
dev.new()
weight <- w / sum(w)
plot(stepfun(theta, c(0, cumsum(weight))),
xlab = substitute(theta), ylab = "cdf", main = "")
```

Using calculus, we find that the maximum of the log-likelihood occurs at \(\theta = 110/200\). The second derivative here is \(-(110/\theta^2 + 90/(1-\theta)^2) = -200^2 \times (1/90 + 1/110) = -1/\sigma^2\).

```
mu <- 110/200
sigma <- 1 / (200 * sqrt(1/90 + 1/110))
curve(dnorm(x, mu, sigma))
```

To find the maximum and second derivative numerically in R:

```
thetaMax <- optimize(loglikelihood, interval = c(0, 1), maximum = TRUE)
$maximum
epsilon <- .001
(loglikelihood(thetaMax + epsilon) + loglikelihood(thetaMax - epsilon)
- 2 * loglikelihood(thetaMax)) / epsilon^2 # second derivative
-200^2*(1/90 + 1/110) # for comparison,
# is very close
```

These commands reproduce Figure 11.10.

```
# Sampling from a normal distribution (no mixture)
theta2 <- sort(rnorm(N, mu, sigma))
w2 <- likelihood(theta2) / dnorm(theta2, mu, sigma)
weight2 <- w2 / sum(w2)
plot(stepfun(theta2, c(0, cumsum(weight2))), xlab = substitute(theta), ylab = "cdf", main = "", xlim = c(0, 1))
dev.new()
plot(theta2, weight2, ylim = c(0, max(weight2)))
# make sure that weights don't blow up anywhere,
# especially in
# the tails
```

Here is code to estimate a probability and standard error for the estimate:

```
y2 <- (theta2 > .6) * w2 # h(theta) = (theta > .6)
r2 <- mean(y2) / mean(w2)   # ratio estimate for P(theta > .6)
r2
sd(y2 - r2 * w2) / (mean(w2) * sqrt(N))   # standard error
```

This reproduces Figure 11.11:

```
# Mixture of 90% normal and 10% uniform
theta3 <- c(rnorm(.9*N, mu, sigma), runif(N))
w3 <- likelihood(theta3) / (0.9 * dnorm(theta3, mu, sigma) + 0.1)
weight3 <- w3 / sum(w3)
out <- order(theta3)
plot(stepfun(theta3[out], c(0, cumsum(weight3[out]))),
xlab = substitute(theta), ylab = "cdf", main = "", xlim = c(0, 1))
dev.new()
plot(theta3, weight3, ylim = c(0, max(weight3)))   # check if weights blow up
```

To estimate a probability and standard error for the estimate based on stratified sampling:

```
y3 <- (theta3 > .6) * w3        # h(theta) = (theta > .6)
r3 <- mean(y3) / mean(w3)    # ratio estimate for P(theta > .6)
r3
(sqrt(.9 * var(y3 - r3 * w3)[1:(.9*N)]) + .1 * var(y3 - r3 * w3)[(.9*N+1):N])/(mean(w3) * sqrt(N))  # SE
```

## 11.8 EXERCISES

- 1. In Section 3.3, we performed a permutation test to determine if men and women consumed, on average, different amounts of hot wings.
  - (a) Do smoothed bootstraps for the mean consumption for men and the mean consumption for women. How do the distributions differ?
  - (b) Do a smoothed bootstrap for the difference in means.
  - (c) Do an ordinary bootstrap for the difference in means.
  - (d) How do the ordinary and smoothed bootstrap distributions differ?
- 2. Perform a smoothed bootstrap for the mean arsenic level from the Bangladesh data set (Example 5.3). Use a transformation to prevent the smooth from creating negative values.
- 3. Refer to Exercise 15 of Chapter 6 where, given the data, we used the method of moments to estimate lambda and r for the Gamma distribution. It turns out that r_hat = 22.88 and lambda = 3.138. Now perform a parametric bootstrap for the mean.
- 4. Refer to Exercise 17 of Chapter 6 where we modeled the time between successive earthquakes using the Weibull distribution. From the given data, we

