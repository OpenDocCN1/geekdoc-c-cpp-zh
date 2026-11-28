loop index, which has a maximum value of 10, never equals or exceeds this value.

Now we can proceed to estimate regression models. For academic promotions, which usually take effect at the beginning of an academic year, it makes sense to view time as being truly discrete. A logit model, then, seems entirely appropriate. Using PROC LOGISTIC, we specify the model with a quadratic effect of YEAR:

```
PROC LOGISTIC DATA=rankyrs;
MODEL promo(DESC)=undgrad phdmed phdprest articles citation prestige year*year;
RUN;
```

# Output 7.4 Estimates of Logit Model for Academic Promotions

| Parameter | DF | Estimate | Standard Error | Wald Chi-Square | Pr > ChiSq |
|---|---|---|---|---|---|
| Intercept | 1 | -8.4845 | 0.7756 | 119.6539 | <.0001 |
| undgrad | 1 | 0.1939 | 0.0635 | 9.3236 | 0.0023 |
| phdmed | 1 | -0.2357 | 0.1718 | 1.8830 | 0.1700 |
| phdprest | 1 | 0.0271 | 0.0932 | 0.0843 | 0.7715 |
| articles | 1 | 0.0734 | 0.0181 | 16.3702 | <.0001 |
| citation | 1 | 0.000126 | 0.00131 | 0.0091 | 0.9238 |
| prestige | 1 | -0.2535 | 0.1138 | 4.9628 | 0.0259 |
| year | 1 | 2.0818 | 0.2338 | 79.3132 | <.0001 |
| year*year | 1 | -0.1586 | 0.0203 | 61.0097 | <.0001 |

Odds Ratio Estimates

| Effect | Point Estimate | 95% Wald Confidence Limits |
|---|---|---|
| undgrad | 1.214 | 1.072 1.375 |
| phdmed | 0.790 | 0.564 1.106 |
| phdprest | 1.027 | 0.856 1.233 |
| articles | 1.076 | 1.039 1.115 |
| citation | 1.000 | 0.998 1.003 |
| prestige | 0.776 | 0.621 0.970 |

Output 7.4 shows the results. Not surprisingly, there is a strong effect of number of years as an assistant professor. The odds of a promotion increase rapidly with time, but at a decreasing rate; there is actually some evidence of a reversal after 7 years. I also estimated a model with a set of