```
data:  model.1$residuals
A = 4.5219, p-value = 3.267e-11
```

We see from the test that p > 0.05 and thus we reject the null and we cannot assume our residuals are normally distributed. Since we cannot assume normality of our errors/residuals, we cannot be confident that the results we find from our sample data will apply to the population as a whole. However, again, violating normality has no effect on whether our estimates are BLUE.

# Assessing normality

There are a few possible solutions when we violate the assumption of normality. One option is to use a generalised linear model where we can relax the normality assumption. Another option is to transform the outcome variable, but this may have an unwanted effect on the model’s functional form (Monagan, 2015). Many researchers simply take the logarithm of the outcome variable and rerun the model. In another approach, Kabacoff (2011) suggests using a Box-Cox transformation for figuring out whether and by what value to transform the outcome variable. To do the transformation, we use the powerTransform() function from the car library.
Now we run the powerTransform() function and specify the variable to be considered; we will wrap summary() around so that we do not need to create a new object.

```
summary(powerTransform(simd$pct_depress))
```

| | Est Power | Rounded Pwr | Wald Lwr Bnd | Wald Upr Bnd |
|---|---|---|---|---|
| simd$pct_depress | 0.5598 | 0.5 | 0.4931 | 0.6266 |

Likelihood ratio test that transformation parameter is equal to 0 (log transformation)

| | LRT | df | pval |
|---|---|---|---|
| LR test, lambda = (0) | 289.2079 | 1 | < 2.22e-16 |

Likelihood ratio test that no transformation is needed

| | LRT | df | pval |
|---|---|---|---|
| LR test, lambda = (1) | 160.6851 | 1 | < 2.22e-16 |

There are two critical pieces of information from the output. First, the number under the column heading Est Power tells us how to transform our variable; here, it says that pct_depress should be raised to the power 0.5598 (thus, pct_depress^0.5598). Second, at the bottom, the likelihood ratio (LR) test for λ = 1 tells us whether we should make the transformation. Here, we see that p ≤ 0.05, which tells us we should make the transformation.
Let’s create this new outcome variable (call it pct_depress2) and rerun our regression model and call it model.1b.

```
simd$pct_depress2 <- (simd$pct_depress)^.5598
```

The outcome variable must only have positive values in order to use the powerTransform() function.