You can create a SQL Server-authenticated login to use the password expiration and complexity policies that apply to the host operating system by using the following options with the CREATE LOGIN statement:

+   CHECK_EXPIRATION Enables you to configure SQL Server-authenticated logins so that the password expiration policy that applies to the host operating system applies to the login. This option can be set to ON or OFF with the default value of OFF.

+   CHECK_POLICY Enables you to configure SQL Server-authenticated logins so that the password complexity policy that applies to the host operating system applies to the login. Password complexity policy includes minimum and maximum password lengths and whether the password must contain a mix of uppercase, lowercase, numeric, and symbol characters. This option can be set to ON or OFF with the default value of ON.

# MORE INFO CREATE LOGIN

To learn more about the CREATE LOGIN Transact-SQL statement, consult http://msdn.microsoft.com/en-us/library/ms189751(SQL.110).aspx.

# Quick Check

+   Which security principals can you use with a SQL Server login that uses Windows authentication?

# Quick Check Answer

+   You can use a local user account, a local security group, a domain user account, or a domain security group as the basis for a Windows-authenticated SQL Server login.

# Certificate Authentication

You can create a certificate to be associated with a login if a database master key is present by using the CREATE CERTIFICATE statement. For example, to create a certificate to be associated with the login that you want to use with a SQL Server login for Dan Bacon and which expires on the first of January 2018, issue the following Transact-SQL statement:

```
CREATE CERTIFICATE Dan_Bacon
WITH SUBJECT = 'Dan Bacon certificate in master database',
EXPRY_DATE = '01/01/2018';
```

After the certificate is present, you can create a login based on the certificate by using the CREATE LOGIN statement. For example, to create a login for Dan_Bacon using the Dan_Bacon certificate created in the earlier example, issue the following Transact-SQL statement:

```
CREATE LOGIN Dan_Bacon FROM CERTIFICATE Dan_Bacon;
```