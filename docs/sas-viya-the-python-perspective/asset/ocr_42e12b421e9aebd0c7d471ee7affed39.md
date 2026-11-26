| 27 | Bought_Fruits | 2.0 | 0.0 | 0.0 |
| 28 | Bought_Vegetables | 2.0 | 0.0 | 0.0 |
| 29 | Bought_Cleaners | 2.0 | 0.0 | 0.0 |
| 30 | Bought_PaperGoods | 2.0 | 0.0 | 0.0 |
| 31 | Bought_Others | 2.0 | 0.0 | 0.0 |
| 32 | purchase_3mon | 500.0 | 0.0 | 1.0 |
| 33 | purchase_6mon | 500.0 | 0.0 | 1.0 |
| 34 | purchase_9mon | 500.0 | 0.0 | 1.0 |
| 35 | purchase_12mon | 500.0 | 0.0 | 1.0 |

In this example, the distinct action loops through the data and has early stops for the distinct count calculations for these columns—ID, purchase_3mon, purchase_6mon, purchase_9mon, and purchase_12mon—after their current distinct counts reach 500. Therefore, in the output table, the number of distinct values for these columns are shown as 500. A new column Trunc is added as a binary indicator for whether the distinct count values are exact.

Note that in this data, the categorical variable with the highest cardinality is DemCluster, which has 56 distinct levels. Missing values is another useful item of information that you can access in the distinct action output. In this example, three columns—DemAffl, DemAge and PromTime—have a significant number of missing values.

In the preceding examples, we requested that the output be downloaded to the Python client. You can also store the output of the distinct action in a table on the CAS server. You can then use the head method to download results from the output table.

```
In [4]: result = conn.CASTable('distinctOutput',
replace=True)
...: organics.distinct(maxnvals=500, casout=result)
...: result.head()
```

Out[4]:
Selected Rows from Table CAS.DISTINCTOUTPUT

| | _Column_ | _NDis_ | _NMiss_ | _Truncated_ |
|---|---|---|---|---|
| 0 | ID | 0.0 | 0.0 | 1.0 |
| 1 | DemAffl | 34.0 | 82460.0 | 0.0 |
| 2 | DemAge | 63.0 | 114608.0 | 0.0 |
| 3 | DemGender | 3.0 | 0.0 | 0.0 |
| 4 | DemHomeowner | 2.0 | 0.0 | 0.0 |