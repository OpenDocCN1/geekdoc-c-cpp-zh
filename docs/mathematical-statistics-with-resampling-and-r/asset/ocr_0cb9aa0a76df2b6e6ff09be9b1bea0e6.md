Plugging in estimates for unknown quantities, we obtain a squared standard error,

\(s_{\hat{r}}^2 = \frac{s_Y^2/n_Y + \hat{r}^2 s_X^2/n_X}{\hat{X}^2}.\) (11.8)

**Example 11.2** In Example 5.7 (relative risk), 55 of 3338 smokers and 21 of 2676 nonsmokers died of cardiovascular disease, with a relative risk of \(\hat{r} = \hat{p}_1 / \hat{p}_2 = 0.0165/0.0078 = 2.1\). This is a ratio of means (a proportion is an average of Bernoulli variables), with independent numerator and denominator; so we use Equation 11.8 with \(\hat{p}_1(1 - \hat{p}_1)\) in place of \(s_Y^2\), and similarly for \(s_X^2\).

\(s_{\hat{r}}^2 = \frac{\hat{p}_1(1 - \hat{p}_1)/n_1 + \hat{p}_1^2 \hat{p}_2(1 - \hat{p}_2)/n_2}{\hat{p}_2^2}\)
\(= \frac{0.016/3338 + 2.1^2(0.00778955)/2676}{0.0078^2} = 0.54^2.\)

The estimated relative risk of 2.1 has a standard error of 0.54. A 95% confidence interval is \(\hat{r} \pm 1.96s_{\hat{r}} = (1.05, 3.15)\). Hence, there is substantial uncertainty in the estimate.

If we flip the numerator and denominator, \(\hat{p}_2 / \hat{p}_1\), the resulting 95% confidence interval is (0.2380, 0.714). Inverting that gives a corresponding confidence interval for \(\hat{p}_1 / \hat{p}_2\), \((1/0.714, 1/0.238) = (1.34, 4.20)\). This is very different from \((1.05, 3.15)\).

This is a weakness of standard intervals of the form \(\hat{\theta} \pm s e_{\hat{\theta}}\); different analysts can get non-equivalent confidence intervals depending on how they express their problem.

To partially address this issue, analysts should use standard transformations, where such transformations exist. For ratios, it is standard to use a log transformation, for example, to work with

\(\hat{\eta} = \log(\hat{r} / \hat{X}) = \log(\hat{Y}) - \log(\hat{X}).\)

**Example 11.3** Referring again to the relative risk example (Example 5.7), we continue with a log transformation,

\(\hat{\eta} = \log(\hat{p}_1 / \hat{p}_2) = \log(\hat{p}_1) - \log(\hat{p}_2).\)

We again need the delta method. The partial derivatives are \(\partial \eta / \partial p_1 = 1 / p_1\) and \(\partial \eta / \partial p_2 = 1 / p_2\),

\(\hat{\eta} \approx \eta + (\hat{p}_1 - p_1) / p_1 - (\hat{p}_2 - p_2) / p_2.\)

with variance (in this case, with independent samples)

\(\text{Var}[\hat{\eta}] \approx \frac{p_1(1 - p_1) / n_1}{p_1^2} + \frac{p_2(1 - p_2) / n_2}{p_2^2} = \frac{(1 - p_1)}{n_1 p_1} + \frac{(1 - p_2)}{n_2 p_2}.\)