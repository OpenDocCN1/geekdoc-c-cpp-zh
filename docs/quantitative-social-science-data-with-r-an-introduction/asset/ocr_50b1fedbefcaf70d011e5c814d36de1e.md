We first include the qqnorm() function to get our normal Q-Q plot for our residuals from model.1. We then we use the qqline() function to get a line that passes through the first and third quartiles.

```
x11()
qqnorm(model.1$residuals)
qqline(model.1$residuals,col="red")
```

![](bbox=[0.15, 0.28, 0.78, 0.55])

From the plot, we see that a large portion of the residuals lie on the line and, as expected, the tails trail away from the line. However, at the upper end we see there are many points above the line. This suggests our residuals may not be normally distributed.

# Anderson-Darling Normality Test

To be certain of our conclusions, we lastly perform a formal test for normality. One common option to test normality is the Shapiro-Wilk normality test (in R, we use the shapiro.test() function). However, the Shapiro-Wilk test in R can only work if the sample size is between 3 and 5000 observations. The sim dataset has 6976 observations and so we need to find an alternative test. There a host of options we could use, all with positives and negatives, and here we will use the Anderson-Darling normality test. The function is ad.test(), which is part of the nortest package. The null hypothesis is that the residuals are normally distributed, and so we do not want to reject the null.

```
library(nortest)
ad.test(model.1$residuals)
```

Anderson-Darling normality test