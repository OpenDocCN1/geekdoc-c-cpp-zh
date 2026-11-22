
### Figure 11.3 Residuals for the fitted level model for the fertility series

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_148_0.png)

### Output 11.2 Outliers

| Obs | year | Break Type | Estimate | Standard Error | Chi-Square | DF | Pr > ChiSq |
|---|---|---|---|---|---|---|---|
| 19 | 1919 | Additive Outlier | -268.00000 | 66.948536 | 16.02 | 1 | < .0001 |
| 20 | 1920 | Additive Outlier | 256.00000 | 66.948536 | 14.62 | 1 | 0.0001 |

### Figure 11.4 Fit and forecasts from the basic model to the fertility series

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_149_0.png)

As previously noted, the largest forecast errors are found for the years 1919, but the fit for the remaining years seems good. A closer look reveals, however, that the forecasts in the forecast plot (Figure 11.4) seem to mirror the observations always one year behind! We saw this also in the forecasts in described in Section 5.3.

The plot=all option in the ESTIMATE statement also produces a panel plot, Figure 11.5. This panel contains a histogram and a Gaussian probability plot for the residuals that show that the hypothesis of normally distributed errors seems acceptable. The autocorrelation plot that is also included in the panel in Figure 11.5 points at some positive autocorrelations for lags one to five. This means that the model is capturing a new level of fertility only after some years' delay. The first two partial autocorrelations are positive, which indicates that an autoregressive model might be suitable. In the last part of this chapter, we will return to this problem of autocorrelation by including a second-order autoregressive model, AR(2), for the residuals.

### Figure 11.5 Panel plot for fit of the basic model

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_150_0.png)

In the text output, the level component is printed as requested by the print option in the LEVEL statement. You could save the level component using the ODS table for use as input in models for other series. The forecasts are printed by default.

## 11.3 Extensions of the Model

The model can be extended with a slope component in order to specify the trend model described in Section 10.3. To do so, include a SLOPE statement, as in Program 11.2. The option plot=smooth in both the SLOPE and LEVEL statements of Program 11.2 specifies that only the smoothed version of the level and the slope components are plotted. The slope component, shown in Figure 11.6, varies according to the local trending behavior in the observed series. The slope component shows fertility declining for approximately the first 30 years, but shows fertility as being rather constant for about 50 years, although with large fluctuations. The slope component is significantly negative for the first 30 years during which fertility declines at a stable rate, but since 1930, the slope component is more volatile. From an overall perspective, it could be considered zero because a trend intuitively cannot change so rapidly.

### Figure 11.6 The slope component estimated by the smoothing algorithm

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_151_0.png)

### Output 11.3 Estimates for the level and trend variances

| Approx Component | Parameter | Estimate | Std Error | t Value | Pr > \|t\| |
|---|---|---|---|---|---|
| Level | Error Variance | 7107.72776 | 1181.5 | 6.02 | <.0001 |
| Slope | Error Variance | 212.36822 | 226.06561 | 0.94 | 0.3475 |

The estimated variances, Output 11.3, show that the variance for the slope is insignificant. In spite of the discussion above, the slope can be considered as a constant instead of as a time-varying component. The slope is fixed by fixing the variance to 0 in the slope statement. The option var=0 gives the value 0 as an initial value for the variance parameter. The option noest specifies that this parameter is not estimated along with the other model parameters.

```
slope plot=smooth var=0 noest;
```

In this situation, the slope parameter is a constant. This constant slope parameter is significant as reported in the table of states of the level and slope component for the last observation in Output 11.4. The estimated coefficient -21.3 is numerically larger than twice its standard error. Fertility is accordingly modeled as having a fixed negative trend. This could, of course, be seen as an acceptable rough fit to the observed fertility for the more than 100 years in the sample period. But when it comes to forecasting, it seems unrealistic when you see the forecast plot, Figure 11.7. Steady, linearly decreasing fertility means that the Danish population will soon die out. The time-varying slope component in the original code of Program 11.2, which is plotted in Figure 11.6, ends up as almost zero for the last observations. This corresponds to an almost horizontal trend in the forecasting period, which is more reasonable, even if the variance parameter is only insignificantly positive.

### Output 11.4 Estimated level and trend for the last observation

| Name | Estimate | Standard Error |
|---|---|---|
| Level | 1842 | 9.964E-16 |
| Slope | -21.2685185 | 8.9190875 |

### Figure 11.7 Forecasts of Danish fertility in a model with a constant trend

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_152_0.png)

As an alternative to a slope component, you could incorporate a cycle component into the model. This component has the form of a sinusoid, which can be defended by some demographic considerations. In the code, it is easily done by including a CYCLE statement, as in Program 11.3.

### Program 11.3 Including a cycle component in PROC UCM

```
ods graphics;
PROC UCM data = sasets.Fertility;
id year interval = year;
model fertility;
irregular;
cycle plot=smooth;
outlier;
estimate plot=all;
forecast lead=100 plot=forecasts alpha=0.1;
run;
ods graphics off;
```

This results in a cycle with a wavelength at 53.6 years, which is too long to provide a clear demographic interpretation. (See Output 11.5.) The wavelength can be used as an approximation of the trending behavior of the series for the first 50 years. The damping factor is estimated to be 1, which is clearly a sinusoid curve in the forecast plot, Figure 11.8. The plot extends the forecast period to 100 years in order to make the forecasting properties more visible.

### Output 11.5 Estimates of cycle period and level variances

| Approx Component | Parameter | Estimate | Std Error | Approx t Value | Pr > \|t\| |
|---|---|---|---|---|---|
| Level | Error Variance | 7885.40044 | 1083.5 | 7.28 | <.0001 |
| Cycle | Damping Factor | 1.00000 | 0.0001376 | 7265.32 | <.0001 |
| Cycle | Period | 53.57975 | 4.20579 | 12.74 | <.0001 |
| Cycle | Error Variance | 0.27539 | 0.31355 | 0.88 | 0.3798 |

### Figure 11.8 Forecasts of the fertility series using a cycle model

![](img/be7ea0aceb4ea1339e0348c3b02e63bc_154_0.png)

As noted in the first part of this chapter, some autocorrelation problems exist in the model with the level as the only component. The autocorrelations are also present in the model with the cycle component and in the fixed-trend slope model. But the autocorrelation problems disappear in the more flexible model with the time-varying slope. Autocorrelations can be introduced to the models in many ways by PROC UCM, examples of which are illustrated in the other chapters about unobserved component models. In this analysis, the lagged fertility variable, which is the dependent variable in the model, is included in the DEPLAG statement. This statement includes just one lag, as specified by the option lag=1. See Program 11.4.

### Program 11.4 Including lags in PROC UCM

```
ods graphics;
PROC UCM data = sasts.Fertility;
id year interval = year;
model fertility;
deplag lag=1;
level plot=smooth;
outlier;
estimate plot=all;
forecast lead=100 plot=forecasts alpha=0.1;
run;
ods graphics off;
```

In the estimate statement for the application in Program 11.4, all available plots are specified by the plot=all option. Among these plots is a more detailed picture of autocorrelation tests with a plot of the p-values at a logarithmic scale with clear indications of the most significant interesting levels for testing. You can clearly see in Figure 11.9 that the p-value for these tests for all lags are at the 1% limit or lower, meaning that the autocorrelation problem is still not solved by just one lag of the dependent variable.
