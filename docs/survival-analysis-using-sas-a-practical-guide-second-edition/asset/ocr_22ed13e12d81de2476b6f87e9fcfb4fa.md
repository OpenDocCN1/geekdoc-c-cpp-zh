Output 3.12 displays the results. Here I have also requested multiple comparisons but now using the Bonferroni adjustment (ADJUST=BON). Note that except for the two extreme strata, each stratum is identified by the midpoint of the interval. Clearly one must reject the null hypothesis that all age strata have the same survivor function. Three of the six pairwise comparisons are also significant, either with or without the adjustment.

# Output 3.12 Tests for Multiple Age Groups

| Stratum | age | Total | Failed | Censored | Percent Censored |
|---|---|---|---|---|---|
| 1 | <21 | 127 | 52 | 75 | 59.06 |
| 2 | 22.5 | 114 | 29 | 85 | 74.56 |
| 3 | 26 | 91 | 17 | 74 | 81.32 |
| 4 | >=28 | 100 | 16 | 84 | 84.00 |
| Total | | 432 | 114 | 318 | 73.61 |

| Test | Chi-Square | DF | Pr > Chi-Square |
|---|---|---|---|
| Log-Rank | 22.2316 | 3 | <.0001 |
| Wilcoxon | 20.9222 | 3 | 0.0001 |
| -2Log(LR) | 19.8330 | 3 | 0.0002 |

| age | age | Chi-Square | Raw | Bonferroni |
|---|---|---|---|---|
| 21.0000 | 22.5000 | 8.4518 | 0.0036 | 0.0219 |
| 21.0000 | 26 | 15.6465 | <.0001 | 0.0005 |
| 21.0000 | 28.0000 | 18.3765 | <.0001 | 0.0001 |
| 22.5000 | 26 | 0.8272 | 0.3631 | 1.0000 |
| 22.5000 | 28.0000 | 1.6912 | 0.1934 | 1.0000 |
| 26 | 28.0000 | 0.1836 | 0.6683 | 1.0000 |