+   - **serveradmin** Role members can perform instance-wide configuration tasks. Members of this role can shut down the instance.

+   - **securityadmin** Assign this role to logins that must be able to manage instance-level permissions. Because this role can configure permissions at the instance level, membership in this role allows the elevation of privileges on logins and user-defined server roles to the equivalent of those assigned to the sysadmin fixed server role.

+   - **processadmin** Role members can terminate processes running on a Database Engine instance.

+   - **setupadmin** Role members can add linked servers to and remove linked servers from the Database Engine instance.

+   - **bulkadmin** Assign this role to logins that you want to allow to use the BULK INSERT statement on databases hosted on an instance.

+   - **diskadmin** Role members can manage instance-related files.

+   - **dbcreator** Role members are able to create, alter, drop, and restore databases hosted on the Database Engine instance.

+   - **public** All SQL Server logins are members of this role. You can alter the permissions assigned to this role, but you cannot alter the membership of the role.

You can use the ALTER SERVER ROLE Transact-SQL statement to modify the membership of a server role. You use the ADD MEMBER option to add a server principal and the DROP MEMBER option to remove a server principal. For example, to add the contoso\domain_group_b login to the serveradmin fixed server role, execute this statement:

```
ALTER SERVER ROLE serveradmin ADD MEMBER "contoso\domain_group_b";
```

You can use the following commands, views, and functions to learn more about the properties of specific server roles:

+   - **sp_helpsrvrole** Provides a list of fixed server roles

+   - **sp_helpsrvrolemember** Provides fixed server role membership

+   - **sp_srvrolepermission** Provides fixed server role permissions

+   - **IS_SRVROLEMEMBER** Enables you to check whether a SQL Server login is a member of a specific fixed or user-defined server role

+   - **sys.server_role_members** Provides information about role members, displayed as role and member id

> **MORE INFO** SERVER-LEVEL ROLES You can learn more about server-level roles at http://msdn.microsoft.com/en-us/library/ms188659(SQL.110).aspx.