You then restore transaction logs in order from oldest, taken after the most recent differential backup by using the NORECOVERY option, until you get to the most recent transaction log, which you restore by using the RECOVERY option. You learn about point-in-time recovery later in this lesson.

The following limitations apply to recovering databases:

+   - You can recover databases backed up on SQL Server 2000, SQL Server 2005, SQL Server 2008, and SQL Server 2008 R2 by using SQL Server 2012.
+   - You cannot recover databases backed up by using SQL Server 2012 backup on previous versions of SQL Server.
+   - You cannot restore system databases backed up on previous versions of SQL Server on SQL Server 2012.

# MORE INFO PLANNING RESTORE SEQUENCES

You can learn more about planning restore sequences at http://msdn.microsoft.com/en-us/library/ms189627.aspx.

To perform a restore of a database that uses the full recovery model and for which there is an existing set of transaction log backups by using SQL Server Management Studio, perform the following steps:

+   1. In SQL Server Management Studio, determine whether the database is still running. If it is, perform a tail-log backup of the current transaction log, as shown in Figure 11-25.

![](bbox=[0.18, 0.51, 0.67, 0.76])

FIGURE 11-25 Tail-log backup