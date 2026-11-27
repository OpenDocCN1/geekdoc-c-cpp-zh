where we minimized the curvature of a density. In this example, the \(\lambda\) would tell us how much curvature is being introduced by each option price constraint.

# 17.2 MEAN-VARIANCE OPTIMIZATION

# 17.2.1 Investor Utility

Because we are now working in the physical measure, we need to incorporate investors preference and utility in our models. A portfolio with certain characteristics may be optimal for one investor who is risk averse but highly suboptimal for another with a higher risk tolerance. Typically, this is structured by creating a utility function, \(U(\tilde{w})\) of an investors wealth. We know from economic theory that investors should prefer a higher levels of wealth. That is, \(U(\tilde{w})\) should be monotonically increasing as we increase \(\tilde{w}\). It is also sensible that as investors accumulate wealth, the value of additional wealth will decline. This is referred to as decreasing marginal utility of wealth, and should be similarly incorporated into \(U(\tilde{w}\)).

```
\(\tilde{w} = \tilde{w}_0(1 + r_p(w))\) (17.12)
\(U(\tilde{w}) = U(\tilde{w}_0(1 + r_p(w)))\) (17.13)
```

where \(\tilde{w}\) is the end of period wealth, \(\tilde{w}_0\) is the starting level of wealth and \(r_p\) is the return of the investors portfolio, which will be a function of the weights, \(w\).

If we assume that \(r_p(w)\) is known with certainty, then our utility function should reflect a higher utility for higher returns. That is, our utility function should be characterized by a positive coefficient on \(r_p\), and again, assuming the returns are constant, would lead investors to the weights, \(w\) that lead to the highest return. Of course, in reality, the returns of our portfolio are not known but instead are stochastic. This means that we need to incorporate the entire distribution of \(r_p(w)\) into our utility function in order to choose an optimal set of weights, \(w\).

We know that investors should be risk averse, that is, all else equal, they should prefer a portfolio with less volatility to more volatility. This means that, as the variance of \(r_p(w)\) increases, utility should decrease.

In the context of stochastic returns for the portfolio, we might look to maximize expected utility:

```
\(\max_w f(w) = \mathbb{E}[U(\tilde{w}_0(1 + r_p(w)))]\) (17.14)
\(\max_w f(w) = \mathbb{E}\left[U(\tilde{w}_0\left(1 + \sum_i w_i r_i\right))\right]\) (17.15)
```

where \(r_p(w)\) is the portfolio return which can be written as the dot product of the weights and the returns of the individual assets.

This is an optimization problem that can be solved using the techniques reviewed at the start of the chapter. In particular, if we apply the chain rule we get the following first and second-order conditions: