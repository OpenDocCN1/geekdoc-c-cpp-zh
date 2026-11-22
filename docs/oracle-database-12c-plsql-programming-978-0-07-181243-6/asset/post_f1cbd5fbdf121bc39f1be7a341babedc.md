
you create a user without a DEFAULT clause and a TEMPORARY TABLESPACE clause, unless you also grant UNLIMITED TABLESPACE as shown here:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_743_0.png)

This type of GRANT statement lets you create a user in a small, developer-only environment, but you shouldn't do this in a production database. It works because you avoid assigning default and temporary tablespaces by granting unlimited space rights. This is never a good thing to do, except on your laptop! Some might say that you shouldn't do it on your laptop either, but this is something for you to decide.

Common users must be granted permissions for each or all pluggable databases by a privileged superuser, like system. The following grants CONNECT and RESOURCE roles to a user-defined c##dba user across the CDB:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_743_1.png)

Omitting CONTAINER=ALL from the statement means the user has granted only privileges to the local CDB. For example, let's say that the system user connects to an hr container, like so:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_743_2.png)

The system user enters the password and grants the privilege without the CONTAINER=ALL clause:

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_743_3.png)

Then, the c##plsql user has only those permissions for the hr pluggable database. Privileges and roles may be granted locally to users regardless of whether they are local or common grantees, granters, or roles. Table B-3 qualifies local grants; you can find more in the Oracle Database Concepts 12c Release manual.

Privileges granted to common roles may be limited to the container where they were granted. Privileges granted to local roles are limited to the container where they were granted. Roles are groups of privileges. Refer to the Oracle Database 12c DBA Handbook for more information on roles.

| Grantee | May Grant Locally | May Be Granted Locally | May Receive a Role or Privilege Granted Locally |
|---|---|---|---|
| Common User | Yes | No | Yes |
| Local User | Yes | No | Yes |
| Common Role | No | Yes (rules apply) | Yes |
| Local Role | No | Yes (rules apply) | Yes |
| Privilege | No | Yes | No |

The ALTER statement also lets you assign a default tablespace and a temporary tablespace after a user is created. Both the CREATE and ALTER statements let you assign quotas to the default tablespace, but you can no longer assign a quota to the temporary tablespace. Any attempt to do so raises an error. This change became effective with Oracle Database 10g. Most commercial databases define user profiles and assign them when creating new users. You can find out more about that in the Oracle Database 12c DBA Handbook.

**NOTE**
Beginning with Oracle Database 10g Release 2, you can no longer assign a temporary tablespace quota.

A sample grant of select privileges, typically made by a user for his or her own schema objects, would look like this:

```
GRANT SELECT ON some_tablename TO some_user;
```

Sometimes a user wants to grant privileges to another user with the privilege to extend that privilege to a third party. This is the infrequent pattern of grants reserved for setting up administrative users. You append a WITH GRANT OPTION clause to give another user the right to provide others with the privileges you've conveyed to them:

```
GRANT SELECT ON some_tablename TO some_user WITH GRANT OPTION;
```

Oracle also supports the concept of a synonym, which simplifies how another user can access your object. Without a synonym, the other user would need to put your user name and a dot (.) in front of the object before accessing it. The dot is called a component selector. A synonym creates an alias that maps the user name, component selector, and object name to a synonym (alias) name in the user's work area or schema.

You don't need to use a component selector on objects that you create in your schema.

They're natively available to you. The sys superuser has access to every object in the Oracle Database 12c Server by simply addressing objects by their fully qualified location—schema name, component selector, and object name. This makes perfect sense when you recall that the user and schema names are synonymous.

You create a synonym like this:

```
CREATE SYNONYM some_tablename FOR some_user.some_tablename;
```

Typically, the local table name is the same as the table name in the other schema, but not always. You can also grant privileges on a table to a PUBLIC account, which gives all other users access to the table. Public synonyms also exist to simplify how those users access the table.

You would grant the SELECT privilege to the PUBLIC account with this syntax:

```
GRANT SELECT ON some_tablename TO PUBLIC;
```

After granting the privilege, you create a public synonym with this syntax:

```
CREATE PUBLIC SYNONYM some_tablename FOR some_user.some_tablename;
```

As a rule of thumb, use the PUBLIC account only when you're granting privileges to invoker rights stored programs. Appendix A discusses the default definer and invoker rights models. Chapter 8 shows you how to define stored programs that run under definer or invoker rights models.

## Revoking Privileges

You can revoke any privilege from a user provided you or a peer superuser made the grant. Let's say you just finished reading the “ALTER Statement” section of this appendix and realized that you should remove the UNLIMITED TABLESPACE privilege from the student user. That command would look like this:

```
REVOKE unlimited tablespace FROM student;
```

The funny thing about this revocation is that it doesn't immediately disable a user from writing to the tablespace generally. That's because revocation only disallows the allocation of another extent to any table previously created by the user. An extent is a contiguous block of space inside a tablespace. Extents are added when an INSERT or UPDATE statement can't add anything more in the allocated space. The number of extents allocated to a table is a measure of the fragmentation of the table on disk. You can export table contents and the table definition and then re-create the table with a new storage clause to defragment storage.

You can revoke privileges from the PUBLIC account with the same type of syntax:

```
REVOKE SELECT ON some_tablename FROM PUBLIC;
```

When you revoke privileges that include a WITH GRANT OPTION clause, make sure you also revoke the granting option. There should be a routine process in place for validating the grants and privileges to ensure that they comply with your company's governance policy and appropriate laws, such as the Sarbanes-Oxley Act in the United States. You can find more about hardening in an application context in the Oracle Press book Oracle E-Business Suite Security.

## Tables

Database tables are two-dimensional record structures that hold data. Grants of permissions to read and write data are most often made to tables. Sometimes grants restrict access to columns in tables.

Although databases contain tables, tables contain data organized by data types. A data type is the smallest container in this model. It defines what type of values can go into its container. Data values such as numbers, strings, or dates belong, respectively, in columns defined as numeric, variable-length string, and DATE data types. Data types that hold a single value are scalar data types (or, to borrow some lingo from Java, primitive data types).

Tables are seldom defined by a single column. They are typically defined by a set of columns. The set of columns that define a table is a type of data structure. It is more complex than a single data type because it contains a set of ordered data types. The position of the elements and their data types define the structure of a table. The definition of this type of structure is formally a record structure, and the elements are fields of the data structure.

This record structure description can be considered the first dimension of a two-dimensional table. The rows in the table are the second dimension. Rows are organized as an unordered list because relational operations should perform against all rows regardless of their positional order.

Tables are defined by the DDL CREATE TABLE command. The command provides names for columns, data types, default values, and constraints. The column, data type, and default values must always be defined on the same line, but constraints can be defined two places. Defining a constraint on the same line as a table column is defining an inline constraint. This is the typical pattern for column constraints, such as a not null or single-column PRIMARY KEY column. You can opt to define column constraints after all columns are defined. When you do so, the constraints are out-of-line constraints. Sometimes constraints involve more than one column. Constraints that apply to two or more columns are table constraints.
