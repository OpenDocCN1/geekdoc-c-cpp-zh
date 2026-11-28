
The following program defines PLANT as a time-dependent indicator of transplant status, with results shown in Output 5.21:

```
PROC PHREG DATA=stan2;
MODEL (ageaccept,agels)*dead(0)=plant surg ageaccept / TIES=EFRON;
IF agetrans=. OR agetrans=. THEN plant=0;
ELSE plant=1;
RUN;
```

Compare the results in Output 5.21 with those in Output 5.11, which had the same covariates but specified the principal time axis as time since acceptance. For PLANT and SURG, the results are very similar. But there is a dramatic increase in the effect of age at acceptance, which is a direct consequence of specifying age as the time axis. With age held constant (every risk set consists of people who are all the same age), age at acceptance is an exact linear function of time since acceptance. In the earlier analysis, any effects of time since acceptance were part of the baseline hazard function and were, therefore, not visible in the estimated coefficients.

## Output 5.21 Results for Transplant Data with Age as the Principal Time Axis

| Parameter | DF | Parameter Estimate | Standard Error | Chi-Square | Pr > ChiSq | Hazard Ratio |
|---|---|---|---|---|---|---|
| plant | 1 | -0.28042 | 0.43761 | 0.4106 | 0.5217 | 0.755 |
| surg | 1 | -0.85312 | 0.46529 | 3.3618 | 0.0667 | 0.426 |
| ageaccept | 1 | 0.75857 | 0.28338 | 7.1655 | 0.0074 | 2.135 |

So far, I have explained how to handle situations in which individuals who are not in the risk set at time 0 enter the risk set at some later point in time and then remain in the risk set until an event occurs. Now let's consider situations in which individuals temporarily leave the risk set for some reason and then return at a later point in time. Suppose, for example, that a sample of children is followed for a period of 5 years to detect any occurrences of parental abuse. If some children are placed in foster homes for temporary periods, it may be desirable to remove them from the risk set for those periods.

To accomplish this, a separate record is created for each interval during which the individual was continuously at risk. Thus, for a child who had one temporary period in a foster home, the first record corresponds to the interval from time 0 (however defined) to the time of entry into the foster home. This record is coded as censored because the event of interest did not occur. The second record is for the interval from the time of exit from the foster home to the last time of observation, coded as censored if no event occurred at the termination of observation. The MODEL statement then uses the counting process syntax:

```
MODEL (start, finish)*CENSOR(0)=X1 X2;
```

Here, start is the time at which the interval begins (measured from the origin) and finish is the time at which the interval ends. The extension to multiple time outs should be straightforward.

## ESTIMATING SURVIVOR FUNCTIONS

As we have seen, the form of the dependence of the hazard on time is left unspecified in the proportional hazards model. Furthermore, the partial likelihood method discards that portion of the likelihood function that contains information about the dependence of the hazard on time. Nevertheless, it is still possible to get nonparametric estimates of the survivor function based on a fitted proportional hazards model.

When there are no time-dependent covariates, the Cox model can be written as

$S_i(t) = [S_0(t)]^{\exp(\mathbf{x}_i' \boldsymbol{\beta})}$ (5.14)

where $S_i(t)$ is the probability that individual $i$ with covariate values $\mathbf{x}$, survives to time $t$. $S_0(t)$ is called the *baseline survivor function* (that is, the survivor function for an individual whose covariate values are all 0). After $\boldsymbol{\beta}$ is estimated by partial likelihood, $S_0(t)$ can be estimated by a nonparametric maximum likelihood method. With that estimate in hand, you can generate the estimated survivor function for any set of covariate values by substitution into equation (5.14).

In PROC PHREG, this is accomplished with the BASELINE statement and the PLOTS option. The easiest task is to get the survivor function for $\mathbf{x} = \bar{\mathbf{x}}$, the vector of sample means. For the recidivism data set, the SAS code for accomplishing this task is as follows:

```
ODS GRAPHICS ON;
PROC PHREG DATA=recid PLOTS=S;
   MODEL week*arrest(0)=fin age prio
      / TIES=EFRON;
   BASELINE OUT=a SURVIVAL=s LOWER=lcl UPPER=ucl;
RUN;
ODS GRAPHICS OFF;
```

In the BASELINE statement, the OUT=A option puts the survival estimates in a temporary data set named A. SURVIVAL=S stores the survival probabilities in a variable named S. The UPPER and LOWER options store the upper and lower 95% confidence limits in variables UCL and LCL, respectively.

Data set A is printed in Output 5.22. There are 50 records, corresponding to the 49 unique weeks in which arrests were observed to occur, plus an initial record for time 0. Each record gives the mean value for each of the three covariates. The S column gives the estimated survival probabilities. The last two columns are the upper and lower 95% confidence limits. The survivor function reported here is very similar to one that would be produced by PROC LIFETEST using the Kaplan-Meier method, but it is not identical. This one allows for heterogeneity in the hazard/survivor functions while the Kaplan-Meier estimator does not.

## Output 5.22 Survivor Function Estimates for Recidivism Data at Sample Means

| Obs | fin | age | prio | week | s | lcl | ucl |
|---|---|---|---|---|---|---|---|
| 1 | 0.5 | 24.5972 | 2.98380 | 0 | 1.00000 | . | . |
| 2 | 0.5 | 24.5972 | 2.98380 | 1 | 0.99801 | 0.99411 | 1.00000 |
| 3 | 0.5 | 24.5972 | 2.98380 | 2 | 0.99602 | 0.99050 | 1.00000 |
| 4 | 0.5 | 24.5972 | 2.98380 | 3 | 0.99403 | 0.98728 | 1.00000 |
| 5 | 0.5 | 24.5972 | 2.98380 | 4 | 0.99204 | 0.98425 | 0.99989 |
| 6 | 0.5 | 24.5972 | 2.98380 | 5 | 0.99005 | 0.98134 | 0.99884 |
| 7 | 0.5 | 24.5972 | 2.98380 | 6 | 0.98805 | 0.97851 | 0.99769 |
| 8 | 0.5 | 24.5972 | 2.98380 | 7 | 0.98605 | 0.97573 | 0.99648 |
| 9 | 0.5 | 24.5972 | 2.98380 | 8 | 0.97610 | 0.96258 | 0.98981 |
| 10 | 0.5 | 24.5972 | 2.98380 | 9 | 0.97209 | 0.95747 | 0.98694 |
| 11 | 0.5 | 24.5972 | 2.98380 | 10 | 0.97009 | 0.95494 | 0.98547 |
| 12 | 0.5 | 24.5972 | 2.98380 | 11 | 0.96606 | 0.94991 | 0.98248 |
| 13 | 0.5 | 24.5972 | 2.98380 | 12 | 0.96197 | 0.94487 | 0.97939 |
| 14 | 0.5 | 24.5972 | 2.98380 | 13 | 0.95993 | 0.94237 | 0.97783 |
| 15 | 0.5 | 24.5972 | 2.98380 | 14 | 0.95381 | 0.93494 | 0.97307 |
| 16 | 0.5 | 24.5972 | 2.98380 | 15 | 0.94970 | 0.92999 | 0.96983 |
| 17 | 0.5 | 24.5972 | 2.98380 | 16 | 0.94558 | 0.92507 | 0.96654 |
| 18 | 0.5 | 24.5972 | 2.98380 | 17 | 0.93942 | 0.91778 | 0.96158 |
| 19 | 0.5 | 24.5972 | 2.98380 | 18 | 0.93321 | 0.91047 | 0.95651 |
| 20 | 0.5 | 24.5972 | 2.98380 | 19 | 0.92904 | 0.90560 | 0.95309 |
| 21 | 0.5 | 24.5972 | 2.98380 | 20 | 0.91865 | 0.89356 | 0.94445 |
| 22 | 0.5 | 24.5972 | 2.98380 | 21 | 0.91448 | 0.88876 | 0.94096 |
| 23 | 0.5 | 24.5972 | 2.98380 | 22 | 0.91240 | 0.88636 | 0.93920 |
| 24 | 0.5 | 24.5972 | 2.98380 | 23 | 0.91031 | 0.88396 | 0.93744 |
| 25 | 0.5 | 24.5972 | 2.98380 | 24 | 0.90198 | 0.87445 | 0.93037 |
| 26 | 0.5 | 24.5972 | 2.98380 | 25 | 0.89573 | 0.86735 | 0.92504 |
| 27 | 0.5 | 24.5972 | 2.98380 | 26 | 0.88938 | 0.86017 | 0.91959 |
| 28 | 0.5 | 24.5972 | 2.98380 | 27 | 0.88514 | 0.85539 | 0.91593 |
| 29 | 0.5 | 24.5972 | 2.98380 | 28 | 0.88090 | 0.85062 | 0.91227 |
| 30 | 0.5 | 24.5972 | 2.98380 | 30 | 0.87665 | 0.84584 | 0.90857 |
| 31 | 0.5 | 24.5972 | 2.98380 | 31 | 0.87451 | 0.84345 | 0.90672 |
| 32 | 0.5 | 24.5972 | 2.98380 | 32 | 0.87024 | 0.83867 | 0.90300 |
| 33 | 0.5 | 24.5972 | 2.98380 | 33 | 0.86596 | 0.83389 | 0.89925 |
| 34 | 0.5 | 24.5972 | 2.98380 | 34 | 0.86165 | 0.82909 | 0.89547 |
| 35 | 0.5 | 24.5972 | 2.98380 | 35 | 0.85302 | 0.81953 | 0.88788 |
| 36 | 0.5 | 24.5972 | 2.98380 | 36 | 0.84653 | 0.81235 | 0.88214 |
| 37 | 0.5 | 24.5972 | 2.98380 | 37 | 0.83787 | 0.80281 | 0.87446 |
| 38 | 0.5 | 24.5972 | 2.98380 | 38 | 0.83569 | 0.80042 | 0.87252 |
| 39 | 0.5 | 24.5972 | 2.98380 | 39 | 0.83133 | 0.79563 | 0.86863 |
| 40 | 0.5 | 24.5972 | 2.98380 | 40 | 0.82262 | 0.78610 | 0.86085 |
| 41 | 0.5 | 24.5972 | 2.98380 | 42 | 0.81823 | 0.78130 | 0.85691 |
| 42 | 0.5 | 24.5972 | 2.98380 | 43 | 0.80948 | 0.77177 | 0.84903 |
| 43 | 0.5 | 24.5972 | 2.98380 | 44 | 0.80505 | 0.76696 | 0.84503 |
| 44 | 0.5 | 24.5972 | 2.98380 | 45 | 0.80061 | 0.76214 | 0.84102 |
| 45 | 0.5 | 24.5972 | 2.98380 | 46 | 0.79171 | 0.75251 | 0.83294 |
| 46 | 0.5 | 24.5972 | 2.98380 | 47 | 0.78947 | 0.75010 | 0.83091 |
| 47 | 0.5 | 24.5972 | 2.98380 | 48 | 0.78500 | 0.74528 | 0.82684 |
| 48 | 0.5 | 24.5972 | 2.98380 | 49 | 0.77384 | 0.73328 | 0.81665 |
| 49 | 0.5 | 24.5972 | 2.98380 | 50 | 0.76712 | 0.72608 | 0.81049 |
| 50 | 0.5 | 24.5972 | 2.98380 | 52 | 0.75812 | 0.71644 | 0.80221 |

The PLOTS=S option produces a graph of the adjusted survivor function, evaluated at the means of the covariates, displayed in Output 5.23. The PLOTS option only works with ODS graphics, which is why the PROC PHREG step is preceded and followed by ODS statements. The “Reference Setting” in the graph title refers to the mean values of the covariates. However, if the MODEL statement contains any CLASS variables, the survivor function is evaluated at the reference levels of those variables rather than at their means. In a moment, we will see how to evaluate and graph the survivor function at other specified covariate values.
