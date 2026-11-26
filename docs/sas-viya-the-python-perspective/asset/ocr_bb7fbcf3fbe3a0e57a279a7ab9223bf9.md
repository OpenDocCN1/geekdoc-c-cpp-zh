in this book. We use them primarily for setting options and reverting options to their previous settings.

Now that we have covered all of the general Python topics and features that you should be familiar with, let's move on to some packages used in this book.

# Using the Pandas Package

The Pandas package is a data analysis library for Python. It includes data structures that are helpful for creating columnar data sets with mixed data types as well as data analysis tools and graphics utilities. Pandas uses other packages under the covers to do some of the heavy lifting. These packages include, but are not limited to, NumPy (a fast N-dimensional array processing library) and Matplotlib (a plotting and charting library).

Pandas is a large Python package with many features that have been adequately documented elsewhere. In addition, the Pandas website, pandas.pydata.org, provides extensive documentation. We provide a brief overview of its features here, but defer to other resources for more complete coverage.

In the following sections, we use the customary way of importing Pandas, shown as follows:

```
In [87]: import pandas as pd
```

# Data Structures

The most basic data structure in the Pandas package is the Series. A series is an ordered collection of data of a single type. You can create a series explicitly using the Series constructor.

```
In [88]: ser = pd.Series([100, 200, 300, 1000])
```

```
In [89]: ser
```

```
Out[89]:
0    100
1    200
2    300
3    1000
dtype: int64
```

You notice that this creates a Series of type int64. Using a collection of