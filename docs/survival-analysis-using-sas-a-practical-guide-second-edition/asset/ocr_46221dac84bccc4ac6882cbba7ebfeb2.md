# Output 5.29 Hazard Ratios for FIN by AGE

| Description | Point Estimate | 95% Profile Likelihood Confidence Limits |
|---|---|---|
| fin Unit=1 At age=20 | 0.866 | 0.559 1.333 |
| fin Unit=1 At age=25 | 0.557 | 0.351 0.854 |
| fin Unit=1 At age=30 | 0.358 | 0.157 0.743 |
| fin Unit=1 At age=35 | 0.230 | 0.065 0.701 |
| fin Unit=1 At age=40 | 0.148 | 0.027 0.676 |

Results are shown in Output 5.29. At age 20, the hazard ratio is not significantly different from 1 (as indicated by the 95% confidence interval, which includes 1). For later ages, all the odds ratios are significantly different from 1. The differences are striking. At age 25, receipt of financial aid reduces the hazard of arrest by 44 percent. At age 40, receipt of financial aid reduces the hazard by 85 percent.

# BAYESIAN ESTIMATION AND TESTING

Beginning with SAS 9.2, PROC PHREG can do a Bayesian analysis of the Cox regression model. We discussed Bayesian analysis for PROC LIFEREG in the last section of Chapter 4. Because the theory, syntax, and output for Bayesian analysis are virtually identical for these two procedures, I will not go into all the details here.

As with PROC LIFEREG, requesting a Bayesian analysis in PROC PHREG can be as simple as including the BAYES statement after the MODEL statement. Here's how to do it for the recidivism data:

```
PROC PHREG DATA=my.recid;
MODEL week*arrest(0)=fin age race wexp mar paro prio;
BAYES;
RUN;
```

The default is to use non-informative priors for the coefficients and to produce 10,000 random draws from the posterior distribution using a Gibbs sampler algorithm. Output 5.30 displays some key summary statistics for the posterior distribution of the regression coefficients.