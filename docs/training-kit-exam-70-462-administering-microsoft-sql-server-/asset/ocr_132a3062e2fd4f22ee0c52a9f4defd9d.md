# # Viewing Backup History

Backup events are written to the SQL Server log from the backup source. These events are also written to the Application Event Log on the host computer. You can view backup events by using the log file viewer, as shown in Figure 11-24. To view only backup-related events, use the Filter option to view only events related to backup.

![](bbox=[0.133, 0.18, 0.642, 0.53])

FIGURE 11-24 Backup job history

You can determine whether a backup was successful by querying the backupset table in the msdb database. For example, to get the backup name, backup finish time, and backup size, execute the following Transact-SQL statement:

```
SELECT database_name, backup_finish_date, backup_size, type FROM msdb.dbo.backupset;
```

> **MORE INFO BACKUP HISTORY**
> You can learn more about backup history at http://msdn.microsoft.com/en-us/library /ms188653.aspx.