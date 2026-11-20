![](bbox=[0.21, 0.05, 0.69, 0.4])

# FIGURE 5-2 New domain group SQL login

To create a Windows-authenticated SQL Server login, use the CREATE LOGIN Transact-SQL statement with the FROM WINDOWS option. For example, to create a SQL Server login by using the local account Local_One on the server SQL-A, use the Transact-SQL statement:

```
CREATE LOGIN "SQL-A\Local_One" FROM WINDOWS;
```

To create a SQL Server login using the local security group Group_One on the server SQL-A, use the Transact-SQL statement:

```
CREATE LOGIN "SQL-A\Group_One" FROM WINDOWS;
```

To create a SQL Server login using the domain account Account_Two from the domain Contoso, use the Transact-SQL statement:

```
CREATE LOGIN "CONTOSO\Account_Two" FROM WINDOWS;
```

To create a SQL Server login using the domain security group Group_Two from the domain Contoso, use the Transact-SQL statement:

```
CREATE LOGIN "CONTOSO\Group_Two" FROM WINDOWS;
```

MORE INFO CREATING LOGINS
To learn more about creating logins, consult the following page: http://msdn.microsoft.com/en-us/library/aa337562(SQL.110).aspx.