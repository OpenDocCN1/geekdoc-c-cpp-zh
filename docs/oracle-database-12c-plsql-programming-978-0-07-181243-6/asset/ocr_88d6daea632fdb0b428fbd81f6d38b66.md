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