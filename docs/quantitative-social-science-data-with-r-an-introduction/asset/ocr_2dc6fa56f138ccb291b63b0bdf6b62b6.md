# SCATTERPLOTS

If we have _interval-_ and _ratio-level x_ and _y_ variables, _scatterplots_ are the preferred visualisation technique. In this section, we will do a series of scatterplots using the basic R plot and _ggplot_.

Here we will use the percentage of psychiatric prescriptions by datazone (_pct_depress_) as our y-axis variable and percentage of people in a datazone that are employment deprived (_pct_employment_deprived_) on the x-axis. The _pct_employment_deprived_ variable measures the percentage of people in a datazone receiving incapacity benefits, employment and support allowance, or severe disablement allowance – essentially financial support from the government due to being unable to work.

# Basic Scatterplot

First, let’s use the built-in R function `plot()`. In the argument, we need to first list the _y_ variable and then the _x_ variable, separated by ~.

```
plot(pct_depress ~ pct_employment_deprived, simd)
```

![](bbox=[0.253, 0.443, 0.885, 0.703])

This is as basic as we can get. It shows a positive relationship between employment deprivation and the percentage of psychiatric prescriptions in a datazone.

# Scatterplots with ggplot

We will start with a basic scatterplot using `ggplot()`. Again, we first tell R what the basis of the plot will be and then we use the `geom_point()` function to create the scatterplot. We also need to specify what the _x_ and _y_ variables are in the `aes()` argument.

```
x11()
ggplot(data=simd) +
geom_point(mapping=aes(x=pct_employment_deprived,y=pct_depress))
```