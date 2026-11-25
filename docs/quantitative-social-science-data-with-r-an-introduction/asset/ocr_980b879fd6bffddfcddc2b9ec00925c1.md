# What do you see now?

Lastly, let's create a histogram with two variables and labels. To do so, we again use the labs() function.

```
x11()
ggplot(data=simd) +
geom_histogram(mapping = aes(pct_depres, fill=urban),
binwidth=1) +
labs(x="Percentage Prescribed Psychiatric Medication", y="Frequency",
title="Psychiatric Medication by Urban/Rural Scottish Datazones",
fill="Community Type")
```

![](bbox=[0.28, 0.345, 0.75, 0.65])

# BOX PLOTS

Box plots provide a simple way to visualise the relationship between an _interval/ratio variable_ and a _nominal/ordinal variable_. Many researchers prefer using box plots to describe relationships because the plots provide five summary statistics: minimum, maximum, median, first quartile or 25th percentile, and third quartile or 75th percentile (the difference between the latter two is known as the inter-quartile range (IQR)).⁷⁵

Let's quickly go through two ways of creating box plots. First, we will do a box plot using R's default `boxplot()` function. We need to put the y-axis variable first and then separate the x-axis variable using ~, then we specify the dataset we are using.

```
boxplot (pct_depress~urban, data=simd)
```

> 'Another and increasingly popular option is violin plots that combine box plots with density plots.