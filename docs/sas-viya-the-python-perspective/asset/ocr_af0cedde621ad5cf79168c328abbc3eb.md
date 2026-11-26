![](bbox=[0.09, 0.04, 0.94, 0.46])

Like the HTML in the previous example, this file has a mixture of data types.

We start by creating a data message handler object, just like in the section about HTML.

```
In [46]: exceldmh =
dmh.Excel('http://www.fsa.usda.gov/Internet/' +
    'FSA_File/disaster_cty_list_ytc
```

Now we can add the table to the server using the addtable action.

```
In [47]: out = conn.addtable(table='crops',
    caslib='casuser',
    ....:
    **exceldmh.args.addtable)
```

```
In [48]: out
Out[48]:
[caslib]
'CASUSER(username) '
[tableName]
```