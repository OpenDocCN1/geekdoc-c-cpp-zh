```
In [119]: iris
Out[119]: CASTable('data.iris', caslib='casuser',
    groupby=['species'],
    where='sepal_length > 6.8 and species =
"virginica"')
```

That covers just about anything you need to do with CASTable parameters. We'll show you how to materialize them in a real table in the server in the next section.

# Materializing CASTable Parameters

We mentioned previously that CASTable objects are essentially client-side views of the data in a CAS table. Setting parameters on a CASTable object has no effect on the table in the server. Once you have created a CASTable with all of your computed columns and filters, you might want to materialize them on to the server as an in-memory table so that you can access it from other CASTable references. You can use the partition action to do this. Note that this is not the only use for the partition action, but it works for this case as well. Just as with loadtable, the partition action output has a casTable key that contains a reference to the new CASTable object.

```
In [122]: sub_iris = iris.partition()
```

```
In [123]: sub_iris
[caslib]
'CASUSER(username)'
[tableName]
'_T_ZX6QZEVP_6FIIJT25_2EYMPQQARS'
[rowsTransferred]
0
[shuffleWaitTime]
0.0
[minShuffleWaitTime]
```