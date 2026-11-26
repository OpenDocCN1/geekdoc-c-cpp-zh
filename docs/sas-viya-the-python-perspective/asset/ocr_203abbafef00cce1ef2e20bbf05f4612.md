![](bbox=[0.1, 0.04, 0.94, 0.55])

Of course, you can display subsets of columns as well using the standard DataFrame syntax.

```
In [38]: tbl[['sepal_length', 'sepal_width']].plot()
Out[38]: <matplotlib.axes._subplots.AxesSubplot at
0x7fa3efc23240>

In [39]: show()
```

Here is a plot of selected columns from the Iris data set: