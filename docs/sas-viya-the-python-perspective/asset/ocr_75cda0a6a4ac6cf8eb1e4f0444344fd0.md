```
```
In [66]: out.casTable.fetch(to=5)
Out[66]:
[Fetch]
```
```

# Selected Rows from Table DATA.IRIS

| species | sepal_length | sepal_width | petal_length | petal_width | |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | set |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | set |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | set |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | set |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | set |

+ Elapsed: 0.00349s, user: 0.003s, mem: 1.64mb

As you can see, calling actions on a table is much more concise and doesn't require you to know the names of the table or the caslib. We briefly showed you the summary action in the previous chapter as well. Executing the summary action on our table now appears as follows:

```
```
In [67]: out.casTable.summary()
Out[67]:
[Summary]
```
```

# Descriptive Statistics for DATA.IRIS

| | Column | Min | Max | N | NMiss | Mean | Sum |
|---|---|---|---|---|---|---|---|
| 0 | sepal_length | 4.3 | 7.9 | 150.0 | 0.0 | 5.843333 | 876.5 |
| 1 | sepal_width | 2.0 | 4.4 | 150.0 | 0.0 | 3.054000 | 458.1 |
| 2 | petal_length | 1.0 | 6.9 | 150.0 | 0.0 | 3.758667 | 563.8 |
| 3 | petal_width | 0.1 | 2.5 | 150.0 | 0.0 | 1.198667 | 179.8 |

| | StdErr | Var | USS | CSS | CV | T |
|---|---|---|---|---|---|---|
| 0 | 0.067611 | 0.685694 | 5223.85 | 102.168333 | 14.171126 | 86.42 |
| 1 | 0.035403 | 0.188004 | 1427.05 | 28.012600 | 14.197587 | 86.26 |
| 2 | 0.144064 | 3.113179 | 2583.00 | 463.863733 | 46.942721 | 26.05 |
| 3 | 0.062312 | 0.582414 | 302.30 | 86.779733 | 63.667470 | 19.23 |

# ProbT

| | |
|---|---|
| 0 | 3.331256e-129 |
| 1 | 4.374977e-129 |
| 2 | 1.994305e-57 |