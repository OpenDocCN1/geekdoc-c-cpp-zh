# Figure 4.2 Typical Hazard Functions for the Log-Logistic Model

![](bbox=[0.2, 0.16, 0.82, 0.42])

When \(\sigma < 1\), the log-logistic hazard is similar to the log-normal hazard: it starts at 0, rises to the peak, and then declines toward 0. When \(\sigma > 1\), the hazard behaves like the decreasing Weibull hazard: it starts at infinity and declines toward 0. When \(\sigma=1\), the hazard has a value of \(\lambda\) at \(t=0\) and then declines toward 0 as \(t\) goes to infinity.

Despite the complexity of its hazard function, the log-logistic model has a rather simple survivor function:

```
S(t) = \frac{1}{1 + (\lambda t)^\gamma}
```

As before, \(\gamma = 1/\sigma\) and \(\lambda = \exp\{-[\beta_0 + \beta_1 x_1 + ... + \beta_k x_k]\}\). A little algebra shows that this can be written as

```
\log \left[ \frac{S(t)}{1 - S(t)} \right] = \beta_0^* + \beta_1^* x_1 + ... + \beta_k^* x_k - \gamma \log t
```

where \(\beta_j^* = \beta_j / \sigma\) for \(i = 1, ..., k\). This is just a logistic regression model for the probability that an event occurs prior to \(t\). Thus, for the recidivism data, the log-logistic model can be estimated by fitting a logistic regression model to the dichotomy arrested versus not arrested in the first year after release. (Because \(t\) is a constant 52 weeks, the term \(\gamma \log t\) gets absorbed into the intercept.) Of course, this estimation method is not fully efficient because we are not using the information on the exact timing of the arrests, and we certainly will not get the same estimates. The point is that the two apparently different methods are actually estimating the same underlying model.