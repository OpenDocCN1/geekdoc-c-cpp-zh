
It will even respond to commands such as the following:

```
EODA@ORA12CR1> begin
  2  dbms_stats.gather_index_stats( user, 'MYINDEX' );
  3  end;
  4  /
PL/SQL procedure successfully completed.
```

It will participate with the optimizer at runtime to determine the relative cost of using a text index over some other index or a full scan. The interesting thing about all of this is that you or I could have developed this index. The implementation of the text index was done without inside kernel knowledge. It was done using the dedicated, documented, and exposed API. The Oracle database kernel is not aware of how the text index is stored (the APIs store it in many physical database tables per index created). Oracle is not aware of the processing that takes place when a new row is inserted. Oracle text is really an application built on top of the database, but in a wholly integrated fashion. To you and me, it looks just like any other Oracle database kernel function, but it is not.

I personally have not found the need to go and build a new exotic type of index structure. I see this particular feature as being of use mostly to third-party solution providers that have innovative indexing techniques.

I think the most interesting thing about application domain indexes is that they allow others to supply new indexing technology I can use in my applications. Most people will never make use of this particular API to build a new index type, but most of us will use the end results. Virtually every application I work on seems to have some new index associated with it, XML to be dealt with, or images to be stored and categorized. The Oracle Multimedia set of functionality, implemented using the Application Domain Indexing feature, provides these capabilities. As time passes, the set of available index types grows. We'll take a more in-depth look at the text index in a subsequent chapter.

## Invisible Indexes

In Oracle Database 11g and higher, you have the option of making an index invisible to the optimizer. The index is only invisible in the sense that the optimizer won't use the index when creating an execution plan. You can either create an index as invisible or alter an existing index to be invisible. Here we create a table, load it with test data, generate statistics, and then create an invisible index:

```
EODA@ORA12CR1> create table t( x int );
Table created.
EODA@ORA12CR1> insert into t select round(dbms_random.value(1,10000)) from dual
  2  connect by level <=10000;
EODA@ORA12CR1> exec dbms_stats.gather_table_stats(user, 'T');
PL/SQL procedure successfully completed.
EODA@ORA12CR1> create index ti on t(x) invisible;
Index created.
```

Now we turn on autotrace and run a query where one would expect the optimizer to use the index when generating an execution plan:

```
EODA@ORA12CR1> set autotrace traceonly explain
EODA@ORA12CR1> select * from t where x=5;
```

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|----|-----------|------|------|-------|-------------|------|
| 0 | SELECT STATEMENT | | 2 | 8 | 7 (0) | 00:00:01 |
| * 1 | TABLE ACCESS FULL | T | 2 | 8 | 7 (0) | 00:00:01 |

The prior output shows that the index wasn't used by the optimizer. You can toggle an index's visibility to the optimizer during a session by setting the OPTIMIZER_USE_INVISIBLE_INDEXES initialization parameter to TRUE (the default is FALSE). For example, for the currently connected session, the following instructs the optimizer to consider invisible indexes when generating an execution plan:

```
EODA@ORA12CR1> alter session set optimizer_use_invisible_indexes=true;
```

Rerunning the prior query shows the optimizer now takes advantage of the index:

```
EODA@ORA12CR1> select * from t where x=5;
```

| Id | Operation | Name | Rows | Bytes | Cost (%CPU) | Time |
|----|-----------|------|------|-------|-------------|------|
| 0 | SELECT STATEMENT | | 2 | 8 | 1 (0) | 00:00:01 |
| * 1 | INDEX RANGE SCAN | TI | 2 | 8 | 1 (0) | 00:00:01 |

If you want all sessions to consider using invisible indexes, then alter the OPTIMIZER_USE_INVISIBLE_INDEXES parameter via the ALTER SYSTEM statement. This makes all invisible indexes visible to the optimizer when generating execution plans.

You can make an index permanently visible to the optimizer by altering it to visible:

```
EODA@ORA12CR1> alter index ti visible;
```

Index altered.

Keep in mind that although an invisible index may be invisible to the optimizer, it can still impact performance in the following ways:

- Invisible indexes consume space and resources as the underlying table has records inserted, updated, or deleted. This could impact performance (slow down DML statements).
- Oracle can still use an invisible index to prevent certain locking situations when a B*Tree index is placed on a foreign key column.
- If you create a unique invisible index, the uniqueness of the columns will be enforced regardless of the visibility setting.

Therefore, even if you create an index as invisible, it can still influence the behavior of SQL statements. It would be erroneous to assume that an invisible index has no impact on the applications using the tables on which invisible indexes exist. Invisible indexes are only invisible in the sense that the optimizer won't consider them for use when generating execution plans unless instructed to do so.

So what is the usefulness of invisible indexes? These indexes still have to be maintained (hence slowing performance), but cannot be used by queries that can't see them (hence never boosting performance). One example would be if you wanted to drop an index from a production system. The idea being you could make the index invisible and see if performance suffered. In this case, before dropping the index, you'd also have to be careful that the index wasn't placed on a foreign key column or wasn't being used to enforce uniqueness. Another example would be where you wanted to add an index to a production system and test it to determine if performance improved. You could add the index as invisible and selectively make it visible during a session to determine its usefulness. Here again, you'd also have to be mindful that even though the index is invisible, it will consume space and require resources to maintain.

## Multiple Indexes on the Same Column Combinations

Prior to Oracle Database 12c, you could not have multiple indexes defined on one table with the exact same combination of columns. For example:

```
EODA@ORA11GR2> create table t(x int);
Table created.
EODA@ORA11GR2> create index ti on t(x);
Index created.
EODA@ORA11GR2> create bitmap index tb on t(x) invisible;
ERROR at line 1:
ORA-01408: such column list already indexed
```

Starting with 12c, you can define multiple indexes on the same set of columns. However, you can only do this if the indexes are physically different; for example, when one index is created as a B*Tree index, and the second index as a bitmap index. Also, there can be only one visible index for the same combination of columns on a table. Therefore, running the prior CREATE INDEX statements works in an Oracle 12c database:

```
EODA@ORA12CR1> create table t(x int);
Table created.
EODA@ORA12CR1> create index ti on t(x);
Index created.
EODA@ORA12CR1> create bitmap index tb on t(x) invisible;
Index created
```

Why would you want two indexes defined on the same set of columns? Say you had originally built a data warehouse star schema with all B*Tree indexes on the fact table foreign key columns, and later discover through testing that bitmap indexes will perform better for the types of queries applied to the star schema. Therefore, you want to convert to bitmap indexes as seamlessly as possible. So you first built the bitmap indexes as invisible. Then when you're ready, you can drop the B*Tree indexes and then alter the bitmap indexes to be visible.

## Indexing Extended Columns

With the advent of Oracle 12c, the VARCHAR2, NVARCHAR2, and RAW datatypes can now be configured to store up to 32,767 bytes of information (previously, the limit was 4,000 bytes for VARCHAR2 and NVARCHAR2, and 2000 bytes for RAW). Since Chapter 12 contains the details for enabling a database with extended datatypes, I won't repeat that information here. The focus of this section is to explore indexing extended columns.

Let's start by creating a table with an extended column and then try to create a regular B*Tree index on that column:

```
EODA@012CE> create table t(x varchar2(32767));
Table created.
```
