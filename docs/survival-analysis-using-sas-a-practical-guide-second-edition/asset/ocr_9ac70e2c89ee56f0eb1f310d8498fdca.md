# Output 6.4 (continued)

| loginc | 1 | -0.17103 | 0.08244 | 4.3044 | 0.0380 | 0.843 |
| growth | 1 | -0.00140 | 0.02131 | 0.0043 | 0.9478 | 0.999 |
| pop | 1 | -0.0000210 | 0.0006375 | 0.0011 | 0.9737 | 1.000 |
| land | 1 | 0.0000107 | 0.0000478 | 0.0502 | 0.8228 | 1.000 |
| literacy | 1 | 0.0008773 | 0.00321 | 0.0747 | 0.7847 | 1.001 |

The picture changes somewhat when we focus on the hazard for nonconstitutional exits in Output 6.5. Leaders who acquired power by nonconstitutional means are 2.4 times as likely as other leaders to exit by nonconstitutional means. Income also has a stronger effect: a 1 percent increase in per capita GNP now yields a .42 percent decrease in the risk of nonconstitutional exit. Age is no longer important, but we still see a reduction in the hazard over time since 1960. In addition, we find that leaders in countries with ethnic conflict have a 62 percent greater chance of nonconstitutional exit.

Constitutional exits show a different pattern (Output 6.6). Manner of acquiring power is not important, nor is income or conflict. Age shows up again, however, and we also see an effect of literacy. Each 1-percentage-point increase in the literacy rate is associated with a 1.4 percent increase in the risk of a constitutional exit.

# Output 6.5 PROC PHREG Analysis for Nonconstitutional Exits

| Parameter | DF | Parameter Estimate | Standard Error | Chi-Square | Pr > ChiSq | Hazard Ratio |
|---|---|---|---|---|---|---|
| manner | 1 | 0.88049 | 0.21958 | 16.0796 | <.0001 | 2.412 |
| start | 1 | -0.03189 | 0.01220 | 6.8278 | 0.0090 | 0.969 |
| military | 1 | -0.38832 | 0.22651 | 2.9392 | 0.0865 | 0.678 |
| age | 1 | 0.00827 | 0.00841 | 0.9670 | 0.3254 | 1.008 |
| conflict | 1 | 0.48053 | 0.20398 | 5.5498 | 0.0185 | 1.617 |
| loginc | 1 | -0.42010 | 0.14129 | 8.8412 | 0.0029 | 0.657 |
| growth | 1 | -0.04585 | 0.03130 | 2.1466 | 0.1429 | 0.955 |
| pop | 1 | -0.00101 | 0.00157 | 0.4170 | 0.5184 | 0.999 |
| land | 1 | 0.0000185 | 0.0000809 | 0.0525 | 0.8188 | 1.000 |
| literacy | 1 | -0.00572 | 0.00454 | 1.5901 | 0.2073 | 0.994 |