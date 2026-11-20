
![](img/59f8a99a90772f125fba7c8bc5614a94_469_0.png)

### FIGURE 10-9 Intent locks

- Exclusive lock (X)
- Intent exclusive (IX)

## Lock Modes

In an effort to be efficient with locking, SQL Server supports different lock modes. The lock modes are listed in Table 10-3.

### TABLE 10-3 Lock Modes

| Lock mode | Description |
| :--- | :--- |
| Shared (S) | Used for read operations that do not change or update data, such as a SELECT statement. |
| Update (U) | Used on resources that might be updated. |
| Exclusive (X) | Used for data-modification operations, such as INSERT, UPDATE, or DELETE. Ensures that multiple updates cannot be made to the same resource at the same time. |
| Intent | Used to establish a lock hierarchy. The types of intent locks are intent shared (IS), intent exclusive (IX), and shared with intent exclusive (SIX). |
| Schema | Used when an operation dependent on the schema of a table is executing. The types of schema locks are schema modification (Sch-M) and schema stability (Sch-S). |
| Bulk Update (BU) | Used when bulk copying data into a table and the TABLOCK hint is specified. |
| Key-range | Protects the range of rows read by a query when using the serializable transaction isolation level. Ensures that other transactions cannot insert rows that would qualify for the queries of the serializable transaction if the queries were run again. |

The intent locks can be regarded as a modifier for the other lock modes, so you would place a shared lock (S) on a row to read it, and an intent shared lock (IS) would be placed along the navigation to the root of the B-tree.

## Explaining Lock Compatibility

Although some lock types prevent other transactions from acquiring locks on the same resource, many locks are compatible with each other. An abbreviated lock compatibility chart is shown in Table 10-4. Reading this chart can be confusing, so an example will help. Transaction T1 currently holds an update lock (U) on a row. Transaction T2 grants a shared lock on that row. By examining the matrix, you can see that T2 will be granted the shared lock. Based on the previous discussion about exclusive locks, you might wonder why a currently granted IX lock would be compatible with the request for another IX lock. This is because the intent locks are never held at the actual resource level (like a row); they are at least one level above in the tree.

| Requested mode | IS | S | U | IX | SIX | X |
|---|---|---|---|---|---|---|
| Intent shared (IS) | Yes | Yes | Yes | Yes | Yes | No |
| Shared (S) | Yes | Yes | Yes | No | No | No |
| Update (U) | Yes | Yes | No | No | No | No |
| Intent exclusive (IX) | Yes | No | No | Yes | No | No |
| Shared with intent exclusive (SIX) | Yes | No | No | No | No | No |
| Exclusive (X) | No | No | No | No | No | No |

> **MORE INFO LOCK COMPATIBILITY MATRIX**
> You can learn more about the lock compatibility matrix at http://msdn.microsoft.com/en-us/library/ms186396(v=sql.110).aspx.

## Understanding Dynamic Lock Management

SQL Server uses dynamic lock management to increase concurrency in the database. For example, if your transaction modifies one row in a table, SQL Server will take a row lock for the duration of the modification. However, in large tables in which many row locks would be required, SQL Server will instead take a page or table lock. This is dependent on all transactions that take locks on a table. If the query optimizer decides that a large number of rows will be affected, the higher-level locks can be taken at the beginning of the transaction.

However, SQL Server can also dynamically escalate the lock types during execution. If the total number of row locks taken by 100 user queries exceeds the threshold, SQL Server will take a table lock and then release all the read locks. This simplifies management of the locks but results in decreased concurrency.

> NOTE TUNING TIP
> 
> Microsoft best practices specify that all tables should have a clustered index created because queries against heaps generally lead to table locks (because all leaf pages have to be scanned for results that match the query predicate) and reduce concurrency.

## Understanding Transaction Isolation Levels

The American National Standards Institute (ANSI) specifies four transaction isolation levels, each of which has very specific characteristics. The characteristics of the isolation levels are as follows:

- **Dirty read** A dirty read occurs when a transaction is allowed to read data from a row that has been modified by another running transaction that has not yet committed.

- **Non-repeatable read** A non-repeatable read occurs when, during the course of a transaction, a row is retrieved twice and the values within the row differ between reads.

- **Phantom read** A phantom read occurs when, in the course of a transaction, two identical queries are executed, and the collection of rows returned by the second query is different from that returned by the first.

Table 10-5 identifies which of these characteristics is associated with each isolation level.

### TABLE 10-5 Isolation Levels and Concurrency Side Effects

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
| :--- | :--- | :--- | :--- |
| SERIALIZABLE | No | No | No |
| REPEATABLE READ | No | No | Yes |
| READ COMMITTED (default) | No | Yes | Yes |
| READ UNCOMMITTED | Yes | Yes | Yes |

> MORE INFO ISOLATION LEVELS
> 
> You can learn more about SQL isolation levels at http://msdn.microsoft.com/en-us/library/ms189122(sql.110).aspx.

> EXAM TIP
> 
> The read committed isolation level is the default isolation level in SQL Server.

In addition to the ANSI standard isolation levels, SQL Server provides a nonstandard isolation level that can improve concurrency and that has the same characteristics as the serializable isolation level. The isolation level specifies that the data read by any statement in a transaction will be the transactionally consistent version of the data that existed at the start of the transaction.

The transaction can recognize only data modifications that were committed before the start of the transaction. Data modifications made by other transactions after the start of the current transaction are not visible to statements running in the current transaction. The effect is that the statements in a transaction get a snapshot of the committed data as it existed at the start of the transaction.

To use this isolation level, a database option must be changed because this isolation level introduces additional resources in tempdb. Also, at the beginning of the transaction, you must specify the snapshot isolation level in your T-SQL code. This isolation level requires both steps for SQL Server to use this feature.

## T-SQL

```
USE [AdventureWorks2012]
GO
ALTER DATABASE AdventureWorks2012 SET ALLOW_SNAPSHOT_ISOLATION ON
GO
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
GO
BEGIN TRANSACTION;
GO
SELECT *
FROM HumanResources.EmployeePayHistory;
GO
SELECT *
FROM HumanResources.Department;
GO
COMMIT TRANSACTION;
GO
```

**NOTE SNAPSHOT ISOLATION LEVEL DATABASE OPTION**

If you attempt to set the transaction isolation level to snapshot, but you have not enabled the database option to this transaction isolation level, you will receive the following error message:

Msg 3952, Level 16, State 1, Line 1

Snapshot isolation transaction failed accessing database ‘AdventureWorks2012’ because snapshot isolation is not allowed in this database. Use ALTER DATABASE to allow snapshot isolation.

DBCC USEROPTIONS can be used to determine the isolation level for the current connection:

```
T-SQL
USE [AdventureWorks2012] ;
GO
DBCC USEROPTIONS ;
GO
```

## Choosing the Read Committed Snapshot Isolation Database Option

The Read Committed Snapshot Isolation (RCSI) database option is similar to snapshot isolation level in that it enables readers to read data without being blocked by locks that have been acquired by writers. However, unlike snapshot isolation level, it does not require the user to ask for it explicitly by declaring a special isolation level. It is automatically applied whenever the transaction is at a read committed isolation level (which is the default transaction isolation level).

## Lock Duration Based on Transaction Isolation Levels

Three factors affect the duration for which locks are held. The first factor is the lock owner, which can be at the transaction level; the second is a server-side cursor; and the third is a session. The duration of each lock type based on the isolation level is shown in Table 10-6.

### TABLE 10-6 Lock Duration by Transaction Isolation Level

| Mode | Read Committed | Repeatable Read | Snapshot | Serializable |
|---|---|---|---|---|
| Shared | Held until data read and processed | Held until end of transaction | N/A | Held until end of transaction |
| Update | Held until data read and processed unless promoted to Exclusive | Held until data read and processed unless promoted to Exclusive | Held until data read and processed unless promoted to Exclusive | Held until end of transaction unless promoted to Exclusive |
| Exclusive | Held until end of transaction | Held until end of transaction | Held until end of transaction | Held until end of transaction |

## Monitoring Locks

You now look at the dynamic management views that provide you with information about locks and transactions currently in effect. The sys.dm_tran_locks DMV can display a view of the locks currently being held by open transactions. The sys.dm_tran_database_transactions DMV displays the open transactions at the database level, whereas sys.dm_tran_session_transactions can be used to obtain correlation information for associated sessions and transactions.
