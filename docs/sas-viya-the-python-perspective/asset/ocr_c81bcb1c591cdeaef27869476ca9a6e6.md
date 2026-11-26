```
In [76]: sorttbl.iloc[:, [3, 1]].head()
Out[76]:
Selected Rows from Table DATA.IRIS

   petal_width  sepal_width
0          2.0          3.8
1          2.3          2.6
2          2.0          2.8
3          2.3          3.0
4          2.2          3.8
```

Finally, the ix accessor enables you to mix labels and position indexes.

```
In [77]: sorttbl.ix[:, [3, 'sepal_width']].head()
Out[77]:
Selected Rows from Table DATA.IRIS

   petal_width  sepal_width
0          2.0          3.8
1          2.3          2.6
2          2.0          2.8
3          2.3          3.0
4          2.2          3.8
```

```
In [78]: sorttbl.ix[:, 'sepal_width'].head()
Out[78]:
0    3.8
1    2.6
2    2.8
3    3.0
4    3.8
Name: sepal_width, dtype: float64
```

```
In [79]: sorttbl.ix[:, 'sepal_width':-2].head()
Out[79]:
Selected Rows from Table DATA.IRIS

   sepal_width  petal_length
0          3.8          6.4
1          2.6          6.9
2          2.8          6.7
```