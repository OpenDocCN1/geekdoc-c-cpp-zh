
## The SQL Data Control Language

The SQL statements that you use to create databases form a group known as the Data Definition Language (DDL). After you create a database, you can use another set of SQL statements — known collectively as the Data Manipulation Language (DML) — to add, change, and remove data from the database. SQL includes additional statements that don’t fall into either of these categories. Programmers sometimes refer to these statements collectively as the Data Control Language (DCL). DCL statements primarily protect the database from unauthorized access, from harmful interaction among multiple database users, and from power failures and equipment malfunctions. In this chapter, I discuss protection from unauthorized access.

## User Access Levels

SQL provides controlled access to nine database-management functions:

- **Creating, seeing, modifying, and deleting**: These functions correspond to the INSERT, SELECT, UPDATE, and DELETE operations that I discuss in Chapter 6.
- **Referencing**: Using the REFERENCES keyword (which I discuss in Chapters 3 and 5) involves applying referential integrity constraints to a table that depends on another table in the database.
- **Using**: The USAGE keyword pertains to domains, character sets, collations, and translations. (I define domains, character sets, collations, and translations in Chapter 5.)
- **Defining new data types**: You deal with user-defined type names with the UNDER keyword.
- **Responding to an event**: The use of the TRIGGER keyword causes an SQL statement or statement block to be executed whenever a predetermined event occurs.
- **Executing**: Using the EXECUTE keyword causes a routine to be executed.

## The database administrator

In most installations with more than a few users, the supreme database authority is the database administrator (DBA). The DBA has all rights and privileges to all aspects of the database. Being a DBA can give you a feeling of power — and responsibility. With all that power at your disposal, you can easily mess up your database and destroy thousands of hours of work. DBAs must think clearly and carefully about the consequences of every action they perform.

The DBA not only has all rights to the database, but also controls the rights that other users have. Thus, highly trusted individuals can access more functions — and, perhaps, more tables — than can the majority of users.

A sure-fire way to become a DBA is to install the database management system. The person that installs a database is automatically a DBA. The installation manual gives you an account, or login, and a password. That login identifies you as a specially privileged user. Sometimes, the system calls this privileged user the DBA, sometimes the system administrator, and sometimes the super user (sorry, no cape and boots provided). As your first official act after logging in, you should change your password from the default to a secret one of your own.

If you don't change the password, then anyone who reads the manual can also log in with full DBA privileges. After you change the password, only people who know the new password can log in as DBA. I suggest that you share the new DBA password with only a small number of highly trusted people. After all, a falling meteor could strike you tomorrow; you could win the lottery; or you may become unavailable to the company in some other way. Your colleagues must be able to carry on in your absence. Anyone who knows the DBA login and password becomes the DBA after using that information to access the system.

If you have DBA privileges, log in as DBA only if you need to perform a specific task that requires DBA privileges. After you finish, log out. For routine work, log in by using your own personal login ID and password. This approach may prevent you from making mistakes that have serious consequences for other users' tables (as well as for your own).

## Database object owners

Another class of privileged user, along with the DBA, is the database object owner. Tables and views, for example, are database objects. Any user who creates such an object can specify its owner. A table owner enjoys every possible privilege associated with that table, including the privilege to grant access to the table to other people. Because you can base views on underlying tables, someone other than a table's owner can create a view based on that table. However, the view owner only receives privileges that he or she has for the underlying table. Bottom line: A user can't circumvent the protection on another user's table simply by creating a view based on that table.

## The public

In network terms, “the public” consists of all users who are not specially privileged users (that is, either DBAs or object owners) and to whom a privileged user hasn’t specifically granted access rights. If a privileged user grants certain access rights to `PUBLIC`, then everyone who can access the system gains those rights.

In most installations, a hierarchy of user privilege exists, in which the DBA stands at the highest level and the public at the lowest. Figure 14-1 illustrates the privilege hierarchy.

![](img/53aa434bb0522d8a751315156b105fa3_315_0.png)

## Granting Privileges to Users

The DBA, by virtue of his or her position, has all privileges on all objects in the database. After all, the owner of an object has all privileges with respect to that object — and the database itself is an object. No one else has any privileges with respect to any object — unless someone who already has those privileges (and the authority to pass them on) specifically grants the privileges. You grant privileges to someone by using the GRANT statement, which has the following syntax:

```
GRANT privilege_list ON object TO user_list [WITH HIERARCHY OPTION] [WITH GRANT OPTION] [GRANTED BY grantor] ;
```

In this statement, `privilege-list` is defined as follows:

```
privilege [, privilege] ...
```

or

```
ALL PRIVILEGES
```

Here `privilege` is defined as follows:

```
SELECT
| DELETE
| INSERT [(column-name [, column-name]...)]
| UPDATE [(column-name [, column-name]...)]
| REFERENCES [(column-name [, column-name]...)]
| USAGE
| INSERT
| TRIGGER
| EXECUTE
```

In the original statement, `object` is defined as follows:

```
| TABLE <table name>
| DOMAIN <domain name>
| COLLATION <collation name>
| CHARACTER SET <character set name>
| TRANSLATION <transliteration name>
| TYPE <schema-resolved user-defined type name>
| SEQUENCE <sequence generator name>
| <specific routine designator>
```

And `user-list` in the statement is defined as follows:

```
| login-ID [, login-ID]...
| PUBLIC
```

The `grantor` is either the CURRENT_USER or the CURRENT_ROLE.

The preceding syntax considers a view to be a table. The SELECT, DELETE, INSERT, UPDATE, TRIGGER, and REFERENCES privileges apply to tables and views only. The USAGE privilege applies to domains, character sets, collations, and translations. The UNDER privilege applies only to types, and the EXECUTE privilege applies only to routines. The following sections give examples of the various ways you can use the GRANT statement — and the results of those uses.

## Roles

A user name is one type of authorization identifier, but it's not the only one. It identifies a person (or a program) authorized to perform one or more functions on a database. In a large organization with many users, granting privileges to every individual employee can be tedious and time-consuming. SQL addresses this problem by introducing the notion of roles.

A role, identified by a role name, is a set of zero or more privileges that can be granted to multiple people who all require the same level of access to the database. For example, everyone who performs the role `SecurityGuard` has the same privileges. These privileges are different from those granted to the people who have the role `SalesClerk`.

As always, not every feature mentioned in the latest version of the SQL specification is available in every implementation. Check your DBMS documentation before you try to use roles.

You can create roles by using syntax similar to the following:

```
CREATE ROLE SalesClerk ;
```

After you've created a role, you can assign people to the role with the GRANT statement, similar to the following:

```
GRANT SalesClerk to Becky ;
```

You can grant privileges to a role in exactly the same way that you grant privileges to users, with one exception. It won't argue or complain.

## Inserting data

To grant a role the privilege of adding data to a table, follow this example:

```
GRANT INSERT
ON CUSTOMER
TO SalesClerk ;
```

This privilege enables any clerk in the sales department to add new customer records to the CUSTOMER table.

## Looking at data

To enable people to view the data in a table, use the following example:

```
GRANT SELECT
ON PRODUCT
TO PUBLIC ;
```
