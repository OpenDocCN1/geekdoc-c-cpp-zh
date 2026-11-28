```
OUTPUT;
END;
RUN;
```

To implement the method of robust standard errors, you can use PROC SURVEY LOGISTIC with the CLUSTER statement:

```
PROC SURVEYLOGISTIC DATA=discrete;
MODEL term(DESC)=prestige logsal ed seq time time*time;
CLUSTER id;
RUN;
```

Notice that, unlike the PROC PHREG models, it's important to include the time since the last event as a covariate. (Actually, I've allowed for a quadratic function by including both TIME and TIME squared.) In PROC PHREG, dependence on time is automatically allowed via the d(t) function. As expected, the results in Output 8.11 are very similar to those in Output 8.5. If you prefer to estimate a proportional hazards model rather than a logit model, just put the / LINK=CLOGLOG option in the MODEL statement.

# Output 8.11 PROC SURVEYLOGISTIC with Robust Standard Errors

| Parameter | DF | Estimate | Standard Error | Wald Chi-Square | Pr > ChiSq |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Intercept | 1 | -0.4169 | 0.6629 | 0.3954 | 0.5295 |
| prestige | 1 | -0.0894 | 0.00840 | 113.2848 | < .0001 |
| logsal | 1 | -0.6253 | 0.1807 | 11.9773 | 0.0005 |
| ed | 1 | 0.2114 | 0.0602 | 12.3411 | 0.0004 |
| seq | 1 | 0.3317 | 0.0385 | 74.2487 | < .0001 |
| time | 1 | 0.4012 | 0.0857 | 21.9219 | < .0001 |
| time*time | 1 | -0.0162 | 0.00492 | 10.8633 | 0.0010 |

Random-effects models (for either link function) can be estimated with PROC NLMIXED, although the syntax is a little simpler than what we used for the Weibull model earlier in this chapter. Even easier is PROC GLIMMIX, which has a much simpler syntax than PROC NLMIXED. Here is the code:

```
PROC GLIMMIX DATA=discrete METHOD=QUAD;
MODEL term=prestige logsal ed seq time
/DIST=BIN SOLUTION LINK=LOGIT;
RANDOM INTERCEPT / SUBJECT=id;
RUN;
```