# Lesson 3: Restoring SQL Server Databases

This lesson covers the techniques you can use to restore user and system databases, either completely or to a specific point in time.

After this lesson, you will be able to:
- Restore databases.
- Perform page restore.
- Restore system databases.
- Perform file restore.
- Restore databases protected by Transparent Data Encryption.

Estimated lesson time: 60 minutes

# Restoring Databases

Restore options depend on the backups that exist. If you have taken only full database backups, your options are going to be different than if you've taken full backups with transaction log backups. The following general rules apply to restoring databases for given existing backups:

+   - **Full backups only** You can restore the database by using the last full backup to the point in time when the backup operation completed.
+   - **Full and differential backups** You can restore the database to the point in time when the most recent differential backup operation completed. You do this by first restoring the most recent full backup by using the NORECOVERY option. You then restore the most recent differential backup by using the RECOVERY option.
+   - **Full and transaction log backups** Depending on the state of the database, you might be able to restore to the most recent transaction. If possible, you first back up the current transaction log by using the NO_TRUNCATE option. You then recover the most recent full backup by using the NORECOVERY option. You then restore transaction logs in order from oldest, taken after the most recent full backup by using the NORECOVERY option, until you get to the most recent transaction log, which you restore by using the RECOVERY option. You learn about point-in-time recovery later in this lesson.
+   - **Full, differential, and transaction log backups** Depending on the state of the database, you might be able to restore to the most recent transaction. If possible, you first back up the current transaction log by using the NO_TRUNCATE option. You then restore the most recent full backup by using the NORECOVERY option. After this is done, recover the most recent differential backup by using the NORECOVERY option.