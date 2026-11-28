
authorities hold that if this hypothesis is not rejected, then there is no point in examining individual coefficients for statistical significance. To calculate this statistic, we need only to fit a null model that includes no covariates. For a Weibull model, we can accomplish that with the following statement:

```
MODEL week*arrest(0) = / D=WEIBULL ;
```

For the recidivism data, this produces a log-likelihood of -338.59. By contrast, the Weibull model with seven covariates displayed in Output 4.3 has a log-likelihood of -321.85. Taking twice the positive difference between these two values yields a chi-square value of 33.48. With seven degrees of freedom (the number of covariates excluded from the null model), the p-value is less than .001. So we reject the null hypothesis and conclude that at least one of the coefficients is nonzero.

You can also test the same hypothesis with a Wald statistic, but that involves the following steps:

- 1. request that the parameter estimates and their covariance matrix be written to a SAS data set
- 2. read that data set into PROC IML, the SAS matrix algebra procedure
- 3. use PROC IML to perform the necessary matrix calculations.

(These calculations include inverting the appropriate submatrix of the covariance matrix and premultiplying and postmultiplying that matrix by a vector containing appropriate linear combinations of the coefficients.) That's clearly a much more involved procedure.

Wald statistics for testing the equality of any two coefficients are simple to calculate. The method is particularly useful for doing post-hoc comparisons of the coefficients of CLASS variables. Earlier we used a CLASS statement to include a three-category education variable in the model. As shown in Output 4.6, there is one chi-square test comparing category 3 with category 5 and another chi-square test comparing category 4 with category 5. But there is no test reported for comparing category 3 with category 4. The appropriate null hypothesis is that \(\beta_3 = \beta_4\), where the subscripts refer to the values of categories. A Wald chi-square for testing this hypothesis can be computed by

```
\(\frac{(\hat{\beta}_3 - \hat{\beta}_4)^2}{Var(\hat{\beta}_3) + Var(\hat{\beta}_4) - 2Cov(\hat{\beta}_3, \hat{\beta}_4)}\) (4.5)
```

Estimates of the variances and covariances in the denominator are easily obtained from the covariance matrix that was requested in the MODEL statement. Output 4.7 shows a portion of the printed matrix.

## Output 4.7 A Portion of the Covariance Matrix for a Model with a CLASS Variable

| | educ3 | educ4 | Scale |
|---|---|---|---|
| Intercept | -0.094637 | -0.090901 | 0.003377 |
| fin | -0.000920 | -0.001186 | 0.001338 |
| age | 0.000137 | 0.000285 | 0.000202 |
| race | 0.002250 | -0.003371 | -0.001341 |
| wexp | 0.002200 | -0.001100 | 0.000398 |
| mar | 0.000551 | 0.000826 | 0.001593 |
| paro | -0.000617 | 0.000704 | 0.000383 |
| prio | -0.000593 | -0.000131 | -0.000260 |
| educ3 | 0.095495 | 0.086663 | -0.002738 |
| educ4 | 0.086663 | 0.105149 | -0.001756 |

$Var(\hat{\beta}_3)$ is found to be .095495 at the intersection of educ3 with itself, and similarly $Var(\hat{\beta}_4)$ is .105149 at the intersection of educ4 with itself. The covariance is .086663 at the intersection of educ3 and educ4. Combining these numbers with the coefficient estimates in Output 4.7, we get

\(\frac{[5116 - (-3536)]^2}{.09549 + .1051 - 2(.08666)} = .9154.\)

With 1 degree of freedom, the chi-square value is far from the .05 critical value of 3.84. We conclude that there is no difference in the time to arrest between those with 9th grade or less and those with 10th or 11th grade education. This should not be surprising because the overall chi-square test is not significant, nor is the more extreme comparison of category 3 with category 5. Of course, another way to get this same test statistic is simply to re-run the model with category 4 as the omitted category rather than category 5 (which can be accomplished by recoding the variable so that category 4 has the highest value). The chi-square statistic for category 3 will then be equal to .9154.

When performing post-hoc comparisons like this, it is generally advisable to adjust the alpha level for multiple comparisons. The simplest approach is the well-known Bonferroni method: For k tests and an overall Type I error rate of \(\alpha\), each test uses \(\alpha/k\) as the criterion value.

We can also test the hypothesis that \(\beta_3=\beta_4\) with the likelihood ratio statistic. To do that, we must re-estimate the model while imposing the constraint that \(\beta_3=\beta_4\). We can do this by recoding the education variable so that levels 3 and 4 have the same value. For example, the DATA step can contain a statement like

```
IF educ = 3 THEN educ = 4;
```

When I estimated the model with this recoding, the log-likelihood was -317.97, compared with -317.50 with the original coding. Twice the positive difference is .94, which, again, is far from statistically significant.

## GOODNESS-OF-FIT TESTS WITH THE LIKELIHOOD-RATIO STATISTIC

As we have seen, the AFT model encompasses a number of submodels that differ in the assumed distribution for T, the time of the event. When we tried out those models on the recidivism data, we found that they produced generally similar coefficient estimates and p-values. A glaring exception is the log-normal model, which yields qualitatively different conclusions for some of the covariates. Clearly, we need some way of deciding between the log-normal and the other models. Even if all the models agree on the coefficient estimates, they still have markedly different implications for the shape of the hazard function. Again we may need methods for deciding which of these shapes is the best description of the true hazard function.

In the next section, we'll consider some graphical methods for comparing models. Here, we examine a simple and often decisive method based on the likelihood-ratio statistic. In general, likelihood-ratio statistics can be used to compare nested models. A model is said to be nested within another model if the first model is a special case of the second. More precisely, model A is nested within model B if A can be obtained by imposing restrictions on the parameters in B. For example, the exponential model is nested within the Weibull model. You get the exponential from the Weibull by forcing the scale parameter sigma equal to 1, and you get the exponential from the gamma by forcing both the shape and scale parameters equal to 1.

If model A is nested within model B, we can evaluate the fit of A by taking twice the positive difference in the log-likelihoods for the two models. Of course, to evaluate a model in this way, you need to find another model within which it is nested. As previously noted, the Weibull and log-normal models (but not the log-logistic) are both nested within the generalized gamma model, making it a simple matter to evaluate them with the likelihood-ratio test.

Here are the restrictions on the generalized gamma that are implied by its submodels:

- δ = 1 Weibull
- σ = 1, δ = 1 exponential
- δ = 0 log-normal

Remember that σ is the scale parameter and δ is the shape parameter. The likelihood-ratio test for each of these models is, in essence, a test for the null hypothesis that the particular restriction is true. Hence, these tests should be viewed not as omnibus tests of the fit of a model but rather as tests of particular features of a model and its fit to the data.

Let's calculate the likelihood-ratio tests for the recidivism data. The log-likelihoods for the models fitted earlier in this chapter are

- -325.83 exponential
- -319.38 Weibull
- -322.69 log-normal
- -319.40 log-logistic
- -319.38 generalized gamma

Because these log-likelihoods are all negative (which will virtually always be the case), lower magnitudes correspond to better fits. Taking the differences between nested models and multiplying by 2 yields the following likelihood-ratio chi-square statistics:

- 12.90 exponential vs. Weibull
- 12.90 exponential vs. g. gamma
- .00 Weibull vs. g. gamma
- 6.62 log-normal vs. g. gamma

With the exception of the exponential model versus the generalized gamma model (which has 2 d.f.), all these tests have a single degree of freedom corresponding to the single restriction being tested.

The conclusions are clear. The exponential model must be rejected (p=.002), implying that the hazard of arrest is not constant over the 1-year interval. This is consistent with the results we saw earlier for the Lagrange multiplier test, although that test produced a chi-square value of 24.93, more than twice as large as the likelihood-ratio statistic. The log-normal model must also be rejected, although somewhat less decisively (p=.01). On the other hand, the Weibull model fits the data very well. Apparently, we can safely disregard the discrepant coefficient estimates for the log-normal model because the model is not consistent with the data.
