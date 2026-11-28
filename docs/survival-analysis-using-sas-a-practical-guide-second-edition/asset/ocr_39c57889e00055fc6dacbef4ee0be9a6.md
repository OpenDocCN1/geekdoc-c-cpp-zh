The covariates describing the biochemists' graduate and undergraduate institutions are constant over time, but article counts, citation counts, and employer prestige all vary with time. The citation counts, taken from Science Citation Index (Institute for Scientific Information), are sometimes interpreted as a measure of the quality of a scientist's published work, but it may be more appropriate to regard them as a measure of the impact on the work of other scientists. The first and most complicated step is to convert the file of 301 persons into a file of person-years. The following DATA step accomplishes that task:

```
DATA rankyrs;
INFILE 'c:rank.dat';
INPUT dur event undergrad phdmed phdprest arti-art10
      cit1-cit10 prest1 prest2 jobtime;
ARRAY arts(*) arti-art10;
ARRAY cits(*) cit1-cit10;
IF jobtime=. THEN jobtime=11;
DO year=1 TO dur;
   IF year=dur THEN promo=event;
   ELSE promo=0;
   IF GE jobtime THEN prestige=prest2;
   ELSE prestige=prest1;
   articles=arts(year);
   citation=cits(year);
   OUTPUT;
END;
RUN;
```

This DATA step has the same basic structure as the one for the job duration data. The DO loop creates and outputs a record for each person-year, for a total of 1,741 person-years. Within the DO loop, the dependent variable (PROMO) is assigned a value of 1 if a promotion occurred in that person-year; otherwise, PROMO has a value of 0.

What's new is that the multiple values of each time-dependent covariate must be read into a single variable for each of the person-years. For the article and citation variables, which change every year, we create arrays that enable us to refer to, say, articles in year 3 as ARTS(3). For the two job prestige variables, we must test to see whether the current year (in the DO loop) is greater than or equal to the year in which a change occurred. If it is, we assign the later value to the variable PRESTIGE; otherwise, PRESTIGE is assigned the earlier value. Note that for this to work, we recode the JOBTIME variable so that missing values (for people who didn't have a second employer) are recoded as 11. That way the DO