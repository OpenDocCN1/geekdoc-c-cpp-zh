![](bbox=[0.22, 0.12, 0.6, 0.38])

# FIGURE 11.5 Histogram of data

The bins in a histogram are not necessarily all of the same width. Histograms are used for statistical analyses on data; more statistics will be covered in Chapter 12.

MATLAB has a function, pie, that will create a pie chart. Calling the function with the form pie(vec) draws a pie chart using the percentage of each element of vec of the whole (the sum). It shows these starting from the top of the circle and going around counterclockwise. For example, the first value in the vector [11 14 8 3 11], 11 is 30% of the sum, 14 is 38% of the sum, and so forth, as shown in Figure 11.6.

```
>> pie([11 14 8 3 11])
```

![](bbox=[0.12, 0.63, 0.45, 0.89])

# FIGURE 11.6 Pie chart showing percentages

![](bbox=[0.55, 0.63, 0.9, 0.89])

# FIGURE 11.7 Pie chart with labels from a cell array