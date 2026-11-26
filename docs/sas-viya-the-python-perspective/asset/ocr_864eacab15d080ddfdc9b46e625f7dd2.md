```
In [16]: desc = df.describe()
```

```
In [17]: desc
```

```
Out[17]:
```

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| count | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| mean | 5.843333 | 3.054000 | 3.758667 | 1.198667 |
| std | 0.828066 | 0.433594 | 1.764420 | 0.763161 |
| min | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 25% | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 75% | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| max | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

```
In [18]: type(desc)
```

```
Out[18]: pandas.core.frame.DataFrame
```

```
# Run the describe method on a CASTable
```

```
In [19]: casdesc = tbl.describe()
```

```
In [20]: casdesc
```

```
Out[20]:
```

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| count | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| mean | 5.843333 | 3.054000 | 3.758667 | 1.198667 |
| std | 0.828066 | 0.433594 | 1.764420 | 0.763161 |
| min | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 25% | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 75% | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| max | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

```
In [21]: type(casdesc)
```

```
Out[21]: pandas.core.frame.DataFrame
```

As you can see, in both cases, we run the describe method and get back
the same results even in the same data type. This might not seem
impressive for only 150 records, but how about running it on a larger
collection? Our table contains 70 million rows and 46 columns, 35 of
which are numeric. Running the describe method on our grid of 48 nodes
requires only seconds.

```
In [22]: conn.tableinfo('datasources.megacorp5m')
```