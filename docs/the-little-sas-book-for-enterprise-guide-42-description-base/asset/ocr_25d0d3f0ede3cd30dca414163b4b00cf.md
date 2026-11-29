Choosing statistics You can choose many different statistics in the Table Analysis task. The different categories of statistics are listed under Table Statistics in the selection pane on the left. Click Association and choose the tests you want. In this example, Chi-square tests has been chosen.

![](bbox=[0.2, 0.2, 0.72, 0.48])

Results The output starts with a frequency table and is followed by the tests of association, including a table for Fisher's Exact Test since this is a 2x2 table. In this example, it appears that late departures tend to be more frequent in the afternoon hours. The probability of obtaining a chi-square value this large or larger by chance alone is less than 0.0001.

| TimeOfDay | | Late | OnTime | Total |
|---|---|---|---|---|
| AfterNoon | Frequency | 63 | 25 | 87 | 113 |
| | Col Pct | 66.25 | 28.75 | | |
| | Row Pct | | | 76.99 | |
| BeforeNoon | Frequency | 37 | 75 | 112 | 180 |
| | Col Pct | 33.75 | 71.25 | | |
| | Row Pct | | | 62.22 | |
| Total | Frequency | 100 | 100 | 213 | 293 |

| Statistic | DF | Value | Prob |
|---|---|---|---|
| Chi-Square | 1 | 35.5961 | <.0001 |
| Likelihood Ratio Chi-Square | 1 | 36.1538 | <.0001 |
| Continuity Adj. Chi-Square | 1 | 34.0070 | <.0001 |
| Mantel-Haenszel Chi-Square | 1 | 35.4346 | <.0001 |
| Phi Coefficient | | 0.3496 | |
| Contingency Coefficient | | 0.3291 | |
| Cramer's V | | 0.3486 | |

**Fisher's Exact Test**

Cell (1,1) Frequency (F) | 53
Left-sided Pr <= F | 1.0000
Right-sided Pr >= F | 3.428E-09

**Table Probability (P)**
2.772E-09

**Two-sided Pr <= P**
3.986E-09

Sample Size = 293