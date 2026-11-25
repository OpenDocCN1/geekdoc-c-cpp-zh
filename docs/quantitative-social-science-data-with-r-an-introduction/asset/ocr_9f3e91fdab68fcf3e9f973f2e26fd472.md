![](bbox=[0.15, 0.1, 0.8, 0.36])

The red line is our best-fit line using the OLS process. For any given value of x, the corresponding point on the red line is our predicted value of y (\(\hat{y}\)). For example, when the percentage of employment deprivation equals 10 (x = 10), the predicted percentage of psychiatric prescriptions is roughly 17 (\(\hat{y} = 17\)).

You should notice that not every data point for pct_employment_deprived = 10 corresponds to a value of 17 for pct_depress. The difference between the predicted value of y (\(\hat{y}\)) and the observed or actual value of y is our error (\(\hat{e}\) from the regression equation). As an equation, \(\hat{e} = y - \hat{y}\) for each observation. Therefore, our error term in the regression equation is the sum of all of these errors. When our data points are close to the best-fit line, we will have a smaller error term. When our data points are far from the best-fit line, we will have a larger error term.

Because any observation may have a positive or negative error, we actually square the error, which has the effect of penalising large errors more than small errors. We can present this summation mathematically as:

```
\hat{e} = \sum_{i=1}^{n} (y_i - \hat{y})^2
```

where n is the number of observations and i is each observation. This equation is known as the sum of squared residuals (SSR) - residuals is just another name for errors. We can rewrite the above equation to include the other pieces of the regression equation:

```
\sum_{i=1}^{n} \hat{e}^2 = \sum_{i=1}^{n} (y_i - \hat{\alpha} - \hat{\beta}x_i)^2
```

What OLS does is to find values for \(\hat{\alpha}\) and \(\hat{\beta}\) that minimise the SSR – in other words, what values of \(\hat{\alpha}\) and \(\hat{\beta}\) produce the smallest SSR. Therefore, the OLS estimates are the estimates that give us the least squares of the errors/residuals.2