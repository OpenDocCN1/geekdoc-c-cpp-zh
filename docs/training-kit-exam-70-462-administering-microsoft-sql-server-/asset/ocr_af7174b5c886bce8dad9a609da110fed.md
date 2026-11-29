# User-Defined Server Roles

User-defined server roles are a new SQL Server 2012 feature. You can use user-defined server roles to create custom server roles when using one of the existing server roles does not suit your specific requirements. Creating a user-defined server role involves performing the following steps:

+   - Creating the user-defined server role
+   - Granting server-level permissions to the role
+   - Adding SQL Server logins to the role

You can create a user-defined server role by using SQL Server Management Studio and performing the following steps:

+   1. In SQL Server Management Studio, right-click the Security\Server Roles node and then click New Server Role.

+   2. In the New Server Role dialog box, shown in Figure 5-5, enter a server role name. Expand the securables that you want to assign to the user-defined server role and then select the permissions that you want to assign.

![](bbox=[0.192, 0.402, 0.642, 0.792])

FIGURE 5-5 Creating a user-defined server role

+   3. On the Members page, click Add. In the Select Server Login Or Role dialog box, click Browse to browse through the SQL logins you can add to the user-defined server role.