(In fitting the gamma model to natural deaths, PROC LIFEREG reported a possible convergence failure after 22 iterations. I've given the log-likelihood at the last iteration.)

For the nonconstitutional exits, we can reject the hypothesis that the hazard is constant over time. That's because the chi-square statistic for comparing the exponential (constant hazard) model with the generalized gamma model is 21.84, which was calculated by taking the difference in the log-likelihoods for the two models and multiplying by 2. With 2 d.f., this has a p-value of .00002. The log-normal model must also be rejected (p=.003). The Weibull model, on the other hand, is only trivially different from the gamma model.

Output 6.8 shows the parameter estimates for the Weibull model. Consider first the scale estimate of 1.41, which can tell us whether the hazard is increasing or decreasing. Using the transformation 1/1.41-1 = -.29, we get the coefficient of log t in the equivalent proportional hazards model. This result indicates that the hazard of a nonconstitutional exit decreases with time since entry into power. The p-values for the covariates are quite similar to those in Output 6.5 for the Cox model, but naturally the coefficients are all reversed in sign. To directly compare the magnitudes of the coefficients with those of the Cox model, each must be divided by the scale estimate of 1.41. After this adjustment, the values are remarkably similar. We also see major differences among the regions, something that was hidden in the Cox analysis. Specifically, expected time until a nonconstitutional exit is more than seven times greater (exp(2.036)) in Asia (REGION=2) than it is in Latin America (REGION=3), and it is nearly four times greater (exp(1.36)) in Africa (REGION=1).

# Output 6.8 Weibull Model for Nonconstitutional Exits

| Parameter | DF | Estimate | Standard Error | 95% Confidence Limits | | Chi-Square | Pr > ChiSq |
|---|---|---|---|---|---|---|---|
| | | | | Lower | Upper | | |
| Intercept | 1 | -40.6136 | 17.1902 | -74.3057 | -6.9215 | 5.58 | 0.0181 |
| manner | 1 | -1.3806 | 0.3143 | -1.9965 | -0.7646 | 19.30 | <.0001 |
| start | 1 | 0.0410 | 0.0178 | 0.0062 | 0.0758 | 5.33 | 0.0210 |
| military | 1 | 0.6510 | 0.3135 | 0.0366 | 1.2655 | 4.31 | 0.0378 |
| age | 1 | -0.0124 | 0.0114 | -0.0348 | 0.0100 | 1.18 | 0.2775 |
| conflict | 1 | -0.7199 | 0.2843 | -1.2771 | -0.1626 | 6.41 | 0.0113 |
| loginc | 1 | 0.6750 | 0.2073 | 0.2688 | 1.0812 | 10.61 | 0.0011 |
| literacy | 1 | 0.0072 | 0.0063 | -0.0052 | 0.0196 | 1.28 | 0.2572 |
| region | 0 1 | 0.9037 | 0.4457 | 0.0301 | 1.7773 | 4.11 | 0.0426 |
| region | 1 1 | 1.3636 | 0.3926 | 0.5941 | 2.1332 | 12.06 | 0.0005 |