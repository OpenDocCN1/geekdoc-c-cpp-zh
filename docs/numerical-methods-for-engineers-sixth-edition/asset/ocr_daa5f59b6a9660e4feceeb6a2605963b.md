![](bbox=[0.43, 0.06, 0.75, 0.47])

# **FIGURE 17.5** Examples of linear regression with [a] small and [b] large residual errors.

difference between the two quantities, \( S_t - S_r \), quantifies the improvement or error reduction due to describing the data in terms of a straight line rather than as an average value. Because the magnitude of this quantity is scale-dependent, the difference is normalized to \( S_t \) to yield

```
\( r^2 = \frac{S_t - S_r}{S_t} \) (17.10)
```

where \( r^2 \) is called the *coefficient of determination* and \( r \) is the *correlation coefficient* (\( = \sqrt{r^2} \)). For a perfect fit, \( S_r = 0 \) and \( r^2 = 1 \), signifying that the line explains 100 percent of the variability of the data. For \( r = r^2 = 0 \), \( S_r = S_t \) and the fit represents no improvement. An alternative formulation for \( r \) that is more convenient for computer implementation is

```
\( r = \frac{n\Sigma x_i y_i - (\Sigma x_i)(\Sigma y_i)}{\sqrt{n\Sigma x_i^2 - (\Sigma x_i)^2} \sqrt{n\Sigma y_i^2 - (\Sigma y_i)^2}} \) (17.11)
```