estimate for SQFEET=36.11, repetition 2=24.13, repetition 3=53.61, repetition 4=52.71, and repetition 5=33.01. The other estimates (BEDRM) show similar fluctuations across the M=5 repetitions. The additional rows contain the covariance matrix information for the regression parameter estimates (in this example a 3 x 3 matrix), identified by _TYPE_=COV for the five MI repetitions. The covariance information will ultimately be used in PROC MIANALYZE for estimation of the variances.

The third and final step in our analysis plan is to use PROC MIANALYZE to combine these five sets of regression estimates to produce final MI estimates of the regression model parameters, their standard errors, and 95% CIs for the true parameter values. For this step, the out_est data set from the PROC REG analysis of the MI repetition data sets (second step) is used as input to PROC MIANALYZE.

The following code illustrates use of PROC MIANALYZE to combine the MI repetition estimates to produce the final MI estimates, standard errors, and CIs for the regression model parameters. Use of the MODELEFFECTS statement, including the intercept followed by the model predictors, declares the effects used in the model. The EST (estimate) type of data set (here named out_est) includes both the needed parameter estimates (_TYPE_=PARMS) and the covariance matrices for the regression parameters (_TYPE_=COV) required by PROC MIANALYZE to complete the MI analysis for this linear regression model. In this example, we use an estimate type of output data set for use in PROC MIANALYZE, but many other types of data sets are also appropriate as input to PROC MIANALYZE. There are numerous examples of this process in action in Chapters 4 through 7 as well as in Chapter 8, which provides more detail on this particular issue.

```
proc mianalyze data=out_est;
modeleffects intercept sqfeet bedrm;
run;
```

# Output 3.17: Variance Information and Parameter Estimates from PROC MIANALYZE