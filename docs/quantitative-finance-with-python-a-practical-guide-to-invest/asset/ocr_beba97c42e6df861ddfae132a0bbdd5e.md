a future return, meaning we are making a forecast, and there are several variables that we postulate have some bearing on that future return. That is, we are trying to model something of the following form:

```
r_{t+1} = f(r_t, x_t, ...) + \epsilon_t \quad (3.1)
```

where \( r_{t+1} \) is the next period return, \( r_t \) is the current return in the last period, \( x_t \) is the starting value of a conditioning variable, and \( \epsilon_t \) is the residual that represents the part of the forecasted return that we are unable to explain. \( r_{t+1} \) is often referred to as the dependent variable, whereas \( r_t \) and \( x_t \) are generally referred to as explanatory variables. For example, \( x_t \) could represent the price-to-earnings ratio of a stock, the seasonality of a commodity or some other relevant quantity. It could rely on traditional data sets, or it could leverage alternative data. There are many approaches to trying to handle models like (3.1), however, perhaps the simplest of which is to assume a linear relationship between the variables and use linear regression techniques. This is the technique that we explore further in this section.

As the name implies, in a linear regression model we would assume a linear relationship between the next period’s return, \( r_{t+1} \) and the conditioning variables \( r_t \), \( x_t \), etc. This makes (3.1) become:

```
r_{t+1} = \alpha + \beta_r r_t + \beta_x x_t + \cdots + \epsilon_t \quad (3.2)
```

where \( \beta_r \) and \( \beta_x \) are the coefficients that define the linear relationship between \( r_t \) and \( r_{t+1} \), and \( x_t \) and \( r_{t+1} \), respectively.

In this context, these \( \beta \)’s tell us how much higher or lower we should expect the next period’s returns to be as the value of the conditioning variables, or explanatory variables changes. If the coefficients are low, then we expect similar returns in the next period regardless of the starting values of \( r_t \) and \( x_t \). If the coefficients are large, however, then the starting value of these variables may lead to significantly different return expectations in the next period.

Clearly, as most relationships in finance are quite complex, especially those in which we are making a prediction, there is very little reason to assume that the relationship between the dependent variable and explanatory variables should be linear. The assumption of linearity implicitly assumes that we have transformed our explanatory variables, or signals in such a way that they have a linear relationship with the dependent variable. This means that how we represent the explanatory variables can make a big difference in our success. Under the right transformation a linear relationship may appear, however, this may not be the case if we use the raw value or a different transformation.

In this context, visualization exercises that plot an explanatory variable against a dependent variable can be highly beneficial in gauging whether a linear relationship is appropriate. We should not, in contrast, just blindly assume a linear relationship in all cases. Having said that, the tractable nature of linear regression has undeniable appeal, and as a result linear regression is one of the most commonly used quant