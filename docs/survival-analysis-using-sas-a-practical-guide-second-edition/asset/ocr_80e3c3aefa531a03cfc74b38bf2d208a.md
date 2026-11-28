nature or structure of the dependence. On the other hand, there is no correction for biases in the coefficients that arise from unobserved heterogeneity.

Here's a PROC PHREG program for the job duration data that includes this option:

```
PROC PHREG DATA=jobmult COVSANDWICH(AGGREGATE);
MODEL duration*event(0)=prestige logsal ed seq;
ID id;
RUN;
```

The option COVSANDWICH can be abbreviated to COVS. To correct for dependence, it's necessary to include both the AGGREGATE option and an ID statement that gives the name of the variable containing the ID number that has the same value for all observations in the same cluster (a person, in this example).

In Output 8.5, we see that the coefficients (and hazard ratios) are identical to what we got in Output 8.3 without the COVSANDWICH option. What has changed are the standard errors, chi-squares, and p-values. We also see a new column, “StdErr Ratio,” that gives the ratio of the new, robust standard errors to the original standard errors. Three of the four standard errors are larger with the robust correction, which is what you typically find when you correct for dependence among repeated observations. However, the standard error for PRESTIGE is a little smaller. It's also common to find the greatest increase in the standard errors for those variables, like ED, that do not change over time.

Another change in the output is that there are now two versions of the score chi-square and the Wald chi-square for testing the null hypothesis that all the coefficients are 0. The model-based versions are what you get when you don't use the COVSANDWICH option. The sandwich chi-squares correct for dependence and will usually be smaller than the model-based chi-squares. In this example, the score statistic gets a much larger correction than the Wald statistic, although it's not obvious why this should be so.