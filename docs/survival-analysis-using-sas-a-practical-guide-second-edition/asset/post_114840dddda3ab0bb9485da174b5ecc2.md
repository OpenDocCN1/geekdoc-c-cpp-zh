
correlated with any of the covariates, the random-effects approach produces more efficient estimates (that is, with smaller standard errors). This differential efficiency is especially great when the average number of events per individual is less than two. The reason is that the FEPL method excludes two types of individuals from the partial likelihood function:

- those with no events (that is, those with only a single censored spell)
- those with one uncensored spell and one censored spell, if the censored spell is shorter than the uncensored spell.

One circumstance in which the unobservable characteristics of individuals are not correlated with their measured characteristics is a randomized experiment. But with nonexperimental data, it’s much safer to assume that they are correlated.

In sum, the FEPL method is the preferred technique for repeated events whenever

- the data do not come from a randomized experiment
- interest is centered on covariates that vary across intervals for each individual
- most individuals have at least two events
- there is a reasonable presumption that the process generating events is invariant over time.

If the data are produced by a randomized experiment or if the main interest is in covariates that are constant for each individual, a random-effects method is preferable.

## Specifying a Common Origin for All Events

Another issue that arises in the analysis of repeated events is whether the hazard varies as a function of time since the last event or as a function of time since the process began. All the analyses so far have made the former assumption, that the clock is reset to 0 whenever an event occurs. But in many applications, it is reasonable to argue that the hazard depends on the time since the individual first became at risk, regardless of how many intervening events have occurred. For example, the hazard for a job change may depend on the time in the labor force rather than the time in the current job.

PROC PHREG makes it easy to specify models in which the hazard depends on a single origin for all of an individual’s events. As before, we create a separate record for each interval for each individual. But instead of a single variable containing the length of the interval, the record must contain a starting time (measured from the common origin) and a stopping time (also measured from the origin). Output 8.9 shows what the records look like for the job duration data set (omitting the covariates). Here is the program that produced this data set and output:

```
DATA strtstop;
SET jobmult;
RETAIN start;
IF seq=1 THEN stop=0;
start=stop;
stop=duration+stop;
PROC PRINT;
VAR id event seq start stop;
RUN;
```

### Output 8.9 First 20 Cases for Job Duration Data with Start and Stop Times

| OBS | ID | EVENT | SEQ | START | STOP |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 0.0000 | 2.3575 |
| 2 | 1 | 1 | 2 | 2.3575 | 6.9029 |
| 3 | 1 | 1 | 3 | 6.9029 | 7.9893 |
| 4 | 1 | 1 | 4 | 7.57893 | 11.5786 |
| 5 | 1 | 1 | 5 | 11.5786 | 16.4262 |
| 6 | 1 | 0 | 6 | 16.4262 | 20.2400 |
| 7 | 2 | 0 | 1 | 0.0000 | 20.0000 |
| 8 | 3 | 1 | 1 | 0.0000 | 7.3753 |
| 9 | 3 | 1 | 2 | 7.3753 | 18.6385 |
| 10 | 3 | 0 | 3 | 18.6385 | 20.0000 |
| 11 | 4 | 1 | 1 | 0.0000 | 1.1436 |
| 12 | 4 | 1 | 2 | 1.1436 | 1.9315 |
| 13 | 4 | 1 | 3 | 1.9315 | 2.9752 |
| 14 | 4 | 1 | 4 | 2.9752 | 3.2098 |
| 15 | 4 | 1 | 5 | 3.2098 | 4.0081 |
| 16 | 4 | 1 | 6 | 4.0081 | 5.2249 |
| 17 | 4 | 1 | 7 | 5.2249 | 6.1409 |
| 18 | 4 | 1 | 8 | 6.1409 | 6.4583 |
| 19 | 4 | 1 | 9 | 6.4583 | 7.1156 |
| 20 | 4 | 1 | 10 | 7.1156 | 8.8192 |

The model is then specified by the following program:

```
PROC PHREG DATA=strtstop COVSANDWICH(AGGREGATE);
MODEL (start,stop)*event(0)=prestige logsal ed seq;
ID id;
RUN;
```

Notice that I have also used the COVSANDWICH option to adjust for possible dependence among the multiple events for each person. The results in Output 8.10 are quite similar to those in Output 8.5, which reset the origin for the hazard function at each job termination, although the coefficient magnitudes are somewhat smaller. These are essentially estimates of the counting process model proposed by Andersen and Gill (1982), although they did not correct the standard errors for dependence. If we stratified by SEQ rather than included it as a covariate, we would get estimates of the total time model described by Prentice and colleagues (1981).

### Output 8.10 PROC PHREG Estimates with a Common Origin for Pooled Job Durations

| Parameter DF | Parameter Estimate | Standard Error | StdErr Ratio | Chi-Square | Pr > ChiSq | Hazard Ratio |
|---|---|---|---|---|---|---|
| prestige 1 | -0.05223 | 0.00382 | 0.671 | 187.0645 | <.0001 | 0.949 |
| logsal 1 | -0.37332 | 0.08465 | 0.710 | 19.4493 | <.0001 | 0.688 |
| ed 1 | 0.12815 | 0.03439 | 1.170 | 13.8827 | 0.0002 | 1.137 |
| seq 1 | 0.17951 | 0.02104 | 0.709 | 72.7975 | <.0001 | 1.197 |

An alternative approach is to use the stop times for each observational record but not the start times. If this is done, however, it is essential that one also stratify on the sequence number, as in the marginal model of Wei and colleagues (1989). Otherwise, the same individual could appear more than once in the same risk set. For example, we can use

```
PROC PHREG DATA=strtstop COVSANDWICH(AGGREGATE);
MODEL stop*event(0)=prestige logsal ed;
ID id;
STRATA seq;
RUN;
```

This approach produces the results in Output 8.11, which are quite similar to those in Output 8.10.

### Output 8.11 PROC PHREG with Common Origin and No Adjustment of Start Times

| Parameter DF | Parameter Estimate | Standard Error | StdErr Ratio | Chi-Square | Pr > ChiSq | Hazard Ratio |
|---|---|---|---|---|---|---|
| prestige 1 | -0.06167 | 0.00628 | 0.987 | 96.5662 | <.0001 | 0.940 |
| logsal 1 | -0.52963 | 0.13594 | 1.123 | 15.1788 | <.0001 | 0.589 |
| ed 1 | 0.13875 | 0.04859 | 1.567 | 8.1543 | 0.0043 | 1.149 |

One disadvantage of specifying a single time origin for all events is that you cannot then do fixed-effects partial likelihood. That is because each individual is treated as a separate stratum in FEPL. For each of those strata, a common time origin implies that there is only one observation in the risk set at any given point in time, so the partial likelihood becomes degenerate. Furthermore, although it's theoretically possible to fit a random-effects model with a common time origin, I am not aware of any software that will do this.

## Repeated Events for Discrete-Time Maximum Likelihood

In Chapter 7, we saw how to use PROC LOGISTIC to estimate models for discrete-time survival data using the method of maximum likelihood. These methods can easily be extended to handle repeated events. In fact, there are even more methods available for discrete-time maximum likelihood, and some of those methods are simpler to implement than the ones that we have already discussed in this chapter.

Before discussing the analytic methods, we must first consider the construction of the data set. In Chapter 7, for non-repeated events, the data set consisted of one record for each unit of time that each individual was observed, up to and including the time unit in which an event occurred. But once an event occurred, no more observational records were created. When events are repeatable, however, you don't stop with the first event occurrence. An observational record is created for each time unit that the individual is observed, regardless of how many events occur before or after.

Once the data set is created, you can simply do a binary regression using PROC LOGISTIC, either with the default logit link (for truly discrete time) or the complementary log-log link (for grouped continuous-time data). Unlike in Chapter 7, however, methods are needed to correct for dependence among the repeated observations. These methods are discussed in detail in Chapter 3 of my book Fixed Effects Regression Methods for Longitudinal Data Using SAS (SAS Institute, 2005).

Here is an example of how to do it for the job duration data. In the following DATA step, I first convert the DURATION variable into discrete years by using the CEIL function (which rounds up to the next higher integer). Then, using a DO loop, I produce a set of multiple records for each person, for a total of 2,072 person years:

```
DATA deceased;
SET jobmult;
durdis=CEIL(duration);
DO time=1 TO durdis;
term=0;
IF time=durdis THEN term=event;
```
