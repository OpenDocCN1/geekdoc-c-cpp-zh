
(Lagakos, 1978). The coefficient for CONFLICT for nonconstitutional exits was .4805, with a standard error of .2040. By contrast, the coefficient for CONFLICT for constitutional exits was –.0338, with a standard error of .2031. The first coefficient is significantly different from 0; the second is not. But is there a significant difference between them? A 1-degree-of-freedom Wald chi-square statistic for testing the null hypothesis that β1 = β2 is easily calculated by the following formula:

```
[(b1 - b2)2] / [s.e.(b1)2 + s.e.(b2)2] (6.8)
```

where b1 is the estimate of β1 and s.e.(.) means estimated standard error. For our particular question, we have

```
(-0.0338 - .4805)2 / [(.2031)2 + (.2040)2] = 3.19 .
```

Because that does not exceed the .05 critical value, we have insufficient statistical justification for concluding that the two coefficients are different.

This particular statistic, in one form or another, is widely used to test for differences in parameter estimates across two independent groups. Here, however, we do not have independent groups because the same set of 472 leaders is used to estimate models for both constitutional and nonconstitutional exits. This suggests that we may need a covariance term in the denominator of the statistic. In fact, we do not. What justifies this statistic is the fact that the likelihood function factors into a distinct likelihood for each event type. It follows that the parameter estimates for each event type are asymptotically independent of the parameter estimates for all other event types. This only holds for mutually exclusive event types, however. We cannot use this statistic to test for the difference between a coefficient for constitutional exits and the corresponding coefficient for all types of exits.

Because we found no reason to reject the hypothesis that the two coefficients for CONFLICT are equal, we may want to go further and test whether they are 0. This is easily accomplished by taking the reported chi-square statistics for CONFLICT, for both constitutional and nonconstitutional exits, and summing them: 0.87+5.55=6.42 with 2 d.f. This is just barely significant at the .05 level.

The tests for a single covariate can be generalized to more than two event types. For a given covariate, let bj be its coefficient for event type j; let sj2 be the squared, estimated standard error of bj; and let X2=bj2/sj2 be the reported Wald chi-square statistic for testing that βj=0. To test the hypothesis that all the coefficients for the chosen covariate are 0, we sum the Wald chi-square statistics as follows:

```
Q = \sum_j X_j^2 (6.9)
```

which has degrees of freedom equal to the number of event types. To test the hypothesis that all coefficients are equal to each other, we calculate

```
Q = \frac{\left( \sum_j \frac{b_j}{s_j} \right)^2}{\sum_j \frac{1}{s_j^2}} (6.10)
```

which has degrees of freedom equal to one less than the number of event types.

## ACCELERATED FAILURE TIME MODELS

Competing risks analysis with accelerated failure time models is basically the same as with Cox models. As before, the key point is to treat all events as censoring except the one that you're focusing on. However, there are some complications that arise in constructing tests of equality of coefficients across event types. There are also some special characteristics of the LEADER data set that require slightly different treatment with accelerated failure time models.

One of those characteristics is the presence of 0s in the YEARS variable. Recall that any leaders who served less than 1 year were assigned a time value of 0. Of the 472 leaders, 106 fell in this category. This poses no problem for PROC PHREG, which is only concerned with the rank order of the time variable. On the other hand, PROC LIFEREG excludes any observations with times of 0 or less because it must take the logarithm of the event time as the first step. But we certainly don't want to exclude 22 percent of the cases. One approach is to assign some arbitrarily chosen number between 0 and 1. A more elegant solution is to treat such cases as if they were left censored at time 1. We discussed how to do this in some detail in the section Left Censoring and Interval Censoring in Chapter 4, “Estimating Parametric Regression Models with PROC LIFEREG.” For the LEADER data set, we need a short DATA step to create LOWER and UPPER variables that are appropriately coded. Here’s how to prepare the data set for modeling the constitutional exits.

```
DATA leaders2;
SET leaders;
lower=years;
upper=years;
IF years=0 THEN DO;
lower=.;
upper=1;
END;
IF lost IN (0,1,2) THEN upper=. ;
RUN;
```

For uncensored observations, LOWER and UPPER have the same value. For observations with YEARS=0, we set LOWER=. and UPPER=1. For right-censored observations (including those with events other than the one of interest), UPPER=. and LOWER=YEARS. If both UPPER and LOWER are missing (which happens for individuals with YEARS=0 who have events other than the one of interest), the observation is excluded. To fit a model for the other two types of exit, we simply change the last IF statement so that the numbers in parentheses include all outcomes to be treated as right censored.

To fit an exponential model to this data set, I used the following PROC LIFEREG program:

```
PROC LIFEREG DATA=leaders2;
CLASS region;
MODEL (lower,upper)= manner start military age conflict
loginc literacy region / D=EXPONENTIAL;
RUN;
```

Notice that REGION is declared to be a CLASS variable. In the PROC PHREG analysis, I simply stratified on this variable. But stratification is not an option in PROC LIFEREG. I also excluded from the models all variables that were not statistically significant in any of the PROC PHREG models (namely, POP, GROWTH, and LAND).

For each of the three event types, I estimated all five of the accelerated failure time models discussed in Chapter 4. The models and their log-likelihoods are shown below:

| | Nonconstitutional | Constitutional | Natural Death |
|---|---|---|---|
| Exponential | -383.39 | -337.30 | -87.17 |
| Weibull | -372.51 | -336.46 | -82.48 |
| Log-normal | -377.04 | -338.09 | -83.60 |
| Gamma | -372.47 | -336.14 | (-81.36) |
| Log-logistic | -374.95 | -335.88 | -82.78 |

(In fitting the gamma model to natural deaths, PROC LIFEREG reported a possible convergence failure after 22 iterations. I've given the log-likelihood at the last iteration.)

For the nonconstitutional exits, we can reject the hypothesis that the hazard is constant over time. That's because the chi-square statistic for comparing the exponential (constant hazard) model with the generalized gamma model is 21.84, which was calculated by taking the difference in the log-likelihoods for the two models and multiplying by 2. With 2 d.f., this has a p-value of .00002. The log-normal model must also be rejected (p=.003). The Weibull model, on the other hand, is only trivially different from the gamma model.

Output 6.8 shows the parameter estimates for the Weibull model. Consider first the scale estimate of 1.41, which can tell us whether the hazard is increasing or decreasing. Using the transformation 1/1.41-1 = -.29, we get the coefficient of log t in the equivalent proportional hazards model. This result indicates that the hazard of a nonconstitutional exit decreases with time since entry into power. The p-values for the covariates are quite similar to those in Output 6.5 for the Cox model, but naturally the coefficients are all reversed in sign. To directly compare the magnitudes of the coefficients with those of the Cox model, each must be divided by the scale estimate of 1.41. After this adjustment, the values are remarkably similar. We also see major differences among the regions, something that was hidden in the Cox analysis. Specifically, expected time until a nonconstitutional exit is more than seven times greater (exp(2.036)) in Asia (REGION=2) than it is in Latin America (REGION=3), and it is nearly four times greater (exp(1.36)) in Africa (REGION=1).

### Output 6.8 Weibull Model for Nonconstitutional Exits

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
