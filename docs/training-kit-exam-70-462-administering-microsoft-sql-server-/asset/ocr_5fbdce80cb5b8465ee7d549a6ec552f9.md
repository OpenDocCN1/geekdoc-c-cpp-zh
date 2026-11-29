You can add a security principal, including another role, to a database role by using the sp_addrolemember stored procedure. For example, to add the Chicken role to the db_datawriter fixed database role, execute the statement:

```
EXEC sp_addrolemember [db_datawriter], [Chicken];
```

You can also use the ALTER ROLE statement to accomplish the same goal. For example, to add the Egg role to the db_datawriter fixed database role, execute the following Transact-SQL statement from the relevant database:

```
ALTER ROLE [db_datawriter] ADD MEMBER [Egg];
```

You cannot add any of the fixed database roles except the Public role to a fixed or flexible database role.

MORE INFO | DATABASE ROLES

You can learn more about database roles at http://msdn.microsoft.com/en-us/library/ms189121(SQL.110).aspx.

# Using Flexible Database Roles

Flexible database roles enable you to use roles with a custom set of permissions. You can nest flexible database roles in a manner similar to the way you nest security groups in Active Directory. To create a flexible database role by using SQL Server Management Studio and to grant that role permissions, perform the following steps:

+   1. Locate the database in which you want to create the flexible database role.
+   2. Right-click the Roles node and click New Database Role.
+   3. On the Database Role dialog box General page, provide a name for the database role and specify a role owner.
+   The role owner can manage the role. The default role owner is the security principal who created the role. You can also choose the schemas owned by the role and the principals who are members of the role.
+   4. On the Securables tab, click Search to find a particular securable.
+   You can search for a specific object, specify a type of object, as shown in Figure 6-1, or choose all objects in a particular schema.