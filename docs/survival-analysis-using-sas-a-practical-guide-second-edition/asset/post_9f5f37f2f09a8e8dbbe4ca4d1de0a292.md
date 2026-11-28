
Before embracing the Weibull model, however, remember that the log-logistic model, which has a nonmonotonic hazard function, does not fit into our nesting scheme. For the recidivism data, its log-likelihood is only trivially lower than that for the gamma model, suggesting a very good fit to the data. While this fact should lead us to retain the log-logistic model as one of our possible candidates, we cannot use it in a formal test of significance.

In interpreting these likelihood-ratio statistics, you should keep in mind that the validity of each test rests on the (at least approximate) truth of the more general model. If that model does not fit the data well, then the test can be quite misleading. I have seen several examples in which the test for the exponential model versus the Weibull model is not significant, but the test for the Weibull model versus the generalized gamma model is highly significant. Without seeing the second test, you might conclude that the hazard is constant when, in fact, it is not. But what about the generalized gamma model itself? How do we know that it provides a decent fit to the data? Unfortunately, we can't get a likelihood-ratio test of the generalized gamma model unless we can fit an even more general model. And even if we could fit a more general model, how would we know that model was satisfactory? Obviously you have to stop somewhere. As noted earlier, the generalized gamma model is a rich family of distributions, so we expect it to provide a reasonably good fit in the majority of cases.

## GRAPHICAL METHODS FOR EVALUATING MODEL FIT

Another way to discriminate between different probability distributions is to use graphical diagnostics. In Chapter 3, we saw how to use PROC LIFETEST to get plots of the estimated survivor function, which can be used to evaluate two of the distributional models considered in this chapter. Specifically, the PLOTS=LS option produces a plot of -log S(t) versus t. If the true distribution is exponential, this plot should yield a straight line with an origin at 0. The LLS option produces a plot of log[-log S(t)] versus log t, which should be a straight line if the true distribution is Weibull.

There are two limitations to these methods. First, PROC LIFETEST cannot produce any graphs suitable for evaluation of the gamma, log-normal or log-logistic. Second, these graphs do not adjust for the effects of covariates. Both limitations are removed by the PROBPLOT statement in PROC LIFEREG.

The PROBPLOT statement could hardly be easier to use. After the MODEL statement, simply write PROBPLOT;

Although several options are available, they are usually not necessary.

The PROBPLOT statement produces non-parametric estimates of the survivor function using a modified Kaplan-Meier method that adjusts for covariates. It then applies a transformation to the survivor estimates that, when graphed against the log of time, should appear as a straight line if the specified model is correct.

Output 4.8 displays a graph produced by the PROBPLOT statement for the exponential model applied to the recidivism data. The upward sloping straight line represents the survival function predicted by the model. The shaded bands around that line are the 95% confidence bands. The circles are the non-parametric survival function estimates. Ideally, all the non-parametric estimates should lie within the confidence bands.

### Output 4.8 Probability Plot for Exponential Model Applied to Recidivism Data

![](img/8a13a9492d23e0b10e2b3941379c32d0_109_0.png)

Output 4.9 displays the probability plot for the log-normal model. Again, we see evidence that the model doesn't fit the data well, although it's not nearly as bad as the exponential model. Finally, Output 4.10 shows the probability plot for the Weibull model. Here all the non-parametric estimates fall within the 95% confidence bands.

### Output 4.9 Probability Plot for Log-Normal Model Applied to Recidivism Data

![](img/8a13a9492d23e0b10e2b3941379c32d0_110_0.png)

The probability plots for these three models are consistent with the likelihood-ratio tests reported earlier. The Weibull model fits well but the exponential and log-normal models do not. Such consistency will not always occur, however. Unlike the likelihood-ratio tests, which compare one model with another, the probability plots compare the model against the data and thus allow us to evaluate the overall goodness of fit of the model.

### Output 4.10 Probability Plot for Weibull Model Applied to Recidivism Data

![](img/8a13a9492d23e0b10e2b3941379c32d0_111_0.png)

## LEFT CENSORING AND INTERVAL CENSORING

One of PROC LIFEREG's more useful features is its ability to handle left censoring and interval censoring. Recall that left censoring occurs when we know that an event occurred earlier than some time t, but we don't know exactly when. Interval censoring occurs when the time of event occurrence is known to be somewhere between times a and b, but we don't know exactly when. Left censoring can be seen as a special case of interval censoring in which a = 0; right censoring is a special case in which b=∞.

Interval-censored data are readily incorporated into the likelihood function. The contribution to the likelihood for an observation censored between a and b is just S(a) - S(b), where S(.) is the survivor function for observation i. (This difference is always greater than or equal to 0 because S(t) is a nonincreasing function of t.) In other words, the probability of an event occurring in the interval (a, b) is the probability of an event occurring after a minus the probability of it occurring after b. For left-censored data, S(a) = 1; for right-censored data, S(b)=0.

PROC LIFEREG can handle any combination of left-censored, right-censored, and interval-censored data, but a different MODEL statement syntax is required if there are any left-censored or interval-censored observations. Instead of a time variable and a censoring variable, PROC LIFEREG needs two time variables, an upper time and a lower time. Let's call them UPPER and LOWER. The MODEL statement then reads as follows:

```
MODEL (lower,upper)=list of covariates;
```

- Uncensored: LOWER and UPPER are both present and equal.
- Interval Censored: LOWER and UPPER are present and different.
- Right Censored: LOWER is present, but UPPER is missing.
- Left Censored: LOWER is missing, but UPPER is present.

You might think that left censoring could also be indicated by coding LOWER as 0, but PROC LIFEREG excludes any observations with times that are 0 or negative. Observations are also excluded if both UPPER and LOWER are missing or if LOWER > UPPER. Here are some examples:

| Observation | Lower | Upper | Status |
|---|---|---|---|
| 1 | 3.9 | 3.9 | Uncensored |
| 2 | 7.2 | . | Right Censored |
| 3 | 4.1 | 5.6 | Interval Censored |
| 4 | . | 2.0 | Left Censored |
| 5 | 0 | 5.8 | Excluded |
| 6 | 3.2 | 1.9 | Excluded |

Let's look at an example of left censoring for the recidivism data. Suppose that of the 114 arrests, the week of arrest was unknown for 30 cases. In other words, we know that an arrest occurred between 0 and 52 weeks, but we don't know when. To illustrate this, I modified the recidivism data by recoding the WEEK variable as missing for the first 30 arrests in the data set. This was accomplished with the following program:

```
PROC SORT DATA=recid OUT=recid2;
BY DESCENDING arrest;
DATA recidft;
SET recid2;
IF _N_ LE 30 THEN week = .;
RUN;
```

The following program further modifies the data set to create the UPPER and LOWER variables needed for PROC LIFEREG:

```
DATA recid3;
SET recid1ft;
/* uncensored cases: */
IF arrest=1 AND week ne . THEN DO;
upper=week;
lower=week;
END;
/* left-censored cases: */
IF arrest=1 AND week = . THEN DO;
upper=52;
lower=.;
END;
/* right-censored cases: */
IF arrest=0 THEN DO;
upper=.;
lower=52;
END;
RUN;
```

The code for estimating a Weibull model is then

```
PROC LIFEREG DATA=recid3;
MODEL (lower,upper)=fin age race wexp mar paro prio
/ D=WEIBULL;
RUN;
```

Results in Output 4.11 should be compared with those in Output 4.3, for which there were no left-censored cases. Although the results are quite similar, the chi-square statistics are nearly all smaller when some of the data are left censored. This is to be expected because left censoring entails some loss of information. Note that you cannot compare the log-likelihood for this model with the log-likelihood for the model with no left censoring. Whenever you alter the data, the log-likelihoods are no longer comparable.
