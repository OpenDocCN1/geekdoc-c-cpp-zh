

![](img/69849ce92238e837aae657650debea64_231_0.png)

Sometimes it is useful to summarize your data by segments, which is accomplished with the groupby parameter.

```python
In [11]: organics.groupby='DemGender'
   ...: result = organics.summary(inputs='DemAge')
```

The groupby parameter groups the data into three segments for DemGender: F, M, or U. Also, it summarizes the column DemAge for each data segment, respectively. The summary statistics are returned in three different DataFrames.

```python
In [12]: list(result.keys())
Out[12]: ['ByGroupInfo', 'ByGroup1.Summary',
'ByGroup2.Summary',
'ByGroup3.Summary']
```

In this case, the summary action also returns a table called ByGroupInfo that provides basic information about the by groups.

```python
In [13]: result['ByGroupInfo']
Out[13]:
ByGroupInfo
```

| | DemGender | DemGender_f__key__ |
|---|---|---|
| 0 | F | F |
| 1 | M | M |
| 2 | U | U |

To merge these tables into one result table, use the CASResults concat_bygroups method. It returns a new CASResults object with all by-group tables that are concatenated.

```python
In [14]: result2 = result.concat_bygroups()
....: result2['Summary']
[['N','Min','Mean','Max','Std']]
```

# Out[14]:
Descriptive Statistics for ORGANICS

| DemGender | N | Min | Mean | Max | Std |
|---|---|---|---|---|---|
| F | 861460.0 | 18.0 | 52.880723 | 79.0 | 13.546649 |
| M | 411768.0 | 18.0 | 54.535807 | 79.0 | 12.817555 |
| U | 301112.0 | 18.0 | 55.408884 | 79.0 | 12.504695 |

When you specify a group-by variable, the summary action does not require any data shuffle to summarize data by segments. In fact, you can have as many group-by variables as you need. For example, the next action call summarizes DemAge by two columns: DemGender and DemHomeowner.

```python
In [15]: varlist='DemAge'
....: organics.groupby=['DemGender','DemHomeowner']
....: result =
organics.summary(inputs=varlist).concat_bygroups()
....: result['Summary'][['N','Min','Mean','Max','Std']]
```

Out[15]:

Descriptive Statistics for ORGANICS

| | | N | Min | Mean | Max |
|---|---|---|---|---|---|
| DemGender | | | | | |
| DemHomeowner | | | | | |
| F | No | 560471.0 | 18.0 | 52.883482 | 79.0 |
| | Yes | 300989.0 | 18.0 | 52.875587 | 79.0 |
| M | No | 267238.0 | 18.0 | 54.525262 | 79.0 |
| | Yes | 144530.0 | 18.0 | 54.555303 | 79.0 |
| U | No | 195894.0 | 18.0 | 55.414745 | 79.0 |
| | Yes | 105218.0 | 18.0 | 55.397974 | 79.0 |

In this example, we concatenate the by-group tables and automatically assign the levels of the group-by variables as the indices of the underlying Pandas DataFrame. The index is shown below:

```python
In [16]: result['Summary'].index
Out[16]:
MultiIndex(levels=[['F', 'M', 'U'], ['No', 'Yes']],
           labels=[[0, 0, 1, 1, 2, 2], [0, 1, 0, 1, 0,
           1]],
           names=['DemGender', 'DemHomeowner'])
```

To remove the grouping variables from the CASTable object, you can use either the Python del statement or the CASTable del_params method. After the grouping variables are removed, the summary action computes summary statistics for the entire data set.

```python
In [17]: del organics.groupby
```

You can also use

```python
In [18]: organics.del_param('groupby')
```

## Histograms

Histograms are another useful visualization tool for summarizing continuous data. A histogram is an estimate of the probability distribution of a continuous variable by _equal-distance binning_. The CAS dataPreprocess action set provides a histogram action. In the next example, we execute the histogram action for the DemAge column:

```python
In [19]: result = organics.histogram(
   ...:     reqpacks=[{'nicebinning':False, 'nbins':10}],
   ...:     inputs=['Purchase_3mon']
   ...: )
```

```python
In [20]: result['BinDetails']
Out[20]:
```

Bin Details for ORGANICS

| Variable | BinSetId | BinId | BinLowerBnd | BinUpperBnd |
|---|---|---|---|---|
| purchase_3mon | 1 | 1 | 698.440 | 747.402 |
| purchase_3mon | 1 | 2 | 747.402 | 796.364 |
| purchase_3mon | 1 | 3 | 796.364 | 845.326 |
| purchase_3mon | 1 | 4 | 845.326 | 894.288 |
| purchase_3mon | 1 | 5 | 894.288 | 943.250 |
| purchase_3mon | 1 | 6 | 943.250 | 992.212 |
| purchase_3mon | 1 | 7 | 992.212 | 1041.174 |
| purchase_3mon | 1 | 8 | 1041.174 | 1090.136 |
| purchase_3mon | 1 | 9 | 1090.136 | 1139.098 |
| purchase_3mon | 1 | 10 | 1139.098 | 1188.060 |

| BinWidth | NInBin | Mean | Std | Min | Max |
|---|---|---|---|---|---|
| 48.962 | 45 | 735.920444 | 11.629722 | 698.44 | 747.30 |
| 48.962 | 1802 | 783.902153 | 10.767204 | 747.72 | 796.3 |
| 48.962 | 28782 | 830.094716 | 12.081154 | 796.37 | 845.32 |
| 48.962 | 193828 | 875.761523 | 13.155664 | 845.33 | 894.26 |
| 48.962 | 529051 | 921.156725 | 13.782269 | 894.29 | 943.24 |
| 48.962 | 597872 | 966.341785 | 13.869978 | 943.25 | 992.21 |
| 48.962 | 279514 | 1011.694702 | 13.360849 | 992.22 | 1041.17 |
| 48.962 | 53719 | 1057.383763 | 12.429201 | 1041.18 | 1090.12 |
| 48.962 | 4214 | 1103.745873 | 11.365814 | 1090.14 | 1139.07 |
| 48.962 | 121 | 1151.365785 | 10.677088 | 1139.32 | 1188.06 |

| MidPoint | Percent |
|---|---|
| 722.921 | 0.002664 |
| 771.883 | 0.106694 |
| 820.845 | 1.704138 |
| 869.807 | 11.476256 |
| 918.769 | 31.324292 |
| 967.731 | 35.399077 |
| 1016.693 | 16.549592 |
| 1065.655 | 3.180619 |
| 1114.617 | 0.249504 |
| 1163.579 | 0.007164 |

Each row of the BinDetails output contains the binning information for a specific bin, including the lower and upper bounds, the bin width, and summary statistics per bin such as counts, averages, standard deviations, minimums, maximums and midpoints. You can also use the Bokeh package to create a histogram.

```python
In [21]: p = Bar(result['BinDetails'], 'MidPoint',
values='Percent',
color='#1f77b4', agg='mean', title='',
legend=None,
xlabel = 'Purchase_3mon',
ylabel = 'Percent'
)
output_file('bar.html')
show(p)
```

![](img/69849ce92238e837aae657650debea64_236_0.png)

In the preceding example, we set nicebinning to False, which is an option to request coarser upper bounds and lower bounds. Such a calculation usually returns nicer cutpoints for visualization and interpretation. A setting of True for nicebinning generates the following Bokeh visualization:

![](img/69849ce92238e837aae657650debea64_237_0.png)

Compared to the previous graph, the nicebinning option allows bounds only at a step size of 100, which is determined automatically by the range of the variable Purchase_3mon. Sometimes you need to increase the number of bins when you use the nicebinning option to get a better understanding of the data. In this example, let us change the number of bins from 10 to 25.

```python
In [22]: result= organics.histogram(
    ...:     reqpacks=[{'nicebinning':True, 'nbins':25}],
    ...:     inputs=['Purchase_3mon']
    ...: )
```

```python
In [23]: p = Bar(result['BinDetails'], 'MidPoint',
values='Percent',
color='#1f77b4', agg='mean', title='',
legend=None,
xlabel = 'Purchase_3mon',
ylabel = 'Percent'
)
output_file('bar.html')
show(p)
```

![](img/69849ce92238e837aae657650debea64_238_0.png)

In this example, 25 is chosen as the step size. The histogram action also enables you to set the bins manually. For example, you can force a fixed bin width of 50. In this case, you don't need to specify a number of bins because it is determined automatically.

```python
In [24]: result = organics.histogram(
   ...:     reqpacks=[{'binwidth':50}],
   ...:     inputs=['Purchase_3mon']
   ...: )
```

```python
In [25]: p = Bar(result['BinDetails'], 'MidPoint',
values='Percent',
color='#1f77b4', agg='mean', title='',
legend=None,
xlabel='Purchase_3mon',
ylabel='Percent'
)
output_file('bar.html')
show(p)
```

![](img/69849ce92238e837aae657650debea64_239_0.png)

Similar to the summary action, the histogram action also supports group-by processing. You can request a histogram for each data segment that is defined by a set of group-by columns.

```python
In [26]: organics.groupby = ['DemGender', 'DemAgeGroup']
  ...: result = organics.histogram(
  ...:   reqpacks=[{'nicebinning':False, 'nbins':20}],
  ...:   inputs=['DemAffl'])
  ...: )
...: list(result.keys())
Out[26]:
['ByGroupInfo',
'ByGroup1.BinDetails',
'ByGroup2.BinDetails',
'ByGroup3.BinDetails',
'ByGroup4.BinDetails',
'ByGroup5.BinDetails',
'ByGroup6.BinDetails',
'ByGroup7.BinDetails',
'ByGroup8.BinDetails',
'ByGroup9.BinDetails',
'ByGroup10.BinDetails',
'ByGroup11.BinDetails',
'ByGroup12.BinDetails']
```

Except for the ByGroupInfo table, each result table contains the histogram statistics for one by group. The ByGroupInfo table provides an overview of the by-group levels:

```python
In [27]: result['ByGroupInfo']
Out[27]:
ByGroupInfo
```

| | DemGender | DemGender_f | DemAgeGroup | DemAgeGroup_f | _key_ |
|---|---|---|---|---|---|
| 0 | F | F | middle | middle | Fmiddle |
| 1 | F | F | senior | senior | Fsenior |
| 2 | F | F | unknown | unknown | Funknown |
| 3 | F | F | young | young | Fyoung |
| 4 | M | M | middle | middle | Mmiddle |
| 5 | M | M | senior | senior | Msenior |
| 6 | M | M | unknown | unknown | Munknown |
| 7 | M | M | young | young | Myoung |

