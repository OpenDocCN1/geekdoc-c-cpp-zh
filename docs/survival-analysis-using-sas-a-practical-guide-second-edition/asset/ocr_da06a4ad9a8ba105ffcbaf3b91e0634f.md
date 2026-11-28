the time of exit from the foster home to the last time of observation, coded as censored if no event occurred at the termination of observation. The MODEL statement then uses the counting process syntax:

```
MODEL (start, finish)*CENSOR(0)=X1 X2;
```

Here, start is the time at which the interval begins (measured from the origin) and finish is the time at which the interval ends. The extension to multiple time outs should be straightforward.

# ESTIMATING SURVIVOR FUNCTIONS

As we have seen, the form of the dependence of the hazard on time is left unspecified in the proportional hazards model. Furthermore, the partial likelihood method discards that portion of the likelihood function that contains information about the dependence of the hazard on time. Nevertheless, it is still possible to get nonparametric estimates of the survivor function based on a fitted proportional hazards model.

When there are no time-dependent covariates, the Cox model can be written as

$S_i(t) = [S_0(t)]^{\exp(\mathbf{x}_i' \boldsymbol{\beta})}$ (5.14)

where $S_i(t)$ is the probability that individual $i$ with covariate values $\mathbf{x}$, survives to time $t$. $S_0(t)$ is called the *baseline survivor function* (that is, the survivor function for an individual whose covariate values are all 0). After $\boldsymbol{\beta}$ is estimated by partial likelihood, $S_0(t)$ can be estimated by a nonparametric maximum likelihood method. With that estimate in hand, you can generate the estimated survivor function for any set of covariate values by substitution into equation (5.14).

In PROC PHREG, this is accomplished with the BASELINE statement and the PLOTS option. The easiest task is to get the survivor function for $\mathbf{x} = \bar{\mathbf{x}}$, the vector of sample means. For the recidivism data set, the SAS code for accomplishing this task is as follows:

```
ODS GRAPHICS ON;
PROC PHREG DATA=recid PLOTS=S;
   MODEL week*arrest(0)=fin age prio
      / TIES=EFRON;
   BASELINE OUT=a SURVIVAL=s LOWER=lcl UPPER=ucl;
RUN;
ODS GRAPHICS OFF;
```