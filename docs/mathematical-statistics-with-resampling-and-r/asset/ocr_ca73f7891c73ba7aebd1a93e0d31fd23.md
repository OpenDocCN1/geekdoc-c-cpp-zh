As in earlier chapters, replacing the population standard deviation with an estimate results in a t rather than standard normal distribution.

Let SE[β̂] = S/√Sxx, the estimate of the standard error of β̂, then we have the following theorem:

# **Theorem 9.5** Let (x₁, Y₁), (x₂, Y₂), ..., (xₙ, Yₙ) satisfy the assumptions for the simple linear model. Then,

```
$$ T = \frac{\hat{\beta} - \beta}{SE[\hat{\beta}]} $$
```

follows a t distribution with n - 2 degrees of freedom.

Proof From Theorem 9.4

```
$$ Z = \frac{\hat{\beta} - \beta}{\sigma/\sqrt{ss_x}} $$
```

follows a standard normal distribution. Also, from Theorem 9.3,

```
$$ \frac{n\hat{\sigma}^2}{\sigma^2} = \frac{(n-2)S^2}{\sigma^2} $$
```

has a χ² distribution with n - 2 degrees of freedom, and Z and (n - 2)S²/σ² are independent. Thus, from Theorem B.17, the ratio

```
$$ \frac{Z}{\sqrt{((n-2)S^2/\sigma^2)/(n-2)}} = \frac{\hat{\beta} - \beta}{S/\sqrt{S_{xx}}} $$
```

has a t distribution with n - 2 degrees of freedom.

In practice, we are often interested in testing if the slope β is zero or we will want a confidence interval for β.

# **INFERENCE FOR β**

To test the hypothesis H₀: β = 0 versus Hₐ: β ≠ 0, form the test statistic

```
$$ T = \frac{\hat{\beta}}{SE[\hat{\beta}]} $$
```

Under the null hypothesis, T has a t distribution with n - 2 degrees of freedom.

A (1 - α) × 100% confidence interval for β is given by

```
$$ \hat{\beta} \pm q SE[\hat{\beta}], $$
```

where q is the 1 - α/2 quantile of the t distribution with n - 2 degrees of freedom and SE[β̂] = S/√Sxx.