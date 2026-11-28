# Output 8.5 PROC PHREG Results with Robust Standard Errors

Testing Global Null Hypothesis: BETA=0

| Test | Chi-Square | DF | Pr > ChiSq |
|---|---|---|---|
| Likelihood Ratio | 433.3143 | 4 | <.0001 |
| Score (Model-Based) | 386.7275 | 4 | <.0001 |
| Score (Sandwich) | 51.6611 | 4 | <.0001 |
| Wald (Model-Based) | 349.3395 | 4 | <.0001 |
| Wald (Sandwich) | 334.6795 | 4 | <.0001 |

Analysis of Maximum Likelihood Estimates

| Parameter | DF | Parameter Estimate | Standard Error | StdErr Ratio | Chi-Square | Pr > ChiSq | Hazard Ratio |
|---|---|---|---|---|---|---|---|
| prestige | 1 | -0.07865 | 0.00615 | 0.972 | 163.4016 | <.0001 | 0.924 |
| logsal | 1 | -0.59694 | 0.14249 | 1.245 | 17.5509 | <.0001 | 0.550 |
| ed | 1 | 0.18663 | 0.04604 | 1.595 | 16.4301 | <.0001 | 1.205 |
| seq | 1 | 0.26911 | 0.03057 | 1.038 | 77.5025 | <.0001 | 1.309 |

Although we have corrected the standard errors for dependence, we have done nothing to improve the coefficients. Not only are they subject to attenuation bias (which we shall correct in the next session), they are also less than fully efficient. That means that the true standard errors are larger than they need to be. This inefficiency can be corrected using methods similar to those of Wei and colleagues (1989). The basic idea is to get coefficient estimates for each successive event (just as we did in Output 8.1) and then calculate a weighted average of those coefficients using the robust covariance matrix to calculate optimal weights.

The trick is to do this all in one run of PROC PHREG. (A SAS macro called WLW, which automates the following steps, can be downloaded at www.pauldallison.com.) The first step is to create interactions between each covariate and a set of dummy variables that indicate whether it's the first event, the second event, and so on. This can most easily be done in a