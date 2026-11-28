is 41 percent greater than for those who did not receive financial aid. (This statement also applies to the median time to arrest, or any other percentile for that matter.) For a quantitative variable like PRIO, we can use the transformation 100(e^β − 1), which gives the percent change in the expected survival time for each one-unit increase in the variable. Thus, 100(exp(−0.655) − 1) = −6.34. According to the model, then, each additional prior conviction is associated with a 6.34 percent decrease in expected time to arrest, holding other covariates constant. We can also interpret the coefficients for any of the other AFT models discussed in this chapter in this way.

The output line labeled SCALE is an estimate of the σ parameter in equation (4.2), along with its estimated standard error. For some distributions, changes in the value of this parameter can produce qualitative differences in the shape of the hazard function. For the log-normal model, however, changes in σ merely compress or stretch the hazard function.

# ALTERNATIVE DISTRIBUTIONS

In ordinary linear regression, the assumption of a normal distribution for the disturbance term is routinely invoked for a wide range of applications. Yet PROC LIFEREG allows for four additional distributions for ε: extreme value (2 parameter), extreme value (1 parameter), log-gamma, and logistic. For each of these distributions, there is a corresponding distribution for T:

| Distribution of ε | Distribution of T |
|---|---|
| extreme value (2 par.) | Weibull |
| extreme value (1 par.) | exponential |
| log-gamma | gamma |
| logistic | log-logistic |
| normal | log-normal |

Incidentally, all AFT models are named for the distribution of T rather than for the distribution of ε or log T. Because the logistic and normal lead to the log-logistic and log-normal, you might expect that the gamma will lead to the log-gamma. But it is just the reverse. This is one of those unfortunate inconsistencies in terminology that we just have to live with.