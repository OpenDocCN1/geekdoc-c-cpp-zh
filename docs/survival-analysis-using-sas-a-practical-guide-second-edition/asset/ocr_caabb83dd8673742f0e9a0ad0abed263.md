When censoring is random (that is, not under the control of the investigator), it's usually not difficult to imagine scenarios that would lead to informative censoring. Suppose, for example, that you're studying how long it takes rookie policemen to be promoted, and those who quit are treated as censored. It doesn't take much insight to suspect that those who quit before promotion have, on average, poorer prospects for promotion than those who stay. Unfortunately, there's no way to test this hypothesis. You can compare the performance records and personal characteristics of those who quit and those who stayed, but these are all things that would probably be included as covariates in your model. Remember that what we're concerned about is *residual* informativeness, after the effects of covariates have been taken into account. And even if we could discriminate between informative and noninformative censoring, there are no standard methods for handling informative censoring. The best that can be done by way of correction is to include as covariates any factors that are believed to affect both event times and censoring times.

There is, however, a kind of sensitivity analysis that can give you some idea of the possible impact that informative censoring might have on your results. The basic idea is to redo the analysis under two extreme assumptions about censored cases. One assumption is that two censored observations experience events immediately after they are censored. This corresponds to the hypothesis that censored cases are those that tend to be at high risk of an event. The opposite assumption is that censored cases have longer times to events than anyone else in the sample. Obviously, this corresponds to the hypothesis that censored cases are those that tend to be at low risk of an event.

This is the general strategy. Some care needs to be taken in implementation, however. Let's consider the LEADERS data set that we analyzed extensively in Chapter 6. There were four outcomes, as coded in the variable LOST:

| Code | Frequency | Reason |
|---|---|---|
| 0 | 115 | leader still in power at the end of the study |
| 1 | 165 | leader left office by constitutional means |
| 2 | 27 | leader died of natural causes |
| 3 | 165 | leader left office by nonconstitutional means |

We saw that types 1 and 3 were similar in many respects. Output 6.12 displayed estimates for a Cox model that combined types 1 and 3 but that treated types 0 and 2 as censoring. Now we want to see how sensitive those estimates in Output 6.12 are to possible informative censoring.