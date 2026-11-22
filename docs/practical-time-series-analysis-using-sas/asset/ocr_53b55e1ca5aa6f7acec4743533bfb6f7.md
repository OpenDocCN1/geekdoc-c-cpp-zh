# Figure 5.9 Forecast with confidence limits for future observations

![](bbox=[0.145, 0.105, 0.885, 0.545])

# 5.10 Determining the Smoothing Constant

The success of the various methods of exponential smoothing relies heavily on the choice of the weight \(\alpha\) in the smoothing algorithm. A weight parameter \(\alpha\) near 0 gives high weight to previous observations and the estimated level. Therefore, the predictions are almost the same for all observations. On the other hand, a value of \(\alpha\) near 1 would give heavy weight to the most recent observation, and the predictions would look very volatile.

The weighting parameters can be estimated by minimizing the error sum of squares for the predictions one step ahead

```
\(\sum_{t=2}^{T} \left( X_t - \hat{X}_{(t-1)+1} \right)^2\)
```

This procedure for estimating the value of the weighting parameter mimics an estimation of a parameter in a Gaussian statistical model. In many ways, it is for that reason a good procedure, and it can be the start of real statistical model building for the time series. But for many practical purposes, it might not be a good idea. The behavior of the time series could vary, and the whole idea behind the application of exponential smoothing for forecasting is to provide forecasts that are robust and that do not rely on rigid assumptions for an underlying statistical model. Practical experience leads to the conclusion that fixed values for the weighting parameters