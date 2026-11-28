This PROC step produces the results in Output 5.7. Comparing this with Output 5.1, it's apparent that the Breslow approximation works well in this case. The coefficients are generally the same to at least two (and sometimes three) decimal places. The test statistics all yield the same conclusions.

# Output 5.7 Recidivism Results Using the EXACT Method

| Test | Chi-Square | DF | Pr > ChiSq |
|---|---|---|---|
| Likelihood Ratio | 33.2663 | 7 | <.0001 |
| Score | 33.5289 | 7 | <.0001 |
| Wald | 32.1190 | 7 | <.0001 |

| Parameter | DF | Parameter Estimate | Standard Error | Chi-Square | Pr > ChiSq | Hazard Ratio |
|---|---|---|---|---|---|---|
| fin | 1 | -0.37942 | 0.19138 | 3.9305 | 0.0474 | 0.684 |
| age | 1 | -0.05743 | 0.02200 | 6.8152 | 0.0090 | 0.944 |
| race | 1 | 0.31393 | 0.30800 | 1.0389 | 0.3081 | 1.369 |
| wexp | 1 | -0.14981 | 0.21223 | 0.4983 | 0.4803 | 0.861 |
| mar | 1 | -0.43372 | 0.38187 | 1.2900 | 0.2560 | 0.648 |
| paro | 1 | -0.08486 | 0.19576 | 0.1879 | 0.6646 | 0.919 |
| prio | 1 | 0.09152 | 0.02865 | 10.2067 | 0.0014 | 1.096 |

Output 5.8 shows the results from using Efron's approximation (invoked by using TIES=EFRON). If Breslow's approximation is good, this one is super. Nearly all the numbers are the same to four decimal places. In all cases where I've tried the two approximations, Efron's approximation gave results that were much closer to the exact results than Breslow's approximation. This improvement comes with only a trivial increase in computation time.