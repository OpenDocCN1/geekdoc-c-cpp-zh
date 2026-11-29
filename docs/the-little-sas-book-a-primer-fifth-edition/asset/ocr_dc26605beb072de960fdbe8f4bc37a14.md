# Results of Regression Analysis

# The REG Procedure

# Model: MODEL1

# Dependent Variable: Distance

|  |  |
|---|---|
| Number of Observations Read | 30 |
| Number of Observations Used | 30 |

**Analysis of Variance**

| Source | ❶ DF | Sum of Squares | ❷ Mean Square | ❸ F Value | ❹ Pr > F |
|---|---|---|---|---|---|
| Model | 1 | 1365.50831 | 1365.50831 | 16.86 | 0.0003 |
| Error | 28 | 2268.35836 | 81.01280 |  |  |
| Corrected Total | 29 | 3633.86667 |  |  |  |

|  |  |  |  |
|---|---|---|---|
| ❺ Root MSE | 9.00071 | R-Square | 0.3758 |
| Dependent Mean | 130.73333 | ❼ Adj R-Sq | 0.3535 |
| ❻ Coeff Var | 6.88479 |  |  |

+   - ❶ DF: degrees of freedom associated with the source
+   - ❷ Mean Square: mean square (sum of squares divided by the degrees of freedom)
+   - ❸ F value: F value for testing the null hypothesis (all parameters are zero except intercept)
+   - ❹ Pr > F: significance probability or p-value
+   - ❺ Root MSE: root mean square error
+   - ❻ Coeff Var: the coefficient of variation
+   - ❼ Adj R-sq: the R-square value adjusted for degrees of freedom

The parameter estimates follow the analysis of variance section and give the parameters for each term in the model, including the intercept:

**Parameter Estimates**

| Variable | ❶ DF | Parameter Estimate | Standard Error | ❷ t Value | ❸ Pr > &#124;t&#124; |
|---|---|---|---|---|---|
| Intercept | 1 | -11.00859 | 34.56363 | -0.32 | 0.7525 |
| Height | 1 | 2.89466 | 0.70506 | 4.11 | 0.0003 |

+   - ❶ DF: degrees of freedom for the variable
+   - ❷ t Value: t test for the parameter equal to zero
+   - ❸ Pr > |t|: two-tailed significance probability

From the parameter estimates you can construct the regression equation:

```
Distance = -11.00859 + (2.89466 * Height)
```

In this example, the distance the ball was hit did increase with the player's height. The slope of the model is significant (p=0.0003) but the relationship is not very strong (R-square = 0.3758). Perhaps age or years of experience are better predictors of how far the ball will go.