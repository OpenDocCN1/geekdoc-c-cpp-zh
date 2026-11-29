
perform the copy. The key is that your strategy should ensure that the databases on the production server remain online.

- 2. You should use the Script Login As method of migrating the SQL logins because the problem statement says that all logins use Windows authentication. You might also consider using the script published with Knowledge Base article KB918992, which enables you to automate the migration of both SQL Server–authenticated and Windows-authenticated SQL logins, although in this case, because you don’t have to worry about migrating passwords, the Script Login As method might be simpler. You can also use the Copy Database Wizard to migrate the logins.

- 3. A detach operation takes the database offline from its current instance. Although you can make a copy of the files and then reattach on the original instance and the destination instance, using the Backup and Restore method of copying a database ensures that the database remains online on the original host during the migration.

## Case Scenario 2

- 1. You use the bcp utility to import data into the database from the command line.
- 2. Use the SQL Server Import and Export Wizard to create an Integration Services package. Schedule the package to execute on a periodic basis.
- 3. You could use the SELECT...INTO statement to copy the contents of existing tables quickly into new tables if the new tables are associated with a different database hosted on the same instance.

## SQL Server Logins, Roles, and Users

## Exam objectives in this chapter:

- Manage logins and server roles.
- Manage users and database roles.

Understanding how to assign appropriate permissions to security principals is critical for database administrators. Many find understanding the differences among SQL logins, users, and roles to be difficult. This is because many have come from a background in server administration in which the terms login and user are used interchangeably. In this chapter, you learn about the difference between logins and users and between database roles and server roles. You also learn about contained users, a feature new in SQL Server 2012, and why you might want to implement this new feature.

## Lessons in this chapter:

- Lesson 1: Managing Logins and Server Roles 194
- Lesson 2: Managing Users and Database Roles 209

## Before You Begin

To complete the practice exercises in this chapter, make sure that you have:

- Completed the setup tasks for installing computers DC, SQL-A, SQL-B, and SQL-CORE as outlined in the introduction of this book.
- Completed the setup tasks outlined in the end-of-lesson practice exercises in Chapter 1, “Planning and Installing SQL Server 2012,” through Chapter 4, “Migrating, Importing, and Exporting.”

No additional configuration is required for this chapter.

## Lesson 1: Managing Logins and Server Roles

This lesson covers managing security principals at the instance level. Security principals at this level allow access to the instance and serve as a gateway to the security principals that allow access to databases hosted on the instance. In this lesson, you learn about the different kinds of authentication you can use to support logins to SQL Server, how to use fixed server roles, and how to create user-defined server roles, a feature new in SQL Server 2012.

After this lesson, you will be able to:

- Create SQL Server-authenticated SQL Server logins.
- Administer Windows-authenticated SQL Server logins.
- Create SQL logins authenticated by certificate and asymmetric key.
- Manage fixed server roles.
- Create user-defined server roles.
- Grant and deny access to the Database Engine instance.

Estimated lesson time: 60 minutes

## SQL Logins

Logins are the credentials that authenticate connections to an instance. Except in the case of an instance configured to support contained databases, a database user must map to an existing SQL Server login. You can differentiate SQL Server logins based on the type of authentication method used. SQL Server 2012 supports the following login types:

- Windows-authenticated login
- SQL Server-authenticated login
- Certificate
- Asymmetric key

A security principal must have the ALTER ANY LOGIN permission to be able to create SQL logins.

> **EXAM TIP**
> It is important to remember the difference between logins and users.

## Windows-Authenticated SQL Server Logins

Windows-authenticated SQL Server logins are instance logins in which the operating system handles authentication. You can map a Windows-authenticated SQL Server login to a local user account, a local security group, a domain user account, or a domain security group. The type of authentication you use depends on your organization's needs. Controlling access by using local computer-based or domain-based groups can reduce the number of SQL logins required but requires giving database administrators the ability to manage membership of these groups. Password complexity and expiration policies are determined by either the local security policy or domain-based Group Policy settings.

To create a Windows-authenticated SQL Server login by using SQL Server Management Studio, perform the following steps:

- 1. Open SQL Server Management Studio and connect to the Database Engine instance on which you want to create the Windows-authenticated SQL Server login.
- 2. Right-click the Security node, click New, and then click Login. This opens the Login - New dialog box. Ensure that Windows Authentication is selected and then click Search.
- 3. The Select User Or Group dialog box defaults to the local host server's security account database. If you want to use a group account, you must click the Object Types button and select the Groups object, as shown in Figure 5-1.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_220_0.png)

FIGURE 5-1 Choose object type

- 4. If you want to use a security principal from the host computer's local account database, enter either the user or group name and then click OK. If you want to create a Windows-authenticated SQL Server login that uses a domain security principal, click Locations and then select the domain that hosts the security principal. Click OK, enter the user or group name, and then click OK.
- 5. On the Login - New page, verify that the appropriate security principal is selected, as shown in Figure 5-2, and then click OK.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_221_0.png)

## FIGURE 5-2 New domain group SQL login

To create a Windows-authenticated SQL Server login, use the CREATE LOGIN Transact-SQL statement with the FROM WINDOWS option. For example, to create a SQL Server login by using the local account Local_One on the server SQL-A, use the Transact-SQL statement:

```
CREATE LOGIN "SQL-A\\Local_One" FROM WINDOWS;
```

To create a SQL Server login using the local security group Group_One on the server SQL-A, use the Transact-SQL statement:

```
CREATE LOGIN "SQL-A\\Group_One" FROM WINDOWS;
```

To create a SQL Server login using the domain account Account_Two from the domain Contoso, use the Transact-SQL statement:

```
CREATE LOGIN "CONTOSO\\Account_Two" FROM WINDOWS;
```

To create a SQL Server login using the domain security group Group_Two from the domain Contoso, use the Transact-SQL statement:

```
CREATE LOGIN "CONTOSO\\Group_Two" FROM WINDOWS;
```

> > **MORE INFO  CREATING LOGINS**
> > To learn more about creating logins, consult the following page: http://msdn.microsoft.com/en-us/library/aa337562(SQL.110).aspx.

## SQL Server–Authenticated Logins

SQL Server–authenticated logins are authenticated by the Database Engine instance rather than through the host operating system or a domain controller. SQL Server–authenticated login passwords are stored within the master database. If the SQL Server authentication option button is disabled, you must configure the instance to support mixed-mode authentication.

To create a SQL Server–authenticated login by using SQL Server Management Studio, perform the following steps:

- 1. Open SQL Server Management Studio, right-click the Security node, click New, and then click Login.
- 2. In the Login - New dialog box, enter a login name, ensure that SQL Server Authentication is selected, and then enter and confirm a password for the SQL Server–authenticated login.
- 3. Choose whether to enforce password policy and password expiration and whether the user must change the password at the next login, as shown in Figure 5-3. Click OK.

![](img/05f0b38c2e0ae151aa45ed17b07ef887_222_0.png)

FIGURE 5-3 New SQL Server–authenticated login

You can create a new SQL Server–authenticated login using the CREATE LOGIN statement and the WITH PASSWORD option. For example, to create a SQL Server–authenticated login named sql_user_a with the password Pa$$w0rd, execute the following statement:

```
CREATE LOGIN sql_user_a WITH PASSWORD = 'Pa$$w0rd';
```
