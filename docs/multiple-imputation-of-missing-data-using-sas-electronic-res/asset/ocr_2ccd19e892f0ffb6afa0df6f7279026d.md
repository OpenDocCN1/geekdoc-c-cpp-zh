SURVEYMEANS statement. These coefficients are used to correctly adjust the JRR variance estimates for the count of “delete one” replicates created for each design stratum. For example, the NHANES 2009–2010 data set has 2 or 3 clusters per stratum and use of the coefficients ensures that the variances are not overestimated as JRR variance estimation (VARMETHOD=JK) will default to a value of 1.0 for the JRR coefficients if replicate weights are provided without the JKCOEFS option in the REPWEIGHTS statement.

The following syntax creates a data set called repwt_c5_ex2 which contains all of the variables already present in the data set along with replicate weights named REPWT_1-REPWT_31. These weights represent the stratification and clustering of the NHANES data and are designed for use with the jackknife repeated replication method for variance estimation. By default, the SURVEYMEANS procedure without a VAR statement will perform a means analysis for each numeric variable in the data set along with creation of the replicate weights (results not shown here). Because we are primarily using the procedure to generate replicate weights for later use, we are not interested in the estimated means of any particular variables. As a check, we use PROC MEANS to examine the results from a means analysis of the 31 replicate weights. We also include a printout of the JK coefficients and then use the values directly in later analyses.

```
proc surveymeans data=c5_ex2 varmethod=jk
(outweights=repwt_c5_ex2
outjkcoefs=repwt_coef_c5_ex2);
strata sdmvstra; cluster sdmvpsu; weight wtmec2yr;
var ridageyr;
run;

proc means data=repwt_c5_ex2;
var repwt_1-repwt_31;
run;

proc print data=repwt_coef_c5_ex2;
run;
```

# Output 5.8: Distributions of Jackknife Replicate Weights and Listing of Jackknife Coefficients