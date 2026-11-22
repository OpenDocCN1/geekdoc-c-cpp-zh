
**Note** If you attempt to create a table with a VARCHAR2 column greater than 4,000 bytes in a database that hasn't been configured for extended datatypes, Oracle will throw an ORA-00910: specified length too long for its datatype MESSAGE.

Next, we attempt to create an index on the extended column:

```
EODA@0012CE> create index ti on t(x);
create index ti on t(x)
*
ERROR at line 1:
ORA-01450: maximum key length (6398) exceeded
```

We've seen this error previously in this chapter. An error is thrown because Oracle imposes a maximum length on the index key, which is about three-fourths of the block size (the block size for the database in this example is 8K). Even though there aren't any entries in this index yet, Oracle knows that it's possible that index key could be larger than 6,398 bytes for a column that can contain up to 32,767 bytes, and therefore won't allow you to create an index in this scenario.

That doesn't mean you can't index extended columns, rather you have to use techniques that limit the length of the index key to less than 6,398 bytes. With that in mind, a few options become apparent:

- Create virtual column based on SUBSTR or STANDARD_HASH functions, and then create an index on the virtual column.
- Create a function-based index using SUBSTR or STANDARD_HASH functions.
- Create a tablespace based on a larger block size; for example, a 16K block size would allow for index keys the size of approximately 12,000 bytes. Having said that, if you need 12,000 bytes for an index key, then you're probably doing something wrong and need to rethink what you're doing. This method will not be explored.

Let's start by looking at the virtual column solution.

## Virtual Column Solution

The idea here is to first create a virtual column applying a SQL function on the extended column that returns a value less than 6,398 bytes. Then that virtual column can be indexed and this provides a mechanism for better performance when issuing queries against extended columns. An example will demonstrate this. First, create a table with an extended column:

```
EODA@0012CE> create table t (x varchar2(32767));
Table created.
```

Now insert some test data into the table:

```
EODA@0012CE> insert into t select to_char(level)|| rpad('abc',10000,'xyz')
2 from dual connect by level < 1001
3 union
4 select to_char(level)
5 from dual connect by level < 1001;
2000 rows created.
```

Now suppose that you know the first ten characters of the extended column are sufficiently selective enough to return small portions of the rows in the table. Therefore, you create a virtual column based on a substring of the extended column:

```
EODA@012CE> alter table t add (xv as (substr(x,1,10)));
Table altered.
```

Now create an index on the virtual column and gather statistics:

```
EODA@012CE> create index te on t(xv);
Index created.
```

```
EODA@012CE> exec dbms_stats.gather_table_stats(user,'T');
PL/SQL procedure successfully completed.
```

Now when querying the virtual column, the optimizer can take advantage of the index in equality and range predicates in the WHERE clause; for example:

```
EODA@012CE> set autotrace traceonly explain
EODA@012CE> select count(*) from t where x = '800';
```

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 1 | 5011 | 2 (0) | 00:00:01 |
| 1 | SORT AGGREGATE | | 1 | 5011 | | |
| * 2 | TABLE ACCESS BY INDEX ROWID BATCHED | T | 1 | 5011 | 2 (0) | 00:00:01 |
| * 3 | INDEX RANGE SCAN | TE | 1 | 1 | 1 (0) | 00:00:01 |

Notice that even though the index is on the virtual column, the optimizer can still use it when querying directly against the extended column X (and not the virtual column XV). The optimizer can also use this type of index in a range-type search:

```
EODA@012CE> select count(*) from t where x >'800' and x<'900';
```

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 1 | 5011 | 4 (0) | 00:00:01 |
| 1 | SORT AGGREGATE | | 1 | 5011 | | |
| * 2 | TABLE ACCESS BY INDEX ROWID BATCHED | T | 239 | 1169K | 4 (0) | 00:00:01 |
| * 3 | INDEX RANGE SCAN | TE | 241 | | 2 (0) | 00:00:01 |

Like the SUBSTR function, you can also base a virtual column on the STANDARD_HASH function. The STANDARD_HASH function can be applied to a long character string and return a fairly unique RAW value much less than 6,398 bytes. Let's look at a couple of examples using a virtual column based on STANDARD_HASH.

Assuming the same table and seed data as used with the prior SUBSTR examples, here we add a virtual column to the table using STANDARD_HASH, create an index, and generate statistics:

```
EODA@012CE> alter table t add (xv as (standard_hash(x)));
```

Table altered.

```
EODA@012CE> create index te on t(xv);
```

Index created.

```
EODA@012CE> exec dbms_stats.gather_table_stats(user, 'T');
```

PL/SQL procedure successfully completed.

The STANDARD_HASH works well when using equality predicates in the WHERE clause. For example:

```
EODA@012CE> set autotrace traceonly explain
```

```
EODA@012CE> select count(*) from t where x = '300';
```

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 1 | 5025 | 2 (0) | 00:00:01 |
| 1 | SORT AGGREGATE | | 1 | 5025 | | |
| * 2 | TABLE ACCESS BY INDEX ROWID BATCHED | T | 1 | 5025 | 2 (0) | 00:00:01 |
| * 3 | INDEX RANGE SCAN | TE | 1 | | 1 (0) | 00:00:01 |

The index on a STANDARD_HASH-based virtual column allows for efficient equality-based searches, but does not work for range-based searches, as the data is stored in an index based on the randomized hash value; for example:

```
EODA@012CE> select count(*) from t where x > '800' and x < '900';
```

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 1 | 5004 | 6 (0) | 00:00:01 |
| 1 | SORT AGGREGATE | | 1 | 5004 | | |
| * 2 | TABLE ACCESS FULL | T | 239 | 1167K | 6 (0) | 00:00:01 |

## Function-Based Index Solution

The concept here is that you're building an index and applying a function to it in a way that limits the length of the index key and also results in a usable index. Here I use the same code (as in the prior section) to create a table with an extended column and populate it with test data:

```
EODA@012CE> create table t(x varchar2(32767));
```

Table created.

```
EODA@012CE> insert into t
 2 select to_char(level)|| rpad('abc',10000,'xyz')
 3 from dual connect by level < 1001
 4 union
 5 select to_char(level)
 6 from dual connect by level < 1001;
```

2000 rows created.

Now suppose you're familiar with the data and know that the first ten characters of the extended columns are usually sufficient for identifying a row; therefore, you create an index on the substring of the first ten characters and generate statistics for the table:

```
EODA@012CE> create index te on t(substr(x,1,10));
```

Index created.

```
EODA@012CE> exec dbms_stats.gather_table_stats(user, 'T');
```

PL/SQL procedure successfully completed.

The optimizer can use an index like this when there are equality and range predicates in the WHERE clause. Some examples will illustrate this:

```
EODA@012CE> set autotrace traceonly explain
EODA@012CE> select count(*) from t where x = '800';
```

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 1 | 16407 | 2 (0) | 00:00:01 |
| 1 | SORT AGGREGATE | | 1 | 16407 | | |
| * 2 | TABLE ACCESS BY INDEX ROWID BATCHED | T | 1 | 16407 | 2 (0) | 00:00:01 |
| * 3 | INDEX RANGE SCAN | TE | 8 | | 1 (0) | 00:00:01 |

This example uses a range predicate:

```
EODA@012CE> select count(*) from t where x>'200' and x<'400';
```

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 1 | 5011 | 6 (0) | 00:00:01 |
| 1 | SORT AGGREGATE | | 1 | 5011 | | |
| * 2 | TABLE ACCESS BY INDEX ROWID BATCHED | T | 477 | 2334K | 6 (0) | 00:00:01 |
| * 3 | INDEX RANGE SCAN | TE | 479 | | 3 (0) | 00:00:01 |

Assuming the same table and seed data as used with the prior SUBSTR examples, here we add a function-based index using STANDARD_HASH:

```
EODA@012CE> create index te on t(standard_hash(x));
```
