| nes2.pid.num | 0.69692527 | -0.594960151 | -0.46438209 |
| nes2.ideology.num | 1.00000000 | -0.539664372 | -0.43137615 |
| nes2.hc.law.num | -0.53966437 | 1.000000000 | 0.41834138 |
| nes2.economy.num | -0.43137615 | 0.418341378 | 1.00000000 |
| nes2.wall.num | 0.54027159 | -0.450951408 | -0.43274510 |
| nes2.isis.num | 0.35531982 | -0.235758688 | -0.18887730 |
| nes2.wall.num nes2.isis.num | | | |
| nes2.gender.num | -0.02726594 | -0.07282299 | |
| nes2.education | -0.18925757 | -0.05356361 | |
| nes2.pid.num | 0.57818791 | 0.36610260 | |
| nes2.ideology.num | 0.54027159 | 0.35531982 | |
| nes2.hc.law.num | -0.45095141 | -0.23575869 | |
| nes2.economy.num | -0.43274510 | -0.18887730 | |
| nes2.wall.num | 1.00000000 | 0.30482853 | |
| nes2.isis.num | 0.30482853 | 1.000000000 | |

Examining the correlations, none appear to be particularly worrisome to indicate a potential multicollinearity issue. The correlation between ideology.num and pid.num is somewhat high (0.69) but it is still below 0.8, the rule-of-thumb value at which we should be concerned.

Now let's carry out the formal VIF test for multicollinearity.

```
vif(model.2)
```

| gender | education | pid.num | ideology.num | hc.law.num |
|---|---|---|---|---|
| 1.029076 | 1.075060 | 2.577450 | 2.221780 | 1.687992 |
| economy.num | wall.num | isis.num | | |
| 1.437624 | 1.712080 | 1.194153 | | |

Since none of the VIF values are near 10, we can confidently conclude that there are no multicollinearity problems.

# Outliers, Leverage, and Influential Data Points

Our final diagnostic tests involve looking for outliers, leverage, and influential data points. Again, we really only care whether there are any influential data points since they are outliers with leverage. As a reminder, we consider points whose residuals are ±2 standard deviations from 0 to be outliers. We need to calculate the cut-point for high leverage using the formula 2(k+1)/n. For our model, the calculation is:

```
(2 * (k+1)) / 1213
[1] 0.0153322
```

Thus any data point with a hat value equal to or greater than 0.015 is considered to have high leverage. To check for influential data points, we check whether any point has a Cook's d-value greater than 1.