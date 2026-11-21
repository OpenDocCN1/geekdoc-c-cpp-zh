
where we convert the categorical predictors to *dummy variables*—1 if Fertilizer = “F” and 0 for “NF”; 1 if Competition = “C” and 0 for “NC.” This equation suggests that trees that grew taller tended to grow thicker; that for a given change in height, these trees that were fertilized tended to grow thicker; and that for a given change in Height, trees that were in competition did not grow as thick—it seems they spend more energy growing taller rather than thicker.

This model has a single slope and different intercepts for the four groups defined by Fertilizer and Competition. Other models can be fit, for example, we may allow different slopes in different groups.

The formulas for calculating multiple regression coefficients are beyond the scope of this course, but can be performed using statistical software; for example, the R command for the model above is

```
lm(Di_change ~ Ht_change + Fertilizer + Competition, data = Spruce),
```

For more about multiple regression, see Kutner et al. (2005), Weisberg (2005), and Draper and Smith (1998).

## 9.4 THE SIMPLE LINEAR MODEL

The least-squares regression line is the “best” fit line for a set of n ordered pairs, (x1, y1), (x2, y2), ... (xn, yn) irrespective of whether this set represents a population or is a sample from a larger population. If this set is just a sample from a larger population, then the least-squares line is an estimate of a “true” least-squares line fit to the entire population.

Thus, in the case of a sample, after we calculate sample estimates such as the sample correlation or regression slope, we often want to quantify how accurate these estimates are using, for example, standard errors, confidence intervals, and significance tests. We will do so here using our usual bag of tricks—permutation tests, bootstrapping, and formulas based on certain assumptions.

### Example 9.7

In figure skating competitions, skaters perform twice: a 2 min short program and a 4 min free skate program. The scores from the two segments are combined to determine the winner. What is the relationship, if any, between the score on the short program and the score on the free skate portion? We will investigate this by looking at the scores of 24 male skaters who competed in the 2010 Olympics in Vancouver. We will consider these observations as a sample taken from a larger population of all Olympic-level male figure skaters.

Figure 9.14a displays the scores, together with the least-squares regression line. The scores are highly correlated, with a correlation of 0.84. The regression line for predicting the score on the free skate program, based on the short program scores, is F̂ree = 7.97 + 1.735 · Short.

But how accurate are these numerical results? Are the correlation and regression slope significantly different from zero? What are standard errors or confidence intervals for the correlation, slope, or the prediction for Ŷ at a particular value of x?

![](img/8b39554766b5ae2263c68dd2c62fa4d6_282_0.png)

**FIGURE 9.14** Scores of the 24 finalists in the 2010 Olympics men's figure skating contest for the short program and free program. (a) The least-squares regression line. (b) The regression lines from 30 bootstrap samples.

Figure 9.14b shows regression lines from 30 bootstrap samples. This gives a useful impression of the variability of the regression predictions. The predictions are most accurate for values of x near the center, and become less accurate as we extrapolate more in either direction.

In the following sections, we will obtain standard errors and confidence intervals in two different ways, first using formulas and then using resampling. These are complementary—the bootstrap is better at visual impressions, while the formula approach gives mathematical expressions that quantify the visual impressions.

The least-squares regression line is derived without making any assumption about the data. That is, we do not require one or both variables to be an independent random sample drawn from any particular distribution or even for the relationship to be linear. However, in order to draw inferences or calculate confidence intervals, we need to make some assumptions.

> **ASSUMPTIONS FOR THE SIMPLE LINEAR MODEL**
> 
> Let $(x_1, Y_1), (x_2, Y_2), \dots, (x_n, Y_n)$ be points with fixed $x$ values and random $Y$ values, independent of other $Y$'s, where the distribution of $Y$ given $x$ is normal, $Y_i \sim N(\mu_i, \sigma^2)$, with
> 
> $$ \mu_i = E[Y_i] = \alpha + \beta x_i, $$
> 
> for constants $\alpha$ and $\beta$.
> 
> In other words, we assume the following:
> 
> - $x$ values are fixed, not random.
> - Relationship between the $x$ values and the means $\mu_i$ is linear, $E[Y_i|x_i] = \alpha + \beta x_i$.
> - Residuals $\epsilon_i = Y_i - \mu_i$ are independent.
> - Residuals have constant variance.
> - Residuals are normally distributed.

See Figure 9.15.

In practice, the linear and independence assumptions are very important, the others less so—the reasons will be explained in Section 9.4.3.

**Theorem 9.2** Let $(x_1, Y_1), (x_2, Y_2), \dots, (x_n, Y_n)$ satisfy the assumptions for a linear model. Then, the maximum likelihood estimates are

$$
\hat{\beta} = \frac{\sum (x_i - \bar{x})(Y_i - \bar{Y})}{\sum (x_i - \bar{x})^2}. \tag{9.14}
$$

$$
\hat{\alpha} = \bar{Y} - \hat{\beta}\bar{x}, \tag{9.15}
$$

$$
\hat{\sigma}^2 = \frac{1}{n} \sum (Y_i - \hat{Y}_i)^2. \tag{9.16}
$$

*Proof* Since the $Y_i$'s are normally distributed, we can form the likelihood function:

$$
L(\alpha, \beta, \sigma) = \prod_{1}^{n} \frac{1}{\sqrt{2\pi}\sigma} e^{-(Y_i - \mu_i)^2/(2\sigma^2)}
$$

$$
= \prod_{1}^{n} \frac{1}{\sqrt{2\pi}\sigma} e^{-(Y_i - \alpha - \beta x_i)^2/(2\sigma^2)}
$$

$$
= \frac{1}{(\sqrt{2\pi}\sigma)^n} e^{-1/(2\sigma^2) \sum [Y_i - (\alpha + \beta x_i)]^2}.
$$

Thus, the log-likelihood is

$$
\ln(L) = -n \ln(\sqrt{2\pi}\sigma) - \frac{1}{2\sigma^2} \sum_{i=1}^n (Y_i - \alpha - \beta x_i)^2.
$$

We take the partial derivatives with respect to \(\alpha\), \(\beta\), and \(\sigma\), respectively:

$$
\frac{\partial \ln(L)}{\partial \alpha} = \frac{-1}{\sigma^2} \sum_{i=1}^n (Y_i - \alpha - \beta x_i)(-1),
$$

$$
\frac{\partial \ln(L)}{\partial \beta} = \frac{-1}{\sigma^2} \sum_{i=1}^n (Y_i - \alpha - \beta x_i)(-x_i),
$$

$$
\frac{\partial \ln(L)}{\partial \sigma} = \frac{-n}{\sigma} + \frac{1}{\sigma^3} \sum_{i=1}^n (Y_i - \alpha - \beta x_i)^2.
$$

Equating each partial derivative to 0 and doing some algebra yield the maximum likelihood estimates:

$$
\hat{\beta} = \frac{\sum_{i=1}^n (x_i - \bar{x})(Y_i - \bar{Y})}{\sum (x_i - \bar{x})^2},
$$

$$
\hat{\alpha} = \bar{Y} - \hat{\beta}\bar{x},
$$

$$
\hat{\sigma}^2 = \frac{1}{n} \sum_{i=1}^n (Y_i - \hat{Y}_i)^2.
$$

Note that these maximum likelihood estimates for \(\beta\) and \(\alpha\) are exactly the same as the least-squares estimates (page 257). We state without proof:

**Theorem 9.3** Suppose \((x_1, Y_1), (x_2, Y_2), \dots, (x_n, Y_n)\) satisfy the assumptions for a linear model. Then,

1. \(\sigma^2\), \(\hat{\beta}\), and \(\bar{Y}\) are mutually independent.
2. \(n \hat{\sigma}^2 / \sigma^2\) has a chi-square distribution with \(n - 2\) degrees of freedom.

We would not actually use \(\hat{\sigma}^2\) much; instead, we will use an unbiased version:

**Corollary 9.5**

$$
S^2 = \frac{n}{n-2}\hat{\sigma}^2 = \frac{1}{n-2} \sum (Y_i - \hat{Y}_i)^2
$$

is an unbiased estimator of \(\sigma^2\).

We call $S$ the residual standard deviation or residual standard error. Note that it is computed with a divisor of $n - 2$, corresponding to the degrees of freedom (this is because the means are affected by two estimated parameters $\hat{\alpha}$ and $\hat{\beta}$).

Proof From Theorem B.12, the expected value of a chi-square distribution with $n - 2$ degrees of freedom is $n - 2$. Thus, from Theorem 9.3 (2), $E [n \hat{\sigma}^2 / \sigma^2] = n - 2$, or upon rearranging,

$$
E[S^2] = E \left[ \frac{n}{n-2} \hat{\sigma}^2 \right] = \sigma^2.
$$

### 9.4.1 Inference for $\alpha$ and $\beta$

We now consider some properties of the maximum likelihood estimators $\hat{\alpha}$ and $\hat{\beta}$ of the intercept and slope for the linear model $E(Y) = \alpha + \beta x$.

**Theorem 9.4** Let $(x_1, Y_1), (x_2, Y_2), \dots, (x_n, Y_n)$ satisfy the assumptions for a simple linear model, and let $\hat{\alpha}$ and $\hat{\beta}$ denote the estimators of $\alpha$ and $\beta$, respectively: Then,

1. $\hat{\alpha}$ and $\hat{\beta}$ are normal random variables,
2. $E[\hat{\alpha}] = \alpha$ and $E[\hat{\beta}] = \beta$,
3. $\text{Var}[\hat{\beta}] = \sigma^2 / ss_x$,
4. $\text{Var}[\hat{\alpha}] = \sigma^2 \left[ 1/n + (x - \bar{x})^2 / ss_x \right]$.

where $ss_x$ is given in Equation 9.6.

Proof

$$
\hat{\beta} = \frac{\sum_{i=1}^n (x_i - \bar{x})(Y_i - \bar{Y})}{\sum_{i=1}^n (x_i - \bar{x})^2}
$$

$$
= \frac{1}{ss_x} \sum_{i=1}^n ((x_i - \bar{x})Y_i - (x_i - \bar{x})\bar{Y})
$$

$$
= \frac{1}{ss_x} \left( \sum_{i=1}^n (x_i - \bar{x})Y_i - \sum_{i=1}^n (x_i - \bar{x})\bar{Y} \right)
$$

$$
= \frac{1}{ss_x} \sum_{i=1}^n (x_i - \bar{x})Y_i.
$$

Note that $\hat{\beta}$ is a linear combination of independent normal random variables, so is also a normal random variable (Theorem A.11).
