names. Beginning with SAS 9 you can access a permanent data set by a physical filename.

An example of the storage of a newly created table called *orders* in the BLUESKY library is shown below. This table will be permanently stored in the directory location specified on the LIBNAME statement unless it is deleted using either SAS or system commands.

```
LIBN... bluesky "C:\mydata\bluesky bookstore\";

CREATE table bluesky.neworder
    (prodcode char(6),
     ord_date date,
     quantity num);
```

Subsequent references to a table stored in a permanent library are made through a two-level name as shown below. Notice that the LIBNAME statement is not repeated. Once a LIBNAME statement has been issued, it remains in effect throughout the current SAS session, even if the SQL procedure is terminated.

```
SELECT    prodcode, ord_date, quantity
FROM      bluesky.orders
WHERE     quantity > 500;
```

| prod Code | ord_date | quantity |
|---|---|---|
| 500120 | 06MAY03 | 600 |
| 200345 | 10NOV03 | 1400 |
| 300680 | 20OCT03 | 2900 |
| 100340 | 09JAN03 | 800 |
| 500120 | 06SEP03 | 1000 |
| 200145 | 12APR04 | 700 |
| 400128 | 12APR04 | 1230 |
| 600125 | 05MAY04 | 600 |
| 200678 | 12JUN04 | 5000 |
| 100601 | 23JUL04 | 590 |
| 400102 | 23JUL04 | 1500 |