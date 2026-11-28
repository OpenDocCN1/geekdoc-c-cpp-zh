simulated job durations, measured from the year of entry into the job until the year that the employee quit. Durations after the fifth year are censored. We know only the year in which the employee quit, so the survival times have values of 1, 2, 3, 4, or 5. These values are contained in a variable called DUR, while the variable EVENT is coded 1 if the employee quit; otherwise, it is coded 0. Covariates are ED (years of education), PRESTIGE (a measure of the prestige of the occupation), and SALARY in the first year of the job. None of these covariates are time-dependent.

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

Observations 1 is for a person who quit in the first year of the job. Observations 2 through 5 correspond to a person who quit in the fourth year. QUIT is coded 0 for the first three years and 1 for the fourth. Observations 6 through 10 correspond to a person who still held the job at the end of the fifth year.