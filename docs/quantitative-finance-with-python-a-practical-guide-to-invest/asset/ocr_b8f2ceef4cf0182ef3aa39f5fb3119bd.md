# # Modeling Expected Returns and Covariance Matrices

# ## 18.1 SINGLE & MULTI-FACTOR MODELS FOR EXPECTED RETURNS

# ### 18.1.1 Building Expected Return Models

In the last chapter, we detailed the main approaches to building a portfolio given a set of potential investments. Building this portfolio required certain assumptions about the underlying assets in the universe. In some cases, with risk parity and the minimum variance portfolios being notable exceptions, an estimate of the future, expected return of each asset was needed. As we saw in the previous chapter, this can often be problematic as forecasting returns is inherently noisy, and any signal or advantage that we obtain in an expected return model is likely to be small. In fact, according to the efficient market hypothesis, it is impossible to estimate this type of expected return, as all available information should already be incorporated in the price. Further, even in the absence of any forecasting error, the estimation error is surprisingly large.

Putting aside these challenges and caveats, if we are going to leverage any of these portfolio optimization techniques discuss in chapter 17, then we need to build a model for the expected return of each asset. There are of course many ways that we could do this. The simplest approach would be to just use the historical average return over some prior dataset as the expected future return in the next period. Doing so yields the following equation for an expected return:

```
E [r_{t+1}] = \frac{1}{N} \sum_{i=1}^{t} r_i (18.1)
```

This assumption is effectively a momentum strategy. That is, we believe the assets who have done the best in some historical window are likely to perform the best in the future. More generally, we may want to place different weights on different returns depending on how recent they are, or how statistically significant they are. We also might want to allow both positive and negative signs on the weights to account for