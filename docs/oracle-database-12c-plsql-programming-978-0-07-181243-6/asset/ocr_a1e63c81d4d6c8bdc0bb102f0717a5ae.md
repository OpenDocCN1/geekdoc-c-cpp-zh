The tnsping utility checks the sqlnet.ora parameter file for any instructions that it may contain. Net8 connections first check the sqlnet.ora file to find any network tracing instructions before proceeding with connection attempts. The Oracle Net8 tracing layers are very powerful tools and can assist you in diagnosing complex connection problems. You will find answers to configuring sqlnet.ora in the Oracle Database Net Services Reference 12c Release.

You can use a GUI tool to start, stop, and status the Oracle listener when you are running on Microsoft Windows. To find the GUI tool from the Control Panel in the Classic view, click Administrative Tools and then click Services; in the Category view, click System and Security, click Administrative Tools, and then click Services. Select OracleORCLListener in the list of services in the right panel and click Stop the service.

This section has explained where the configuration files are located and how they work to enable you to start, stop, and check the status of the Oracle listener.

# # Multiversion Concurrency Control

Multiversion Concurrency Control (MVCC) uses database snapshots to provide transactions with memory-persistent copies of the database. This means that users, via their SQL statements, interact with the in-memory copies of data rather than directly with physical data. MVCC systems isolate user transactions from each other and guarantee transaction integrity by preventing dirty transactions, writes to the data that shouldn’t happen and that make the data inconsistent. Oracle Database 12c prevents dirty writes by its MVCC and transaction model.

Transaction models depend on transactions, which are ACID-compliant blocks of code. Oracle Database 12c provides a MVCC architecture that guarantees that all changes to data are ACID-compliant, which ensures the integrity of concurrent operations on data—transactions.

As described earlier, in the section “Oracle Database Architecture,” ACID-compliant transactions meet four conditions:

+   - **Atomic** They complete or fail while undoing any partial changes.
+   - **Consistent** They change from one state to another the same way regardless of whether the change is made through parallel actions or serial actions.
+   - **Isolated** Partial changes are never seen by other users or processes in the concurrent system.
+   - **Durable** They are written to disk and made permanent when completed.

Oracle Database 12c manages ACID-compliant transactions by writing them to disk first, as redo log files only or as both redo log files and archive log files. Then it writes them to the database. This multiple-step process with logs ensures that Oracle database’s buffer cache (part of the instance memory) isn’t lost from any completed transaction. Log writes occur before the acknowledgement-of-transactions process occurs.

The smallest transaction in a database is a single SQL statement that inserts, updates, or deletes rows. SQL statements can also change values in one or more columns of a row in a table. Each SQL statement is by itself an ACID-compliant and MVCC-enabled transaction when managed by a transaction-capable database engine. The Oracle database is always a transaction-capable system. Transactions are typically a collection of SQL statements that work in close cooperation to accomplish a business objective. They’re often grouped into stored programs, which are functions, procedures, or triggers. Triggers are specialized programs that audit or protect data. They enforce business rules that prevent unauthorized changes to the data.