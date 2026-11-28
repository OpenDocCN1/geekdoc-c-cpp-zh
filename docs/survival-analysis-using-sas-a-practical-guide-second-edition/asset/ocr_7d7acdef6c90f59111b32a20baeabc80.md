authorities hold that if this hypothesis is not rejected, then there is no point in examining individual coefficients for statistical significance.) To calculate this statistic, we need only to fit a null model that includes no covariates. For a Weibull model, we can accomplish that with the following statement:

```
MODEL week*arrest(0) = / D=WEIBULL ;
```

For the recidivism data, this produces a log-likelihood of -338.59. By contrast, the Weibull model with seven covariates displayed in Output 4.3 has a log-likelihood of -321.85. Taking twice the positive difference between these two values yields a chi-square value of 33.48. With seven degrees of freedom (the number of covariates excluded from the null model), the p-value is less than .001. So we reject the null hypothesis and conclude that at least one of the coefficients is nonzero.

You can also test the same hypothesis with a Wald statistic, but that involves the following steps:

+   1. request that the parameter estimates and their covariance matrix be written to a SAS data set
+   2. read that data set into PROC IML, the SAS matrix algebra procedure
+   3. use PROC IML to perform the necessary matrix calculations.

(These calculations include inverting the appropriate submatrix of the covariance matrix and premultiplying and postmultiplying that matrix by a vector containing appropriate linear combinations of the coefficients.) That's clearly a much more involved procedure.

Wald statistics for testing the equality of any two coefficients are simple to calculate. The method is particularly useful for doing post-hoc comparisons of the coefficients of CLASS variables. Earlier we used a CLASS statement to include a three-category education variable in the model. As shown in Output 4.6, there is one chi-square test comparing category 3 with category 5 and another chi-square test comparing category 4 with category 5. But there is no test reported for comparing category 3 with category 4. The appropriate null hypothesis is that \(\beta_3 = \beta_4\), where the subscripts refer to the values of categories. A Wald chi-square for testing this hypothesis can be computed by

```
\(\frac{(\hat{\beta}_3 - \hat{\beta}_4)^2}{Var(\hat{\beta}_3) + Var(\hat{\beta}_4) - 2Cov(\hat{\beta}_3, \hat{\beta}_4)}\) (4.5)
```

Estimates of the variances and covariances in the denominator are easily obtained from the covariance matrix that was requested in the MODEL statement. Output 4.7 shows a portion of the printed matrix.