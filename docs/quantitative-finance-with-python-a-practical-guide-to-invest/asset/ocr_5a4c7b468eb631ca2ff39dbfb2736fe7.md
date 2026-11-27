according to the theory of market efficiency introduced earlier in the chapter, we should have very little ability, if any, to forecast returns for an asset. In chapters 17 and 18 we explore the procedure for constructing expected return estimates and also emphasize the difficulty in producing reliable estimates, and how to make our estimates robust in the presence of estimation error.

The formula in (3.65) can be generalized to a portfolio of \( n \) assets with weights \( w_i \) in each asset:

```
\( R_p = \sum_{i=1}^N w_i r_i \) (3.66)
```

Here we can see that again the returns on a portfolio can be expressed as a linear combination of the returns on the individual assets. This is because calculating portfolio return is a linear function. It is often more convenient to express this portfolio return in matrix form, where we can equivalently express the portfolio return \( R_p \) as the dot product of the vector of weights and vector of expected returns. The matrix equivalent of equation 3.66 can be written as:

```
\( R_p = w^T r \) (3.67)
```

That is, the portfolio return is the dot product of the weights vector \( w \) and the vector of individual asset returns, \( r \).

+   • **Computing Portfolio Volatility:**
+   Of course, investors are not only concerned with expected returns, they should instead be concerned with the entire distribution of returns, most notably including the variance or standard deviation. Knowledge of this standard deviation, or volatility of returns, enables us to measure returns in a risk-adjusted, instead of absolute context. Returning to the case of two assets, we can leverage the basic properties of the variance of the sum of random variables, in addition to the scaling properties of variance, to obtain the following portfolio variance, \( \sigma_p^2 \), for a portfolio invested in two assets:

```
\( \sigma_p^2 = w_1^2 \sigma_1^2 + w_2^2 \sigma_2^2 + 2\rho\sigma_1\sigma_2 \) (3.68)
```

where \( \sigma_1^2 \) and \( \sigma_2^2 \) are the variances of assets one and two, respectively, and \( \rho \) is the correlation between asset one and asset two. Note that because variance is a non-linear function of the underlying returns, we now observe that the portfolio variance is not a linear combination of the underlying component variances. Instead, it is also a function of the embedded correlation between the assets. Importantly, we can see from this equation that the variance of a