10 dummy variables for years as an assistant professor, but a likelihood ratio chi-square test showed no significant difference between that model and the more restricted version shown here. Higher-order polynomials also failed to produce a significant improvement. On the other hand, the chi-square test for comparing the model in Output 7.4 and a model that excluded both YEAR and YEAR2 was 178.98 with 2 d.f.

Article counts had the next largest effect (as measured by the Wald chi-square test); each additional published article is associated with an increase of 7.6 percent in the odds of a promotion. But there is no evidence of any effect of citations, suggesting that it's the quantity of publications that matters in promotions, not the importance or impact of the published work.

Somewhat surprisingly, while there is no effect of the prestige of the institution where a biochemist got his doctorate, there is a substantial effect of the selectivity of his undergraduate institution. Each 1-point increase on the 7-point selectivity scale is associated with a 21 percent increase in the odds of a promotion, controlling for other covariates. There is also a slightly negative effect of the prestige of the current employer, suggesting that it may be harder to get promoted at a more prestigious department.

Notice that once the person-year data set is created, the time-dependent covariates are treated just like fixed covariates. Thus, many models can be estimated with the saved data set without additional data manipulations, making it especially convenient to estimate models with large numbers of time-dependent covariates.

# ISSUES AND EXTENSIONS

In this section, we look at a number of complications and concerns that arise in the analysis of tied data using maximum likelihood methods.

# Dependence Among the Observations?

A common reaction to the methods described in this chapter is that there must be something wrong. In general, when multiple observations are created for a single individual, it's reasonable to suppose that those observations are not independent, thereby violating a basic assumption used to construct the likelihood function. The consequence of dependence is usually biased standard error estimates and inflated test statistics. Even worse, there are different numbers of observations for different individuals, so some appear to get more weight than others.