substantially different from 0, so the seasonal structure is allowed to vary. However, because the value is also much smaller than 1, the seasonal factors are not extremely fluctuating but only moderately varying.

# Output 6.1 Estimates by PROC ESM for the smoothing parameters

Multiplicative Seasonal Exponential Smoothing Parameter Estimates

| Standard Parameter | Approx Estimate | Error | t Value | Pr > |t| |
|---|---|---|---|---|
| Level Weight | 0.11378 | 0.01531 | 7.43 | <.0001 |
| Seasonal Weight | 0.52914 | 0.04715 | 11.22 | <.0001 |

# Figure 6.3 Forecasting the number of overnight stays by seasonal exponential smoothing in PROC ESM

![](bbox=[0.15, 0.285, 0.88, 0.71])

The forecasts simply form a continuation of the seasonal pattern in the observation period. As such they seem to be a realistic prediction of future values. The confidence limits in Figure 6.3 are broadening as the forecasting horizon increases. This is due to the fact that they are defined similarly to the definition in ARIMA models, including a difference operation. (See Section 7.5.) This means that forecast errors are cumulated for larger forecasting horizons, which is natural for time series that include trends in which departures from the trend seem to persist. For this actual series, no trend is present and steadily increasing forecast limits seem misleading. The next section presents a procedure call of PROC ESM, providing more realistic forecast limits.