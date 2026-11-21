Of note is the use of indicator variables in the imputation model in MI steps 2 and 3. This direct parameterization of the gender and race/ethnicity variables using indicator variables created in a DATA step simplifies the post-estimation processing required to input the results of this analysis to PROC MIANALYZE.

In the next block of code we use the ten repetition data sets output by PROC MI and analyze each separately using PROC SURVEYREG with the VARMETHOD=JK option. Use of the REPWEIGHTS statement with the JRR replicate weights and the JK coefficients option plus the full sample weight (WTMEC2YR) account for the complex sample design features. The analysis focuses on total cholesterol regressed on systolic blood pressure, an indicator of being Mexican-American (reference group is all other race/ethnicities) and male (reference group is female), among the subpopulation of adults age 25–35. The DOMAIN statement is used for our subpopulation of interest along with the BY statement for analysis of each MI repetition data set. The ODS OUTPUT statement outputs a data set containing parameter estimates and standard errors (c5ex3imp_regparms).

```
proc surveyreg data=c5ex3_imp varmethod=jk;
repweights repwt_1-repwt_31 / jkcoefs=.5 .5 .5 .5 .5
.5 .5 .5 .5 .5 .5 .5 .5 .5 .5 .66667 .66667 .66667 .5 .5
.5 .5 .5 .5 ;
weight wtmec2yr;
by _imputation;
domain age25_35;
model lbxtc = bpxsyl mexam male / solution;
ods output parameterestimates=c5ex3imp_regparms;
run;
```

```
data c5ex3imp_regparms 1;
set c5ex3imp_regparms;
where domain eq 'Age 25-35=1';
run;
```

```
proc print;
run;
```

# Output 5.21: Listing of Output Parameter Data Set from PROC