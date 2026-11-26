# [Fetch]

Selected Rows from Table DATA.IRIS

| | sepal_length | petal_length | length_factor |
|---|---|---|---|
| 0 | 6.9 | 5.4 | 37.26 |
| 1 | 6.9 | 5.1 | 35.19 |
| 2 | 7.1 | 5.9 | 41.89 |
| 3 | 7.6 | 6.6 | 50.16 |
| 4 | 7.3 | 6.3 | 45.99 |
| 5 | 7.2 | 6.1 | 43.92 |
| 6 | 7.7 | 6.7 | 51.59 |
| 7 | 7.7 | 6.9 | 53.13 |
| 8 | 6.9 | 5.7 | 39.33 |
| 9 | 7.7 | 6.7 | 51.59 |
| 10 | 7.2 | 6.0 | 43.20 |
| 11 | 7.2 | 5.8 | 41.76 |
| 12 | 7.4 | 6.1 | 45.14 |
| 13 | 7.9 | 6.4 | 50.56 |
| 14 | 7.7 | 6.1 | 46.97 |

+ Elapsed: 0.0135s, user: 0.01s, sys: 0.007s, mem: 2.55mb

CASTable objects can also be used as output tables.

```
**In [86]:** outtbl = conn.CASTable('summout',
caslib='casuser',
......: promote=True)
```

```
**In [87]:** iris.summary(casout=outtbl)
```

```
**Out[87]:**
```

# [OutputCasTables]

| | casLib | Name | Rows | Columns | \
|---|---|---|---|---|---|
| 0 | CASUSER(username) | summout | 5 | 15 |

casTable

0 CASTable('summout', caslib='CASUSER (...

+ Elapsed: 0.0179s, user: 0.012s, sys: 0.011s, mem: 2.72mb

```
**In [88]:** outtbl.fetch()
```

```
**Out[88]:**
```