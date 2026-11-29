DBCC USEROPTIONS can be used to determine the isolation level for the current connection:

```
T-SQL
USE [AdventureWorks2012] ;
GO
DBCC USEROPTIONS;
GO
```

# Choosing the Read Committed Snapshot Isolation Database Option

The Read Committed Snapshot Isolation (RCSI) database option is similar to snapshot isolation level in that it enables readers to read data without being blocked by locks that have been acquired by writers. However, unlike snapshot isolation level, it does not require the user to ask for it explicitly by declaring a special isolation level. It is automatically applied whenever the transaction is at a read committed isolation level (which is the default transaction isolation level).

# Lock Duration Based on Transaction Isolation Levels

Three factors affect the duration for which locks are held. The first factor is the lock owner, which can be at the transaction level; the second is a server-side cursor; and the third is a session. The duration of each lock type based on the isolation level is shown in Table 10-6.

# TABLE 10-6 Lock Duration by Transaction Isolation Level

| Mode | Read Committed | Repeatable Read | Snapshot | Serializable |
| :--- | :--- | :--- | :--- | :--- |
| Shared | Held until data read and processed | Held until end of transaction | N/A | Held until end of transaction |
| Update | Held until data read and processed unless promoted to Exclusive | Held until data read and processed unless promoted to Exclusive | Held until data read and processed unless promoted to Exclusive | Held until end of transaction unless promoted to Exclusive |
| Exclusive | Held until end of transaction | Held until end of transaction | Held until end of transaction | Held until end of transaction |

# Monitoring Locks

You now look at the dynamic management views that provide you with information about locks and transactions currently in effect. The sys.dm_tran_locks DMV can display a view of the locks currently being held by open transactions. The sys.dm_tran_database_transactions DMV displays the open transactions at the database level, whereas sys.dm_tran_session_transactions can be used to obtain correlation information for associated sessions and transactions.