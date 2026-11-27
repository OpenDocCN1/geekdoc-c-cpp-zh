# 17.3 CHALLENGES ASSOCIATED WITH MEAN-VARIANCE OPTIMIZATION

While mean-variance optimization techniques are a useful tool for constructing portfolios, there are many issues associated with applying it in practice that quants should be aware of. Much research has been dedicated to overcoming these issues, as we detail later in the chapter, however, in this section we provide a synopsis of some of these main challenges. Awareness of these potential pitfalls is critical in formulating portfolio optimization solutions that are robust, reliable and have the best chance to deliver strong out-of-sample performance.

Most notably, as we saw in the last section, portfolio optimization requires inversion of a covariance matrix, however, in practice this covariance matrix is often not full rank. If this is not handled properly it can lead to unstable and undesirable results when performing the inversion operation. Further, our portfolio optimization algorithms assume that the returns (and covariances) that we pass in are known with certainty, but in reality there is a great deal of error in our estimates. This especially creates challenges when optimizing among highly correlated assets, and can lead to unstable and implausible portfolios.

# 17.3.1 Estimation Error in Expected Returns

The first potential pitfall of a mean-variance approach is related to estimation error of the input parameters. As mentioned in the previous section, in order to construct a mean-variance optimization, we need to input expected returns and a covariance matrix. To do this, we need to create forecasts. Clearly, principles like the Efficient Market Hypothesis5 imply that forecasting expected returns will be quite challenging and we should not assume that we will be able to do this accurately. It turns out, however, that even in the absence of this difficulty in forecasting, the relatively small samples that we are working with, and the lack of repeatable experiments to enhance our sample size, creates a significant amount of estimation error.

It can be shown that the error in our estimate of a mean, or expected return is [1]:

$\epsilon_\mu = \frac{\sigma}{\sqrt{T}}$ (17.61)

where $\epsilon_\mu$ is the estimation error, $\sigma$ is the volatility of the asset and $T$ is the length of the measurement period.

As an example, if we are given 20 years of data, as is often the case in financial datasets, and are estimating the mean for an asset with a volatility of 20%, then the estimation error in the mean is almost 4.5%. To achieve an estimation error of 1% for this asset, we would need 400 years of data. Even more problematic, a 90% confidence interval of the mean estimate would be close to +/- 7%, a range of 14%. The magnitude of this estimation error and the implicit requirements regarding the length of the measurement period are truly striking. Clearly, if we shift our input expected returns by close to 5% we are likely to uncover a fundamentally different

5 As detailed in chapter 3