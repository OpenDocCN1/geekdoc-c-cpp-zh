# Output 4.16 Results for Piecewise Exponential Model Applied to Recidivism Data

| Effect | DF | Chi-Square | Pr > ChiSq |
|---|---|---|---|
| j | 3 | 8.6954 | 0.0336 |

| Parameter | DF | Estimate | Standard Error | 95% Confidence Limits | Chi-Square | Pr > ChiSq |
|---|---|---|---|---|---|---|
| Intercept | 1 | 3.7226 | 0.6082 | 2.5307 4.9146 | 37.47 | <.0001 |
| fin | 1 | 0.3774 | 0.1913 | 0.0023 0.7524 | 3.89 | 0.0486 |
| age | 1 | 0.0570 | 0.0220 | 0.0140 0.1000 | 6.73 | 0.0095 |
| race | 1 | -0.3126 | 0.3080 | -0.9162 0.2910 | 1.03 | 0.3101 |
| wexp | 1 | 0.1489 | 0.2122 | -0.2670 0.5648 | 0.49 | 0.4828 |
| mar | 1 | 0.4331 | 0.3818 | -0.3152 1.1814 | 1.29 | 0.2566 |
| paro | 1 | 0.0836 | 0.1957 | -0.3000 0.4672 | 0.18 | 0.6692 |
| prio | 1 | -0.0909 | 0.0286 | -0.1470 -0.0347 | 10.07 | 0.0015 |
| j | 1 | 0.8202 | 0.2841 | 0.2633 1.3771 | 8.33 | 0.0039 |
| j | 2 | 0.1883 | 0.2446 | -0.2911 0.6677 | 0.59 | 0.4414 |
| j | 3 | 0.3134 | 0.2596 | -0.1953 0.8221 | 1.46 | 0.2273 |
| j | 4 | 0 | 0.0000 | . . | . | . |
| Scale | 0 | 1.0000 | 0.0000 | 1.0000 1.0000 | . | . |

The chi-square tests for the individual indicator variables show that the hazard of arrest in the first quarter is significantly lower than the hazard in the last quarter. Although the two middle quarters have lower estimated hazards than the last, the differences are not significant. A Wald test (constructed from the covariance matrix produced by the COVB option) comparing the first and second quarters is also significant at about the .03 level. The coefficients and p-values for the remaining variables are consistent with those found with the conventional exponential and Weibull models.

Of course, there is a certain arbitrariness that arises from the division of the observation period into quarters. To increase confidence in the results, you may want to try different divisions and see if the results are stable. I re-estimated the model for the recidivism data with a division into 13 “months” of four weeks each, simply by changing all the 13’s to 4’s in