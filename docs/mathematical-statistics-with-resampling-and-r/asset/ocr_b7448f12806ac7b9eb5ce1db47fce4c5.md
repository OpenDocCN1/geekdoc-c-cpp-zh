An important special case is \(\bar{Y}/\bar{X}\) as an estimator for \(r = \mu_X/\mu_Y\). In this case, we will use some algebra to obtain a similar expansion:

```
\begin{align*}
\frac{\bar{Y}}{\bar{X}} &= \frac{\mu_Y + (\bar{Y} - \mu_Y)}{\mu_X + (\bar{X} - \mu_X)} \\
&= r \frac{1 + (\bar{Y} - \mu_Y)/\mu_Y}{1 + (\bar{X} - \mu_X)/\mu_X} \\
&= r \frac{1 + \Delta_Y}{1 + \Delta_X} \\
&= r(1 + \Delta_Y)(1 - \Delta_X + \Delta_X^2 + \cdots) \\
&= r(1 + (\Delta_Y - \Delta_X) + (-\Delta_Y\Delta_X + \Delta_X^2) + \cdots), \quad (11.5)
\end{align*}
```

where \(\Delta_Y = (\bar{Y} - \mu_Y)/\mu_Y\) and \(\Delta_X = (\bar{X} - \mu_X)/\mu_X\) measure relative differences between the sample means and their expected values. The last line of Equation 11.5 groups terms by their size. As long as both \(Y\) and \(X\) have finite variance, \(\bar{Y}\) and \(\bar{X}\) have standard deviations that decrease at the rate \(1/\sqrt{n}\); so \(\Delta_Y\) and \(\Delta_X\) tend to decrease at the rate \(1/\sqrt{n}\) (more formally, they are \(O_P(1/\sqrt{n})\) of "order \(1/\sqrt{n}\) in probability"; i.e., for any probability \(\epsilon > 0\), there exists a constant \(z\) and integer \(m\) such that \(P(|\Delta| > z/\sqrt{n}) < \epsilon\) for all \(n \ge m\)).

Using only the first approximation in Equation 11.5, \(\bar{Y}/\bar{X} \approx \mu_Y\), suggests that the estimate is consistent.

The second approximation,

```
\(\bar{Y}/\bar{X} \approx r(1 + \Delta_Y - \Delta_X) = r + (\bar{Y} - r\bar{X})/\mu_X, \quad (11.6)\)
```

is a constant plus a sample average \(1/n \sum (Y_i - rX_i)/\mu_X\). This suggests that the estimate is asymptotically normal with mean \(r\) and variance \(\text{Var}[Y - rX]/(n\mu_X^2)\).

The third approximation can be used to estimate the bias of the estimate. We do not do so here, but do note that the asymptotic bias decreases at the same rate \(1/n\) as the terms \(\Delta_Y\Delta_X\) and \(\Delta_X^2\); so for large \(n\), the bias is negligible compared to the standard error.

**Theorem 11.1** If \((X_i, Y_i)\) are i.i.d. from a joint distribution with \(0 < E[X] < \infty\) and \(\text{Var}_r[Y - \mu_Y X] < \infty\), then \(\bar{Y}/\bar{X}\) is asymptotically normal with mean \(r = \mu_Y/\mu_X\) and variance

```
\(\text{Var}[Y - rX]/(n\mu_X^2). \quad (11.7)\)
```

Proof See (Hesterberg 1991).

If \(\bar{X}\) and \(\bar{Y}\) are independent samples from two populations, then the theorem does not apply, but the expansions 11.5 and 11.6 still hold, \(\bar{r} \approx r + (\bar{Y} - r\bar{X})/\mu_X\), so

```
\(\text{Var}[\hat{r}] = \frac{\text{Var}[\bar{Y}] + r^2\text{Var}[\bar{X}]}{\mu_X^2}.\)
```