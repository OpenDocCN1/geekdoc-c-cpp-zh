Example 11.5 According to a poll conducted by the Pew Research Center for the People and the Press (October 2010), 66% of 325 people, between 18 and 29 years of age, surveyed believe that the average temperature on earth has been getting warmer over the past few decades (http://people-press.org/report/669/). We will consider the binomial model for the data and assume \(X \sim \text{Binom}(n, \theta)\) with \(X = 215, n = 325, \hat{\theta} = 0.66\). Consider the following prior density for \(\theta\):

\(\pi(\theta) = c e^{-25[\theta-0.5]^2}, \quad 0 \le \theta \le 1,\)

where \(c\) is a normalizing constant. Then by Equation 10.3, the posterior density is

\(p(\theta|X=215) = \frac{c e^{-25[\theta-0.5]^2} \theta^{215}(1-\theta)^{110}}{\int_0^1 c e^{-25[u-0.5]^2} u^{215}(1-u)^{110} du} = e^{-25[\theta-0.5]^2} \theta^{215}(1-\theta)^{110} / K,\) (11.12)

where \(K\) is another normalizing constant. To compute the expected value of \(\theta\), given the data,

\(\text{E}[\theta|X=215] = \int_0^1 \theta p(\theta|X=215) d\theta = \int_0^1 \theta e^{-25[\theta-0.5]^2} \theta^{215}(1-\theta)^{110} d\theta / K.\)

Thus, we have two integrals to compute: one for the numerator and another for the normalizing constant \(K\).

```
R Note:

We define three functions in R, draw random numbers from the uniform distribution on (0, 1], and then evaluate each of these functions at these random numbers.

f0 <- function(u) exp(-25 * abs(u-0.5))   # prior, except constant
f1 <- function(u) f0(u) * u^215 * (1-u)^110 # prior*likelihood
f2 <- function(u) u * f1(u)               # for expected value
x <- runif(10^6)
a <- mean(f0(x))   # constant for prior
K <- mean(f1(x))   # constant in denom. of E[theta|x=215]
b <- mean(f2(x))   # numerator of E[theta|x=215]
c(a, K, b, b/K)    # output all

# Plot the prior and posterior curve(f0(x)/a, from=0, to=1, ylim=c(0, 15))
curve(f1(x)/K, col="blue", lty = 2, add=TRUE)
legend(.05, 14, legend=c("Prior", "Posterior"),
col=c("black", "blue"), lty=c(1, 2))
```