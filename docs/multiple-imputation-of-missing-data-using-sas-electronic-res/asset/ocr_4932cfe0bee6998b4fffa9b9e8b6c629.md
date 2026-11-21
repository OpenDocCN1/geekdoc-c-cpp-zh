# Output 5.12: Listing of the Output Domain Data Set from PROC SURVEYMEANS

| _Imputation_ | age20p | RIAGENDR | VarName | VarLabel | Mean | StdErr |
|---|---|---|---|---|---|---|
| 1 | 0 | 1 | BPXPLS | 60 sec. pulse (30 sec. pulse * 2): | 74.996521 | 0.408191 |
| 1 | 0 | 1 | bpdxr1_1 | Diastolic Blood Pressure with Zero Set to Missing | 57.560387 | 0.935145 |
| 1 | 0 | 2 | BPXPLS | 60 sec. pulse (30 sec. pulse * 2): | 80.920681 | 0.473906 |
| 1 | 0 | 2 | bpdxr1_1 | Diastolic Blood Pressure with Zero Set to Missing | 58.109117 | 0.643203 |
| 1 | 1 | 1 | BPXPLS | 60 sec. pulse (30 sec. pulse * 2): | 70.607455 | 0.306198 |
| 1 | 1 | 1 | bpdxr1_1 | Diastolic Blood Pressure with Zero Set to Missing | 71.919643 | 0.433193 |
| 1 | 1 | 2 | BPXPLS | 60 sec. pulse (30 sec. pulse * 2): | 74.532855 | 0.377329 |
| 1 | 1 | 2 | bpdxr1_1 | Diastolic Blood Pressure with Zero Set to Missing | 68.819827 | 0.565795 |

Output 5.12 details the estimated male and female means of pulse rate and diastolic blood pressure by AGE20P, and _IMPUTATION_ (for the first MI repetition only). The standard errors of the estimated means for each age X gender domain produced by PROC SURVEYMEANS correctly account for the complex sample design. It is important to take note of the variable names in the output DOMAIN data set for later use in PROC MI ANALYZE.

Next, the MI data set is sorted by using the names derived from the output data set produced by the statement, ODS OUTPUT DOMAIN=c5ex2imp_reg_m. This sort is needed for PROC MI ANALYZE to correctly identify the estimated means and standard errors for each combination of the values of the VARNAME, AGE20P, RIAGENDR (gender), and _IMPUTATION_ variables.

```
proc sort data=c5ex2imp_reg_m;
by varname age20p riagendr _imputation_;
run;
```

To complete the MI process, PROC MI ANALYZE is used to combine the estimates saved in the newly sorted output data set from step 2. This step generates the final MI estimates, standard errors and confidence intervals for the estimates of the subpopulation means. The code below uses EDF=16 option to define the complete design-based degrees of freedom for the NHANES analysis. Again, this is approximated as 31 clusters–15 strata=16 “complete” degrees of freedom. We also use a BY statement to