# Determining Effective Permissions

You can use the HAS_PERMS_BY_NAME function to determine a specific principal's effective permission on a certain securable. An effective permission can be one of the following:

+   - Permission is granted directly to the security principal.
+   - Permission is granted to a role of which the security principal is a member.
+   - Permission is implied by a higher-level permission held by the security principal.
+   - Permission is not denied to the principal directly or indirectly through role membership.

The HAS_PERMS_BY_NAME function returns a result of 1 if the principal has an effective permission on the securable and returns 0 if the principal has no effective permission on the securable. The function returns NULL if neither the permission nor securable class is valid. The HAS_PERMS_BY_NAME function runs in the context of the current principal. To use the HAS_PERMS_BY_NAME function to determine the effective permission of another security principal, the caller must have the IMPERSONATE permission on that security principal.

**MORE INFO** HAS_PERMS_BY_NAME
You can learn more about the HAS_PERMS_BY_NAME function at http://msdn.microsoft.com/en-us/library/ms189802.aspx.

# PRACTICE Configuring Database Permissions

In this practice, you configure database permissions, schemas, and roles.

# EXERCISE 1 Create Schema, Roles, and Permissions

In this exercise, you create database objects and then assign them permissions. To complete this exercise, perform the following steps:

+   1. Log on to the default instance with the Kim_Akers user account.
+   2. Create a new database named Saturn.
+   3. Create a new role named Moon_Table_Editors.
+   4. Create three tables in the default location, named Mimas, Thetys, and Hyperion.
+   5. Create a new schema named Orbits.
+   6. Grant the Moon_Table_Editors role SELECT, REFERENCES, INSERT, UPDATE, DELETE, and VIEW DEFINITION privileges on the Orbits schema.

# EXERCISE 2 Modify Privileges by Using Transact-SQL

In this exercise, you use Transact-SQL to configure additional permissions on the Orbits schema. To complete this exercise, perform the following steps: