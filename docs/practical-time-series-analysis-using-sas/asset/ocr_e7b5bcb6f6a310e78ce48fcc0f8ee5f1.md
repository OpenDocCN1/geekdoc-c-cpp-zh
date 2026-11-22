# Figure 13.1 Forecasts in a model with a fixed slope parameter

![](bbox=[0.146, 0.11, 0.873, 0.525])

In this application, the variance of the level component is significantly positive, and the level component follows the observed series with only small residuals. In order to give an idea of the model fit, the forecast plot is specified in the FORECAST statement. The forecasts are plotted with 90% confidence limits by the option alpha=0.1 instead of with the default 95% confidence; see Figure 13.1. The model structure is dominated by the negative trend, which is also apparent in the forecasting period. In the printed output, the estimate of the slope component appears; see Output 13.2. Because this value is about one and a half times its standard deviation, the slope is insignificant, but this might be due to the rather small number of observations.

# Output 13.2 The level and slope component estimated for the last observation

Trend Information (Based on the Final State)

| Name | Estimate | Standard Error |
| :--- | :--- | :--- |
| Level | 8717149.282 | 0.0039063 |
| Slope | -61676.9409 | 49814.238 |