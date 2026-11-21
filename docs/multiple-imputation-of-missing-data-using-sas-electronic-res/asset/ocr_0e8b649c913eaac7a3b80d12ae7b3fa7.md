pertains to the multiple imputation variance of the estimated means for the PRICE and SQFEET variables for which missing values have now been imputed.

The Parameter Estimates output also pertains to the estimates of the mean of PRICE and SQFEET and includes the combined MI standard error and MI 95% confidence limits for each student. The MI degrees of freedom used to select the critical value of the Student t distribution for constructing the 95% CI for the mean of SQFEET is 21.741. As described in Section 2.5.3, PROC MI uses a special formula derived by Barnard and Rubin (1999) to estimate the degrees of freedom for the construction of the MI confidence interval for the true mean value of SQFEET and PRICE.

We next examine the output data set (by repetition) means for PRICE and SQFEET as an informal check of the imputation results. The five imputed data sets are contained in the **out_imputed** data set and are identified by the _IMPUTATION_ variable with values 1–5. We expect the five means to be similar but not exactly the same given the variability of the MI process.

```
proc means data=out_imputed mean;
class _imputation_;
var price sqfeet;
run;
```

# **Output 3.15: Means Analysis of Price by Imputation**