+   - **SUCCESSFUL_DATABASE_AUTHENTICATION_GROUP** Audit contained database user login.
+   - **USER_CHANGE_PASSWORD_GROUP** Audit contained database user password change.
+   - **USER_DEFINED_AUDIT_GROUP** Audit use of the sp_audit_write Transact-SQL statement.

You can also audit the use of specific actions directly on database schema and schema objects with database audit specifications. For example, you could use a database audit specification to audit the use of UPDATE statements on a specific table. You can use the following audit actions when creating a database audit specification:

+   - **SELECT** Audit use of SELECT on specific database schema and schema objects.
+   - **UPDATE** Audit use of UPDATE on specific database schema and schema objects.
+   - **INSERT** Audit use of INSERT on specific database schema and schema objects.
+   - **DELETE** Audit use of DELETE on specific database schema and schema objects.
+   - **EXECUTE** Audit use of EXECUTE on specific database schema and schema objects.
+   - **RECEIVE** Audit use of RECEIVE on specific database schema and schema objects.
+   - **REFERENCES** Audit use of REFERENCES on specific database schema and schema objects.

**MORE INFO AUDIT ACTION GROUPS AND ACTIONS**
You can learn more about SQL Server Audit action groups and actions at http://msdn.microsoft.com/en-us/library/cc280663.aspx.

# Creating a Server Audit Specification

You can create a server audit specification only after a server audit is present. The general process of using SQL Server Audit to audit activities at the instance level involves the following steps:

+   1. Verify that a server audit is present.
+   2. Create a server audit specification that maps to the audit.
+   3. Enable the audit specification.

To create a server audit specification in SQL Server Management Studio, perform the following steps:

+   1. In SQL Server Management Studio, right-click the Server Audit Specifications node under the Security node and then choose New Server Audit Specification.
+   2. In the Create Server Audit Specification dialog box, shown in Figure 6-10, provide a name for the server audit specification and use the drop-down list to select an existing server audit to use with the specification.