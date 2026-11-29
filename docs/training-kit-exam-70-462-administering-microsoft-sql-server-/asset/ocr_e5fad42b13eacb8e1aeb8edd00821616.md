using the BACKUP LOG statement. For example, to perform a transaction log backup of the AdventureMirror database to the c:\backup\adventuremirror.trn location, execute this statement:

```
BACKUP LOG AdventureMirror
TO DISK = 'C:\backup\adventuremirror.trn'
GO
```

You then must apply this transaction log backup to the database that you restored by using the WITH NORECOVERY option on the restoring instance. You can do this by using SQL Server Management Studio or by using the RESTORE LOG statement with the WITH NORECOVERY option. For example, to restore the c:\backup\adventuremirror.trn transaction log backup file to the AdventureMirror database by using the WITH NORECOVERY option, execute the statement:

```
RESTORE LOG AdventureMirror
FROM DISK = 'C:\backup\adventuremirror.trn'
WITH FILE=1, NORECOVERY
GO
```

You must also restore any other transaction log backups that were taken prior to enabling mirroring. You learn about backup and recovery in detail in Chapter 11, "SQL Server Agent, Backup, and Restore."

> **MORE INFO PREPARE MIRROR DATABASE FOR MIRRORING**
> You can learn more about preparing a mirror database for mirroring at http://msdn.microsoft.com/en-us/library/ms189047(SQL.110).aspx.

# Endpoint Firewall Rules

When configuring a mirroring session, you must configure firewall rules to allow traffic through on the endpoint. For example, to support the mirroring configuration shown in Figure 7-3, it is necessary to allow traffic on TCP port 7024.

+   ### Quick Check
+   - What recovery model must a database be set to use before you can mirror it?
+   
+   ### Quick Check Answer
+   - A database must be set to use the full recovery model before you can mirror it.