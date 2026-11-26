
....: except ZeroDivisionError:
....:     print('An error occurred')
....:
An error occurred

As you can see, this example works the same way as when you do not specify the type of exception. In addition, you can specify as many except blocks as appropriate, each with different exception types. There is also a finally block that can be used at the end of a try/except sequence. The finally block gets executed at the end of a try/except sequence regardless of the path that was taken through the sequence.

Because we introduce some custom exceptions later on in the book, it is handy to have some knowledge about how Python's exception handling works.

## Context Managers

A relatively new feature of Python is the context manager. Context managers are typically used to clean up resources when they are no longer needed. However, they can also be used for other purposes such as reverting options and settings back to the state before a context was entered.

Context managers are used by the with statement. Here is a typical example that uses a file context manager to make sure that the file being read is closed as soon as execution exits the with block. Just replace myfile.txt with the name of a file that is located in your working directory.

```
In [85]: with open('myfile.txt') as f:
    ....:     print(f.closed)
    ....:
False
```

```
In [86]: f.closed
Out[86]: True
```

As you can see, while the with block is active, the closed attribute of the file is False. This means that the file is still open. However, as soon as we exit the with block, closed is set to True.

Support for context management is used in various packages that we use in this book. We use them primarily for setting options and reverting options to their previous settings.

Now that we have covered all of the general Python topics and features that you should be familiar with, let's move on to some packages used in this book.

## Using the Pandas Package

The Pandas package is a data analysis library for Python. It includes data structures that are helpful for creating columnar data sets with mixed data types as well as data analysis tools and graphics utilities. Pandas uses other packages under the covers to do some of the heavy lifting. These packages include, but are not limited to, NumPy (a fast N-dimensional array processing library) and Matplotlib (a plotting and charting library).

Pandas is a large Python package with many features that have been adequately documented elsewhere. In addition, the Pandas website, pandas.pydata.org, provides extensive documentation. We provide a brief overview of its features here, but defer to other resources for more complete coverage.

In the following sections, we use the customary way of importing Pandas, shown as follows:

```
In [87]: import pandas as pd
```

## Data Structures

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

You notice that this creates a Series of type int64. Using a collection of floats (or a mixture of integers and floats) results in a Series of type float64. Character data results in a Series of type object (since it contains Python string objects). There are a large number of possible data types, including different sizes of integers and floats, Boolean, dates and times, and so on. For details about these data types, see the Pandas documentation.

The next step up from the Series object is the DataFrame. The DataFrame object is quite similar to a SAS data set in that it can contain columns of data of different types. DataFrames can be constructed in many ways, but one way is to construct a Series for each column, and then to add each column to the DataFrame. In this example, we do both operations in one step by using a dictionary as an argument to the constructor of the DataFrame. We also add the columns argument so that we can specify the order of the columns in the resulting DataFrame.

```
In [90]: df = pd.DataFrame({'name': pd.Series(['Joe',
    'Chris',
    'Mandy']),
    'age': pd.Series([18, 22,
    19]),
    'height': pd.Series([70., 68.,
    64.]}),
    columns=['name', 'age',
    'height'])
```

```
In [91]: df
Out[91]:
   name  age  height
0  Joe   18   70
1  Chris 22   68
2  Mandy 19   64
```

You see that all of the data now appears as columns in the variable df. Let's look at the data types of the columns:

```
In [92]: df.dtypes
Out[92]:
name     object
age      int64
height   float64
dtype: object
```

From this code, we can see that the data types are mapped to the types that were mentioned in the discussion on Series types.

DataFrames can also have an index to help access specific rows of information. Let's convert our name column to an index. We also use the inplace=True argument to modify the DataFrame in place rather than creating a new object.

```
In [93]: df.set_index('name', inplace=True)
```

```
In [94]: df
Out[94]:
name   age height
Joe    18  70
Chris  22  68
Mandy  19  64
```

We can now quickly access the rows of data based on the index value.

```
In [95]: df.loc['Joe']
Out[95]:
age      18
height   70
Name: Joe, dtype: float64
```

In this case, the result is a Series object because it returns only one row. If the index value is not unique, you get another DataFrame back with the selected rows. Let's look at other ways to select data in the next section.

## Data Selection

Subsetting and selecting data is done through Python's index and slicing syntax as well as several properties on the DataFrame: at, iat, loc, iloc, and ix. First, let's show what the DataFrame looks like again.

```
In [96]: df
Out[96]:
name   age height
Joe    18  70
Chris  22  68
Mandy  19  64
```

You can access individual columns in the DataFrame using the same syntax that you use to access keys in a dictionary.

```
In [97]: df['age']
Out[97]:
name
Joe     18
Chris   22
Mandy   19
Name: age, dtype: int64
```

If you use this syntax with a slice as the key, it is used to access rows. The endpoints of the slice can be either numeric indexes of the rows to slice or values in the DataFrame's index. However, note that when you use numeric indexes, the starting point is included, but the ending point is not included. When using labels, both endpoints are included.

```
In [97]: df[1:3]
Out[97]:
     age  height
name
Chris   22     68
Mandy   19     64
```

```
In [98]: df['Chris':'Mandy']
Out[98]:
      age  height
name
Chris   22     68
Mandy   19     64
```

Python's slice step-size works in this context as well.

```
In [99]: df[::2]
Out[99]:
      age  height
name
Joe     18     70
Mandy   19     64
```

Although using the slicing syntax on the DataFrame directly is handy, it can create confusion because the value of the slice determines whether the slice refers to columns or rows. So using this form is fine for interactive use, but for actual programs, using the data selection accessors is preferred. Let's look at some examples of the data selection accessors.

## The loc and iloc DataFrame Accessors

We have already seen the loc accessor, which uses the DataFrame index label to locate the rows.

```
In [100]: df.loc['Chris']
Out[100]:
age    22
height  68
Name: Chris, dtype: float64
```

The loc accessor can be combined with column names to return a subset of columns in a specified order.

```
In [101]: df.loc['Chris', ['height', 'age']]
Out[101]:
height   68
age      22
Name: Chris, dtype: float64
```

Again, if the label resolves only to a single row, you get a Series back, but if it resolves to more than one, you get a DataFrame back. You can force a DataFrame to get returned by specifying the label within a list.

```
In [102]: df.loc[['Chris'], ['height', 'age']]
Out[102]:
     height  age
name
Chris   68   22
```

The iloc accessor works the same way as loc except that it uses row and column indexes in the slices and the lists of values.

```
In [103]: df.iloc[:2, [0,1]]
Out[103]:
     age  height
name
Joe    18     70
Chris  22     68
```

## The at and iat DataFrame Accessors
