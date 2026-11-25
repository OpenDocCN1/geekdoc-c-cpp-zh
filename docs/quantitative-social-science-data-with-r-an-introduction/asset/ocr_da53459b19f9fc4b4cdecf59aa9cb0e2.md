Nope. The two correlations are exactly the same. So, is it a case of employment deprivation explaining psychiatric prescriptions or is it psychiatric prescriptions explaining employment deprivation? We might theoretically expect that employment deprivation could explain the amount of psychiatric prescriptions, but correlation analysis cannot help us sort out the predictor from the outcome variable.

Lastly, we will consider an alternative correlation measure – Spearman’s correlation – to the commonly used Pearson’s correlation. While Pearson calculates the correlation by assuming a linear relationship, Spearman only considers whether the relationship is increasing or decreasing monotonically. So as one variable increases, does the other increase (positive) or decrease (negative), regardless of the shape of the increase or decrease (i.e. it does not need to be linear)? Additionally, we can use ordinal-level variables with Spearman, whereas Pearson requires interval- and/or ratio-level variables. Spearman’s correlation is also bounded between –1 and 1 and we interpret the strength of the relationship in the same way as before. One difference from before is that instead of denoting the correlation value by r it is now denoted by ρ (rho).

To perform the Spearman correlation, we again use the cor.test() function, but we need to specify in the argument that we want Spearman (method="spearman").

```
cor.test(simd$pct_depress, simd$pct_employment_deprived, method="spearman", use="complete.obs")
```

```
Warning in cor.test.default(simd$pct_depress, simd $pct_employment_deprived, : Cannot compute exact p-value with ties
```

```
Spearman's rank correlation rho
data: simd$pct_depress and simd$pct_employment_deprived
S = 9327800000, p-value < 2.2e-16
alternative hypothesis: true rho is not equal to 0
sample estimates:
rho
0.8350002
```

The R output is very similar to the output for Pearson’s correlation and we look again for the p-value and the correlation, which is at the bottom of the output underneath rho. We see that Spearman’s correlation is 0.835, slightly stronger than Pearson’s, and the relationship is statistically significant. (The warning message in the output is essentially telling us that the significance test is not based on the default exact p-value and instead it is based on the asymptotic t approximation. This is because there are observations in the two variables with the same value (or rank) – a quirk of the Spearman correlation test. Normally, we can ignore this warning, and we can suppress it by including exact=FALSE in the cor.test() argument.)

# CONCLUSION

This chapter offered a taste of bivariate analysis and how we start statistically testing relationships between variables. Bivariate analysis allows us to determine whether a predictor variable has a