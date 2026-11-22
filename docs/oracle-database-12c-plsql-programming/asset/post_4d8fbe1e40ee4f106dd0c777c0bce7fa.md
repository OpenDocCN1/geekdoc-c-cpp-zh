
### PLAN_TABLE_OUTPUT

Plan hash value: 1303508680

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 1 | 12 | 2 (0) | 00:00:01 |
| 1 | TABLE ACCESS BY INDEX ROWID | T | 1 | 12 | 2 (0) | 00:00:01 |
| * 2 | INDEX UNIQUE SCAN | T_PK | 1 | 1 | (0) | 00:00:01 |

Predicate Information (identified by operation id):

+   2 - access("X"='S')

we get the expected INDEX UNIQUE SCAN, and we can see the function is not being applied. You should *always* avoid implicit conversions anyway. Always compare apples to apples and oranges to oranges. Another case where this comes up frequently is with dates. We try to query

```
-- find all records for today
select * from t where trunc(date_col) = trunc(sysdate);
```

and discover that the index on DATE_COL will not be used. We can either index the TRUNC(DATE_COL) or, perhaps more easily, query using range comparison operators. The following demonstrates the use of greater than and less than on a date. Once we realize that the condition

```
TRUNC(DATE_COL) = TRUNC(SYSDATE)
```

is the same as the condition

```
select *
from t
where date_col > trunc(sysdate)
and date_col < trunc(sysdate+1)
```

this moves all of the functions to the right-hand side of the equation, allowing us to use the index on DATE_COL (and provides the same result as WHERE TRUNC(DATE_COL) = TRUNC(SYSDATE)).

If possible, you should always remove the functions from database columns when they are in the predicate. Not only will doing so allow for more indexes to be considered for use, but it will also reduce the amount of processing the database needs to do. In the preceding case, when we used

```
where date_col > trunc(sysdate)
and date_col < trunc(sysdate+1)
```

the TRUNC values are computed once for the query, and then an index could be used to find just the qualifying values. When we used TRUNC(DATE_COL) = TRUNC(SYSDATE), the TRUNC(DATE_COL) had to be evaluated once *per row* for every row in the entire table (no indexes).

## Case 5

The index, if used, would actually be slower. I see this often—people assume that, of course, an index will always make a query go faster. So, they set up a small table, analyze it, and find that the optimizer doesn’t use the index. The optimizer is doing exactly the right thing in this case. Oracle (under the CBO) will use an index only when it makes sense to do so. Consider this example:

```
EODA@ORA12CR1> create table t(x int);
Table created.
```

```
EODA@ORA12CR1> insert into t select rownum from dual connect by level < 1000000;
999999 rows created.
```

```
EODA@ORA12CR1> create index ti on t(x);
Index created.
```

```
EODA@ORA12CR1> exec dbms_stats.gather_table_stats(user, 'T');
PL/SQL procedure successfully completed.
```

If we run a query that needs a relatively small percentage of the table, as follows

```
EODA@ORA12CR1> set autotrace on explain
EODA@ORA12CR1> select count(*) from t where x < 50;
COUNT(*)
----------
49
```

### Execution Plan

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 1 | 5 | 3 (0) | 00:00:01 |
| 1 | SORT AGGREGATE | | 1 | 5 | | |
| * 2 | INDEX RANGE SCAN | TI | 49 | 245 | 3 (0) | 00:00:01 |

it will happily use the index; however, we’ll find that when the estimated number of rows to be retrieved via the index crosses a threshold (which varies depending on various optimizer settings, physical statistics, version, and so on), we’ll start to observe a full table scan:

```
EODA@ORA12CR1> select count(*) from t where x < 1000000;
COUNT(*)
----------
999999
```

### Execution Plan

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|---|---|---|---|---|---|---|
| 0 | SELECT STATEMENT | | 1 | 5 | 620 (1) | 00:00:01 |
| 1 | SORT AGGREGATE | | 1 | 5 | | |
| * 2 | TABLE ACCESS FULL | T | 999K | 4882K | 620 (1) | 00:00:01 |

This example shows the optimizer won't *always* use an index, and, in fact, it makes the right choice in skipping indexes. While tuning your queries, if you discover that an index isn't used when you think it *ought to be*, don't just force it to be used—test and prove first that the index is indeed faster (via elapsed and I/O counts) before overruling the CBO. Reason it out.

## Case 6

There aren't fresh statistics for tables. The tables used to be small, but now when we look at them, they have grown quite large. An index will now make sense, whereas it didn't originally. If we generate statistics for the table, it will use the index.

Without correct statistics, the CBO *cannot* make the correct decisions.

## Index Case Summary

In my experience, these six cases are the *main* reasons I find that indexes are not being used. It usually boils down to a case of “They cannot be used—using them would return incorrect results,” or “They should not be used—if they were used, performance would be terrible.”

## Myth: Space Is Never Reused in an Index

This is a myth that I would like to dispel once and for all: space *is* reused in an index. The myth goes like this: you have a table, T, in which there is a column, X. At some point, you put the value X=5 in the table. Later you delete it. The myth is that the space used by X=5 will not be reused unless you put X=5 back into the index later. The myth states that once an index slot is used, it will be there forever and can be reused only by the same value. A corollary to this is the myth that free space is never returned to the index structure, and a block will never be reused. Again, this is simply not true.

The first part of the myth is trivial to disprove. All we need to do is to create a table like this:

```
EODA@ORA12CR1> create table t ( x int, constraint t_pk primary key(x) );
Table created.

EODA@ORA12CR1> insert into t values (1);
1 row created.

EODA@ORA12CR1> insert into t values (2);
1 row created.

EODA@ORA12CR1> insert into t values (999999999);
1 row created.

EODA@ORA12CR1> analyze index t_pk validate structure;
Index analyzed.
```

```
EODA@ORA12CR1> select lf_blks, br_blks, btree_space from index_stats;
```

| LF_BLKS | BR_BLKS | BTREE_SPACE |
|---|---|---|
| 1 | 0 | 7996 |

So, according to the myth, if I delete from T where X=2, that space will never be reused unless I reinsert the number 2. Currently, this index is using one leaf block of space. If the index key entries are never reused upon deletion, and I keep inserting and deleting and never reuse a value, this index should grow like crazy. Let’s see:

```
EODA@ORA12CR1> begin
  2  for i in 2 .. 999999
  3    loop
  4      delete from t where x = i;
  5      commit;
  6      insert into t values (i+1);
  7      commit;
  8    end loop;
  9  end;
 10  /
PL/SQL procedure successfully completed.
```

```
EODA@ORA12CR1> analyze index t_pk validate structure;
Index analyzed.
```

```
EODA@ORA12CR1> select lf_blks, br_blks, btree_space from index_stats;
```

| LF_BLKS | BR_BLKS | BTREE_SPACE |
|---|---|---|
| 1 | 0 | 7996 |

This shows the space in the index was reused. As with most myths, however, there is a nugget of truth in there. The truth is that the space used by that initial number 2 would remain on that index block forever. The index will not coalesce itself. This means if I load a table with values 1 to 500,000 and then delete every other row (all of the even numbers), there will be 250,000 holes in the index on that column. Only if I reinsert data that will fit onto a block where there is a hole will the space be reused. Oracle makes no attempt to shrink or compact indexes. This can be done via ALTER INDEX REBUILD or COALESCE command. On the other hand, if I load a table with values 1 to 500,000 and then delete from the table every row where the value was 250,000 or less, I would find the blocks were cleaned out of the index were put back onto the FREELIST for the index. This space can be totally reused.

If you recall, this was the second myth: index space is never reclaimed. It states that once an index block is used, it will be stuck that place in the index structure forever and will only be reused if you insert data that would go into that place in the index anyway. We can show that this is false as well. First, we need to build a table with about 500,000 rows in it. For that, we’ll use the big_table script found in the Setting Up Your Environment section in the front of this book. After we have that table with its corresponding primary key index, we’ll measure how many leaf blocks are in the index and how many blocks are on the FREELIST for the index. Also, with an index, a block will only be on the FREELIST if the block is entirely empty, unlike a table. So any blocks we see on the FREELIST are completely empty and available for reuse:

```
EODA@ORA12CR1> select count(*) from big_table;
```

| COUNT(*) |
|---|
| 500000 |
