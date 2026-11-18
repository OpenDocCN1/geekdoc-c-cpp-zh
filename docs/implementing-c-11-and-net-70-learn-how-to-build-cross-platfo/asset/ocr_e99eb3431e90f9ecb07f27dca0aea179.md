# Overview of relational database management systems and SQL

Relational databases are hosted inside Relational Database Management Systems (RDBMS). There are several different RDBMS technologies manufactured by different vendors. Although there are some fundamental architectural differences between them, there are also some shared characteristics. Any RDBMS, regardless of the vendor, has the following components:

+   - Databases comprised of tables.
+   - Each table has a rigid schema, which means that it consists of a fixed number of columns, and each of these columns only accepts data of a specific type (integer, textual, binary / Boolean, and so on).
+   - Tables refer to each other via the so-called foreign keys, which enables relationships between tables.
+   - SQL language is used for retrieving data, manipulating data, and modifying the structure of the database itself.

Structured Query Language (SQL) is a universal language of database management. Different RDBMS vendors use different flavors (or dialects) of SQL, so a statement written for a particular type of RDBMS would not necessarily be compatible with another type of RDBMS manufactured by another vendor. The most fundamental commands will either be the same regardless of the vendor or very similar. For example, let us look at the following SQL expression:

```
SELECT * FROM USERS
```

Anyone who is familiar with SQL will be able to tell what this expression does. The SELECT keyword indicates that we are selecting some data. The * symbol means that we are selecting all fields. Alternatively, we could have written down specific fields that we wanted to return. FROM is the keyword that is used to specify the object that we want to retrieve the data from, which would typically be a table. USER is the name of a specific object.

Typically, a SQL expression to retrieve data is known as a query. A SQL expression to modify the data, either inserting or updating it, is referred to as a command.

The most popular RDBMS types are the following:

+   - SQL Server: manufactured by Microsoft as a proprietary product primarily used for commercial projects
+   - Oracle Database: the main RDBMS product manufactured by Oracle as a proprietary product primarily used for commercial projects