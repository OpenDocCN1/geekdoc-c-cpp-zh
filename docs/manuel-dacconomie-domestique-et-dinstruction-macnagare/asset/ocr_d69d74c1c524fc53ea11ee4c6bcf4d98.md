```
USE [master]
GO
DENY CONNECT SQL "contoso\domain_user_b";
GO
```

![](bbox=[0.13, 0.13, 0.61, 0.48])

FIGURE 5-4: Deny permission to connect to the Database Engine

# # Server Roles

Server roles enable you to simplify the assignment of permissions at the database instance level. Although it is possible to assign permissions to SQL logins, this can be difficult to manage in all but the smallest environments. Permissions are assigned to server roles rather than to individual SQL logins. To grant a set of permissions to a specific SQL login, add the login to a server role. SQL Server 2012 ships with nine built-in server roles. These built-in server roles are fixed and, other than the public role, it is not possible to modify the permissions assigned to these roles. In SQL Server 2012, you can modify the permissions assigned to a new type of server role known as a user-defined server role. You learn about user-defined server roles later in this lesson.

The nine fixed server-level roles are as follows:

+   - **sysadmin** Role members can perform all activities possible on the Database Engine instance. You specify initial membership of this role when performing installation of the Database Engine feature.