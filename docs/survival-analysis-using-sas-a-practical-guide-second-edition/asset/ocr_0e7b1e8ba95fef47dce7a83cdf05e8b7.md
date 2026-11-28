# Output 6.12 Cox Model for Timing of Constitutional and Nonconstitutional Exits

| Parameter | DF | Parameter Estimate | Standard Error | Chi-Square | Pr > ChiSq | Hazard Ratio |
|---|---|---|---|---|---|---|
| manner | 1 | 0.37642 | 0.15922 | 5.5892 | 0.0181 | 1.457 |
| age | 1 | 0.01718 | 0.00575 | 8.9381 | 0.0028 | 1.017 |
| start | 1 | -0.01497 | 0.00840 | 3.1769 | 0.0747 | 0.985 |
| military | 1 | -0.20906 | 0.16439 | 1.6174 | 0.2035 | 0.811 |
| conflict | 1 | 0.17099 | 0.13607 | 1.5792 | 0.2089 | 1.186 |
| loginc | 1 | -0.24071 | 0.08860 | 7.3820 | 0.0066 | 0.786 |
| literacy | 1 | 0.00186 | 0.00331 | 0.3150 | 0.5747 | 1.002 |

Three results stand out in Output 6.12:

+   - Those who acquired power by nonconstitutional means had about a 46 percent higher risk of losing power (by means other than natural death).
+   - Each additional year of age increased the risk of exit by about 1.7 percent.
+   - A 1 percent increase in GNP per capita yielded about a .24 percent decrease in the risk of exit.

In my judgment, of all the analyses done in this chapter, Output 6.11 and Output 6.12 give the most meaningful representation of the processes governing the removal of leaders from power. To that, we may also wish to add Output 6.7, which shows that only age is associated with the risk of a death from natural causes.

# Cumulative Incidence Functions

In equation (6.3) I defined the type-specific survivor function S_j(t), but I warned that it did not apply to any well-defined, observable random variable. Nevertheless, if you do Kaplan-Meier (or life table) estimation with PROC LIFETEST, treating other events as censoring, what you get is an estimate of the function S(t). This can be interpreted as the probability that an individual makes it to time t without having an event of type j, under the hypothetical presumption that other kinds of events cannot occur. Similarly, F(t) = 1 – S(t) can be interpreted as the probability that an event of type j occurs to an individual by time t, in the absence of any competing risks.

In some fields, especially those that are more oriented toward applications, this is not regarded as a useful function to estimate, because the competing risks cannot be removed. A further reason is that