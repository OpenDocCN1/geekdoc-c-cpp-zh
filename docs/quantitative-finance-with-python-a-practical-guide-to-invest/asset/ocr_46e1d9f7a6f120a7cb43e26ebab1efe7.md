Clearly, \(\hat{\mu}\) is an unbiased estimator of \(\mu\). Further, using the definition of the variance of the sum of random variables, the variance of \(\mu\) can be written as:

\(Var(\hat{\mu}) = \frac{1}{4}var(X_1) + \frac{1}{4}var(X_2) + \frac{1}{2}cov(X_1, X_2)\) (10.40)

In the case of i.i.d. samples, the final covariance term disappears, we are left with only the two i.i.d. terms. This leads to the familiar convergence rate of \(\sqrt{N}\). Equation (10.40) also shows that the variance of our estimator, \(\mu\) is smallest when the pairs of samples are perfectly negatively correlated. Further, if the correlation between the pair is negative, then the variance of our estimator will be smaller than when using i.i.d. samples. As a result, the use of such pairs is attractive when we are able to create them such that they are negatively correlated.

In order to apply the antithetic variable technique, we need to leverage our knowledge of the underlying distribution in order to generate samples that are significantly negatively correlated. For most distributions, this process of generating negatively correlated pairs is fairly easy. For example, for a standard normal distribution the pair \((Z, -Z)\) are perfectly negatively correlated and are a natural choice for antithetic variables. Another example would be \((U, 1-U)\) in the case of uniform random samples between 0 and 1. This pair would again be perfectly negatively correlated.

# Control Variates

The Control Variate method [95] uses information about a related quantity that has known expectation in order to give us information about a harder problem. In practice this could mean that we are pricing an exotic option with unknown expectation, and using a European call option with known expectation as a control variate. At a high level, we can think of this as adjusting our estimator based on the deviation of our control variate from its known expected value.

When using a control variate, we use the adjusted estimator:

\(\tilde{\theta} \equiv \mathbb{E}(F(X)) + c(Z - \mathbb{E}(Z))\) (10.41)

where \(F(X)\) is the payoff function, \(Z\) is the value of the control variate, \(\mathbb{E}(Z)\) is the expected value of the control variate and \(c\) is a constant that determines the relative weight between the first and second terms. This is in contrast to our standard simulation estimator: \(\theta = \mathbb{E}(F(X))\). The adjusted estimator defined in (10.41) is still unbiased, as clearly:

\(\mathbb{E}\left[\tilde{\theta}\right] = \theta\) (10.42)

Further, we can write the variance of our new estimator is:

\(var(\tilde{\theta}) = var(\mathbb{E}(F(X)) + c(Z - \mathbb{E}(Z)))\) (10.43)
\(= var(\theta) + (c^2)var(Z) + (2c)cov(\theta, Z)\) (10.44)

where in the second step we are again substituting the definition of the variance of the sum of random variables. Recall that \(c\) is a constant that can be chosen to minimize the variance of our estimator. To do this, we can use the techniques covered in