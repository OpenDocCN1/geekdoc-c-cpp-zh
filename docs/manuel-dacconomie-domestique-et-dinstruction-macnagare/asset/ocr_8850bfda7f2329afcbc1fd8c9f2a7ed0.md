# # Backing Up the AdventureWorks2012 Database

In this practice, you perform backup operations on the AdventureWorks2012 database.

# ## EXERCISE 1 Create a Backup Device and Prepare AdventureWorks2012

In this exercise, you prepare the AdventureWorks2012 database for backup operations. To complete this exercise, perform the following steps:

+   1. Log on to server SQL-A with the Kim Akers user account.
+   2. Open SQL Server Management Studio and connect to the default instance.
+   3. Verify that AdventureWorks2012 uses the full recovery model. If it does not, change the database so that it does.
+   4. Create a backup device named adv2012back that uses the c:\backup\adv2012back.bak file.

# ## EXERCISE 2 Back Up AdventureWorks2012

In this exercise, you perform a full, a differential, and two transaction log backups of the AdventureWorks2012 database. To complete this exercise, perform the following steps:

+   1. Create a full backup of the AdventureWorks2012 database by using SQL Server Management Studio to the adv2012back backup device.
+   2. Use Transact-SQL to perform a differential backup of the AdventureWorks2012 database to the adv2012back backup device.
+   3. Create a transaction log backup of the AdventureWorks2012 database by using the Back Up Database dialog box. Have this backup written to the adv2012back backup device.
+   4. Create a second transaction log backup of the AdventureWorks2012 database by using Transact-SQL. Have this backup written to the adv2012back backup device.
+   5. Use the log file viewer to view only information about backups.
+   6. Use a Transact-SQL statement to query the msdb.dbo.backupset table for information on the database name, backup finish time, backup size, and backup type.

# ## Lesson Summary

+   - Full database backups back up all database objects, system tables, and data.
+   - Differential backups back up all data that has changed since the last full backup.
+   - Transaction log backups back up all transaction log data that has been generated since the last transaction log backup.
+   - File and filegroup backups enable you to back up large databases.
+   - Copy backups enable you to perform backups without affecting the existing backup sequence.
+   - The system databases use the simple recovery model by default.