You'll notice that when we specified the caslib to look in, we used Casuser, but we didn't include the username enclosed in parentheses. The username part can be specified, but it is primarily there to differentiate multiple Casuser caslibs in the listing. You'll also notice that caslib names as well as CAS table names are case-insensitive. In addition, since Casuser is our active caslib, we don't have to specify a caslib option at all.

```
In [5]: conn.fileinfo('data')
Out[5]:
[FileInfo]
```

| | Permission | Owner | Group | |
|---|---|---|---|---|
| 0 | -rw-r--r- | username | users | iris.csv |
| 1 | -rw-r--r- | username | users | cars.csv |
| 2 | -rw-r--r- | username | users | sashelp_class.sashdat |
| 3 | -rw-r--r- | username | users | class.csv |

| | Size | Encryption | Time |
|---|---|---|---|
| 0 | 3716 | | 18Feb2016:17:25:43 |
| 1 | 42177 | | 18Feb2016:17:25:49 |
| 2 | 82136 | NONE | 19Feb2016:17:02:37 |
| 3 | 519 | | 14Apr2016:10:39:02 |

```
+ Elapsed: 0.0103s, user: 0.003s, sys: 0.003s, mem:
0.118mb
```

Although you can omit the caslib option, it’s generally a good practice to include it. When you create larger programs and start moving code around, your active caslib might not be what was in your original program context.

In addition to the files that are accessible to this caslib, there can also be tables that have already been loaded that are available to the caslib. These can be seen using the tableinfo action.

```
In [6]: out = conn.tableinfo()
NOTE: No tables are available in caslib CASUSER(username)
```