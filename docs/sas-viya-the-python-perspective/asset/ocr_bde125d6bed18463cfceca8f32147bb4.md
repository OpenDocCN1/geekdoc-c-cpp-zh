```
species = "virginica"')
```

```
In [94]: iris.fetch(to=5, fetchvars=['sepal_length',
'petal_length',
'length_factor'])

Out[94]:
[Fetch]
```

Selected Rows from Table DATA.IRIS

| | sepal_length | petal_length | length_factor |
|---|---|---|---|
| 0 | 6.9 | 5.4 | 37.26 |
| 1 | 6.9 | 5.1 | 35.19 |
| 2 | 7.1 | 5.9 | 41.89 |
| 3 | 7.6 | 6.6 | 50.16 |
| 4 | 7.3 | 6.3 | 45.99 |

+ Elapsed: 0.0167s, user: 0.015s, sys: 0.004s, mem: 2.48mb

All of the forms of set_param on CASAction objects work as well. This includes using two-element tuples, dictionaries, and keyword arguments. Therefore, all of the following are equivalent:

```
# String / value pairs
In [95]: iris.set_params('where', ''''sepal_length > 6.8
and
.....:             species =
"virginica'''',
.....:             'computedvars',
['length_factor'],
.....:             'computedvarsprogram', ''''length_factor
=
.....:             sepal_length *
petal_length;'''')
```

```
# Tuples
In [95]: iris.set_params(('where', ''''sepal_length > 6.8
and
.....:             species =
"virginica''''),
.....:             ('computedvars',
['length_factor']),
.....:             ('computedvarsprogram',
```