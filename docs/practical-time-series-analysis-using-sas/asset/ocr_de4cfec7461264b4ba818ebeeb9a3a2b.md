The parameters as estimated by PROC ESM using the whole time series as basis are shown in Output 6.3. They are much higher than when estimated using only observations before the crisis. This means that the calculation of the various components is performed giving less equal weight to past values and much more to the most recent observation. The weight parameter for the seasonal component is very large because the estimated value 0.999 is the maximal possible value for this parameter that is bounded by 1. This large value must be due to the volatile behavior during the crisis where the forecasting method tries to adapt to a new situation in which past experiences are of little use.

# Output 6.3 Estimates by PROC ESM for the parameters of the Winters method

| Parameter | Estimate | Standard Error | t Value | Approx Pr > |t| |
| :--- | :--- | :--- | :--- | :--- |
| Level Weight | 0.76377 | 0.07527 | 10.15 | <.0001 |
| Trend Weight | 0.70522 | 0.21331 | 3.31 | 0.0020 |
| Seasonal Weight | 0.99900 | 0.43346 | 2.30 | 0.0266 |

# 6.6 Forecasting the Relative Importance of E-Commerce by PROC ESM

Next, the series of e-commerce relative to the total retail sales is forecast. This series is plotted in Figure 6.10. The main fact is that it increases steadily from around 1% in 2000 to approximately 4% in 2010. The relative importance of e-commerce seems to be unaffected by the financial crisis. The series is considered as a series of fractions and not as percents, because the series is transformed later in Section 6.7.

# Figure 6.10 The relative importance of e-commerce

![](bbox=[0.15, 0.485, 0.88, 0.91])