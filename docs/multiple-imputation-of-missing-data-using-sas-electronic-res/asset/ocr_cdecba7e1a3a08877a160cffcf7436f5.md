```
proc mi data=c8_ex1 out=outc8ex1 seed=2012 nimpute=5
round=.01
min= 109
max= 6100;
var Batting_average On_base_percentage HomeRuns
Runs_batted_in Walks Strike_Outs Stolen_bases Errors
arbitration_salary;
run;

data outc8ex1_1;
set outc8ex1;
if errors >= 0 and errors <=8 then errors_cat=2;
else if 9 <= errors then errors_cat=1;
run;
```

# 8.3.1 PROC GLM Output Data Set for Use in PROC MIANALYZE

Example 8.3.1 inputs the outc8ex1_1 data set generated above by PROC MI and performs a linear regression analysis using PROC GLM. This analysis estimates the linear regression of a player’s salary (SALARY) on the on-base percentage (ON_BASE_PERCENTAGE), number of home runs (HOMERUNS), number of errors made (ERRORS_CAT), and if the player participated in arbitration (ARBITRATION). ERRORS_CAT is declared as classification in the CLASS statement. Note that the SOLUTIONS option must be included on the MODEL statement in PROC GLM to obtain fixed effects regression parameter estimates that are based on a reference category approach for the ERRORS_CAT variable used in the CLASS statement. By default, when PROC GLM outputs the parameter estimates, the highest number category, ERRORS_CAT=2, will be the reference category.

The ODS OUTPUT statement creates a parameter estimates data set named glmmest. This data set contains the regression parameter estimates and standard errors that are the necessary inputs for use by PROC MIANALYZE in the MI “combining step,” or step 3 as we have referred to it in this book.

```
proc glm data=outc8ex1_1;
class errors_cat;
model salary = on_base_percentage homeruns errors_cat
```