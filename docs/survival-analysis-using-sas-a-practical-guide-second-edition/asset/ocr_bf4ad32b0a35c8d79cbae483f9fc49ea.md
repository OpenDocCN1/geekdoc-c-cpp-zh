# Output 7.2 Maximum Likelihood Estimates of Discrete-Time Logistic Model for Job Duration Data

| Effect | DF | Chi-Square | Pr > ChiSq |
|---|---|---|---|
| ed | 1 | 6.8392 | 0.0089 |
| prestige | 1 | 46.5794 | <.0001 |
| salary | 1 | 6.6791 | 0.0098 |
| year | 4 | 23.2529 | 0.0001 |

| Parameter | DF | Estimate | Standard Error | Wald Chi-Square | Pr > ChiSq |
|---|---|---|---|---|---|
| Intercept | 1 | 3.4443 | 1.1821 | 8.4896 | 0.0036 |
| ed | 1 | 0.2249 | 0.0860 | 6.8392 | 0.0089 |
| prestige | 1 | -0.1235 | 0.0181 | 46.5794 | <.0001 |
| salary | 1 | -0.0268 | 0.0104 | 6.6791 | 0.0098 |
| year 1 | 1 | -2.6875 | 0.8327 | 10.4174 | 0.0012 |
| year 2 | 1 | -1.4475 | 0.7671 | 3.5605 | 0.0592 |
| year 3 | 1 | -0.0130 | 0.7272 | 0.0003 | 0.9857 |
| year 4 | 1 | 0.2355 | 0.7779 | 0.0916 | 0.7621 |
| year 5 | 0 | 0 | . | . | . |

Unlike partial likelihood, the maximum likelihood method also gives us estimates for the effect of time on the odds of quitting, as reflected in the \(\alpha_j\)s in equation (7.1). The intercept in Output 7.2 is an estimate of \(\alpha_5\), the log-odds of quitting in year 5 for a person with values of 0 on all covariates. For level \(j\) of the YEAR variable, the coefficient is an estimate of \(\alpha_j - \alpha_5\) (that is, the difference in the log-odds of quitting in year \(j\) and the log-odds of quitting in year 5, controlling for the covariates). We see that the log-odds is lowest in the first year of the job, rises steadily to year 3, and then stays approximately constant for the next 2 years. Overall, the effect of YEAR is highly significant with a Wald chi-square statistic of 23.25 with 4 d.f., as shown in the Type 3 table.

When the model in equation (7.1) is estimated by partial likelihood, there can be no restrictions on the \(\alpha_j\)s. With the maximum likelihood method of this chapter, however, we can readily estimate restricted versions of the model. In fact, because time (in this case, YEAR) is just another variable in the regression model, we can specify the dependence of the hazard on time as any function that SAS allows in the DATA statement. For example, if we remove YEAR from the CLASS statement but