
```
PROC LIFEREG DATA=recid;
MODEL week*arrest(0)=fin age race wexp mar paro prio
     / DISTRIBUTION=LNORMAL;
RUN;
```

Note that WEEK*ARREST(0) in the MODEL statement follows the same syntax as the TIME statement in PROC LIFETEST. However, it is now followed by an equal sign and a list of covariates. The slash (/) separates the variable list from the specification of options, of which there are several possibilities. Here, we have merely indicated our choice of the log-normal distribution.

Output 4.1 displays the results. The output first provides some preliminary information: the names of the time and censoring variables, the values that correspond to censoring, and the numbers of cases with each type of censoring. Then the output shows that the log-likelihood for the model is –322.6946. This is an important statistic that we will use later to test various hypotheses.

The table labeled “Fit Statistics” gives four modifications of the log-likelihood that may be used in assessing model fit. The first is simply the log-likelihood multiplied by –2. The second, Akaike’s information criterion (AIC), is a modification of the –2 log-likelihood that penalizes models for having more covariates. Specifically,

AIC = –2logL + 2k

where k is the number of covariates. The next statistic (AICC) is a “corrected” version of the AIC that may have better behavior in small samples:

AICC = AIC + 2k(k+1) / n - k - 1

Finally, the Bayesian information criterion (also known as Schwarz’s criterion) gives a more severe penalization for additional covariates, at least for most applications:

BIC = –2logL + klogn

All three of these penalized statistics can be used to compare models with different sets of covariates. The models being compared do not have to be nested, in the sense of one model being a special case of another. However, these statistics cannot be used to construct a formal hypothesis test, so the comparison is only informal. For all three statistics, smaller values mean a better fit. But keep in mind that the overall magnitude of these statistics depends heavily on sample size.

For this example, the “Type III Analysis of Effects” table is completely redundant with the table that follows. But the Type III table will be important later when we consider CLASS variables.

Finally, we get a table of estimated coefficients, their standard errors, chi-square statistics for the null hypothesis that each coefficient is 0, and p-values associated with those statistics. The chi-squares are calculated by dividing each coefficient by its estimated standard error and squaring the result.

## Output 4.1 Results from Fitting a Log-Normal Model to the Recidivism Data

| Property | Value |
|---|---|
| **The LIFEREG Procedure** | |
| **Model Information** | |
| Data Set | RECID |
| Dependent Variable | Log(week) |
| Censoring Variable | arrest |
| Censoring Value(s) | 0 |
| Number of Observations | 432 |
| Noncensored Values | 114 |
| Right Censored Values | 318 |
| Left Censored Values | 0 |
| Interval Censored Values | 0 |
| Name of Distribution | Lognormal |
| Log Likelihood | -322.6945851 |
| Number of Observations Read | 432 |
| Number of Observations Used | 432 |
| **Fit Statistics** | |
| -2 Log Likelihood | 645.389 |
| AIC (smaller is better) | 663.389 |
| AICC (smaller is better) | 663.816 |
| BIC (smaller is better) | 700.005 |
| Algorithm converged. | |

## Output 4.1 (continued)

Type III Analysis of Effects

| Effect | DF | Wald Chi-Square | Pr > ChiSq |
| :--- | :--- | :--- | :--- |
| fin | 1 | 4.3657 | 0.0367 |
| age | 1 | 2.9806 | 0.0843 |
| race | 1 | 1.8824 | 0.1701 |
| wexp | 1 | 2.2466 | 0.1339 |
| mar | 1 | 2.4328 | 0.1188 |
| paro | 1 | 0.1092 | 0.7411 |
| prio | 1 | 5.8489 | 0.0156 |

Analysis of Maximum Likelihood Parameter Estimates

| Parameter | DF | Estimate | Standard Error | 95% Confidence Limits | Chi-Square | Pr > ChiSq |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Intercept | 1 | 4.2677 | 0.4617 | 3.3628 5.1726 | 85.44 | < .0001 |
| fin | 1 | 0.3428 | 0.1641 | 0.0212 0.6645 | 4.37 | 0.0367 |
| age | 1 | 0.0272 | 0.0158 | -0.0037 0.0581 | 2.98 | 0.0843 |
| race | 1 | -0.3632 | 0.2647 | -0.8819 0.1556 | 1.88 | 0.1701 |
| wexp | 1 | 0.2681 | 0.1789 | -0.0825 0.6187 | 2.25 | 0.1339 |
| mar | 1 | 0.4604 | 0.2951 | -0.1181 1.0388 | 2.43 | 0.1188 |
| paro | 1 | 0.0559 | 0.1691 | -0.2756 0.3873 | 0.11 | 0.7411 |
| prio | 1 | -0.0655 | 0.0271 | -0.1186 -0.0124 | 5.85 | 0.0156 |
| Scale | 1 | 1.2946 | 0.0990 | 1.1145 1.5038 | | |

Two variables meet the .05 criterion for statistical significance: FIN (whether the inmate received financial aid) and PRIO (number of prior convictions). The signs of the coefficients tell us the direction of the relationship. The positive coefficient for FIN indicates that those who received financial aid had longer times to arrest than those who did not. The negative coefficient for PRIO indicates that additional convictions were associated with shorter times to arrest. As in any regression procedure, these coefficients adjust or control for the other covariates in the model.

The numerical magnitudes of the coefficients are not very informative in the reported metrics, but a simple transformation leads to a more intuitive interpretation. For a 1-0 variable like FIN, if we simply take e^β, we get the estimated ratio of the expected (mean) survival times for the two groups. Thus, e^0.3428 = 1.41. Therefore, controlling for the other covariates, the expected time to arrest for those who received financial aid is 41 percent greater than for those who did not receive financial aid. (This statement also applies to the median time to arrest, or any other percentile for that matter.) For a quantitative variable like PRIO, we can use the transformation 100(e^β − 1), which gives the percent change in the expected survival time for each one-unit increase in the variable. Thus, 100(exp(−0.0655) − 1) = −6.34. According to the model, then, each additional prior conviction is associated with a 6.34 percent decrease in expected time to arrest, holding other covariates constant. We can also interpret the coefficients for any of the other AFT models discussed in this chapter in this way.

The output line labeled SCALE is an estimate of the σ parameter in equation (4.2), along with its estimated standard error. For some distributions, changes in the value of this parameter can produce qualitative differences in the shape of the hazard function. For the log-normal model, however, changes in σ merely compress or stretch the hazard function.

## ALTERNATIVE DISTRIBUTIONS

In ordinary linear regression, the assumption of a normal distribution for the disturbance term is routinely invoked for a wide range of applications. Yet PROC LIFEREG allows for four additional distributions for ε: extreme value (2 parameter), extreme value (1 parameter), log-gamma, and logistic. For each of these distributions, there is a corresponding distribution for T:

| Distribution of ε | Distribution of T |
|---|---|
| extreme value (2 par.) | Weibull |
| extreme value (1 par.) | exponential |
| log-gamma | gamma |
| logistic | log-logistic |
| normal | log-normal |

Incidentally, all AFT models are named for the distribution of T rather than for the distribution of ε or log T. Because the logistic and normal lead to the log-logistic and log-normal, you might expect that the gamma will lead to the log-gamma. But it is just the reverse. This is one of those unfortunate inconsistencies in terminology that we just have to live with.

What is it about survival analysis that makes these alternatives worth considering? The main reason for allowing other distributions is that they have different implications for hazard functions that may, in turn, lead to different substantive interpretations. The remainder of this section explores each of these alternatives in some detail.

### The Exponential Model

The simplest model that PROC LIFEREG estimates is the exponential model, invoked by DISTRIBUTION=EXPONENTIAL in the MODEL statement. This model specifies that ε has a standard extreme-value distribution and constrains σ = 1. If ε has an extreme-value distribution, then log T also has an extreme-value distribution, conditional on the covariates. This implies that T itself has an exponential distribution, which is why we call it the exponential model. The standard extreme value distribution is also known as a Gumbel distribution or a double exponential distribution. It has a p.d.f. of f(ε) = exp{ε − exp(ε)}. Like the normal distribution, this is a unimodal distribution defined on the entire real line. Unlike the normal, however, it is not symmetrical, being slightly skewed to the left.

As we saw in Chapter 2, “Basic Concepts of Survival Analysis,” an exponential distribution for T corresponds to a constant hazard function, which is the most characteristic feature of this model. However, equation (2.12) expresses the exponential regression model as

log h(t) = β₀* + β₁*x₁ + ... + βₖ*xₖ (4.3)

where the *'s have been added to distinguish these coefficients from those in equation (4.2). Although the dependent variable in equation (4.2) is the log of time, in equation (4.3) it is the log of the hazard. It turns out that the two models are completely equivalent. Furthermore, there is a simple relationship between the coefficients in equation (4.2) and equation (4.3): namely, that βj = −βj* for all j.

The change in signs makes intuitive sense. If the hazard is high, then events occur quickly and survival times are short. On the other hand, when the hazard is low, events are unlikely to occur and survival times are long. It is important to be able to shift back and forth between these two ways of expressing the model so that you can compare results across different computer programs. In particular, because PROC PHREG reports coefficients in log-hazard form, we need to make the conversion in order to compare PROC LIFEREG output with PROC PHREG output.

You may wonder why there is no disturbance term in equation (4.3) (a characteristic it shares with the more familiar logistic regression model). No disturbance term is needed because there is implicit random variation
