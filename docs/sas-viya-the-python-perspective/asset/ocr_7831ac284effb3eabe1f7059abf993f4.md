The table name that you get from the loadtable action is generated and is based on the file name that was loaded. You can change the name of the loaded table using the casout option. In the following example, we specify both the name and the caslib that the loaded table is written to:

```
```
In [8]: out = conn.loadtable('data/iris.csv',
    ...:
    ...:     caslib='casuser',
    ...:
    ...:     casout=dict(name='mydata',
    ...:                 caslib='casuser'))
```
```

NOTE: Cloud Analytic Services made the file data/iris.csv available as table MYDATA in caslib CASUSER(username).

```
```
In [9]: out
Out[9]:
[caslib]
'CASUSER(username)'
[tableName]
'MYDATA'
[casTable]
CASTable('MYDATA', caslib='CASUSER(username)')
+ Elapsed: 0.0907s, user: 0.054s, sys: 0.039s, mem: 64.7mb
```
```

Now that our data is loaded into a table, let's request information about the table from the server. The first action you'll want to use is the tableinfo action.

```
```
In [10]: conn.tableinfo('data.iris', caslib='casuser')
Out[10]:
[TableInfo]
    Name  Rows  Columns Encoding
CreateTimeFormatted \
0  DATA.IRIS  150   5   utf-8  02Nov2016:11:54:28
ModTimeFormatted
JavaCharSet  CreateTime   ModTime \
```
```