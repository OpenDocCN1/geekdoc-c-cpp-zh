
The covariates describing the biochemists' graduate and undergraduate institutions are constant over time, but article counts, citation counts, and employer prestige all vary with time. The citation counts, taken from Science Citation Index (Institute for Scientific Information), are sometimes interpreted as a measure of the quality of a scientist's published work, but it may be more appropriate to regard them as a measure of the impact on the work of other scientists. The first and most complicated step is to convert the file of 301 persons into a file of person-years. The following DATA step accomplishes that task:

```
DATA rankyrs;
INFILE 'c:rank.dat';
INPUT dur event undergrad phdmed phdprest arti-art10
      cit1-cit10 prest1 prest2 jobtime;
ARRAY arts(*) arti-art10;
ARRAY cits(*) cit1-cit10;
IF jobtime=. THEN jobtime=11;
DO year=1 TO dur;
   IF year=dur THEN promo=event;
   ELSE promo=0;
   IF year GE jobtime THEN prestige=prest2;
   ELSE prestige=prest1;
   articles=arts(year);
   citation=cits(year);
   OUTPUT;
END;
RUN;
```

This DATA step has the same basic structure as the one for the job duration data. The DO loop creates and outputs a record for each person-year, for a total of 1,741 person-years. Within the DO loop, the dependent variable (PROMO) is assigned a value of 1 if a promotion occurred in that person-year; otherwise, PROMO has a value of 0.

What's new is that the multiple values of each time-dependent covariate must be read into a single variable for each of the person-years. For the article and citation variables, which change every year, we create arrays that enable us to refer to, say, articles in year 3 as ARTS(3). For the two job prestige variables, we must test to see whether the current year (in the DO loop) is greater than or equal to the year in which a change occurred. If it is, we assign the later value to the variable PRESTIGE; otherwise, PRESTIGE is assigned the earlier value. Note that for this to work, we recode the JOBTIME variable so that missing values (for people who didn't have a second employer) are recoded as 11. That way the DO loop index, which has a maximum value of 10, never equals or exceeds this value.

Now we can proceed to estimate regression models. For academic promotions, which usually take effect at the beginning of an academic year, it makes sense to view time as being truly discrete. A logit model, then, seems entirely appropriate. Using PROC LOGISTIC, we specify the model with a quadratic effect of YEAR:

```
PROC LOGISTIC DATA=rankyrs;
MODEL promo(DESC)=undgrad phdmed phdprest articles citation prestige year*year;
RUN;
```

### Output 7.4 Estimates of Logit Model for Academic Promotions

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

### Odds Ratio Estimates

| Effect | Point Estimate | 95% Wald Confidence Limits |
|---|---|---|
| undgrad | 1.214 | 1.072 1.375 |
| phdmed | 0.790 | 0.564 1.106 |
| phdprest | 1.027 | 0.856 1.233 |
| articles | 1.076 | 1.039 1.115 |
| citation | 1.000 | 0.998 1.003 |
| prestige | 0.776 | 0.621 0.970 |

Output 7.4 shows the results. Not surprisingly, there is a strong effect of number of years as an assistant professor. The odds of a promotion increase rapidly with time, but at a decreasing rate; there is actually some evidence of a reversal after 7 years. I also estimated a model with a set of 10 dummy variables for years as an assistant professor, but a likelihood ratio chi-square test showed no significant difference between that model and the more restricted version shown here. Higher-order polynomials also failed to produce a significant improvement. On the other hand, the chi-square test for comparing the model in Output 7.4 and a model that excluded both YEAR and YEAR2 was 178.98 with 2 d.f.

Article counts had the next largest effect (as measured by the Wald chi-square test); each additional published article is associated with an increase of 7.6 percent in the odds of a promotion. But there is no evidence of any effect of citations, suggesting that it's the quantity of publications that matters in promotions, not the importance or impact of the published work.

Somewhat surprisingly, while there is no effect of the prestige of the institution where a biochemist got his doctorate, there is a substantial effect of the selectivity of his undergraduate institution. Each 1-point increase on the 7-point selectivity scale is associated with a 21 percent increase in the odds of a promotion, controlling for other covariates. There is also a slightly negative effect of the prestige of the current employer, suggesting that it may be harder to get promoted at a more prestigious department.

Notice that once the person-year data set is created, the time-dependent covariates are treated just like fixed covariates. Thus, many models can be estimated with the saved data set without additional data manipulations, making it especially convenient to estimate models with large numbers of time-dependent covariates.

## ISSUES AND EXTENSIONS

### Dependence Among the Observations?

A common reaction to the methods described in this chapter is that there must be something wrong. In general, when multiple observations are created for a single individual, it's reasonable to suppose that those observations are not independent, thereby violating a basic assumption used to construct the likelihood function. The consequence of dependence is usually biased standard error estimates and inflated test statistics. Even worse, there are different numbers of observations for different individuals, so some appear to get more weight than others.

While concern about dependence is often legitimate, it is not applicable here. In this case, the creation of multiple observations is not an ad-hoc method; rather, it follows directly from factoring the likelihood function for the data (Allison, 1982). The basic idea is this: In its original form, the likelihood for data with no censoring can be written as a product of probabilities over all $n$ observations, as follows:

```
\(\prod_{j=1}^n Pr(T_i = t_i)\) (7.3)
```

where $T_i$ is the random variable and $t_i$ is the particular value observed for individual $i$. Each of the probabilities in equation (7.3) can be factored in the following way. If $t_i=5$, we have

```
\(Pr(T_i = 5) = P_{i5}(1 - P_{i4})(1 - P_{i3})(1 - P_{i2})(1 - P_{i1})\) (7.4)
```

where, again, $P_{it}$ is the conditional probability of an event at time $t$, given that an event has not already occurred. This factorization follows directly from the definition of conditional probability. Each of the five terms in equation (7.4) behaves as if it came from a distinct, independent observation.

For those who may still be unconvinced, a comparison of the standard errors in Output 5.10 with those in Output 7.2 should be reassuring. They are virtually identical, despite the fact that the partial likelihood estimates in Output 5.10 are based on 100 persons, while the maximum likelihood estimates in Output 7.2 are based on 272 person-years.

This lack of dependence holds only when no individual has more than one event. When events are repeatable, as discussed in Chapter 8, “Heterogeneity, Repeated Events, and Other Topics,” there is a real problem of dependence. But the problem is neither more nor less serious than it is for other methods of survival analysis.

### Handling Large Numbers of Observations

Although the creation of multiple observations for each individual does not violate any assumptions about independence, it may cause practical problems when the number of individuals is large and the time intervals are small. For example, if you have a sample of 1,000 persons observed at monthly intervals over a 5-year period, you could end up with a working data set of nearly 60,000 person-months. While this is not an impossibly large number, it can certainly increase the time you spend waiting for results, thereby inhibiting exploratory data analysis.

If you find yourself in this situation, there are several options you may want to consider:
