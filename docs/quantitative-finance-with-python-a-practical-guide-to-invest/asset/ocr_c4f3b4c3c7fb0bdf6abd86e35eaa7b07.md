techniques we will need a more general framework than we covered in the last section on root finding. Generally speaking optimization problems in finance are characterized by multiple parameters. A few examples of where optimization techniques may be applied in finance are:

+   - Calibration: Finding an optimal set of parameters to fit a volatility surface
+   - Estimation: Finding the best fit line to forecast an asset price$^7$ (e.g., via regression)
+   - Asset Allocation: Constructing an optimal portfolio given a set of constraints$^8$.
+   - Yield Curve Construction: Finding the model rates that best match traded market rate products.$^9$
+   - Risk Neutral Density Extraction: Extracting a set of probabilities that best fit market data directly.$^{10}$

As we can see, applications of optimization are wide and span asset classes and modeling approaches. This is intuitive as in many settings we are interested in finding a set of model parameters that provide the best fit to observed market data. In this chapter we focus on applications related to calibration. Other examples are provided later in the book.

In the context of calibration, one way to find the optimal set of parameters would be to find those that minimize the squared pricing error from the market data:

```
\(\bar{p}_{\min} = \arg\min_{\bar{p}} \left\{ \sum_{\tau, K} \left( \hat{c}(\tau, K, \bar{p}) - c_{\tau, K} \right)^2 \right\}\) (9.76)
```

where \(c\) and \(\hat{c}\) are the market and model price for a given option. For example, if we were using the Variance Gamma model, then the parameters would be: \(\{\sigma, \theta, \nu\}\). The number of parameters, and the corresponding dimensionality of our optimization depends on the stochastic process that we choose. In the case of Variance Gamma, we have a 3D optimization problem. When working with other models, the space may be larger.

In order to solve equations of the form of (9.76) requires us to be able to solve optimization problems. It should be noted that (9.76) is only one possible formulation of a calibration problem. We could choose many different functions to find the parameters that best fit the data. In the following section we show how to formulate and solve these types of optimization problems.