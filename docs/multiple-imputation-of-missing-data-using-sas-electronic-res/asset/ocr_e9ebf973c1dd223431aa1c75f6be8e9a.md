| Parameter | rngseed | ridreth1 | Between | Within | Total | DF | Relative Increase in Variance | Fraction Missing Information | Relative Efficiency |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| intercept | | | 0.000043196 | 0.022423 | 0.022467 | 14.283 | 0.002011 | 0.002009 | 0.999659 |
| ridgendr | 1=Male | | 0.000011182 | 0.007725 | 0.007739 | 14.291 | 0.001737 | 0.001735 | 0.999953 |
| ridreth1 | 1=MexAm | | 0.000021002 | 0.026885 | 0.026909 | 14.304 | 0.000843 | 0.000843 | 0.999931 |
| ridreth1 | 2=Other Hispanic | | 0.000003388 | 0.027956 | 0.027967 | 14.273 | 0.000376 | 0.000371 | 0.999960 |
| ridreth1 | 3=Non-Hisp White | | 0.000059613 | 0.018534 | 0.018602 | 14.263 | 0.003678 | 0.003672 | 0.999963 |
| ridreth1 | 4=Non-Hisp Black | | 0.000008797 | 0.031333 | 0.031344 | 14.311 | 0.000337 | 0.000337 | 0.999993 |
| ridageyr | | | 2.6859744E-6 | 0.000001517 | 0.000001550 | 13.867 | 0.021242 | 0.021012 | 0.999915 |
| irrpulse | | | 0.00020634 | 0.051120 | 0.054629 | 13.501 | 0.051705 | 0.050310 | 0.990038 |

| Parameter | rngseed | ridreth1 | Estimate | Std Error | 95% Confidence Limits | DF | Minimum | Maximum | Theta0 | Parameter=H0 for H0: Parameter=Theta0 | Pr > |t| |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| intercept | | | -2.771799 | 0.149918 | -3.06273 -2.45086 | 14.263 | -2.760873 | -2.762503 | 0 | -18.49 | <.0001 |
| ridgendr | 1=Male | | -0.021655 | 0.057999 | -0.23067 0.18767 | 14.291 | -0.023659 | -0.017094 | 0 | -0.25 | 0.8090 |
| ridreth1 | 1=MexAm | | 0.945020 | 0.172949 | 0.57833 1.31187 | 14.304 | 0.943074 | 0.950524 | 0 | 5.46 | <.0001 |
| ridreth1 | 2=Other Hispanic | | 0.782431 | 0.190335 | 0.42932 1.13555 | 14.273 | 0.773812 | 0.794657 | 0 | 4.70 | 0.0003 |
| ridreth1 | 3=Non-Hisp White | | 0.632062 | 0.130358 | 0.34004 0.92409 | 14.263 | 0.615264 | 0.637875 | 0 | 4.93 | 0.0004 |
| ridreth1 | 4=Non-Hisp Black | | 1.313490 | 0.177042 | 0.93451 1.69242 | 14.311 | 1.302497 | 1.317433 | 0 | 7.42 | <.0001 |
| ridageyr | | | 0.020408 | 0.001245 | 0.02074 0.03100 | 13.967 | 0.020142 | 0.020854 | 0 | 22.82 | <.0001 |
| irrpulse | | | -0.306340 | 0.253563 | -0.83065 0.15837 | 13.501 | -0.477056 | -0.340963 | 0 | -1.54 | 0.1468 |

A comparison of parameter estimates and t tests from the MCMC/monotone multistep method (Output 6.16) with the same statistics based on the FCS imputation method (Output 6.13) reveals slight differences in the estimated parameters of the final logistic model predicting the probability of being obese. However, the differences are so small that both approaches would lead to the same inferences about the relationship of obesity to the predictors: age, gender, race/ethnicity, and irregular pulse rate.

These results suggest that either the FCS or multistep approach would be good options for imputation of the NHANES classification variables with an arbitrary missing data pattern. In general, though, the comparability of the FCS and MCMC/monotone methods will depend on the variables included in the imputation model and the rates and specific arbitrary pattern for the missing data. Given the flexibility and ease of use, our