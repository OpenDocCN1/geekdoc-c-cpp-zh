that levels 3 and 4 have the same value. For example, the DATA step can contain a statement like

```
IF educ = 3 THEN educ = 4;
```

When I estimated the model with this recoding, the log-likelihood was -317.97, compared with -317.50 with the original coding. Twice the positive difference is .94, which, again, is far from statistically significant.

# GOODNESS-OF-FIT TESTS WITH THE LIKELIHOOD-RATIO STATISTIC

As we have seen, the AFT model encompasses a number of submodels that differ in the assumed distribution for T, the time of the event. When we tried out those models on the recidivism data, we found that they produced generally similar coefficient estimates and p-values. A glaring exception is the log-normal model, which yields qualitatively different conclusions for some of the covariates. Clearly, we need some way of deciding between the log-normal and the other models. Even if all the models agree on the coefficient estimates, they still have markedly different implications for the shape of the hazard function. Again we may need methods for deciding which of these shapes is the best description of the true hazard function.

In the next section, we'll consider some graphical methods for comparing models. Here, we examine a simple and often decisive method based on the likelihood-ratio statistic. In general, likelihood-ratio statistics can be used to compare nested models. A model is said to be nested within another model if the first model is a special case of the second. More precisely, model A is nested within model B if A can be obtained by imposing restrictions on the parameters in B. For example, the exponential model is nested within the Weibull model. You get the exponential from the Weibull by forcing the scale parameter sigma equal to 1, and you get the exponential from the gamma by forcing both the shape and scale parameters equal to 1.

If model A is nested within model B, we can evaluate the fit of A by taking twice the positive difference in the log-likelihoods for the two models. Of course, to evaluate a model in this way, you need to find another model within which it is nested. As previously noted, the Weibull and log-normal models (but not the log-logistic) are both nested within the generalized gamma model, making it a simple matter to evaluate them with the likelihood-ratio test.