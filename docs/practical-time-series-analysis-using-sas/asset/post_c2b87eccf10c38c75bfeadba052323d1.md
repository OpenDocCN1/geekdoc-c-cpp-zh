
### Figure 6.8 Forecasting US e-commerce using the Winters method in PROC ESM from 2007

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_73_0.png)

In the observation period for the years until 2007, Figure 6.8 shows that the peaks in the fourth quarters are fitted well by the predictions even if the absolute jump from third to fourth quarter is increasing. This result supports the choice of a multiplicative description of the seasonality, in contrast to the examples in Section 6.4.

The forecasts in Figure 6.8 are generated based on observations up to the fourth quarter of 2007. The forecasting period is 2008 and 2009, and for those years the forecasts are much higher than the actual observations of the sales. As previously suggested, these forecast errors can be seen as the impact of the financial crisis. In this case, the observed series is dominated by a clear linear trend, which is extracted by the Winters method and continued into the forecasting period. The forecasts are plotted for a long forecasting horizon, five years, by the option lead=20 in the SAS code. The functional form is dominated by the very strict seasonal component with the large retail sales in fourth quarter. An important feature of this forecasting method is that the seasonal component increases as the level of the retail sales increases, due to the trend component. For this data set, it is natural to expect the seasonality to be relative rather than absolute. For example, sales in the fourth quarter are 10% higher than the sales in the third quarter and not a fixed amount, such as one billion dollars higher independent of the level of the sales.

The forecast error variance in the observation period is rather small, and the forecast limits (which are by default 95%) are quite narrow. These narrow limits indicate that the forecasts are reliable. The confidence limits broaden for long-term forecasting, but in a way that seems reasonable. The poor performance of the forecasts is due to changing conditions, which are impossible to guess by using a technical procedure that uses historical data as the only information. Because departures from the one-period-ahead forecasts in the observation period are very small, the confidence limits are narrow and are in no way able to indicate an upcoming crisis in the near future.

The parameters, which are written to the output window by the option print=estimates, are shown in Output 6.2. They are all around 0.5, which means that the calculation of the various components is performed giving almost equal weight to past values and to the most recent observation.

### Output 6.2 Estimates for the parameters using the Winters method in PROC ESM

| Parameter | Estimate | Standard Error | t Value | Approx Pr > \|t\| |
|---|---|---|---|---|
| Level Weight | 0.54805 | 0.08436 | 6.50 | <.0001 |
| Trend Weight | 0.41988 | 0.13571 | 3.09 | 0.0042 |
| Seasonal Weight | 0.47184 | 0.11908 | 3.96 | 0.0004 |

In Figure 6.9, the series is forecast using the last observed value, which is the first quarter of 2010, as a basis. This is done simply by deleting the option back=9 from the procedure statement. To some extent, the predictions during the crisis adapt to the new situation, so that the predictions almost equal the observed values. However, in the third and fourth quarters of 2009, the prediction errors are large. The forecast errors have a larger variance, and the confidence limits are for that reason much broader than in the plot where only information before the crisis was applied.

Predictions for the remaining quarters of 2010 and the following years are basically of the same form as the predictions based on 2007 where there is a strict seasonal pattern with an upward trend. Judging from these plots, the crisis caused a temporary pause in the upward trend in e-commerce. After this break, the upward trend is predicted to continue, which might well be the case. The effect of the broken trend is also seen by the prediction of the total value of e-commerce in 2012, which varies around $50,000M, compared with the predictions around $60,000M when 2007 is used as the basis.

### Figure 6.9 Forecasting e-commerce from the last observation

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_74_0.png)

The parameters as estimated by PROC ESM using the whole time series as basis are shown in Output 6.3. They are much higher than when estimated using only observations before the crisis. This means that the calculation of the various components is performed giving less equal weight to past values and much more to the most recent observation. The weight parameter for the seasonal component is very large because the estimated value 0.999 is the maximal possible value for this parameter that is bounded by 1. This large value must be due to the volatile behavior during the crisis where the forecasting method tries to adapt to a new situation in which past experiences are of little use.

### Output 6.3 Estimates by PROC ESM for the parameters of the Winters method

| Parameter | Estimate | Standard Error | t Value | Approx Pr > \|t\| |
|---|---|---|---|---|
| Level Weight | 0.76377 | 0.07527 | 10.15 | <.0001 |
| Trend Weight | 0.70522 | 0.21331 | 3.31 | 0.0020 |
| Seasonal Weight | 0.99900 | 0.43346 | 2.30 | 0.0266 |

## 6.6 Forecasting the Relative Importance of E-Commerce by PROC ESM

Next, the series of e-commerce relative to the total retail sales is forecast. This series is plotted in Figure 6.10. The main fact is that it increases steadily from around 1% in 2000 to approximately 4% in 2010. The relative importance of e-commerce seems to be unaffected by the financial crisis. The series is considered as a series of fractions and not as percents, because the series is transformed later in Section 6.7.

### Figure 6.10 The relative importance of e-commerce

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_75_0.png)

In this example, the seasonality in the curve formed by the forecasts in Figure 6.11 seems to change in the observation period from a rather smooth sinusoid to a jagged curve. This change in the seasonal component is reflected by the estimated parameters; see Output 6.4. The seasonal weight parameter is estimated to the maximum value 0.999. Then the algorithm gives total weight to the most recent observation of the seasonal component and neglects past values. The level parameter is also estimated using a high weight, which could be an indicator of instability in the level component. The weight in the trend estimation is as low as possible, 0.001, which indicates that the trend is completely fixed, as shown in the plot of the series.

### Output 6.4 Estimates by PROC ESM for the parameters of the Winters method

| Parameter | Estimate | Standard Error | t Value | Approx Pr > \|t\| |
|---|---|---|---|---|
| Level Weight | 0.63408 | 0.09984 | 6.35 | <.0001 |
| Trend Weight | 0.00010000 | 0.02166 | 0.05 | 0.9634 |
| Seasonal Weight | 0.99900 | 0.32822 | 3.04 | 0.0042 |

### Figure 6.11 Forecasting the relative importance of e-commerce in the US retail sector

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_76_0.png)

Although the fit and the plot of the forecast errors in the observation period, shown in Figure 6.12, indicate no signs of systematic behavior (which could be seen as obvious possibilities for improving the forecast), the plot discloses some heteroscedasticity in the residuals. The forecasts' errors are numerically larger in the most recent years, which affects the assumptions underlying the calculation of confidence limits for these forecasts. In Section 6.7, this problem is discussed further and a solution by a natural transformation is applied.

### Figure 6.12 Prediction errors for one-step-ahead forecasting of relative e-commerce

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_77_0.png)

Even if the fit from a statistical viewpoint is doubtful because the variance is increasing, the forecasts are successful, as seen in Figure 6.13. The forecasts in Figure 6.13 are generated for a three-year horizon at three different starting times. Compared with the actual observations, the forecasts are precise. Moreover, the steadily increasing trend of the series is combined with a similar increase in the seasonal structure so that the amplitude of the seasonal fluctuations is much larger for the latest years than in the beginning of the observation period. This is clearly reflected because the forecasts fit the actual observations well.

This plot demonstrates that this forecasting method as applied by PROC ESM is very flexible and adaptable to changing situations. More standard statistical modeling typically relies on an assumption of a steady situation such as the formal definition of a stationary time series. For practical purposes, the flexibility offered by PROC ESM seems to make further statistical analyses superfluous.
