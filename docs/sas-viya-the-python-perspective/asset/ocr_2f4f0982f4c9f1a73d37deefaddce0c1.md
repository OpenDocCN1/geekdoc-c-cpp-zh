| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setc |
|---|---|---|---|---|---|
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setc |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setc |

```
In [14]: tbl.tail(n=4)
Out[14]:
Selected Rows from Table DATA.IRIS
```

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| 146 | 6.4 | 2.8 | 5.6 | 2.2 |
| 147 | 6.3 | 2.8 | 5.1 | 1.5 |
| 148 | 6.1 | 2.6 | 5.6 | 1.4 |
| 149 | 7.7 | 3.0 | 6.1 | 2.3 |

As you can see from the preceding code, the head and tail methods accept the n parameter to indicate the number of records to retrieve (the default is 5). CAS commonly deals with large data sets and you might not want to bring all of the variables back. Using the columns parameter, it is possible to subset the columns that are retrieved.

```
In [15]: tbl.head(columns=['sepal_length',
'petal_length'])
Out[15]:
Selected Rows from Table DATA.IRIS
```

| | sepal_length | petal_length |
|---|---|---|
| 0 | 5.1 | 1.4 |
| 1 | 4.9 | 1.4 |
| 2 | 4.7 | 1.3 |
| 3 | 4.6 | 1.5 |
| 4 | 5.0 | 1.4 |

Although this part of the DataFrame API is fairly simple, it already shows how easy working with CASTable objects can be. Let's move on to computing some basic statistics.

# Computing Simple Statistics

A common DataFrame method that is used to learn about the characteristics of your data is the describe method. Here is a simple example of getting basic summary statistics from a DataFrame and a CASTable, both using the describe method.

```
# Run the describe method on a DataFrame
```