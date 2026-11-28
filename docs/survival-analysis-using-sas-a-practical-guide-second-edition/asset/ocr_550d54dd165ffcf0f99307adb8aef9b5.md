# Output 5.8 Recidivism Results Using Efron's Approximation

Testing Global Null Hypothesis: BETA=0

| Test | Chi-Square | DF | Pr > ChiSq |
|---|---|---|---|
| Likelihood Ratio | 33.2659 | 7 | <.0001 |
| Score | 33.5287 | 7 | <.0001 |
| Wald | 32.1192 | 7 | <.0001 |

Analysis of Maximum Likelihood Estimates

| Parameter | DF | Parameter Estimate | Standard Error | Chi-Square | Pr > ChiSq | Hazard Ratio |
|---|---|---|---|---|---|---|
| fin | 1 | -0.37942 | 0.19138 | 3.9304 | 0.0474 | 0.684 |
| age | 1 | -0.05743 | 0.02200 | 6.8152 | 0.0090 | 0.944 |
| race | 1 | 0.31392 | 0.30799 | 1.0389 | 0.3081 | 1.369 |
| wexp | 1 | -0.14981 | 0.21223 | 0.4983 | 0.4803 | 0.861 |
| mar | 1 | -0.43372 | 0.38187 | 1.2900 | 0.2560 | 0.648 |
| paro | 1 | -0.08486 | 0.19576 | 0.1879 | 0.6646 | 0.919 |
| prio | 1 | 0.09152 | 0.02865 | 10.2067 | 0.0014 | 1.096 |

If the approximations are so good, why do we need the computationally intensive EXACT method? Farewell and Prentice (1980) showed that the Breslow approximation deteriorates as the number of ties at a particular point in time becomes a large proportion of the number of cases at risk. For the recidivism data in Output 5.6, the number of tied survival times at any given time point is never larger than 2 percent of the number at risk, so it's not surprising that the approximations work well.

Now let's look at an example where the conditions are less favorable.

The data consist of 100 simulated job durations, measured from the year of entry into the job until the year that the employee quit. Durations after the fifth year are censored. If the employee was fired before the fifth year, the duration is censored at the end of the last full year in which the employee was working. We know only the year in which the employee quit, so the survival times have values of 1, 2, 3, 4, or 5.