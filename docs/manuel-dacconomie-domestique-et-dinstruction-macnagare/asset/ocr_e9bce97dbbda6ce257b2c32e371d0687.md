# # Recover by Using NO RECOVERY

Prior to commencing a mirroring session, you must restore a database by using the NO RECOVERY option on the mirror instance. To do this, you need a full backup of the database that you mirror. You can create a full backup either by using SQL Server Management Studio, as shown in Figure 7-2, or by using the BACKUP DATABASE Transact-SQL statement.

![](bbox=[0.13, 0.175, 0.62, 0.52])

**FIGURE 7-2** Full database backup

For example, to perform a full backup of the AdventureMirror database to the c:\backup \adventuremirror.bak location, overwriting any existing backup file, execute the statement:

```
BACKUP DATABASE [AdventureMirror] TO DISK = 'N'c:\backup\adventuremirror.bak' WITH FORMAT ;
```

You must then restore the database backup on the mirror instance by using the NO RECOVERY option. You can configure this option on the Options page of the Restore Database dialog box. You can also do this by using the RESTORE DATABASE Transact-SQL statement with the WITH NORECOVERY option. For example, to restore the AdventureMirror database from the c:\backup\adventuremirror.bak backup file by using the WITH NORECOVERY option, execute the statement:

```
RESTORE DATABASE AdventureMirror FROM DISK = 'c:\backup\adventuremirror.bak' WITH NORECOVERY GO
```

After you have performed these steps, go back to the principal database and perform a transaction log backup. You can do this from SQL Server Management Studio or by