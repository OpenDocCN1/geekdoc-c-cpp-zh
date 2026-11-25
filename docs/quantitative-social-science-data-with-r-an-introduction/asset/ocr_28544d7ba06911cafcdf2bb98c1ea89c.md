# Faceting

Faceting, in the ggplot2 context, involves creating separate plots for the different values of our variable(s). Ordinarily, this is done with a categorical (nominal- or ordinal-level) variable, where each plot consists of a single value from the variable. Let's use faceting to create different scatterplots for urban and factor_quintile, where we use pct_employment_deprived on the x-axis and pct_depression on the y-axis. We do this by adding the facet_wrap() function to our code. To do subplots for a third variable, we specify the code as facet_wrap(~urban); - separates the column and row variables, but here we just use a column variable.

```
x11()
ggplot(data=simd) +
  geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depression),
             position="jitter") +
  facet_wrap(~urban)
```

![](bbox=[0.25, 0.41, 0.86, 0.71])

We see that we now have two scatterplots: the left-hand side shows the relationship between employment deprivation and psychiatric prescriptions for rural datazones and the right-hand side shows the relationship for urban datazones.

With faceting we can include a fourth variable where the plots are combinations of the values from both variables. We can use facet_wrap() to do this or we can use facet_grid() which better organises the plot.

```
x11()
ggplot(data=simd) +
  geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depression),
             position="jitter") +
  facet_grid(factor_quintile~urban)
```