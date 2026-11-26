$t=0.3533 - 0.056 \times 30 + 0.000008864 \times 500 + 0.000003651 \times 1200 + 0.8! - 0.42024$

$P_{event} = \frac{1}{1+e^{-t}} = 39.65\%$

The following table summarizes the output tables that are returned by the logistic action.

| Table Name | Description |
| :--- | :--- |
| NObs | The number of observations that are read and used. Missing values are excluded, by default. |
| ResponseProfile | The frequency distribution of the response variable. The event level is marked with an asterisk (*). |
| ConvergenceStatus | The convergence status of the parameter estimation. |
| Dimension | The dimension of the model, including the number c effects and the number of parameters. |
| GlobalTest | A likelihood ratio test that measures the overall moc fitting. |
| FitStatistics | The fit statistics of the model such as log likelihood (multiplied by -2), AIC, AICC and BIC. |
| ParameterEstimates | The estimation of the logistic regression parameters. |
| Timing | A timing of the subtasks of the GLM action call. |

In Python, you can define the logistic model first and add options, step-by-step, which enables you to reuse a lot of code when you need to change only a few options in a logistic model. The preceding logistic action code can be rewritten as follows:

```
In [4]: all_preds = ['DemAge', 'Purchase_3mon',
'Purchase_9mon', 'DemGender',
'DemHomeowner']
....: all_cats = ['DemGender', 'DemHomeowner']
```