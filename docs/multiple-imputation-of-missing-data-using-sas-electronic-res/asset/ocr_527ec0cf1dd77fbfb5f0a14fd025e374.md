and _IMPUTATION_ and use PROC MIANALYZE to process c6_ex1outfreqs_se and produce MI estimated percentages and standard errors for each level of the myocardial infarction and self-rated health variables. We choose to use ODS OUTPUT to save a data set of parameter estimates, outmi_c6_ex1, and produce a compact listing of the estimated percentages and standard errors with PROC PRINT. This approach is illustrated here only as a way to save space in the output listings. The standard output produced directly from PROC MIANALYZE would also suffice.

```
proc sort data=c6_exloutfreqs_se;
by infarc self_health _imputation_ ;
run ;

proc mianalyze data=c6_exloutfreqs_se;
ods output parameterestimates=outmi_c6_ex1;
by infarc self_health;
modeleffects percent;
stderr stderr;
run;

proc print noobs data=outmi_c6_ex1;
var infarc self_health estimate stderr;
run;
```

# Output 6.5: Estimated Category Percentages for Myocardial Infarction and Self-Rated Health