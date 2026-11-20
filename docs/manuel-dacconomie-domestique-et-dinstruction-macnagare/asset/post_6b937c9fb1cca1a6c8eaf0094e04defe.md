
![](img/59f8a99a90772f125fba7c8bc5614a94_260_0.png)

FIGURE 6-1 Select Object Types page

- 5. In the Securables box, choose a securable. In the Permissions area, specify the permissions you want to grant on the securable. For example, in Figure 6-2, the Alter, Insert, and Select privileges have been granted on the Person.Address table.

![](img/59f8a99a90772f125fba7c8bc5614a94_260_1.png)

FIGURE 6-2 Role securables

You use the CREATE ROLE statement to create flexible roles. For example, to create a role named Beta-Role in the AdventureWorks2012 database, issue the statement:

```
CREATE ROLE [Beta-Role]
```

### MORE INFO CREATING ROLES
You can learn more about creating roles at http://msdn.microsoft.com/en-us/library/ms187936.aspx.

## Protecting Objects from Modification

Protecting objects from modification involves configuring permissions so that only authorized principals can make modifications. The most basic way to do this is by adding security principals to the db_denydatawriter role. The drawback of this method is that it applies to the entire database.

You can protect specific database objects from modification by using the DENY setting with the ALTER, CONTROL, DELETE, INSERT, TAKE OWNERSHIP, and UPDATE permissions. When granting, denying, or revoking permissions from a securable, you must perform one operation at a time. For example, to deny the ALTER, INSERT, and UPDATE permissions to the Gamma-Role role on the Person.Address table, issue the following statement:

```
use [AdventureWorks2012]
GO
DENY ALTER ON [Person].[Address] TO [GAMMA-ROLE]
DENY INSERT ON [Person].[Address] TO [GAMMA-ROLE]
DENY UPDATE ON [Person].[Address] TO [GAMMA-ROLE]
GO
```

### NOTE READ-ONLY FILEGROUPS
Placing objects such as tables in read-only filegroups doesn't stop all forms of modification. For example, it is possible to drop columns from tables stored in read-only filegroups.

## Using Schemas

Schemas simplify the application of permissions by enabling you to collect securables into containers. Objects belong to schemas, and schemas belong to security principals. You can create a flexible database role and then create a schema owned by that role, adding security principals to that role as necessary to grant them permissions over the objects within that schema. For example, you want to grant one group of principals the ability to perform any actions on the database user tables but not allow that group of principals the ability to alter or drop those user tables. You want to allow this same group of principals to create application-related objects such as views, stored procedures, and functions.

To accomplish this goal, perform the following steps:

- 1. Create a new role. Add all the security principals to whom you want to give the ability to perform all actions except alter and drop on user tables to this role.
- 2. Create a new schema for the user tables. Move all the user tables to this schema.

- 3. Grant the role created in Step 1 SELECT, REFERENCES, INSERT, UPDATE, DELETE, and VIEW DEFINITION permissions on the new schema created in Step 2.

- 4. Create a second new schema for views, stored procedures, and functions. Grant the role created in Step 1 the CREATE TABLE permission on the second schema.

You can create a new schema by using the CREATE SCHEMA statement. You can create a new schema in SQL Server Management Studio by performing the following steps:

- 1. Expand the Security node under the user database in which you want to create the schema.
- 2. Right-click the Schemas node and click New Schema.
- 3. On the General page, provide a name for the schema and a schema owner.
- 4. On the Permissions page, shown in Figure 6-3, configure appropriate permissions on the schema for each role.

![](img/59f8a99a90772f125fba7c8bc5614a94_262_0.png)

FIGURE 6-3 Schema permissions

You can use the ALTER SCHEMA Transact-SQL statement to move securables between schemas in the same database. For example, to move the Engines table from the dbo schema to the Lockdown schema, execute the following statement:

```
ALTER SCHEMA Lockdown TRANSFER dbo.Engines;
```

### MORE INFO USING SCHEMAS TO SECURE DATABASE OBJECTS
You can learn more about using schemas to secure database objects at http://msdn.microsoft.com/en-us/library/dd283095(SQL.100).aspx.

## Determining Effective Permissions

You can use the HAS_PERMS_BY_NAME function to determine a specific principal's effective permission on a certain securable. An effective permission can be one of the following:

- Permission is granted directly to the security principal.
- Permission is granted to a role of which the security principal is a member.
- Permission is implied by a higher-level permission held by the security principal.
- Permission is not denied to the principal directly or indirectly through role membership.

The HAS_PERMS_BY_NAME function returns a result of 1 if the principal has an effective permission on the securable and returns 0 if the principal has no effective permission on the securable. The function returns NULL if neither the permission nor securable class is valid. The HAS_PERMS_BY_NAME function runs in the context of the current principal. To use the HAS_PERMS_BY_NAME function to determine the effective permission of another security principal, the caller must have the IMPERSONATE permission on that security principal.

### MORE INFO HAS_PERMS_BY_NAME
You can learn more about the HAS_PERMS_BY_NAME function at http://msdn.microsoft.com/en-us/library/ms189802.aspx.

## PRACTICE Configuring Database Permissions

In this practice, you configure database permissions, schemas, and roles.

## EXERCISE 1 Create Schema, Roles, and Permissions

In this exercise, you create database objects and then assign them permissions. To complete this exercise, perform the following steps:

- 1. Log on to the default instance with the Kim_Akers user account.
- 2. Create a new database named Saturn.
- 3. Create a new role named Moon_Table_Editors.
- 4. Create three tables in the default location, named Mimas, Tethys, and Hyperion.
- 5. Create a new schema named Orbits.
- 6. Grant the Moon_Table_Editors role SELECT, REFERENCES, INSERT, UPDATE, DELETE, and VIEW DEFINITION privileges on the Orbits schema.

## EXERCISE 2 Modify Privileges by Using Transact-SQL

In this exercise, you use Transact-SQL to configure additional permissions on the Orbits schema. To complete this exercise, perform the following steps:

- 1. Use Transact-SQL to configure the Moon_Table_Editors role with only SELECT and REFERENCES permissions on the Orbits schema.
- 2. Use Transact-SQL to create a new role named Moon_Table_Designers.
- 3. Use Transact-SQL to assign the Moon_Table_Designers the ability to create new tables in the Orbits schema but ensure that they cannot create tables in other schemas in the Saturn database.

## Lesson Summary

- A securable is an item for which you can assign permissions. Securables can be contained within other securables.
- A scope is a container. Permissions assigned at the scope level are inherited by objects within that scope.
- The GRANT, DENY, and REVOKE statements are used to manage permissions on objects.
- Roles enable you to simplify the management of permissions. Assign permissions to roles and then add principals to roles.
- Fixed database roles have fixed permissions. Flexible database roles enable you to assign custom permissions.
- Schemas enable you to collect objects to simplify the process of assigning permissions.

## Lesson Review

Answer the following questions to test your knowledge of the information in this lesson. You can find the answers to these questions and explanations of why each answer choice is correct or incorrect in the “Answers” section at the end of this chapter.

- 1. Which permission must you assign on a table if you want to allow a database user to view the information in that table?
     A. REFERENCE
     B. INSERT
     C. UPDATE
     D. SELECT

- 2. You want to configure permissions on a table so that members of a database role are allowed to insert data into a table but cannot change existing data in that table. Which of the following permissions should you assign?
     A. REFERENCE
     B. INSERT
     C. RECEIVE
     D. UPDATE
