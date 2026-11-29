# ## 8.6 Creating Series Plots

A series plot is similar to a scatter plot except that instead of marking each data point, SAS connects the data points with a line. Series plots make sense whenever data must be displayed in a particular order. Dates and times of any kind are good candidates for series plots. To create a series plot, use a SERIES statement with this basic form:

```
```
PROC SGPLOT;
   SERIES X=horizontal-variable Y=vertical-variable / options;
```
```

Possible options include

+   - **CURVELABEL = 'text-string'** adds a label for the curve. If you do not specify a text string, then SAS uses the label from the Y variable.
+   - **DATALABEL = variable-name** displays a label for each data point. If you specify a variable name, the values of that variable will be used as labels. If you do not specify a variable name, then the values of the Y variable will be used.
+   - **GROUP = variable-name** specifies a variable to be used for grouping the data. A separate line is created for each unique value of the grouping variable.
+   - **MARKERS** adds a marker for each data point.
+   - **NOMISSINGGROUP** specifies that observations with missing values for the group variable should not be included.
+   - **TRANSPARENCY = n** specifies the degree of transparency for plot line. The value of n must be between 0 (the default) and 1, with 1 being completely transparent and 0 being completely opaque.

Note that SAS will connect the points in the order in which they appear in the data set. To have the points connected properly, your data must be sorted by the horizontal variable. If your data are not already sorted, then use PROC SORT before plotting your data.

**Example** A technical writer collects data about her use of electricity for one day. Each hour she checks her meter and records the number of kilowatt hours used since the last reading. The data include the time (on a 24 hour clock) and the number of kilowatt hours. Note that each line of data contains six readings.

```
```
0 .22 1 .15 2 .17 3 .18 4 .19 5 .23
6 .5 7 .63 8 .61 9 .6 10 .48 11 .45
12 .44 13 .44 14 .39 15 .35 16 .42 17 .47
18 .7 19 .66 20 .7 21 .69 22 .6 23 .4
```
```