

![](img/59f8a99a90772f125fba7c8bc5614a94_318_0.png)

FIGURE 7-8 sys.database_mirroring catalog view

## Database Mirroring Monitor

The Database Mirroring Monitor, shown in Figure 7-9, enables you to monitor how data is being transmitted between the primary and mirrored instances in a mirroring session. You must register a database with the Database Mirroring Monitor before you can monitor that database. You can use this tool to determine the size of unsent logs, the data transfer rate, the oldest unsent transaction, the current restore rate, and the mirror commit overhead. The Database Mirroring Monitor can also provide the status of the connection to the witness if one is present, the witness address, and the operating mode.

![](img/59f8a99a90772f125fba7c8bc5614a94_318_1.png)

FIGURE 7-9 Database Mirroring Monitor

To launch the Database Mirroring Monitor from within SQL Server Management Studio, perform the following steps:

- 1. Connect to the principal server instance by using SQL Server Management Studio.
- 2. Right-click the mirrored database that you want to monitor, choose Tasks, and select Launch Database Mirroring Monitor.
- 3. In the Database Mirroring Monitor dialog box, click Register Mirrored Database.

**MORE INFO DATABASE MIRRORING MONITOR**
You can learn more about the Database Mirroring Monitor at http://msdn.microsoft.com/en-us/library/ms365809(SQL.100).aspx.

## Monitoring Mirroring by Using Stored Procedures

You can use the following stored procedures, which work independently of the Database Mirroring Monitor, to manage the monitoring of mirrored databases:

- sp_dbmmonitoraddmonitoring Enables you to create a job that updates status information of all databases mirrored on the instance
- sp_dbmmonitordropmonitoring Deletes the mirror monitoring job for all databases mirrored on an instance
- sp_dbmmonitorchangemonitoring Enables you to modify the value of a database mirroring parameter
- sp_dbmmonitorresults Enables you to view the status of monitored databases

**MORE INFO MONITORING MIRRORING**
You can learn more about monitoring database mirrors at http://msdn.microsoft.com/en-us/library/ms365781(SQL.100).aspx.

## Upgrading Mirrored Databases

You can establish a mirror session between instances running different versions of SQL Server only when you are upgrading an existing set of mirrored instances. For example, if you are upgrading a database mirrored between SQL Server 2008 instances, you can have a period when the primary and witness instances are running SQL Server 2008 and the mirror instance is running SQL Server 2012. Although it is possible to run a mix of versions, you should upgrade all instances as soon as possible so that they are running the same version of SQL Server.

- When performing an upgrade, you should:
- 1. If necessary, modify the mirroring session safety mode so that you are using high safety without automatic failover. This involves either switching from high performance or removing the witness server if you are using high safety with automatic failover.
- 2. Perform a full backup of the principal database.
- 3. Run DBCC CHECKDB on the new principal server.
- 4. Upgrade the mirror server to SQL Server 2012.
- 5. Manually fail over to the upgraded mirror server running SQL Server 2012.
- 6. Upgrade the witness server to SQL Server 2012 if you were originally using high safety with automatic failover.
- 7. Resume mirroring the database.
- 8. Switch back to the original safety mode.
- 9. Upgrade the new mirror instance to SQL Server 2012.

> **MORE INFO** UPGRADING MIRRORED DATABASES
> You can learn more about upgrading mirrored databases at http://msdn.microsoft.com/en-us/library/bb677181(SQL.110).aspx.

## **PRACTICE** Mirroring a Database

In this practice, you configure a database so that it is mirrored with high safety but without automatic failover.

### **EXERCISE 1** Prepare a Database for Mirroring

In this exercise, you make a copy of the AdventureWorks2012 database and prepare that copy so it can be used in a mirroring session between instances SQL-A and SQL-B. To complete this exercise, perform the following steps:

- 1. Log on to server SQL-A with the Kim_Akers user account and connect to the default Database Engine instance by using SQL Server Management Studio.
- 2. Use the Database Copy Wizard to make a copy of the AdventureWorks2012 database on the default instance. Name this copy AdventureMirror.
- 3. Configure AdventureMirror so that it uses the full recovery model.
- 4. Create the c:\backup directory. Back up the AdventureMirror database to the c:\backup\adventuremirror.bak file.
- 5. Log on to SQL-B with the Kim_Akers user account and create the c:\backup directory.
- 6. Copy the adventuremirror.bak file from SQL-A to the c:\backup directory of SQL-B.
- 7. On SQL-A, connect to SQL-B by using SQL Server Management Studio. Restore adventuremirror.bak on SQL-B with NO RECOVERY.
- 8. Perform a transaction log backup of the AdventureMirror database on SQL-A to the file c:\backup\adventuremirror.trn.
- 9. Copy adventuremirror.trn from SQL-A to the c:\backup directory of SQL-B.
- 10. On SQL-A, use the connection to SQL-B to restore adventuremirror.trn on that instance with NO RECOVERY.

### **EXERCISE 2** Prepare Firewall Rules, Certificates, and Endpoints for Mirroring

In this exercise, you create a firewall rule to support the endpoints that you configure. You also create the necessary certificates to support endpoint authentication. To complete this exercise, perform the following steps:

- 1. On the domain controller, edit the SQL-POLICY GPO. Add a firewall rule that allows traffic on TCP port 7024.
- 2. In SQL Server Management Studio, use appropriate Transact-SQL queries to create database master keys for SQL-A and SQL-B if none already exist.
- 3. On SQL-A, create a certificate named SQL_A_cert. On SQL-B, create a certificate named SQL_B_cert.
- 4. On SQL-A, create an endpoint named Endpoint_Mirroring that listens on all IPs on port 7024. Configure authentication to use SQL_A_cert.
- 5. On SQL-B, create an endpoint named Endpoint_Mirroring that listens on all IPs on port 7024. Configure authentication to use SQL_B_cert.
- 6. On SQL-A, back up the SQL_A_cert certificate to c:\backup\SQL_A_cert.cer.
- 7. On SQL-B, back up the SQL_B_cert certificate to c:\backup\SQL_B_cert.cer.

### **EXERCISE 3** Configure Logins, Users, Endpoint Permissions, and Database Mirroring

In this exercise, you configure logins and users for each instance and then configure partnerships for the database, which enable mirroring. To complete this exercise, perform the following steps:

- 1. On SQL-A, create a login named SQL_B_login that uses the password Pa$$w0rd.
- 2. On SQL-A, create a user named SQL_B_user for the SQL_B_login.
- 3. On SQL-A, create a certificate for SQL_B_user that uses the backed up certificate SQL_B_cert.cer that you exported from instance SQL-B.
- 4. On SQL-B, create a login named SQL_A_login that uses the password Pa$$w0rd.
- 5. On SQL-B, create a user named SQL_A_user for the SQL_A_login.
- 6. On SQL-B, create a certificate for SQL_A_user that uses the backed up certificate SQL_A_cert.cer that you exported from instance SQL-A.
- 7. On instance SQL-A, grant CONNECT on the Endpoint_Mirroring endpoint to the SQL_B_login.
- 8. On instance SQL-B, grant CONNECT on the Endpoint_Mirroring endpoint to the SQL_A_login.
- 9. On instance SQL-B, use the ALTER DATABASE statement to set the partner as TCP://sql-a.contoso.com:7024.
- 10. On instance SQL-A, use the ALTER DATABASE statement to set the partner as TCP://sql-b.contoso.com:7024.

### **EXERCISE 4** Perform Failover and Change Operating Mode

In this exercise, you perform failover so that instance SQL-B is the principal instance for the AdventureMirror database. To complete this exercise, perform the following steps:

- 1. On SQL-A, open SQL Server Management Studio and edit the properties of the AdventureMirror database.
- 2. Perform failover so that instance SQL-B is the primary instance.
- 3. View the properties of the AdventureMirror database on instance SQL-B. Verify that they match Figure 7-10.

![](img/59f8a99a90772f125fba7c8bc5614a94_322_0.png)

FIGURE 7-10 Properties after failover

- 4. Use an appropriate Transact-SQL statement to switch the operating mode from high safety to high performance.
- 5. Use the Database Mirroring Monitor to verify that these changes have been made and that the principal and the mirror are synchronized.

