```
# Store the CASTable object in a new variable
In [78]: iris = out.casTable
```

```
# Create an instance of the summary action
In [79]: summ = iris.Summary()
```

```
# Display the summary action definition
In [80]: summ
Out[80]: ?.simple.Summary(__table__=CASTable('DATA.IRIS',
    caslib='CASUSER(username)'))
```

As you can see, the table is now part of the action object. You can then call the action to verify that it executed on our table.

```
In [81]: summ()
Out[81]:
[Summary]
```

Descriptive Statistics for DATA.IRIS

| | Column | Min | Max | N | NMiss | Mean | Sum |
|---|---|---|---|---|---|---|---|
| 0 | sepal_length | 4.3 | 7.9 | 150.0 | 0.0 | 5.843333 | 876.5 |
| 1 | sepal_width | 2.0 | 4.4 | 150.0 | 0.0 | 3.054000 | 458.1 |
| 2 | petal_length | 1.0 | 6.9 | 150.0 | 0.0 | 3.758667 | 563.8 |
| 3 | petal_width | 0.1 | 2.5 | 150.0 | 0.0 | 1.198667 | 179.8 |

| | StdErr | Var | USS | CSS | CV | T... |
|---|---|---|---|---|---|---|
| 0 | 0.067611 | 0.685694 | 5223.85 | 102.168333 | 14.171126 | 86.42 |
| 1 | 0.035403 | 0.188004 | 1427.05 | 28.012600 | 14.197587 | 86.26 |
| 2 | 0.144064 | 3.113179 | 2583.00 | 463.863733 | 46.942721 | 26.05 |
| 3 | 0.062312 | 0.582414 | 302.30 | 86.779733 | 63.667470 | 19.2... |

| | ProbT |
|---|---|
| 0 | 3.331256e-129 |
| 1 | 4.374977e-129 |
| 2 | 1.994305e-57 |
| 3 | 3.209704e-42 |

+ Elapsed: 0.00671s, user: 0.007s, sys: 0.002s, mem: 1.73mb

As we mentioned previously, just like CASAction objects, CASTable objects