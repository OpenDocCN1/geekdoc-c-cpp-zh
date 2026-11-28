# Output 6.6 PROC PHREG Analysis for Constitutional Exits

| Parameter | DF | Parameter Estimate | Standard Error | Chi-Square | Pr > ChiSq | Hazard Ratio |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| manner | 1 | -0.27001 | 0.25623 | 1.1105 | 0.2920 | 0.763 |
| start | 1 | 0.00276 | 0.01200 | 0.0530 | 0.8178 | 1.003 |
| military | 1 | -0.02793 | 0.25913 | 0.0116 | 0.9142 | 0.972 |
| age | 1 | 0.02267 | 0.00865 | 6.8729 | 0.0088 | 1.023 |
| conflict | 1 | -0.03383 | 0.20309 | 0.0278 | 0.8677 | 0.967 |
| loginc | 1 | -0.12894 | 0.11904 | 1.1733 | 0.2787 | 0.879 |
| growth | 1 | 0.03254 | 0.03452 | 0.8887 | 0.3458 | 1.033 |
| pop | 1 | 0.0004148 | 0.0008444 | 0.2413 | 0.6233 | 1.000 |
| land | 1 | -0.0000233 | 0.0000699 | 0.1108 | 0.7393 | 1.000 |
| literacy | 1 | 0.01376 | 0.00559 | 6.0532 | 0.0139 | 1.014 |

For deaths from natural causes (Output 6.7), it is not terribly surprising that age is the only significant variable. Each 1-year increase in age is associated with a 7.8 percent increase in the hazard of death.

# Output 6.7 Deaths from Natural Causes

| Parameter | DF | Parameter Estimate | Standard Error | Chi-Square | Pr > ChiSq | Hazard Ratio |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| manner | 1 | 0.30550 | 0.70173 | 0.1895 | 0.6633 | 1.357 |
| start | 1 | -0.05731 | 0.03526 | 2.6410 | 0.1041 | 0.944 |
| military | 1 | -0.30438 | 0.78263 | 0.1513 | 0.6973 | 0.738 |
| age | 1 | 0.07834 | 0.02035 | 14.8145 | 0.0001 | 1.081 |
| conflict | 1 | -0.55599 | 0.50965 | 1.1901 | 0.2753 | 0.574 |
| loginc | 1 | 0.19416 | 0.28346 | 0.4692 | 0.4934 | 1.214 |
| growth | 1 | 0.09201 | 0.08551 | 1.1579 | 0.2819 | 1.096 |
| pop | 1 | 0.0009613 | 0.00220 | 0.1910 | 0.6621 | 1.001 |
| land | 1 | 0.0000348 | 0.0001800 | 0.0373 | 0.8468 | 1.000 |
| literacy | 1 | -0.01268 | 0.01364 | 0.8644 | 0.3525 | 0.987 |

We see, then, that the coefficients can differ greatly across different event types. But perhaps these differences are merely the result of random variation. What we need is a test of the null hypothesis that βj = β for all j, where βj is the vector of coefficients for event type j. A test statistic is readily constructed from output given by PROC PHREG. For each model,