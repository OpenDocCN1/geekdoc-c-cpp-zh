```
In [44]: conn.columninfo(table=dict(name='banklist',
 .....:
 caslib='casuser'))
```

| | Column | ID | Type | RawLength | Format |
|---|---|---|---|---|---|
| 0 | Bank | 1 | varchar | 90 | 90 |
| 1 | City | 2 | varchar | | 17 |
| 2 | ST | 3 | varchar | | 2 |
| 3 | CERT | 4 | int64 | | 8 |
| 4 | Acquiring Institution | 5 | varchar | 65 | 65 |
| 5 | Closing Date | 6 | datetime | 8 | 20 |
| 6 | Updated Date | 7 | datetime | 8 | 20 |

| Format | NFL | NFD |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 0 | 0 |
| 5 | DATETIME | 0 | 0 |
| 6 | DATETIME | 0 | 0 |

+ Elapsed: 0.000638s, user: 0.001s, mem: 0.175mb

There are a couple of things to note about the preceding output. First, columns 5 and 6 now have the datetime type and a DATETIME format. We know that our date parsing option worked. Second, notice the replace=True option in our second call to the addtable action. If a table already exists in CAS with the given name, you receive an error and the existing table is not overwritten. In order for the addtable action to overwrite the existing table, you must supply the replace=True option.

We can fetch a sample of the data to verify that it looks correct. We specify sastypes=False on the fetch call so that it returns the data in the richest form possible.

```
In [45]: conn.fetch(table=dict(name='banklist',
 .....:
 caslib='casuser'),
```