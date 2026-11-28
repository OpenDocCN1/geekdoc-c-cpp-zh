where \(\alpha_j = \log \lambda_j\). Thus, the intercept in the log-hazard equation is allowed to vary in an unrestricted fashion from one interval to another. The choice of intervals is arbitrary, however, leading to some arbitrariness in the estimates.

The procedure for estimating this model is best explained by way of example. For the recidivism data, let's break up the 52-week observation period into four quarters of 13 weeks each and assume that the hazard is constant within each quarter. We then create a new data set with possibly multiple records for each person. One record is created for each quarter during which an individual was at risk of the first arrest. Four records are created for persons who were arrested in the fourth quarter or who were not arrested at all. Three records are created for those arrested in the third quarter, two records are created for those arrested in the second quarter, and one record is created for those arrested in the first quarter. This yields a total of 1,573 person-quarters for the 432 ex-convicts.

Each record is treated as a distinct observation, with the time reset to 0 at the beginning of the quarter. If an arrest occurred in the quarter, a censoring variable for that person-quarter is set to 1; otherwise, it is set to 0. If no arrest occurred in the quarter, a time variable is assigned the full 13 weeks. If an arrest occurred, the time variable is coded as the length of time from the start of the quarter until the arrest.

For the recidivism data, all censoring is at the end of the fourth quarter. Had there been any censoring within quarters, the time variable would be coded as the length of time from the beginning of the quarter until censoring occurred. The fixed covariates are simply replicated for each quarter. If there were any time-dependent covariates, their values at the beginning of each quarter could be assigned to the records for that quarter.

Here's a DATA step for creating such a data set:

```
DATA quarter;
SET recid;
quarter=CEIL(week/13);
DO j=1 TO quarter;
   time=13;
   event=0;
   IF j=quarter AND arrest=1 THEN DO;
      event=1;
      time=week-13*(quarter-1);
   END;
END;
OUTPUT;
END;
RUN;
```