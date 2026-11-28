The censoring that occurred because the study ended is, in fact, random censoring because the leaders began their spells in power at varying points in time. It's possible that those who entered power later had higher or lower risks of exit than those who entered earlier. Nonetheless, we can control for this kind of random censoring by including the START time as a covariate, which we did in Output 6.12. We can't do anything like that for deaths, however, so our sensitivity analysis will focus on the 27 cases that have a value of 2 for the LOST variable.

The first reanalysis assumes that if the 27 people had not died in a particular year, they would have *immediately* been removed from power by constitutional or nonconstitutional means. We can accomplish this reanalysis by removing the value 2 from the list of censored values in the MODEL statement, thereby treating it as if it were a 1 or a 3:

```
PROC PHREG DATA=leaders;
MODEL years*lost(0)=manner age start military conflict
    loginc literacy / TIES=EXACT;
STRATA region;
RUN;
```

The second reanalysis assumes that if those 27 leaders had not died of natural causes, they would have remained in power at least as long as anyone else in the sample. We still treat them as censored, but we change their censoring time to the largest event time in the sample, which, in this case, is 24 years. Because we're doing a partial likelihood analysis, we could change it to any number greater than or equal to 24, and the result would be the same. If we were using PROC LIFEREG, which uses the exact times of all observations, we might want to change the censoring time to the longest observed time, either censored or uncensored. The longest censored time in this sample is 27 years.

Here's the SAS code for changing the censoring times to 24 and then running the model:

```
DATA leaders2;
SET leaders;
IF lost=2 THEN years=24;
PROC PHREG DATA=leaders2;
MODEL years*lost(0,2)=manner age start military conflict
    loginc literacy / TIES=EXACT;
STRATA region;
RUN;
```

Compare the results for these two models, shown in Output 8.14, with those in Output 6.12. For each covariate, the two new estimates