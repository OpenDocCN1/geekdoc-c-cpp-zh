change of variables and re-arranging leads to the so-called Black-Scholes formula in equation (8.2).

# ## 8.1.2 Black-Scholes Model in Practice: Are Equity Returns Log-Normally Distributed?

While the Black-Scholes model has some theoretical appealing properties, such as its analytical tractability and intuitive motivating replication argument, it is natural to question whether asset prices in practice are actually log-normally distributed. In this example we see how this assumptions holds up in the context of a popular equity market, the S&P 500. In the following chart, we show a QQ plot of log returns of the S&P 500 to that of the normal distribution, as is implied by the Black-Scholes model:

![](bbox=[0.26, 0.33, 0.73, 0.56])

In this chart we can clearly see that equity returns do not appear to be normally distributed. Instead we observe much fatter tails in the empirical distribution of equity returns than in the normal distribution. Thus, this is an argument against leveraging the Black-Scholes model, and instead working to build a model that can incorporate this feature of fatter tails. In fact, we will see in many stochastic volatility and jump process models that we will be better able to calibrate the kurtosis in the distribution, leading to much more realistic dynamics.

# ## 8.1.3 Implied Volatility Surfaces in Practice: Equity Options

In the previous section we performed a test of the Black-Scholes model against actual movements in the underlying asset, for the S&P. Said differently, we compared a potential distribution for modeling options prices in the risk-neutral measure, to movements in the physical measure, where risk preferences are introduced. As such, deviations in distributions could theoretically be explained by differing risk preferences in the measure. Therefore, in this section we look to make a more apples to apples comparison. That is, we compare the theoretical Black-Scholes model to a set of observed option prices for the S&P. If the Black-Scholes model were to properly