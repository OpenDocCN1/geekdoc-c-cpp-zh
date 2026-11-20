audit specifications. When creating a database-level audit specification, you can use the following audit action groups:

+   - **APPLICATION_ROLE_CHANGE_PASSWORD_GROUP** Audit modification of application role passwords.
+   - **AUDIT_CHANGE_GROUP** Audit modification of database audit specifications.
+   - **BACKUP_RESTORE_GROUP** Audit backup and restore operations.
+   - **DATABASE_CHANGE_GROUP** Audit database creation, alteration, or deletion.
+   - **DATABASE_LOGOUT_GROUP** Audit contained database user logout.
+   - **DATABASE_OBJECT_ACCESS_GROUP** Audit database object access.
+   - **DATABASE_OBJECT_CHANGE_GROUP** Audit modification of database objects, including use of CREATE, ALTER, and DROP statements.
+   - **DATABASE_OBJECT_OWNERSHIP_CHANGE_GROUP** Audit modification of database object ownership.
+   - **DATABASE_OBJECT_PERMISSION_CHANGE_GROUP** Audit modification of permissions on database objects.
+   - **DATABASE_OPERATION_GROUP** Audit database operations, including checkpoint and subscribe queries.
+   - **DATABASE_OWNERSHIP_CHANGE_GROUP** Audit modification of database ownership.
+   - **DATABASE_PERMISSION_CHANGE_GROUP** Audit modification of database permissions.
+   - **DATABASE_PRINCIPAL_CHANGE_GROUP** Audit modification of database principals.
+   - **DATABASE_PRINCIPAL_IMPERSONATION_GROUP** Audit use of EXECUTE AS or SETUSER statements.
+   - **DATABASE_ROLE_MEMBER_CHANGE_GROUP** Audit modifications to database roles.
+   - **DBCC_GROUP** Audit use of DBCC commands.
+   - **FAILED_DATABASE_AUTHENTICATION_GROUP** Audit failed contained database user logins.
+   - **SCHEMA_OBJECT_ACCESS_GROUP** Audit when object permissions are used in a schema.
+   - **SCHEMA_OBJECT_CHANGE_GROUP** Audit ALTER, CREATE, and DROP operations on a schema.
+   - **SCHEMA_OBJECT_OWNERSHIP_CHANGE_GROUP** Audit schema ownership permission changes.
+   - **SCHEMA_OBJECT_PERMISSION_CHANGE_GROUP** Audit schema object permission changes.