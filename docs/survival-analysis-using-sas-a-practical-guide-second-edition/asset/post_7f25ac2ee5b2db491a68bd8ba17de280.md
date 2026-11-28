
occur in each time unit. Covariates are allowed to vary over time from one time unit to another.

This general approach has two versions, depending on the form of the binary regression model. By specifying a logit link, you get estimates of the discrete-time proportional odds model proposed by Cox. This model is identical to the model estimated when you specify the TIES=DISCRETE option in PROC PHREG. Alternatively, by specifying a complementary log-log link, you get estimates of an underlying proportional hazards model in continuous time. This is identical to the model that is estimated when you specify the TIES=EXACT option in PROC PHREG.

The mechanics of this approach are similar to those of the piecewise exponential model described in Chapter 4 and the counting process syntax of Chapter 5. The main difference is that those methods assumed that you know the exact time of the event within a given interval. By contrast, the procedures in this chapter presume that you know only that an event occurred within a given interval.

## THE LOGIT MODEL FOR DISCRETE TIME

We begin with the logit version of the model because it is more widely used and because logistic regression is already familiar to many readers. In Chapter 5 (see **The DISCRETE Method**), we considered Cox's model for discrete-time data. In brief, we let $P_{it}$ be the conditional probability that individual $i$ has an event at time $t$, given that an event has not already occurred to that individual. The model says that $P_{it}$ is related to the covariates by a logistic regression equation:

\(\log \left[ \frac{P_{it}}{1 - P_{it}} \right] = \alpha_t + \beta_1 x_{1it} + ... + \beta_k x_{kit}\) (7.1)

where \(t = 1, 2, 3, ....\) This model is most attractive when events can only occur at regular, discrete points in time, but it has also been frequently employed when ties arise from grouping continuous-time data into intervals.

In Chapter 5, we saw how to estimate this model by the method of partial likelihood, thereby discarding any information about the \(\alpha\)s. Now we are going to estimate the same model by maximum likelihood, so that we get explicit estimates of the \(\alpha\)s. The procedure is best explained by way of an example. As in Chapter 5, we'll estimate the model for 100 simulated job durations, measured from the year of entry into the job until the year that the employee quit. Durations after the fifth year are censored. We know only the year in which the employee quit, so the survival times have values of 1, 2, 3, 4, or 5. These values are contained in a variable called DUR, while the variable EVENT is coded 1 if the employee quit; otherwise, it is coded 0. Covariates are ED (years of education), PRESTIGE (a measure of the prestige of the occupation), and SALARY in the first year of the job. None of these covariates are time-dependent.

The first task is to take the original data set (JOBDUR) with one record per person and create a new data set (JOBYRS) with one record for each year that each person was observed. Thus, someone who quit in the third year gets three observations, while someone who still had not quit after five years on the job gets five observations. The following DATA step accomplishes this task:

```
DATA jobyrs;
SET jobdur;
DO year=1 TO DUR;
 IF year=dur AND event=1 THEN quit=1;
 ELSE quit=0;
 OUTPUT;
END;
RUN;
```

The DO loop creates 272 person-years that are written to the output data set. The IF statement defines the dependent variable QUIT, which equals 1 if the employee quit in that particular person-year; otherwise, QUIT equals 0. Thus, if a person quit in the fifth year, QUIT is coded 0 for the first four records and 1 in the last record. For people who don't quit during any of the 5 years, QUIT is coded 0 for all five records.

Output 7.1 shows the first 20 records produced by this DATA step.

Observation 1 is for a person who quit in the first year of the job. Observations 2 through 5 correspond to a person who quit in the fourth year. QUIT is coded 0 for the first three years and 1 for the fourth. Observations 6 through 10 correspond to a person who still held the job at the end of the fifth year.

### Output 7.1 First 20 Cases of Person-Year Data Set for Job Durations

| Obs | dur | event | ed | prestige | salary | year | quit |
|-----|-----|-------|----|----------|--------|------|------|
| 1 | 1 | 1 | 7 | 3 | 19 | 1 | 1 |
| 2 | 4 | 1 | 14 | 62 | 17 | 1 | 0 |
| 3 | 4 | 1 | 14 | 62 | 17 | 2 | 0 |
| 4 | 4 | 1 | 14 | 62 | 17 | 3 | 0 |
| 5 | 4 | 1 | 14 | 62 | 17 | 4 | 1 |
| 6 | 5 | 0 | 16 | 70 | 18 | 1 | 0 |
| 7 | 5 | 0 | 16 | 70 | 18 | 2 | 0 |
| 8 | 5 | 0 | 16 | 70 | 18 | 3 | 0 |
| 9 | 5 | 0 | 16 | 70 | 18 | 4 | 0 |
| 10 | 5 | 0 | 16 | 70 | 18 | 5 | 0 |
| 11 | 2 | 1 | 12 | 43 | 135 | 1 | 0 |
| 12 | 2 | 1 | 12 | 43 | 135 | 2 | 1 |
| 13 | 3 | 1 | 9 | 18 | 12 | 1 | 0 |
| 14 | 3 | 1 | 9 | 18 | 12 | 2 | 0 |
| 15 | 3 | 1 | 9 | 18 | 12 | 3 | 1 |
| 16 | 1 | 1 | 11 | 31 | 12 | 1 | 1 |
| 17 | 1 | 1 | 13 | 26 | 6 | 1 | 1 |
| 18 | 1 | 1 | 10 | 1 | 4 | 1 | 1 |
| 19 | 2 | 1 | 12 | 28 | 17 | 1 | 0 |
| 20 | 2 | 1 | 12 | 28 | 17 | 2 | 1 |

Now we're ready to estimate a logistic regression model for these data. The following program accomplishes this task:

```
PROC LOGISTIC DATA=jobyrs;
CLASS year / PARAM=GLM;
MODEL quit(DESC)=ed prestige salary year;
RUN;
```

By specifying YEAR as a CLASS variable, we tell PROC LOGISTIC to treat this variable as categorical rather than quantitative. The PARAM=GLM option overrides the default effect coding and tells PROC LOGISTIC to create a set of four indicator (dummy) variables, with the reference category being YEAR=5 (the highest value). The DESC option specifies that the model will predict the probability of a 1 for QUIT rather than a 0.

Output 7.2 shows the results. Comparing these estimates with the partial likelihood estimates in Output 5.10, we see that the coefficients of ED, PRESTIGE, and SALARY are similar, as are the chi-square statistics. Again, this is not surprising because they are simply alternative ways of estimating the same model.

### Output 7.2 Maximum Likelihood Estimates of Discrete-Time Logistic Model for Job Duration Data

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
