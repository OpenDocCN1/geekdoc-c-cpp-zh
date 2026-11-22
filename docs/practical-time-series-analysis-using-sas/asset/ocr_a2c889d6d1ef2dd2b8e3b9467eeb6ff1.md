# Chapter 6: Forecasting by Exponential Smoothing of Seasonal Series

+   6.1 Seasonal Exponential Smoothing ....................................55
+   6.2 Using the Winters Method for Seasonal Forecasting ................56
+   6.3 Forecasting the Number of Overnight Stays by US Citizens at Danish Hotels ....57
+   6.4 Forecasting Using Additive Seasonal Exponential Smoothing with PROC ESM ....61
+   6.5 Forecasting US Retail E-Commerce Using the Winters Method................63
+   6.6 Forecasting the Relative Importance of E-Commerce by PROC ESM ............67
+   6.7 Forecasting the Relative Importance of E-Commerce Using a Transformation in PROC ESM ....................................70

# 6.1 Seasonal Exponential Smoothing

Seasonal factors can be included in forecasts derived from the exponential smoothing method by extending the basic idea behind exponential smoothing in order to allow for seasonal behavior. In this and the following section, these methods are outlined in theory. The sections that follow them are devoted to various examples. These examples cover many practical applications, which demonstrate the facilities offered by SAS procedures such as PROC ESM.

Seasonality is included in exponential smoothing by introducing a new multiplicative seasonal factor so that the hypothetical true level is \(\overline{X}_t \times S_t\). The seasonal factor \(S_t\) for monthly data is dependent on the month, and the index \(t\) could reflect a constant value each year for the month of May. The factor \(\overline{X}_t\) is considered as the level of the time series apart from any seasonality. The seasonal factors vary around 1 and explain nothing more about the actual level but the monthly structure. In order to extend the model, these seasonal factors are made more flexible by letting them change over time by a mechanism of the same form as exponential smoothing. For that reason, an additional index has to be introduced so that \(S_u(May)\) denotes the seasonal factor for the month of May, calculated by knowledge of the time series up to the time index \(u\).

Using this notation, the prediction beyond the latest observation \(X_T\) becomes

```
\(\hat{X}_{T+h} = \overline{X}_T \times S_T(May)\)
```

where time index T + 1 corresponds to the month of May.

The value of the level \(\overline{X}_t\), assuming that \(t\) corresponds to the month of May, is calculated by a formula similar to that of exponential smoothing

```
\(\overline{X}_t = \alpha \frac{X_t}{S_{t-12}(May)} + (1 - \alpha)\overline{X}_{t-1}\)
```