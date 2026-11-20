![](bbox=[0.135, 0.055, 0.615, 0.405])

# FIGURE 5-12 New application role

On the General page, provide the application role with a name and a password. On the Securables page, choose the securables and the explicit permissions to which you want to grant the application role access.

You use the CREATE APPLICATION ROLE Transact-SQL statement. When you use this statement, you must create a password for the application role. The password you use for the application role must meet the complexity requirements that apply to passwords on the host operating system. For example, to create an application role named app_role_alpha in the AdventureWorks2012 database with the password Pa$$w0rd, execute the statement:

```
USE [AdventureWorks2012]
GO
CREATE APPLICATION ROLE app_role_alpha WITH PASSWORD = 'Pa$$w0rd';
GO
```

You can use the ALTER APPLICATION ROLE Transact-SQL statement to change the name, password, or default schema applied to an application role. You can use the DROP APPLICATION ROLE statement to remove an existing application role.

> **MORE INFO** APPLICATION ROLES
> 
> You can learn more about application roles at http://msdn.microsoft.com/en-us/library /ms190998(SQL.110).aspx.