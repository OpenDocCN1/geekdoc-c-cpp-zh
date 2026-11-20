You have the option of enabling Database Mail when you run the Configure Database Mail Wizard. You can also enable Database Mail by using the sp_configure stored procedure with the Database Mail XPs option. To enable Database Mail by using sp_configure, use the following code:

```
sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
sp_configure 'Database Mail XPs', 1;
GO
RECONFIGURE;
GO
```

You can disable Database Mail by changing the Database Mail XPs value to 0.

# EXAM TIP

Remember which stored procedure you use to enable Database Mail.

You can create Database Mail accounts by using the sysmail_add_account_sp stored procedure. For example, to create a Database Mail account named Example that uses the address example@contoso.com and the SMTP server smtp.contoso.com, use the following code:

```
EXECUTE msdb.dbo.sysmail_add_account_sp
@account_name = 'Example',
@email_address = 'example@contoso.com',
@mailserver_name = 'smtp.contoso.com';
```

# MORE INFO SYSMAIL_ADD_ACCOUNT_SP

You can learn more about sysmail_add_account_sp at http://msdn.microsoft.com/en-us/library/ms182804(v=sql.110).aspx.

You can configure Database Mail system parameters by using the sysmail_configure_sp stored procedure. By using this stored procedure, you can configure account retry attempts, account retry delay, how long the external mail process remains active, attachment encoding, maximum attachment size, prohibited attachment extensions, and logging level. For example, to configure Database Mail to retry 15 times before considering the account unreachable, use the following code:

```
EXECUTE msdb.dbo.sysmail_configure_sp
'AccountRetryAttempts', '15';
```

# MORE INFO SYSMAIL_CONFIGURE_SP

You can learn more about sysmail_configure_sp at http://msdn.microsoft.com/en-us/library/ms186321(v=sql.110).aspx.