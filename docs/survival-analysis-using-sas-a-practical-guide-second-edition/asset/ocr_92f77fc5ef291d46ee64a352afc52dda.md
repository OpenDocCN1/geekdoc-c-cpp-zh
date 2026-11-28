$\sum_{j=1}^{t} w_j(d_{.j} - e_{.j})$

For the Tarone-Ware test, $w_j$ is the square root of $n_j$, so this test behaves much like the Wilcoxon test in being more sensitive to differences at earlier rather than later times. That's also true of the two Peto tests, for which $w_j$ is a function of the survivor function itself. Fleming-Harrington is actually a family of tests in which the weights depend on two parameters, $p$ and $q$, which can be chosen by the user:

$w_j = \hat{S}(t_{j-1})^p [1 - \hat{S}(t_{j-1})]^q$

Although $p$ and $q$ can be any nonnegative numbers, here are a few special cases. When both $p$ and $q$ are 0, you get the log-rank test. When $p$ is 1 and $q$ is 0, you get something very close to the Peto-Peto test. When $q$ is 1 and $p$ is 0, $w_j$ increases with time, unlike any of the other tests. When both $q$ and $p$ are 1, you get a weight function that is maximized at the median and gets small for large or small times.

To get all these tests, the STRATA statement can be changed to

```
STRATA treat / TESTS=ALL;
```

which produces the results in Output 3.9. By default, the Fleming-Harrington test is performed with $p=1$ and $q=0$.

# **Output 3.9 Optional Tests for Differences between Survival Functions**

| Test | Chi-Square | DF | Pr > Chi-Square |
| :--- | :--- | :--- | :--- |
| Log-Rank | 1.3126 | 1 | 0.2519 |
| Wilcoxon | 0.2490 | 1 | 0.6178 |
| Tarone | 0.6514 | 1 | 0.4196 |
| Peto | 0.3766 | 1 | 0.5394 |
| Modified Peto | 0.3321 | 1 | 0.5644 |
| Fleming(1) | 0.3045 | 1 | 0.5811 |

So far, we have only tested for differences between two groups. The tests readily generalize to three or more groups, with the null hypothesis that all groups have the same survivor function. If the null hypothesis is true, the test statistics all have chi-square distributions with degrees of