```
mean(vfraud$cases)
```

```
[1] 0.72
```

We see that the mean number of news articles on voter fraud is 13.3 articles and the mean number of cases is 0.72 cases.

Note that, like other statistical programs, R will often let us use certain statistics in situations where we probably should not. For example, we probably should not look at the mean for our recoded variable `totalcat` since it is a five-category ordinal variable (where one of the categories has no observations), but R will still let us ask for the mean.

```
mean(vfraud$totalcat)
```

```
[1] 1.9
```

We see that the mean for `totalcat` is 1.9. What does that mean? There is no obvious answer, and for us in this situation it makes no sense. We need to be mindful of what statistics we can and cannot use, depending on the level of measurement of a variable and the variable's values.

# When to Use the Mode, Median, and Mean

We can summarise when to use the mode, median, and mean as follows:

![](bbox=[0.08, 0.55, 0.15, 0.62])

+   - Nominal-Level Variable: mode
+   - Ordinal-Level Variable: mode, median
+   - 'High' Ordinal-Level Variable (7+ Categories): mode, median, mean
+   - Interval or Ratio-Level Variable: mode, median, mean

# MEASURES OF DISPERSION

Measures of dispersion convey information about the variability in our data. These measures basically tell us how the observations in our variables are spread out. These measures are often more important and informative than measures of central tendency. The best practice is to combine measures of central tendency with measures of dispersion to gain a complete picture of our data and variables. In this section, we will focus on three measures of dispersion: the minimum/maximum (range), variance, and standard deviation.

# Minimum/Maximum (Range)

The range is simply the maximum value minus the minimum value of a variable. I do not find knowing the value of a variable's range very informative, but knowing the minimum and maximum values can be. The minimum and maximum provide the boundaries of a variable and together are informative when considering other statistics such as the median and mean.