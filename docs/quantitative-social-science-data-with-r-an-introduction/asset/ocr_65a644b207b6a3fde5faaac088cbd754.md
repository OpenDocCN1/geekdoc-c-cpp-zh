# Normality

As discussed previously, the normality assumption is not part of BLUE, but it is critical for being able to make inferences about the population from our sample data. If we violate normality and make no corrections, then we are not confident that the results we obtain in our sample necessarily apply to the population. We will consider three different tests for normality: histograms, Q-Q plots, and the Anderson–Darling normality test.

# Histograms.

First, we will create a histogram of the residuals for model.1 using the hist() function. With the histogram we are looking for whether the residuals appear normally distributed. With real data the residuals will never be perfectly normal, and so we need to use our own judgement of how normal they appear.

```
x11()
hist(model.1$residuals,xlab="Residuals",main="")
```

![](bbox=[0.25, 0.46, 0.85, 0.71])

These residuals are not far off being normal, but the non-symmetry implies that our residuals are normally distributed.

# Q-Q Plots.

Next, we will use a Q-Q plot to examine the normality of the residuals. The Q-Q plot graphs whether our model's residuals are the same as theoretical values for residuals in a perfect normal distribution. Each point represents one quantile. When the residuals are the same, they will lie on the 45-degree line. We are looking for how many, in general, of the residuals fall on the line; we almost always get the tails trailing away from the line. Like the histogram, there is no hard-and-fast rule for normality and so it is more of a judgement call.