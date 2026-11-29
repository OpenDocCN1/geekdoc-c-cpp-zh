**EXAM TIP**
You can disable automatic failover in SQL Server Management Studio by changing the operating mode to either high performance (asynchronous) or high safety without automatic failover (synchronous) on the Mirroring page of the mirrored database properties.

A forced service switchover enables you to switch from the principal to the mirror. You can perform a forced service switchover only if the mirror cannot contact the principal server. Forced service switchover can result in data loss. Microsoft does not recommend performing a forced service switchover except when it is necessary to restore the service and you accept the possibility of data loss. You can perform a forced service failover by issuing the ALTER DATABASE Transact-SQL statement with the SET PARTNER FORCE_SERVICE_ALLOW_DATA_LOSS option against the mirror database. For example, to configure forced service switchover on the AdventureMirror database, connect to the mirror instance and execute the following statement:

```
USE master;
ALTER DATABASE AdventureMirror SET PARTNER FORCE_SERVICE_ALLOW_DATA_LOSS;
```

**MORE INFO ROLE SWITCHING**
You can learn more about role switching at http://msdn.microsoft.com/en-us/library/ms189850(SQL.110).aspx.

# # Monitoring Mirrored Databases

There are several tools you can use to monitor mirrored databases. You can determine the operating mode of a mirroring session by querying the sys.database_mirroring catalog view on either the principal or mirror instance. The key columns to examine are:

+   - **mirroring_safety_level_desc** Describes the mirroring safety level as FULL, OFF, UNKNOWN, or NULL if the database is offline.
+   - **mirroring_witness_name** Describes the name of the witness instance. A value of NULL indicates that no witness is configured.
+   - **mirroring_witness_state_desc** Describes the state of the witness instance. States include CONNECTED, DISCONNECTED, UNKNOWN, and NULL.

Figure 7-8 shows the results of this query against a mirrored database configured to use high-safety mode.