+   3. Grant the role created in Step 1 SELECT, REFERENCES, INSERT, UPDATE, DELETE, and VIEW DEFINITION permissions on the new schema created in Step 2.

+   4. Create a second new schema for views, stored procedures, and functions. Grant the role created in Step 1 the CREATE TABLE permission on the second schema.

You can create a new schema by using the CREATE SCHEMA statement. You can create a new schema in SQL Server Management Studio by performing the following steps:

+   1. Expand the Security node under the user database in which you want to create the schema.

+   2. Right-click the Schemas node and click New Schema.

+   3. On the General page, provide a name for the schema and a schema owner.

+   4. On the Permissions page, shown in Figure 6-3, configure appropriate permissions on the schema for each role.

![](bbox=[0.18, 0.33, 0.68, 0.68])

FIGURE 6-3 Schema permissions

You can use the ALTER SCHEMA Transact-SQL statement to move securables between schemas in the same database. For example, to move the Engines table from the dbo schema to the Lockdown schema, execute the following statement:

```
ALTER SCHEMA Lockdown TRANSFER dbo.Engines;
```

**MORE INFO** USING SCHEMAS TO SECURE DATABASE OBJECTS

You can learn more about using schemas to secure database objects at http://msdn.microsoft.com/en-us/library/dd283095(SQL.100).aspx.