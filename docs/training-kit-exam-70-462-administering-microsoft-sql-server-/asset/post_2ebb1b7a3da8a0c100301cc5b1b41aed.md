
## Performing Transaction Log Backups

To perform a transaction log backup by using SQL Server Management Studio, execute the following steps:

- 1. Right-click the database you want to back up, choose Tasks, and then choose Back Up.
- 2. In the Back Up Database dialog box, shown in Figure 11-23, verify that Backup Type is set to Transaction Log. You can choose to back up to a backup device that hosts existing full, differential, and transaction log backups, or you can choose to back up to a separate backup device.
- 3. If backing up to the same backup device as full backups, on the Options page, choose Append To The Existing Backup Set. You can choose either to truncate the transaction log after performing the transaction log backup or to perform a tail-log backup, leaving the database in a restoring state.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_525_0.png)

FIGURE 11-23 Transaction log backup

You perform a tail-log backup prior to performing a database restoration. The default option is to have the transaction log truncated. You can perform transaction log backups by using the BACKUP LOG Transact-SQL statement. For example, to perform a transaction log backup of the AdventureWorks2012 database to the Alpha-Backup backup device, execute the following statement:

```
BACKUP LOG [AdventureWorks2012] TO [Alpha-Backup]
```

## Viewing Backup History

Backup events are written to the SQL Server log from the backup source. These events are also written to the Application Event Log on the host computer. You can view backup events by using the log file viewer, as shown in Figure 11-24. To view only backup-related events, use the Filter option to view only events related to backup.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_526_0.png)

FIGURE 11-24 Backup job history

You can determine whether a backup was successful by querying the backupset table in the msdb database. For example, to get the backup name, backup finish time, and backup size, execute the following Transact-SQL statement:

```
SELECT database_name, backup_finish_date, backup_size, type FROM msdb.dbo.backupset;
```

> **MORE INFO BACKUP HISTORY**
> You can learn more about backup history at http://msdn.microsoft.com/en-us/library/ms188653.aspx.

In this practice, you perform backup operations on the AdventureWorks2012 database.

## EXERCISE 1 Create a Backup Device and Prepare AdventureWorks2012

In this exercise, you prepare the AdventureWorks2012 database for backup operations. To complete this exercise, perform the following steps:

- 1. Log on to server SQL-A with the Kim Akers user account.
- 2. Open SQL Server Management Studio and connect to the default instance.
- 3. Verify that AdventureWorks2012 uses the full recovery model. If it does not, change the database so that it does.
- 4. Create a backup device named adv2012back that uses the c:\backup\adv2012back.bak file.

## EXERCISE 2 Back Up AdventureWorks2012

In this exercise, you perform a full, a differential, and two transaction log backups of the AdventureWorks2012 database. To complete this exercise, perform the following steps:

- 1. Create a full backup of the AdventureWorks2012 database by using SQL Server Management Studio to the adv2012back backup device.
- 2. Use Transact-SQL to perform a differential backup of the AdventureWorks2012 database to the adv2012back backup device.
- 3. Create a transaction log backup of the AdventureWorks2012 database by using the Back Up Database dialog box. Have this backup written to the adv2012back backup device.
- 4. Create a second transaction log backup of the AdventureWorks2012 database by using Transact-SQL. Have this backup written to the adv2012back backup device.
- 5. Use the log file viewer to view only information about backups.
- 6. Use a Transact-SQL statement to query the msdb.dbo.backupset table for information on the database name, backup finish time, backup size, and backup type.

## Lesson Summary

- Full database backups back up all database objects, system tables, and data.
- Differential backups back up all data that has changed since the last full backup.
- Transaction log backups back up all transaction log data that has been generated since the last transaction log backup.
- File and filegroup backups enable you to back up large databases.
- Copy backups enable you to perform backups without affecting the existing backup sequence.
- The system databases use the simple recovery model by default.
- You should back up the master and msdb databases regularly. You should back up the model database when you make changes to it.
- You can view backup history by using the log file viewer or by querying msdb.dbo.backupset.

## Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. You perform a full backup daily at 1 A.M. and transaction log backups every half hour on a database. You want to perform a full backup of the database at 1 P.M. without affecting the existing restore sequence. Which of the following backup types should you perform to accomplish this goal?
  - A. Full backup
  - B. Transaction log backup
  - C. Differential backup
  - D. Copy backup

- 2. You perform a full backup daily at 1 A.M. You perform transaction log backups every 30 minutes. You want to back up all data that has changed since the last full backup. Which of the following backups should you perform?
  - A. Full backup
  - B. Transaction log backup
  - C. Differential backup
  - D. Copy backup

- 3. Which of the following system databases do you NOT need to back up because it is regenerated each time the Database Engine restarts?
  - A. master
  - B. msdb
  - C. tempdb
  - D. model

- 4. Which backup preference should you set for an AlwaysOn availability group if you want backups to occur on secondary replicas but which enables backups to occur on the primary replica if that replica is the only one online?
  - A. Prefer Secondary
  - B. Secondary Only
  - C. Primary
  - D. Any Replica

## Lesson 3: Restoring SQL Server Databases

This lesson covers the techniques you can use to restore user and system databases, either completely or to a specific point in time.

After this lesson, you will be able to:

- Restore databases.
- Perform page restore.
- Restore system databases.
- Perform file restore.
- Restore databases protected by Transparent Data Encryption.

Estimated lesson time: 60 minutes

## Restoring Databases

Restore options depend on the backups that exist. If you have taken only full database backups, your options are going to be different than if you've taken full backups with transaction log backups. The following general rules apply to restoring databases for given existing backups:

- **Full backups only** You can restore the database by using the last full backup to the point in time when the backup operation completed.
- **Full and differential backups** You can restore the database to the point in time when the most recent differential backup operation completed. You do this by first restoring the most recent full backup by using the NORECOVERY option. You then restore the most recent differential backup by using the RECOVERY option.
- **Full and transaction log backups** Depending on the state of the database, you might be able to restore to the most recent transaction. If possible, you first back up the current transaction log by using the NO_TRUNCATE option. You then recover the most recent full backup by using the NORECOVERY option. You then restore transaction logs in order from oldest, taken after the most recent full backup by using the NORECOVERY option, until you get to the most recent transaction log, which you restore by using the RECOVERY option. You learn about point-in-time recovery later in this lesson.
- **Full, differential, and transaction log backups** Depending on the state of the database, you might be able to restore to the most recent transaction. If possible, you first back up the current transaction log by using the NO_TRUNCATE option. You then restore the most recent full backup by using the NORECOVERY option. After this is done, recover the most recent differential backup by using the NORECOVERY option.
