```
96 dbms_output.put_line( x.data );
97 end loop;
98 end;
99
100 end;
101 /
Package body created.
```

Now you are ready to use Runstats. By way of example, we'll demonstrate how to use Runstats to see which is more efficient, a single bulk INSERT versus row-by-row processing. We'll start by setting up two tables into which we'll insert 1,000,000 rows (the BIG_TABLE table creation script is provided later in this section):

```
EODA@ORA12CRI> create table t1
2 as
3 select * from big_table
4 where i=0;
Table created.
```

```
EODA@ORA12CRI> create table t2
2 as
3 select * from big_table
4 where i=0;
Table created.
```

And now we are ready to perform the first method of inserting the records, using a single SQL statement. We start by calling RUNSTATS_PKG.RS_START:

```
EODA@ORA12CRI> exec runstats_pkg.rs_start;
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CRI> insert into t1
2 select *
3 from big_table
4 where rownum <= 1000000;
1000000 rows created.
```

```
EODA@ORA12CRI> commit;
Commit complete.
```

Now we are ready to perform the second method, row-by-row insertion of data:

```
EODA@ORA12CRI> exec runstats_pkg.rs_middle;
PL/SQL procedure successfully completed.
```