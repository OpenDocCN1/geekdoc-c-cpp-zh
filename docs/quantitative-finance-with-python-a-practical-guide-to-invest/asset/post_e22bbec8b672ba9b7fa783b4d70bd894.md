
amount, which could be done through its inclusion as an inequality constraint. If this approach is pursued, we can write the new optimization problem mathematically as:

```
min_w w^T C w (17.50)
s.t. w^T R = \hat{R} (17.51)
w^T 1 = 1 (17.52)
d^T d \le T (17.53)
```

where T is the maximum allowable turnover and d is the distance between the weights and previous weight \(\hat{w}_i\): \(d_i = w_i - \hat{w}_i\). This enforces that, if the current weights in the portfolio are \(\hat{w}_i\), then the total squared deviation after a re-balance will be less than T.

### 17.2.11 Minimizing Tracking Error to a Benchmark

Active managers are commonly asked to generate superior returns compared to some benchmark rather than in absolute terms. To do this, they may want to minimize their tracking error for a given level of expected outperformance and will be less concerned with the overall volatility of their fund. Instead they will want to know how much this volatility differs from their benchmark.

Mathematically, we can re-formulate the mean-variance optimization problems that we have seen in terms of tracking error as follows:

```
min_w \sqrt{Var(r_p - r_b)} (17.54)
s.t. w^T R = r_p (17.55)
w^T 1 = 1 (17.56)
```

where r_p is the return of the portfolio and r_b is the return of the benchmark. Using this framework, fund managers can then make an efficient frontier analogous to what we saw before, except now tracking error would be on the x-axis and expected outperformance, r_p - r_b, would be on the y-axis.

While (17.54) is a perfectly valid optimization formulation, we could equivalently substitute the definition of the variance of the difference in two random variables, yielding:

```
Var(r_p - r_b) = Var(r_p) - 2Cov(r_p, r_b) + Var(r_b) (17.57)
```

If we look through this lens, we can see that the last term is the variance of the benchmark. As mentioned above, this quantity is not of interest to the fund manager as it is exogenous and beyond his or her control. Therefore, he or she can focus on the first two terms in the optimization and omit the final term. This means rewriting the optimization as:

```
min_w w^T C w - 2w^T Cov(r_p, r_b) (17.58)
s.t. w^T R = r_p (17.59)
w^T 1 = 1 (17.60)
```

### 17.2.12 Estimation of Portfolio Optimization Inputs

Up to now, in this section, we discussed many different variations of portfolio optimization techniques, and we found there to be a great deal of commonality between them. In particular we saw that as we changed the constraint set, or the desired optimization procedure, it was generally a tweak on the same underlying optimization framework. This is a convenient feature of Modern Portfolio Theory. It also tends to be true for the post-modern approaches to portfolio optimization that look to extend the basic mean-variance framework. In subsequent sections, we discuss a handful of these post-modern approaches, such as risk parity, Black-Litterman and resampling.

One commonality in applying portfolio optimization techniques, is the need to estimate a set of input parameters. We saw in a mean-variance framework that we need to feed the optimization a set of expected returns and a covariance matrix in order to get an optimal portfolio. This means we need to estimate:

- Expected Returns
- Asset Volatilities
- Asset Correlations

The process for developing an estimate of each of these quantities may require different techniques. For example, we may use a factor model, or ARMA approach to estimate expected returns. Conversely, we may choose to use an exponentially weighted moving average or GARCH model for the volatility terms. Techniques for estimating these input parameters, with a particular emphasis on returns and volatility, are discussed in chapter 18.

Importantly, when we are providing these inputs we are attempting to make a **forecast**. We are also trying to do so by looking at limited amounts of historical data. In the next section, we explore the impact of this type of estimation error, solely due to small sample sizes that we encounter in finance. These challenges mean that expected return estimates will necessarily be noisy and have a significant amount of estimation error. Because of this, it is best practice to make sure that our portfolios are robust to these potential errors. A desirable property of an optimization is that it is robust to small changes in the input parameters, and when leveraging a portfolio optimization framework we should ensure that small changes in return, volatility or correlation estimates don't lead to fundamentally different portfolios.

## 17.3 CHALLENGES ASSOCIATED WITH MEAN-VARIANCE OPTIMIZATION

While mean-variance optimization techniques are a useful tool for constructing portfolios, there are many issues associated with applying it in practice that quants should be aware of. Much research has been dedicated to overcoming these issues, as we detail later in the chapter, however, in this section we provide a synopsis of some of these main challenges. Awareness of these potential pitfalls is critical in formulating portfolio optimization solutions that are robust, reliable and have the best chance to deliver strong out-of-sample performance.

Most notably, as we saw in the last section, portfolio optimization requires inversion of a covariance matrix, however, in practice this covariance matrix is often not full rank. If this is not handled properly it can lead to unstable and undesirable results when performing the inversion operation. Further, our portfolio optimization algorithms assume that the returns (and covariances) that we pass in are known with certainty, but in reality there is a great deal of error in our estimates. This especially creates challenges when optimizing among highly correlated assets, and can lead to unstable and implausible portfolios.

### 17.3.1 Estimation Error in Expected Returns

The first potential pitfall of a mean-variance approach is related to estimation error of the input parameters. As mentioned in the previous section, in order to construct a mean-variance optimization, we need to input expected returns and a covariance matrix. To do this, we need to create forecasts. Clearly, principles like the Efficient Market Hypothesis5 imply that forecasting expected returns will be quite challenging and we should not assume that we will be able to do this accurately. It turns out, however, that even in the absence of this difficulty in forecasting, the relatively small samples that we are working with, and the lack of repeatable experiments to enhance our sample size, creates a significant amount of estimation error.

It can be shown that the error in our estimate of a mean, or expected return is [1]:

$\epsilon_\mu = \frac{\sigma}{\sqrt{T}}$ (17.61)

where $\epsilon_\mu$ is the estimation error, $\sigma$ is the volatility of the asset and $T$ is the length of the measurement period.

As an example, if we are given 20 years of data, as is often the case in financial datasets, and are estimating the mean for an asset with a volatility of 20%, then the estimation error in the mean is almost 4.5%. To achieve an estimation error of 1% for this asset, we would need 400 years of data. Even more problematic, a 90% confidence interval of the mean estimate would be close to +/- 7%, a range of 14%. The magnitude of this estimation error and the implicit requirements regarding the length of the measurement period are truly striking. Clearly, if we shift our input expected returns by close to 5% we are likely to uncover a fundamentally different optimal portfolio. This could lead us to think that we are investing in a portfolio that is along the efficient frontier, but in reality is sub-optimal.

5 As detailed in chapter 3

It should also be emphasized that this estimate of the error assumes perfect forecasting ability, and is still quite large. As such, in practice, our estimates are likely to be significantly less accurate than this. A byproduct of this is that techniques have arisen in recent decades that try to formulate portfolio construction problems without requiring expected return estimates as inputs. Most notably, the minimum variance portfolio detailed in section 17.2.6 does not use expected returns in its optimization. Similarly, in section 17.8 we introduce risk parity as an alternative to mean-variance optimization. As we will see, like the minimum variance portfolio, risk-parity portfolios depend only on estimates of the covariance matrix, and do not require assumptions on the underlying expected returns.

### 17.3.2 Mean-Variance Optimization in Practice: Impact of Estimation Error

In this example, we highlight the impact of estimation error in expected returns by analyzing how the efficient frontier changes as we shift expected returns within their confidence intervals. Recall that (17.61) defines the standard error of an expected return. We then assume, for illustrative purposes, that the return distribution is Gaussian, allowing us to obtain a confidence interval. We then use the upper and lower boundaries, as well as our estimated expected returns, to construct three efficient frontiers. These efficient frontiers, using 90% confidence intervals and a portfolio of five sector ETFs, are shown in the following chart:

![](img/4b80eed2aec45e14a32c7bb728dac10f_513_0.png)

It is interesting to see that the two new efficient frontiers deviate quite a lot from the original one. Further, as we shifted all assets expected returns in the same direction, this is likely to understate the impact of estimation error. For example, increasing some ETFs to the upper bound of their confidence and other to their lower bound would likely lead to larger deviations. This is left as an exercise for the reader.
