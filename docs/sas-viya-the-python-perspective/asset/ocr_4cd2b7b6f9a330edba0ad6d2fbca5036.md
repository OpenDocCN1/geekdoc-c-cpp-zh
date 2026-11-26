```
0 02Nov2016:11:54:28      UTF8   1.793707e+09 1.793707e+(
    Global   Repeated   View      SourceName      SourceCaslib
0       0        0        0       data/iris.csv   CASUSER(username)
    Compressed   Creator   Modifier
0       0        username
+ Elapsed: 0.00101s, user: 0.000999s, mem: 0.104mb
```

From these results, we see that there are 150 rows of data in 5 columns. Another field of particular note is the Global value. This indicates whether the table can be seen in other CAS sessions. In our case, the value is 0, and therefore, it is local to this session only.

Now that we have some information about the table as a whole, let’s see what information we can get about the columns. To get information about CAS table columns, you use the columninfo action. Since the tableinfo action gives a broad view of the table information, it needs only a table name and a caslib name. The columninfo action is somewhat more complex and uses a dictionary as a table argument.

```
In [11]: out =
conn.columninfo(table=dict(name='data.iris',
     ....:
     caslib='casuser'))
```

```
In [12]: out
Out[12]:
[ColumnInfo]
```

| Column | ID | Type | RawLength | FormattedLength | NF |
|---|---|---|---|---|---|
| sepal_length | 1 | double | 8 | 12 | |
| sepal_width | 2 | double | 8 | 12 | |
| petal_length | 3 | double | 8 | 12 | |
| petal_width | 4 | double | 8 | 12 | |
| species | 5 | varchar | 10 | 10 | |

```
+ Elapsed: 0.000751s, mem: 0.168mb
```

From this output, you can see the column names, the data types, the data sizes, and various formatting information.

Now that we know about our data, let’s look at the data itself.