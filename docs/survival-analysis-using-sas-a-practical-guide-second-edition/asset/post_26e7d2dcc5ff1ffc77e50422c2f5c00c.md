
| region | 2 | 1 | 2.0362 | 0.4692 | 1.1166 | 2.9558 | 18.83 | <.0001 |
|---|---|---|---|---|---|---|---|---|
| region | 3 | 0 | 0.0000 | . | . | . | . | . |
| Scale | | 1 | 1.4064 | 0.1121 | 1.2030 | 1.6441 | | |
| Weibull Shape | | 1 | 0.7111 | 0.0567 | 0.6082 | 0.8313 | | |

For constitutional exits, the picture is rather different. All the models have similar log-likelihoods, and even the exponential model is not significantly worse than the Weibull or gamma models. Invoking parsimony, we might as well stick with the exponential model, which is displayed on Output 6.9. The Lagrange multiplier test at the bottom of the output shows, again, that the exponential model cannot be rejected. As with the nonconstitutional exits, the results are quite similar to those of the Cox model in Output 6.6. Apart from the region differences, the only significant variables are AGE and LITERACY. Except for the reversal of sign, the coefficients are directly comparable to those of the Cox model. Again, we see that Latin America has the shortest expected time until a constitutional exit, but the longest expected time is now in Africa rather than Asia.

## Output 6.9 Exponential Model for Constitutional Exits

| Parameter | DF | Estimate | Standard Error | 95% Confidence Limits | Chi-Square | Pr > ChiSq |
|---|---|---|---|---|---|---|
| Intercept | 1 | 12.4138 | 11.7600 | -10.6353 35.4630 | 1.11 | 0.2912 |
| manner | 1 | 0.3112 | 0.2624 | -0.2030 0.8255 | 1.41 | 0.2356 |
| start | 1 | -0.0092 | 0.0120 | -0.0328 0.0144 | 0.58 | 0.4453 |
| military | 1 | 0.0284 | 0.2526 | -0.4667 0.5236 | 0.01 | 0.9104 |
| age | 1 | -0.0317 | 0.0083 | -0.0480 -0.0154 | 14.52 | 0.0001 |
| conflict | 1 | 0.1573 | 0.1983 | -0.2314 0.5460 | 0.63 | 0.4277 |
| loginc | 1 | 0.1366 | 0.1135 | -0.0858 0.3590 | 1.45 | 0.2287 |
| literacy | 1 | -0.0113 | 0.0056 | -0.0223 -0.0003 | 4.09 | 0.0432 |
| region 0 | 1 | 0.5413 | 0.3326 | -0.1106 1.1932 | 2.65 | 0.1036 |
| region 1 | 1 | 1.7032 | 0.3702 | 0.9776 2.4288 | 21.17 | <.0001 |
| region 2 | 1 | 0.5336 | 0.2180 | 0.1062 0.9609 | 5.99 | 0.0144 |
| region 3 | 0 | 0.0000 | . | . . | . | . |
| Scale | 0 | 1.0000 | 0.0000 | 1.0000 1.0000 | . | . |
| Weibull Shape | 0 | 1.0000 | 0.0000 | 1.0000 1.0000 | | |

Lagrange Multiplier Statistics

| Parameter | Chi-Square | Pr > ChiSq |
|---|---|---|
| Scale | 1.4704 | 0.2253 |

For deaths due to natural causes, the only model that is clearly rejectable is the exponential model. Of the remaining models, the Weibull model again appears to be the best choice because its log-likelihood is only trivially different from that of the gamma model. The Weibull estimates are reported in Output 6.10. As in the Cox model, there is a strong effect of age at entry, with older leaders having shorter times until death.

## Output 6.10 Weibull Estimates for Natural Deaths

| Parameter | DF | Estimate | Standard Error | Lower | Upper | Chi-Square | Pr > ChiSq |
|---|---|---|---|---|---|---|---|
| Intercept | 1 | -23.1476 | 20.0574 | -62.4595 | 16.1642 | 1.33 | 0.2485 |
| manner | 1 | -0.2216 | 0.3909 | -0.9878 | 0.5445 | 0.32 | 0.5707 |
| start | 1 | 0.0302 | 0.0209 | -0.0107 | 0.0712 | 2.09 | 0.1480 |
| military | 1 | 0.2210 | 0.4158 | -0.5939 | 1.0360 | 0.28 | 0.5950 |
| age | 1 | -0.0451 | 0.0108 | -0.0662 | -0.0240 | 17.58 | <.0001 |
| conflict | 1 | 0.0736 | 0.2804 | -0.4761 | 0.6232 | 0.07 | 0.7930 |
| loginc | 1 | -0.1514 | 0.1563 | -0.4577 | 0.1549 | 0.94 | 0.3328 |
| literacy | 1 | 0.0030 | 0.0073 | -0.0112 | 0.0172 | 0.17 | 0.6769 |
| region 0 | 1 | 0.3597 | 0.4472 | -0.5168 | 1.2361 | 0.65 | 0.4212 |
| region 1 | 1 | 0.7672 | 0.4491 | -0.1131 | 1.6475 | 2.92 | 0.0876 |
| region 2 | 1 | 0.6378 | 0.3745 | -0.0963 | 1.3718 | 2.90 | 0.0886 |
| region 3 | 0 | 0.0000 | . | . | . | . | . |
| Scale | 1 | 0.5994 | 0.0885 | 0.4487 | 0.8007 | | |
| Weibull Shape | 1 | 1.6684 | 0.2465 | 1.2489 | 2.2287 | | |

The next logical step is to construct tests of hypotheses about equality of coefficients across different event types. For tests about individual covariates, the chi-square statistics in equations (6.8) – (6.10) will do just fine. Unfortunately, we cannot use the method employed for Cox models to construct a global test of whether all the coefficients for one event type are equal to the corresponding coefficients for another event type. For the accelerated failure time models, fitting a model to all events without distinction involves a different likelihood than constraining parameters to be equal across the separate likelihoods. As a result, if you try to calculate the statistics described in the previous section, you're likely to get negative chi-square statistics.

In general, there's no easy way around this problem. For Weibull models (actually for any parametric proportional hazards model), the likelihood test can be corrected by a function of the number of events of each type at each point in time (Narendranathan and Stewart, 1991). Here, I consider an alternative test for Weibull models that I think is more easily performed. It also yields a test for each covariate as a by-product. It is, in fact, a simple generalization of the test for proportional hazards discussed earlier in this chapter (see Time in Power for Leaders of Countries: Example).

Suppose we believe that constitutional and nonconstitutional exits are both governed by Weibull models but with different parameters. We can write the two models as

log h_j(t) = \alpha_j \log t + \beta_{0j} + \beta_{1j} x_1 + ... + \beta_{qj} x_k (6.11)

with j=1 for constitutional exits and j=2 for nonconstitutional exits. Now consider the following question: Given that an exit (other than a natural death) occurs at time t, what determines whether it is a constitutional or a nonconstitutional exit? Equation (6.11) implies that this question is answered by a logistic regression model:

log Pr(J=1 | T=t) = (\alpha_1 - \alpha_2) \log t + (\beta_{01} - \beta_{02}) + (\beta_{11} - \beta_{12})x_1 + ... + (\beta_{k1} - \beta_{k2})x_k

This model can be easily estimated with PROC LOGISTIC:

```
DATA leaders3;
SET leaders;
lyears=LOG(years+.5);
PROC LOGISTIC DATA=leaders3;
WHERE lost=1 OR lost=3;
CLASS region / PARAM=GLM;
MODEL lost=lyears manner age start military conflict loginc
    literacy region;
RUN;
```

The DATA step is needed so that the log of time can be included in the model (0.5 was added to avoid problems with times of 0). The WHERE statement eliminates the censored cases and those who died of natural causes.

Output 6.11 shows the results. We can interpret each of the coefficients in this table as an estimate of the difference between corresponding coefficients in the two Weibull models. We see that there are highly significant differences in the coefficients for MANNER and LITERACY but only marginally significant differences between the coefficients for AGE, START, and LYEARS. The test for LYEARS is equivalent to a test of whether the scale parameters are the same in the accelerated failure time version of the model.

The null hypothesis that all the corresponding coefficients are equal in the two Weibull models is equivalent to the hypothesis that all the coefficients in the implied logit model are 0. That hypothesis, of course, is tested by the three chi-square statistics in the panel labeled “Testing Global Null Hypothesis: BETA=0”. Although the three statistics vary quite a bit in magnitude, they all indicate that the hypothesis should be rejected.

## Output 6.11 Logit Model Comparing Constitutional and Nonconstitutional Exits

| Test | Chi-Square | DF | Pr > ChiSq |
|---|---|---|---|
| Likelihood Ratio | 129.1322 | 11 | <.0001 |
| Score | 108.7634 | 11 | <.0001 |
| Wald | 76.2327 | 11 | <.0001 |

| Parameter | DF | Estimate | Standard Error | Wald Chi-Square | Pr > ChiSq |
|---|---|---|---|---|---|
| Intercept | 1 | -42.9260 | 20.7274 | 4.2890 | 0.0384 |
| lyears | 1 | 0.2749 | 0.1424 | 3.7239 | 0.0536 |
| manner | 1 | -1.3252 | 0.3801 | 12.1579 | 0.0005 |
| age | 1 | 0.0277 | 0.0144 | 3.7136 | 0.0540 |
| start | 1 | 0.0407 | 0.0214 | 3.6004 | 0.0578 |
| military | 1 | 0.0698 | 0.3949 | 0.0313 | 0.8596 |
| conflict | 1 | -0.2433 | 0.3425 | 0.5044 | 0.4776 |
| loginc | 1 | 0.0581 | 0.2502 | 0.0539 | 0.8163 |
| literacy | 1 | 0.0334 | 0.00895 | 13.9201 | 0.0002 |
| region 0 | 1 | 0.1111 | 0.5062 | 0.0481 | 0.8263 |
| region 1 | 1 | -0.6684 | 0.5034 | 1.7626 | 0.1843 |
| region 2 | 1 | 0.4737 | 0.4568 | 1.0754 | 0.2997 |
| region 3 | 0 | 0 | . | . | . |

| Effect | Point Estimate | Lower | Upper |
|---|---|---|---|
| lyears | 1.316 | 0.996 | 1.740 |
| manner | 0.266 | 0.126 | 0.560 |
| age | 1.028 | 1.000 | 1.057 |
| start | 1.041 | 0.999 | 1.086 |
| military | 1.072 | 0.495 | 2.325 |
