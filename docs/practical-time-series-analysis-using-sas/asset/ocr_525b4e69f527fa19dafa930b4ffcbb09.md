In most practical situations, the penalty term (the first term) is more severe for SBC than for AIC as log(T) > 2 for all time series. Forecasting by automatically finding an order p of an AR(p) model and then predicting using the estimated parameters is referred to as STEPwise AutoRegression (STEPAR).

This procedure could be refined and extended in many directions. It can be seen as a starting point of a statistical model-building process for the time series and not an easy-to-use black box procedure. A classical reference to parameterized time series analysis is Box And Jenkins (1972).

# ## 7.4 Autocorrelations

Violations of the independence assumption can be considered as a simple plot of the forecast errors in the observation period. The autocorrelation function is briefly introduced in this section for two purposes. First, the autocorrelations for the series of forecast errors form a basis for investigating whether the errors behave in a systematic way, which indicates that the forecasting method is inadequate. Second, the autocorrelation function of an observed time series can be used to study its behavior and to identify a proper statistical model to the series.

The kth-order autocorrelation is defined as the correlation between values of the time series with a time lag of k periods. In order to theoretically validate such a definition, the series is supposed to be stationary so that the correlation coefficients depend not on the timing but only on the time lag k. For an observed time series, this autocorrelation is estimated by

```
r_k = \frac{\sum_{t=k+1}^T (X_t - \bar{X})(X_{t-k} - \bar{X})}{\sum_{t=1}^T (X_t - \bar{X})^2}
```

where \(\bar{X}\) denotes the average of the observed series. This empirical autocorrelation can be calculated even if a theoretical autocorrelation is meaningless. These estimated autocorrelations define a method for fitting ARIMA models in the Box and Jenkins (1972) procedure for fitting ARIMA models to an observed time series.

The calculated autocorrelations for the series of forecasting errors are often applied to validating the forecasting procedure. If some dependency is present in the forecast errors, this dependency can be exploited in order to improve the forecasts, because the dependencies are seen as autocorrelations significantly different from zero. For the forecast errors, it is important to determine whether these autocorrelations are close to zero. You can do this graphically by simply looking at a plot of the autocorrelations. More explicit testing procedures rely on the result that the variance of the autocorrelations is at most T^-1, but more precise formulas exist. Another possibility is to define a test statistic as the sum of squares of the calculated autocorrelations, which could be used as a chi-square test statistic. In the example in Section 7.8, the autocorrelation function is applied in the validation of the forecasting method, but more advanced testing is beyond the scope of this book. For more information about time series within a SAS framework, see Brocklebank and Dickey (2003).