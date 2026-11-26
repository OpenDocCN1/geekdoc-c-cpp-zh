
| Petal | 3 | 15.2 | 16.7 | sepal / petal | Sepal / |
|---|---|---|---|---|---|
| Petal | 4 | 13.6 | 15.2 | sepal / petal | Sepal / |
| Petal | | | | | |

Now that we have seen that we can filter our data and create computed columns, let's look at the topic of grouping data by data values.

## By Group Processing

Many analytic actions and Pandas DataFrame methods support grouping by values in one or more columns in a table. There are a couple of ways to apply by grouping in CASTable objects, one of which is borrowed from the DataFrame API.

The most direct way of applying by groupings to a CASTable object is to use the groupby parameter. We'll start with the Iris table for this example.

```
In [100]: tbl.set_param('groupby', ['species'])
```

```
In [101]: tbl
Out[101]: CASTable('DATA.IRIS',
caslib='CASUSER(username)',
groupby=['species'])
```

Now that we have some grouping variables set, we'll run the summary action.

```
In [102]: tbl.summary(subset=['min', 'max'])
Out[102]:
[ByGroupInfo]
```

| | species | species_f | _key_ |
|---|---|---|---|
| 0 | setosa | setosa | setosa |
| 1 | versicolor | versicolor | versicolor |
| 2 | virginica | virginica | virginica |

### [ByGroup1.Summary]

### Descriptive Statistics for DATA.IRIS

| species | Column | Min | Max |
|---|---|---|---|
| setosa | sepal_length | 4.3 | 5.8 |
| setosa | sepal_width | 2.3 | 4.4 |
| setosa | petal_length | 1.0 | 1.9 |
| setosa | petal_width | 0.1 | 0.6 |

### [ByGroup2.Summary]

### Descriptive Statistics for DATA.IRIS

| species | Column | Min | Max |
|---|---|---|---|
| versicolor | sepal_length | 4.9 | 7.0 |
| versicolor | sepal_width | 2.0 | 3.4 |
| versicolor | petal_length | 3.0 | 5.1 |
| versicolor | petal_width | 1.0 | 1.8 |

### [ByGroup3.Summary]

### Descriptive Statistics for DATA.IRIS

| species | Column | Min | Max |
|---|---|---|---|
| virginica | sepal_length | 4.9 | 7.9 |
| virginica | sepal_width | 2.2 | 3.8 |
| virginica | petal_length | 4.5 | 6.9 |
| virginica | petal_width | 1.4 | 2.5 |

+ Elapsed: 0.0082s, user: 0.006s, sys: 0.007s, mem: 1.94mb

You see that we now get multiple tables as output rather than just the single table that the summary action produces when running without groupings. The first table is called ByGroupInfo. This table contains information about all of the by grouping tables that follow. This information is more useful if there are a large number of by groupings and you want to know about them in advance so that you can prepare for the tables as they come from the server. The remaining tables correspond to each of the by groupings.

Each by grouping generates a new output table. The name of the key for that output is the name of the table prefixed by a label ByGroup#, where # is the index of the grouping (starting with 1). Without by grouping applied, the summary action creates a table called Summary. With by grouping applied, the result keys are ByGroup1.Summary, ByGroup2.Summary, and so on.

We mentioned that the DataFrame method for applying by groupings works with CASTable objects as well. The DataFrame groupby method is used to group the data. In the following example, we delete the groupby parameter from the table, and then use the groupby method to apply by groupings instead.

```
In [103]: tbl.del_param('groupby')
```

```
In [104]: tbl
Out[104]: CASTable('DATA.IRIS',
caslib='CASUSER(username)')
```

```
In [105]: grptbl = tbl.groupby(['species'])
```

```
In [106]: grptbl
Out[106]: <swat.cas.table.CASTableGroupBy at 0x7f2148e12358>
```

You notice that when using this method, we don't get a CASTable object back. Instead, we get a CASTableGroupBy object. This object corresponds to the Pandas GroupBy object. This object works much like a DataFrame object in many ways. For example, you can still call most DataFrame methods, call CAS actions on it, access columns, and so on, but the CASTableGroupBy object also adds methods for traversing the by-groupings in various ways.

Using the summary action on our grptbl variable shows that we get the same result as when we used the groupby parameter on the CASTable object.

```
In [107]: grptbl.summary(subset=['min', 'max'])
Out[107]:
[ByGroupInfo]
```

| | species | species_f | _key_ |
|---|---|---|---|
| 0 | setosa | setosa | setosa |
| 1 | versicolor | versicolor | versicolor |
| 2 | virginica | virginica | virginica |

### [ByGroup1.Summary]

### Descriptive Statistics for DATA.IRIS

| species | Column | Min | Max |
|---|---|---|---|
| setosa | sepal_length | 4.3 | 5.8 |
| setosa | sepal_width | 2.3 | 4.4 |
| setosa | petal_length | 1.0 | 1.9 |
| setosa | petal_width | 0.1 | 0.6 |

### [ByGroup2.Summary]

### Descriptive Statistics for DATA.IRIS

| species | Column | Min | Max |
|---|---|---|---|
| versicolor | sepal_length | 4.9 | 7.0 |
| versicolor | sepal_width | 2.0 | 3.4 |
| versicolor | petal_length | 3.0 | 5.1 |
| versicolor | petal_width | 1.0 | 1.8 |

### [ByGroup3.Summary]

### Descriptive Statistics for DATA.IRIS

| species | Column | Min | Max |
|---|---|---|---|
| virginica | sepal_length | 4.9 | 7.9 |
| virginica | sepal_width | 2.2 | 3.8 |
| virginica | petal_length | 4.5 | 6.9 |
| virginica | petal_width | 1.4 | 2.5 |

```
+ Elapsed: 0.00862s, user: 0.008s, sys: 0.009s, mem: 1.98mb
```

## Concatenating By Groups

If you already use Pandas, you might want to combine all of the by-grouping tables into a single DataFrame so that you can continue your workflow, as usual. Fortunately, there is a method on the CASResults object that can be used to combine by-grouping tables into a single DataFrame: concat_bygroups.

```
In [108]: grpsumm = grptbl.summary(subset=['min', 'max'])
```

```
In [109]: grpsumm.concat_bygroups()
```

```
Out[109]:
[Summary]
```

### Descriptive Statistics for DATA.IRIS

| species | Column | Min | Max |
|---|---|---|---|
| setosa | sepal_length | 4.3 | 5.8 |
| setosa | sepal_width | 2.3 | 4.4 |
| setosa | petal_length | 1.0 | 1.9 |
| setosa | petal_width | 0.1 | 0.6 |
| versicolor | sepal_length | 4.9 | 7.0 |
| versicolor | sepal_width | 2.0 | 3.4 |
| versicolor | petal_length | 3.0 | 5.1 |
| versicolor | petal_width | 1.0 | 1.8 |
| virginica | sepal_length | 4.9 | 7.9 |
| virginica | sepal_width | 2.2 | 3.8 |
| virginica | petal_length | 4.5 | 6.9 |
| virginica | petal_width | 1.4 | 2.5 |

This method preserves all of the DataFrame index information so that it can be treated just like the output of the native DataFrame methods with by-groups enabled.

If you prefer to keep your by-group tables separate, there are a couple of other methods on the CASResults object that can query specific table names or groups.

## Selecting Result Keys by Table Name

Unlike the summary action, some CAS actions return multiple result table names, including the correlation action. We won't explain the correlation action in detail, but we use it in our example to select a particular table name from a result set. We still use our grptbl variable from the previous example as our starting point.

```
In [110]: grpcorr = grptbl.correlation()
```

In [111]: grpcorr
Out[111]:
[ByGroupInfo]
ByGroupInfo

| | species | species_f | _key_ |
|---|---|---|---|
| 0 | setosa | setosa | setosa |
| 1 | versicolor | versicolor | versicolor |
| 2 | virginica | virginica | virginica |

### [ByGroup1.CorrSimple]

### Summary Statistics in Correlation Analysis for DATA.IRIS

| species | Variable | N | Mean | Sum | StdDev | Minimum |
|---|---|---|---|---|---|---|
| setosa | sepal_length | 50.0 | 5.006 | 250.3 | 0.352490 | 4.3 |
| setosa | sepal_width | 50.0 | 3.418 | 170.9 | 0.381024 | 2.3 |
| setosa | petal_length | 50.0 | 1.464 | 73.2 | 0.173511 | 1.0 |
| setosa | petal_width | 50.0 | 0.244 | 12.2 | 0.107210 | 0.1 |
| | Maximum | | | | | |
| species | | | | | | |
| setosa | | 5.8 | | | | |
| setosa | | 4.4 | | | | |
| setosa | | 1.9 | | | | |
| setosa | | 0.6 | | | | |

### [ByGroup1.Correlation]

### Pearson Correlation Coefficients for DATA.IRIS

| species | Variable | sepal_length | sepal_width | petal_length |
|---|---|---|---|---|
| setosa | sepal_length | 1.000000 | 0.746780 | 0.263... |
| setosa | sepal_width | 0.746780 | 1.000000 | 0.176... |
| setosa | petal_length | 0.263874 | 0.176695 | 1.000... |
| setosa | petal_width | 0.279092 | 0.279973 | 0.306... |
| | petal_width | | | | |
| species | | | | |
