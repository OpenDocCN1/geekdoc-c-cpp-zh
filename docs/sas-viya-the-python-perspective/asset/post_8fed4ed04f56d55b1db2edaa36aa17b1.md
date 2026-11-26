

| Column | Label | Description |
|---|---|---|
| FmtVar | Formatted Value | Formatted value of the variable (SAS formats) |
| Level | Level | Index of the distinct variable value |
| Frequency | Frequency | Frequency count |

Next, let's visualize the result from the freq action. Similar to the data explorations in the previous section, a Bokeh bar chart is used.

```
In [8]: from bokeh.charts import Bar, output_file, show
...:
...: df = organics['TargetBuy'].freq()
...: p = Bar(df['Frequency'], 'FmtVar',
...:     values='Frequency',
...:     color='#1f77b4', agg='mean', title='',
...:     legend=None,
...:     xlabel='TargetBuy',
...:     ylabel='Frequency'
...: )
...: output_file('bar.html')
...: show(p)
```

You can request multiple frequency tables in a single freq call by adding more variables to the variable list of the CASTable object.

```
In [9]:
organics[['TargetBuy', 'DemAgeGroup', 'DemHomeowner']].freq()
Out[9]:
[Frequency]
```

Frequency for ORGANICS

| | Column | CharVar | FmtVar | Level | Frequency |
|---|---|---|---|---|---|
| 0 | TargetBuy | Bought | Bought | 1 | 418380.0 |
| 1 | TargetBuy | No | No | 2 | 1270568.0 |
| 2 | DemAgeGroup | middle | middle | 1 | 991800.0 |
| 3 | DemAgeGroup | senior | senior | 2 | 532456.0 |
| 4 | DemAgeGroup | unknown | unknown | 3 | 114608.0 |
| 5 | DemAgeGroup | young | young | 4 | 50084.0 |
| 6 | DemHomeowner | No | No | 1 | 1097860.0 |
| 7 | DemHomeowner | Yes | Yes | 2 | 591088.0 |

It is valid to use the freq action on numeric variables as well. The next example uses the freq action to generate a frequency table of the DemAge variable. In this example, the freq action is equivalent to a histogram action with integer binning and a step size set to 1.

```
In [10]: df =
...: organics['DemAge'].freq(includemissing=False)
...:     p = Bar(df['Frequency'], 'FmtVar',
...:         values='Frequency',
...:         color='#1f77b4', agg='mean', title='',
...:         legend=None,
...:         xlabel='Age',
...:         ylabel='Frequency',
...:         bar_width=1,
...:         plot_width=1200, plot_height=600
...:     )
...:     output_file('bar.html')
...:     show(p)
```

![](img/69849ce92238e837aae657650debea64_255_0.png)

You can see that the age of the customers in this data set has a mode of 51, and it is skewed to the left. The minimum age is 18 and the maximum age is 79. From the distinct action, we also learn that this variable has a lot of missing values. So it is also helpful to enable the includemissing flag to display a missing bar on the bar chart.

```
In [11]: df =
...: organics['DemAge'].freq(includemissing=True)
...:
...: p = Bar(df['Frequency'], 'FmtVar',
...:     values='Frequency',
...:     color='#1f77b4', agg='mean', title='',
...:     xlabel='Age',
...:     ylabel='Frequency',
...:     bar_width=1,
...:     plot_width=1200, plot_height=600
...: )
...: output_file('bar.html')
...: show(p)
```

![](img/69849ce92238e837aae657650debea64_256_0.png)

## Top K

The freq action returns a complete one-way frequency table. For high cardinality categorical variables, computation of the entire frequency tables might be time-consuming. In this case, the simple action set also provides a topk action to generate partial frequency tables.

```
In [12]: organics['purchase_12mon'].topk(topk=5,
...: bottomk=0)
Out[12]:
[Topk]
```

### Top and Bottom Distinct Values for ORGANICS

| | Column | FmtVar | Rank |
|---|---|---|---|
| 0 | purchase_12mon | 4684.88 | 1 |
| 1 | purchase_12mon | 4653.49 | 2 |
| 2 | purchase_12mon | 4646.95 | 3 |
| 3 | purchase_12mon | 4641.13 | 4 |
| 4 | purchase_12mon | 4631.91 | 5 |

[TopkMisc]

### Miscellaneous Information on Distinct Values for ORGANICS

|   | Column | N | TruncatedTopk | TruncatedBtmk | Score |
|---|---|---|---|---|---|
| 0 | purchase_12mon | 61444 | 0 | 0 | |

Unlike the freq action, the topk action produces two output tables instead of one output table. The first table contains the top or bottom values of the input variables, and the second table contains a brief report for each input variable. You can loop through the CASResults object to obtain the name of each table and its columns.

```
In [13]: result = organics['purchase_12mon'].topK(topk=5,
...: bottomk=0)
...: for df in result:
...:     print(df + ' table has: ' +
...:         ', '.join(result[df].columns.values))
```

Topk table has: Column, NumVar, Rank
TopkMisc table has: Column, N, TruncatedTopk, TruncatedBtmk, ScoreOther

Similar to the freq action, the topk action can be used to work on more than one variable and to compute both the bottom and top values of the variables. Simply specify the preferred variables when you subset the CASTable object, and specify the topk and bottomk parameters.

```
In [14]:
organics[['purchase_12mon','DemAge']].topK(topk=5,
...: bottomk=5)
Out[14]:
[Topk]
```

### Top and Bottom Distinct Values for ORGANICS

|   | Column | FmtVar | Rank |
|---|---|---|---|
| 0 | purchase_12mon | 4684.88 | 1 |
| 1 | purchase_12mon | 4653.49 | 2 |
| 2 | purchase_12mon | 4646.95 | 3 |
| 3 | purchase_12mon | 4641.13 | 4 |
| 4 | purchase_12mon | 4631.91 | 5 |
| 5 | purchase_12mon | 3826 | 61444 |
| 6 | purchase_12mon | 3833 | 61443 |
| 7 | purchase_12mon | 3849 | 61442 |
| 8 | purchase_12mon | 3850 | 61441 |
| 9 | purchase_12mon | 3851 | 61440 |
| 10 | DemAge | 79 | 1 |
| 11 | DemAge | 78 | 2 |
| 12 | DemAge | 77 | 3 |
| 13 | DemAge | 76 | 4 |
| 14 | DemAge | 75 | 5 |
| 15 | DemAge | . | 63 |
| 16 | DemAge | 18 | 62 |
| 17 | DemAge | 19 | 61 |
| 18 | DemAge | 20 | 60 |
| 19 | DemAge | 21 | 59 |

[TopkMisc]

### Miscellaneous Information on Distinct Values for ORGANICS

|   | Column | N | TruncatedTopk | TruncatedBtmk | Score |
|---|---|---|---|---|---|
| 0 | purchase_12mon | 61444 | 0 | 0 | |
| 1 | DemAge | 63 | 0 | 0 | |

The smallest reported value of DemAge is NaN. By default, the includemissing flag for the topk action is enabled, and missing values are always treated as the lowest machine value by topk. This is the reason NaN is reported as the bottom value of DemAge in the preceding example. To disable reporting NaN as the bottom value, set includemissing to False.

The topk action is not only used to report the smallest and largest values of a variable, but also to report the levels of a categorical variable with the largest or smallest values with respect to another score variable. In the following example, the topk action is used to return the top and bottom rich TV regions with respect to customers' affluence score:

```
In [15]: organics['DemTVReg'].topk(topk=3, bottomk=3,
...:     weight='DemAffl',
...:     agg='mean')
```

```
Out[15]:
[Topk]
```

### Top and Bottom Distinct Values for ORGANICS

| | Column | FmtVar | Rank | Score |
|---|---|---|---|---|
| 0 | DemTVReg | Unknown | 1 | 8.968397 |
| 1 | DemTVReg | East | 2 | 8.921506 |
| 2 | DemTVReg | Yorkshire | 3 | 8.752555 |
| 3 | DemTVReg | Ulster | 14 | 8.493976 |
| 4 | DemTVReg | N East | 13 | 8.512684 |
| 5 | DemTVReg | N West | 12 | 8.533601 |

[TopkMisc]

### Miscellaneous Information on Distinct Values for ORGANICS

| Column | N | TruncatedTopk | TruncatedBtmk | ScoreOther |
|---|---|---|---|---|
| DemTVReg | 14 | 0 | 0 | 8.716037 |

The first result table shows that Unknown, East, and Yorkshire are the top three TV Regions with the highest average affluence scores 8.97, 8.92, and 8.75. TV Regions Ulster, N East, and N West are the bottom three TV Regions with the lowest average affluence scores 8.49, 8.51, and 8.53. The second table also indicates that there are 14 TV Regions in this data set, and the average affluence score for other TV regions (ScoreOther column) is 8.72.

You can also apply aggregators other than sample average in the topk action. For example, let's get the TV regions with the highest and lowest total sales amounts.

```
In [16]: organics['DemTVReg'].topK(topk=3, bottomk=3,
...:     weight='purchase_3mon',
...:     agg='sum')
```

```
Out[16]:
[Topk]
```

### Top and Bottom Distinct Values for ORGANICS

| | Column | FmtVar | Rank | Score |
|---|---|---|---|---|
| 0 | DemTVReg | London | 1 | 4.468443e+08 |
| 1 | DemTVReg | Midlands | 2 | 2.255111e+08 |
| 2 | DemTVReg | S & S East | 3 | 1.765412e+08 |
| 3 | DemTVReg | Border | 14 | 1.465313e+07 |
| 4 | DemTVReg | Ulster | 13 | 1.919992e+07 |
| 5 | DemTVReg | N Scot | 12 | 2.374323e+07 |

[TopkMisc]

### Miscellaneous Information on Distinct Values for ORGANICS

| | Column | N | TruncatedTopk | TruncatedBtmk | ScoreOther |
|---|---|---|---|---|---|
| 0 | DemTVReg | 14 | 0 | 0 | 6.980542e+08 |

The aggregators that are supported by the topk action are max, mean, min, n, and sum.

## Cross Tabulations

Crosstab is another useful action from the simple action set for categorical data exploration. This action requires a row variable and a col variable to generate a two-way frequency table.

```
In [17]: result = organics.crosstab(row='DemAgeGroup',
...:     col='DemGender')
...: result
```

```
Out[17]:
[Crosstab]
```

| | DemAgeGroup | Col1 | Col2 | Col3 |
|---|---|---|---|---|
| 0 | middle | 550240.0 | 258172.0 | 183388.0 |
| 1 | senior | 278312.0 | 143412.0 | 110732.0 |
| 2 | unknown | 61864.0 | 30172.0 | 22572.0 |
| 3 | young | 32908.0 | 10184.0 | 6992.0 |

The crosstab output table has a DemAgeGroup column that indicates the levels of the row variable (DemAgeGroup) in the two-way frequency

