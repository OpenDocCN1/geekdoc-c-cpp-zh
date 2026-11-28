# Output 3.14 Hazard Estimates for Recidivism Data

![](bbox=[0.21, 0.18, 0.81, 0.53])

We can fix this by explicitly setting the last interval to end at 53. (If we set it at 52, the interval will not include arrests that occurred in week 52 because the interval is open on the right). At the same time, it is better to recode the censored times from 52 to 53 because they are not censored within the interval but rather at the end. Recoding effectively credits the full interval (rather than only half) as exposure time for the censored cases.

Here's the revised code:

```
DATA newrecid;
   SET recid;
   IF arrest=0 THEN week=53;
PROC LIFETEST DATA=newrecid METHOD=LIFE PLOTS=(S,H)
   INTERVALS=10 20 30 40 50 53;
   TIME week*arrest(0);
RUN;
```

The resulting hazard estimates and plot in Output 3.15 show only a slight tendency for the hazard to decline in the last interval.