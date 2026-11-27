```
\frac{\partial f(w)}{w_i} = U' \left( \bar{w}_0 + \sum_i w_i r_i \right) r_i = 0
```

```
\frac{\partial^2 f(w)}{w_i^2} = U'' \left( \bar{w}_0 + \sum_i w_i r_i \right) r_i^2 < 0
```

Economic theory teaches us that we should prefer higher to lower returns, therefore we should expect the first derivative of the utility function, \(U'(\tilde{w})\) to be positive. Similarly, we should expect the second derivative, \(U''(\tilde{w})\), to be negative to reflect investors risk aversion.

One could make many different assumptions about the form of investor utility functions. A simplistic approach that leads to the intuitive, familiar, mean-variance optimization framework is a quadratic utility function such as:

```
U(\tilde{w}) = \bar{w} - \alpha \bar{w}^2
```

If \(\alpha > 0\), this form of the utility function is concave, meaning the second order condition will be never be violated, and the first-order condition will represent a unique, global maximum. A positive \(\alpha\), and a corresponding negative sign on the \(\tilde{w}\) term, therefore incorporate decreasing marginal utility of wealth.

# 17.2.2 Unconstrained Mean-Variance Optimization

Markowitz, [129] suggested that we formulate optimal portfolio problems in terms of mean and variance. This is often referred to as Modern Portfolio Theory. This formulation, and the exclusion of higher moments from the optimization, can be motivated by making a few different assumptions about investors utility functions. Most notably, an assumption of quadratic utility or an underlying Gaussian return distribution leads to a mean-variance optimization approach.

As we know that investors prefer higher to lower returns, and lower to higher levels of volatility, Markowitz wrote the investor utility function to be maximized as:

```
\max_w f(w) = w^T R - \lambda w^T C w
```

where \(\lambda\) is an investor's risk aversion coefficient and is assumed to be a constant in the optimization. The presence of \(\lambda\) in the optimization means that as different investors are likely to have different risk preferences, they may naturally end up with different optimal portfolios. The optimization techniques that we introduced in chapter 9, and then reviewed at the beginning of the chapter can be used to find the solution to (17.19) analytically. Specifically, the first-order condition can be written as:

```
\frac{\partial f(w)}{\partial w} = R - \lambda C w = 0
```