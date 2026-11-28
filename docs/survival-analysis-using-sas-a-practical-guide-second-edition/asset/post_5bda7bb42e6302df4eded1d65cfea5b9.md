
## Output 5.11 Results for Transplant Data with a Time-Dependent Covariate

| Parameter | DF | Parameter Estimate | Standard Error | Chi-Square | Pr > ChiSq | Hazard Ratio |
|---|---|---|---|---|---|---|
| plant | 1 | 0.01610 | 0.30859 | 0.0027 | 0.9584 | 1.016 |
| surg | 1 | -0.77332 | 0.35967 | 4.6229 | 0.0315 | 0.461 |
| ageaccpt | 1 | 0.03054 | 0.01389 | 4.8312 | 0.0279 | 1.031 |

Now let's redo the analysis using the counting process method. To do this, we must construct a data set with multiple records per person, one record for each period of time during which all the covariates remain constant. For persons who did not receive transplants, only one record is needed. Persons who received transplants need two records: one for the interval of time between acceptance and transplantation (with PLANT=0) and a second record for the interval between transplantation and either death or censoring (PLANT=1). The first interval is coded as censored. The second interval may be either censored or uncensored, depending on whether the person died during the observation period. Time-invariant variables are replicated for the two records. For each record, we also need two time variables, one for the start of the interval and one for the end of the interval. Both time variables are measured in days since acceptance into the study.

Here is the DATA step needed to produce the required data set:

```
DATA stanlong;
SET stan;
plant=0;
start=0;
IF trans=0 THEN DO;
dead2=dead;
stop=surv1;
IF stop=0 THEN stop=.1;
OUTPUT;
END;
ELSE DO;
stop=wait;
IF stop=0 THEN stop=.1;
dead2=0;
OUTPUT;
plant=1;
start=wait;
IF stop=1 THEN start=.1;
stop=surv1;
dead2=dead;
OUTPUT;
END;
RUN;
```

Clearly this is a lot more programming than was required for the programming statements method. Here is a brief explanation. The first two assignment statements initialize the time-dependent covariate (PLANT) and the starting time at 0. The IF-DO statement begins a block of definitions for those who did not receive transplants. A new censoring indicator, DEAD2, is specified to have the same value as the old indicator DEAD, and the stop time is set to be the same as the original time variable SURV1. The OUTPUT statement writes the record to the new data set. By default, all other variables in the original data set are included in this record.

A peculiarity of this data set is that there were two individuals who died on their day of acceptance into the study, so both their start time and their stop time would be 0. Unfortunately, the counting process syntax deletes records that have the same start and stop time. That's why there is an IF statement that changes a stop time of 0 to .1.

The ELSE DO statement begins a block of variable definitions for those who received transplants. First, a record is created for the interval from acceptance to transplant. The stop time is set to be the waiting time to transplant. Again, because there was one person who was transplanted on the day of acceptance, it is necessary to change the stop time from 0 to .1. The censoring indicator DEAD2 is set to 0 since this interval did not end in a death. And the OUTPUT statement writes the record to the new data set.

Next, a record is created for the interval from transplant to death or censoring. PLANT is now set to 1. The START time is set to the time of transplant (WAIT). The STOP time is reset to the original death or censoring time, and the censoring indicator is reset to its original values. For the one person transplanted on the day of acceptance, the IF statement aligns the start time of the second interval with the stop time of the first interval.

The new data set has 172 records, one each for the 34 people who did not receive transplants and two records for each of the 69 people who did receive transplants. Output 5.12 displays the last 15 records in the new data set, representing eight people. All but one (record 164) had a transplant and, therefore, the rest have two records. Only one person died (record 163).

## Output 5.12 Last 15 Records for Counting Process Data Set

| Obs | start | stop | dead2 | plant | surg | ageaccpt |
|---|---|---|---|---|---|---|
| 158 | 0.0 | 35.0 | 0 | 0 | 1 | 36.6543 |
| 159 | 35.0 | 1141.0 | 0 | 1 | 1 | 36.6543 |
| 160 | 0.0 | 57.0 | 0 | 0 | 1 | 45.3032 |
| 161 | 57.0 | 1321.0 | 0 | 1 | 1 | 45.3032 |
| 162 | 0.0 | 36.0 | 0 | 0 | 0 | 54.0123 |
| 163 | 36.0 | 1386.0 | 1 | 1 | 0 | 54.0123 |
| 164 | 0.0 | 1400.0 | 0 | 0 | 0 | 30.5352 |
| 165 | 0.0 | 40.0 | 0 | 0 | 1 | 48.4819 |
| 166 | 40.0 | 1407.0 | 0 | 1 | 1 | 48.4819 |
| 167 | 0.0 | 22.0 | 0 | 0 | 0 | 40.5530 |
| 168 | 22.0 | 1571.0 | 0 | 1 | 0 | 40.5530 |
| 169 | 0.0 | 50.0 | 0 | 0 | 0 | 48.9035 |
| 170 | 50.0 | 1586.0 | 0 | 1 | 0 | 48.9035 |
| 171 | 0.0 | 24.0 | 0 | 0 | 0 | 33.2238 |
| 172 | 24.0 | 1799.0 | 0 | 1 | 0 | 33.2238 |

To estimate the model, we use the counting process syntax,
specifying both the starting time and the stopping time for each record:

```
PROC PHREG DATA=stanlong;
MODEL (start,stop)*dead2(0)=plant surg ageaccpt /TIES=EFRON;
RUN;
```

Results are identical to those in Output 5.11.

Although this syntax is similar to the PROC LIFEREG syntax for
interval-censored data, the intent is completely different. In the PROC
LIFEREG syntax, the event is known to occur sometime within the
specified interval. In the counting process syntax, on the other hand,
(START, STOP) represents an interval of time during which the individual
was continuously at risk of the event, and events can only occur at the end
of the interval.

## Construction of the Partial Likelihood with Time-Dependent Covariates

With time-dependent covariates, the partial likelihood function has
the same form that we saw previously in equation (5.4) and equation
(5.10). The only thing that changes is that the covariates are now indexed
by time. Consider, for example, the 12 selected cases from the Stanford
Heart Transplant Data that are shown in Output 5.13. These are all the
cases that had death or censoring times between 16 and 38 days, inclusive.

## Output 5.13 Selected Cases from the Stanford Heart Transplant Data

| OBS | SURV1 | DEAD | WAIT |
|---|---|---|---|
| 19 | 16 | 1 | 4 |
| 20 | 17 | 1 | . |
| 21 | 20 | 1 | . |
| 22 | 20 | 1 | . |
| 23 | 27 | 1 | 17 |
| 24 | 29 | 1 | 4 |
| 25 | 30 | 0 | . |
| 26 | 31 | 1 | . |
| 27 | 34 | 1 | . |
| 28 | 35 | 1 | . |
| 29 | 36 | 1 | . |
| 30 | 38 | 1 | 35 |

On day 16, one death occurred (to case 19). Because 18 people had already died or been censored by day 16, there were 103–18 = 85 people left in the risk set on that day. Let's suppose that we have a single covariate, the time-dependent version of transplant status. The partial likelihood for day 16 is therefore

\(\frac{e^{\beta x_{16}(16)}}{e^{\beta x_{16}(16)} + e^{\beta x_{19}(16)} + e^{\beta x_{20}(16)} + ... + e^{\beta x_{116}(16)}}\)

To calculate this quantity, PROC PHREG must compute the value of x on day 16 for each of the 85 people at risk. For cases 19 and 24, a transplant occurred on day 4. Since this was before day 16, we have x19(16) = 1 and x24(16) = 1. Waiting time is missing for cases 20–22 and cases 25–29, indicating that they never received a transplant. Therefore, x20(16) = x21(16) = x22(16) = x25(16) = x26(16) = x27(16) = x28(16) = x29(16) = 0. Case 23 had a transplant on day 17, so on day 16, the patient was still without a transplant and x23(16) = 0. Similarly, we have x30(16) = 0 because case 30 didn't get a transplant until day 35.

For the programming statements method, the calculation of the appropriate x values is accomplished by the IF statement shown earlier in the heart transplant example. At each unique event time, PROC PHREG calculates a term in the partial likelihood function (like the one above) by applying the IF statement to all the cases in the risk set at that time. Again, the value of SURV1 in the IF statement is the event time that PROC PHREG is currently operating on, not the survival time for each individual at risk.

For the counting process method, to compute the partial likelihood for a death occurring on day 16, PHREG simply searches through all the records in the data set to find those with START and STOP times that bracket day 16. Note that the intervals defined by those times are open on the left and closed on the right. That means that, if the START time is 16
