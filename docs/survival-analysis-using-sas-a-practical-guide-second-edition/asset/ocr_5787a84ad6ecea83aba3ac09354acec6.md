keep it in the MODEL statement, we constrain the effect of YEAR to be linear on the log-odds of quitting. Alternatively, we can take the logarithm of YEAR before putting it in the model, or we can fit a quadratic model with YEAR and YEAR squared. To compare the fit of these models, we can use the AIC (Akaike's information criterion) or SC (Schwarz's criterion) statistics reported by PROC LOGISTIC. These are simply adjustments to –2 times the log-likelihood that penalize models for having more parameters. Here are the results:

| | AIC | SC |
|---|---|---|
| Unrestricted | 215.67 | 244.21 |
| Linear | 216.28 | 234.31 |
| Quadratic | 212.19 | 233.82 |
| Logarithmic | 211.98 | 230.00 |

For both fit measures, smaller values are better. Clearly, the logarithmic model is the best. The coefficients for ED, PRESTIGE, and SALARY in the logarithmic model (not shown) hardly change at all from the unrestricted model. The coefficient for the logarithm of YEAR is 2.00, indicating that a 1 percent increase in time in the job is associated with a 2 percent increase in the odds of quitting.

# THE COMPLEMENTARY LOG-LOG MODEL FOR CONTINUOUS-TIME PROCESSES

As already noted, the logit model presumes that events can occur only at discrete points in time. For most applications, however, ties occur because event times are measured coarsely even though events can actually occur at any point in time. Aside from the implausibility of the logit model for such data, the logit model suffers from a lack of invariance to the length of the time interval. In other words, switching from person-months to person-years changes the model in a fundamental way, so that coefficients are not directly comparable across intervals of different length.

To avoid these difficulties, we can first specify a model for continuous-time data and from that derive a model for data grouped into intervals. (In essence, that's how the EXACT method was developed for PROC PHREG.) Suppose that the intervals are of equal length beginning at the origin. We'll index them by t=1, 2, 3, .... As before, let P_it be the probability that an event occurs to individual i in interval t, given that the individual did not have events in any of the earlier intervals. If we now