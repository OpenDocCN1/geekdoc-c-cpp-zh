
![](img/05f0b38c2e0ae151aa45ed17b07ef887_97_0.png)

FIGURE 2-6 Configuring MSDTC by using Failover Cluster Manager

## Quick Check

- Which system database must you modify if you want all future databases to use the Full recovery model?

## Quick Check Answer

- You must modify the model database because all new databases created on an instance inherit settings from the model database.

## Configuring Database Mail

Database Mail enables the SQL Server Database Engine to send email messages. Developers can use Database Mail to create database applications that can send email. Database Mail uses the SMTP protocol, so any compatible SMTP server can receive messages. Database Mail on SQL Server 2012 has the following properties:

- The Database Mail process is isolated from the SQL Server Database Engine. If the Database Mail process fails, SQL Server queues messages until it becomes available.
- Database Mail can use more than one target SMTP server. If one SMTP server is unavailable, Database Mail routes mail through another server.
- Database Mail is cluster aware and can be installed on failover clusters.
- You can configure multiple mail profiles within a SQL Server instance. SQL application developers choose an appropriate profile when sending messages.

Database Mail stored procedures are disabled by default. It is only possible to transmit messages using Database Mail; it is necessary to be a member of the DatabaseMailUserRole database role in the msdb database.

You configure Database Mail by performing the following steps:

1. Open SQL Server Management Studio.
2. Right-click Database Mail under the Management node and then click Configure Database Mail. This launches the Database Mail Configuration Wizard. Click Next.
3. On the Select Configuration Task page shown in Figure 2-7, choose Set Up Database Mail By Performing The Following Tasks and then click Next.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_98_0.png)

FIGURE 2-7 Select Configuration Task

4. In the Microsoft SQL Server Management Studio dialog box informing you that the Database Mail feature is not available, click Yes.
5. On the New Profile page, provide a profile name and a description and then click Add.
6. In the New Database Mail Account dialog box, as shown in Figure 2-8, provide email account details and click OK. On the New Profile page, click Next.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_99_0.png)

FIGURE 2-8 New Database Mail Account dialog box

7. On the Manage Profile Security page, click Next.

8. On the Configure System Parameters page, as shown in Figure 2-9, choose values for Account Retry Attempts and other settings and then click Next.

| System parameters | Value |
|---|---|
| Account Retry Attempts | 1 |
| Account Retry Delay (seconds) | 60 |
| Database Mail Executable Minimum Lifetime | 60000 |
| Prohibited Attachment File Extensions | .exe,.dll,.vbs |
| Database Mail Executable Minimum Lifetime (seconds) | 600 |
| Logging Level | Extended |

FIGURE 2-9 Configuring Database Mail system parameters

9. On the Complete The Wizard page, click Finish.

You have the option of enabling Database Mail when you run the Configure Database Mail Wizard. You can also enable Database Mail by using the sp_configure stored procedure with the Database Mail XPs option. To enable Database Mail by using sp_configure, use the following code:

```
sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
sp_configure 'Database Mail XPs', 1;
GO
RECONFIGURE;
```

You can disable Database Mail by changing the Database Mail XPs value to 0.

EXAM TIP Remember which stored procedure you use to enable Database Mail.

You can create Database Mail accounts by using the sysmail_add_account_sp stored procedure. For example, to create a Database Mail account named Example that uses the address example@contoso.com and the SMTP server smtp.contoso.com, use the following code:

```
EXECUTE msdb.dbo.sysmail_add_account_sp
@account_name = 'Example',
@email_address = 'example@contoso.com',
@mailserver_name = 'smtp.contoso.com';
```

MORE INFO SYSMAIL_ADD_ACCOUNT_SP You can learn more about sysmail_add_account_sp at http://msdn.microsoft.com/en-us/library/ms182804(v=sql.110).aspx.

You can configure Database Mail system parameters by using the sysmail_configure_sp stored procedure. By using this stored procedure, you can configure account retry attempts, account retry delay, how long the external mail process remains active, attachment encoding, maximum attachment size, prohibited attachment extensions, and logging level. For example, to configure Database Mail to retry 15 times before considering the account unreachable, use the following code:

```
EXECUTE msdb.dbo.sysmail_configure_sp
'AccountRetryAttempts', '15';
```

MORE INFO SYSMAIL_CONFIGURE_SP You can learn more about sysmail_configure_sp at http://msdn.microsoft.com/en-us/library/ms186321(v=sql.110).aspx.

Database Mail profiles determine which users are able to send messages by using Database Mail:

- Public profiles can be accessed by all users of any mail-host database.
- Private profiles can be accessed by a specific user of a mail-host database only. To configure a private profile, this user must be an msdb database user.

You configure public profile and private profile settings on the Manage Profile Security page, which is accessible through the Database Mail Configuration Wizard, shown in Figure 2-10.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_101_0.png)

FIGURE 2-10 Manage Profile Security page

## MORE INFO DATABASE MAIL CONFIGURATION

You can learn more about Database Mail configuration at http://technet.microsoft.com/en-us/library/ms189635(SQL.110).aspx.

## PRACTICE Configure SQL Server 2012 Instance-Level Settings

In this practice, apply what you learned in the lesson to perform SQL Server configuration tasks, including configuring memory and fill factor settings for an instance, configuring Database Mail, and configuring the properties of the model database.

### EXERCISE 1 Configure Minimum Memory and Fill Factor

In this exercise, you configure the minimum memory and default fill factor settings for a SQL Server 2012 instance. To complete this exercise, perform the following steps:

1. Log on to server SQL-A with the Kim_Akers user account.
2. Open SQL Server Management Studio and connect to the default instance on SQL-A.
3. Use sp_configure to set the minimum amount of server memory used by instance SQL-A as 512 MB.
4. Use sp_configure to set the default fill factor on the SQL-A instance to 90%.

### EXERCISE 2 Configure Database Mail on SQL-A

In this exercise, you configure Database Mail on server SQL-A. To complete this exercise, perform the following steps:

1. Log on to server SQL-A with the Kim_Akers user account.
2. Open SQL Server Management Studio.
3. Use sp_configure to enable Database Mail.
4. Start the Database Mail Configuration Wizard and create a new profile named DBMail.
5. Create a new Database Mail account with the following settings:
   - Account Name: sql-a
   - E-Mail Address: sql-a@contoso.com
   - Server Name: smtp.contoso.com
   - SMTP Authentication: Anonymous authentication
6. Configure DBMail as the default public profile.
7. Configure the following Database Mail system parameters:
   - Account Retry Attempts: 5
   - Account Retry Delay (Seconds): 120
   - Database Mail Executable Minimum Lifetime (Seconds): 800
8. Use sysmail_configure_sp to change the Account Retry Attempts value to 10.

### EXERCISE 3 Configure New Database Standardization

In this exercise, you configure the model database to ensure that all future databases you create on instance SQL-A will use the simple recovery model and have Auto Shrink and Auto Close enabled. To complete this exercise, perform the following steps:

1. Using SQL Server Management Studio, edit the properties of the model database and configure the database to use the simple recovery model.
2. Use Transact-SQL to enable Auto Shrink and Auto Close on the model database.
3. Create a new database named Exemplar. Verify that the database uses the simple recovery model and is configured to Auto Shrink and Auto Close.
