# Figure 5.6 Residuals from double exponential smoothing

![](bbox=[0.146, 0.105, 0.861, 0.52])

The forecast errors as plotted in Figure 5.6 seem to vary systematically, having the same sign for long periods. This indicates that the predictions are either too high or too small for many successive years. This systematic behavior is called positive autocorrelation by statisticians, and it could be modeled in order to improve the forecasting performance. Chapter 7 will examine this subject in more detail.

# 5.6 Moving Average Representations

This section provides a first attempt to see exponential smoothing as a specific type of time series model. The conclusion is that more detailed model building is often superfluous if a proper exponential smoothing is applied.

The basic formula for simple exponential smoothing,

```
\(\overline{X}_t = (1-\alpha)\overline{X}_{t-1} + \alpha X_t\)
```

could be considered in the following way. Assume that the forecast error for a prediction that is one time period ahead is considered as a residual \(\mathcal{E}_t\), defined by the difference

```
\(\mathcal{E}_t = X_t - \hat{X}_{-(t-1)t} = X_t - \overline{X}_{t-1}\)
```