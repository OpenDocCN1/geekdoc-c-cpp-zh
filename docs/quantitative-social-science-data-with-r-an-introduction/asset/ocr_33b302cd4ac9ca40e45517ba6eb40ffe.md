# Confidence Intervals

An additional way we can assess statistical significance in R is through confidence intervals. Confidence intervals provide a lower bound and upper bound for our regression coefficients to where our population regression coefficient may actually be. To use confidence intervals, we need to specify what level of confidence we would like to examine. Commonly, people use 95% confidence levels, but sometimes 90% and 99% confidence levels are used by researchers for how confident they wish to be. As Imai (2017) discusses, a confidence interval tells us the range of values that the true value of the parameter (or population coefficient) is expected to appear at different levels of confidence if we were to infinitely repeat the data-generating process. So, a 95% confidence interval tells us that 95% of the time the true value of the parameter is expected to be in the interval. Generally, the smaller the interval, the better our estimate, and vice versa.

```
confint(model.1,level=0.95)
             2.5 %      97.5 %
(Intercept) 11.9657692 12.1988227
pct_employment_deprived 0.4908454 0.5079491
```

We look to see whether the interval (from 2.5% to 97.5%) contains 0 or not. Neither the intercept nor our predictor variable, pct_employment_deprived, contains 0 and thus we can conclude they are both statistically significant. In fact, the conclusions we make about what variables are statistically significant by looking at confidence intervals should be the same as we made from looking at the regression output from R. If they are different then we made a mistake somewhere.

Another situation where researchers often use confidence intervals is with plotting relationships. We can redo the scatterplot from Chapter 10 with pct_depress on the y-axis and pct_employment_deprived on the x-axis. Instead of including se=FALSE in the geom_smooth() function, we specify se=TRUE to have the confidence intervals included in the plot, since the default is se=TRUE, we could also just not include the code. Although we usually refer to these as confidence intervals, a better description would be prediction intervals, since they refer to the predicted effect on y and do not directly deal with statistical significance. We will include mapping= in the ggplot() function, so we do not have to specify it for the other functions.

```
library(ggplot2)
x11()
ggplot(data=simd, mapping=aes(x=pct_employment_deprived, y=pct_depress)) +
  geom_point(positions="jitter") +
  geom_smooth(method="lm", se=TRUE)
```