**MORE INFO COPY DATABASE WIZARD**

You can learn more about the Copy Database Wizard at http://msdn.microsoft.com/en-us/library/ms188664(SQL.110).aspx.

**NOTE FIREWALL CONFIGURATION ON DESTINATION INSTANCE**

If you are having problems performing a database copy by using the wizard, set the firewall on the destination instance to allow incoming traffic on UDP ports 137, 138 (for the object method), and 1434 (for the detach and attach method).

# # Copying Databases with Backup and Restore

You can restore backups taken of databases hosted on SQL Server 2005, SQL Server 2008, SQL Server 2008 R2, and SQL Server 2012 on a SQL Server 2012 instance. Prior to performing this task, you should create the same backup devices on the destination instance as you use on the source instance.

The general steps involved in using the backup and restore method are as follows:

+   1. Use either SQL Server Management Studio or Transact-SQL to back up the database that you want to copy on the source instance.
+   2. Transfer the backup file to the destination instance.
+   3. Restore the backup on the destination instance.

**EXAM TIP**

SQL Server 2012 uses different default paths than SQL Server 2005, SQL Server 2008, and SQL Server 2008 R2. When restoring a database backup taken from a previous version, remember to use the MOVE option.

When performing a restore operation, you might need to restore to an alternate location, especially if the destination instance doesn’t have the same volume configuration as the source instance. Depending on the configuration of the destination instance, it also might be necessary to restore by using a different name. When you perform a restore operation, the principal who performs the restore operation becomes the owner of the restored database. Performing a backup of a database does not back up all the metadata for the database. For example, you must migrate logins and jobs from the original server instance when using the backup and restore method of migrating or copying a database. You learn more about backup devices, backup, and restore in Chapter 11, “SQL Server Agent, Backup, and Restore.”

**MORE INFO COPY DATABASES WITH BACKUP AND RESTORE**

You can learn more about copying databases with backup and restore at http://msdn.microsoft.com/en-us/library/ms190436(SQL.110).aspx.