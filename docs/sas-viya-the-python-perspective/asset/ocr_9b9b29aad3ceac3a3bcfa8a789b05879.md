applied, the summary action creates a table called Summary. With by grouping applied, the result keys are ByGroup1.Summary, ByGroup2.Summary, and so on.

We mentioned that the DataFrame method for applying by groupings works with CASTable objects as well. The DataFrame groupby method is used to group the data. In the following example, we delete the groupby parameter from the table, and then use the groupby method to apply by groupings instead.

```
In [103]: tbl.del_param('groupby')
```

```
In [104]: tbl
Out[104]: CASTable('DATA.IRIS',
caslib='CASUSER(username)')
```

```
In [105]: grptbl = tbl.groupby(['species'])
```

```
In [106]: grptbl
Out[106]: <swat.cas.table.CASTableGroupBy at
0x7f2148e12358>
```

You notice that when using this method, we don't get a CASTable object back. Instead, we get a CASTableGroupBy object. This object corresponds to the Pandas GroupBy object. This object works much like a DataFrame object in many ways. For example, you can still call most DataFrame methods, call CAS actions on it, access columns, and so on, but the CASTableGroupBy object also adds methods for traversing the by-groupings in various ways.

Using the summary action on our grptbl variable shows that we get the same result as when we used the groupby parameter on the CASTable object.

```
In [107]: grptbl.summary(subset=['min', 'max'])
Out[107]:
[ByGroupInfo]
```

| | species | species_f | _key_ |
|---|---|---|---|
| 0 | setosa | setosa | setosa |
| 1 | versicolor | versicolor | versicolor |