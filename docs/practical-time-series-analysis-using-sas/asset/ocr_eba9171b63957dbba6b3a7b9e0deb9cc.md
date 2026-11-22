The slope component, shown in Figure 11.6, varies according to the local trending behavior in the observed series. The slope component shows fertility declining for approximately the first 30 years, but shows fertility as being rather constant for about 50 years, although with large fluctuations. The slope component is significantly negative for the first 30 years during which fertility declines at a stable rate, but since 1930, the slope component is more volatile. From an overall perspective, it could be considered zero because a trend intuitively cannot change so rapidly.

# Figure 11.6 The slope component estimated by the smoothing algorithm

![](bbox=[0.152, 0.211, 0.882, 0.632])

# Output 11.3 Estimates for the level and trend variances

| Approx Component | Parameter | Estimate | Std Error | t Value | Pr > |t| |
|---|---|---|---|---|---|
| Level | Error Variance | 7107.72776 | 1181.5 | 6.02 | <.0001 |
| Slope | Error Variance | 212.36822 | 226.06561 | 0.94 | 0.3475 |

The estimated variances, Output 11.3, show that the variance for the slope is insignificant. In spite of the discussion above, the slope can be considered as a constant instead of as a time-varying component. The slope is fixed by fixing the variance to 0 in the slope statement. The option var=0 gives the value 0 as an initial value for the variance parameter. The option noest specifies that this parameter is not estimated along with the other model parameters.

```
slope plot=smooth var=0 noest;
```