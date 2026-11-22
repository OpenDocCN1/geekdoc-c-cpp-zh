

```
USE db_name;
SHOW TABLES FROM db_name;
```

To refer to a table, you have two choices:

- A fully qualified table name consists of a database identifier and a table identifier:

```
SHOW COLUMNS FROM db_name.tbl_name;
SELECT * FROM db_name.tbl_name;
```

- A table identifier by itself refers to a table in the default (current) database. If sampdb is the default database, the following statements are equivalent:

```
SELECT * FROM member;
SELECT * FROM sampdb.member;
```

If no database has been selected, you cannot refer to a table without specifying a database qualifier because it is unclear which database the table belongs to.

The same considerations about qualifying table names apply to names of views (which are “virtual” tables) and stored programs.

To refer to a table column, there are three choices:

- A name written as db_name.tbl_name.col_name is fully qualified.

- A partially qualified name written as tbl_name.col_name refers to a column in the named table in the default database.

- An unqualified name written simply as col_name refers to whatever table is indicated by the surrounding context. The following two queries use the same column names, but the context supplied by the FROM clause of each statement indicates the table from which to select the columns:

```
SELECT last_name, first_name FROM president;
SELECT last_name, first_name FROM member;
```

It’s usually unnecessary to supply fully qualified names, although it’s always legal to do so if you like. If you select a database with a USE statement, that database becomes the default database and implicit in every unqualified table reference. If you’re using a SELECT statement that refers to only one table, that table is implicit for every column reference in the statement. It’s necessary to qualify identifiers only when a table or column cannot be determined from context. For example, if a statement refers to tables from multiple databases, any table not in the default database must be referenced using the db_name.tbl_name form to let MySQL know which database contains the table. Similarly, if a query uses multiple tables and refers to a column name that is used in more than one table, it’s necessary to qualify the column identifier with a table identifier to make it clear which column you mean.

If you use quotes when referring to a qualified name, quote individual identifiers within the name separately. For example:

```
SELECT * FROM 'sampdb'.'member' WHERE 'sampdb'.'member'.'member_id' > 100;
```

Do not quote the name as a whole. This statement is incorrect:

```
SELECT * FROM 'sampdb.member' WHERE 'sampdb.member.member_id' > 100;
```

The requirement that a reserved word be quoted if used as an identifier is waived if the word follows a qualifier period because context then dictates that the reserved word is an identifier.

## 2.3 Case Sensitivity in SQL Statements

Case sensitivity rules in SQL statements vary for different statement elements, and also depend on what you are referring to and the operating system of the machine on which the server is running.

### SQL keywords and function names

Keywords and function names are not case sensitive. They can be given in any lettercase. The following statements all retrieve the same information (although the column headings displayed for the result will differ in lettercase):

```
SELECT NOW();
select now();
SeLeCt NoW();
```

### Database, table, and view names

MySQL represents databases and tables using directories and files in the underlying filesystem on the server host. As a result, the default case sensitivity of database and table names depends on the way the operating system on that host treats filenames. Windows filenames are not case sensitive, so a MySQL server running on Windows does not treat database and table names as case sensitive. Servers running on Unix usually treat database and table names as case sensitive because Unix filenames are case sensitive. An exception is that names in HFS+ filesystems under Mac OS X are not case sensitive.
MySQL represents each view using a file, so the preceding remarks about tables also apply to views.

### Stored program names

Stored function and procedure names and event names are not case sensitive. Trigger names are case sensitive, which differs from standard SQL.

### Column and index names

Column and index names are not case sensitive in MySQL. The following statements all retrieve the same information:

```
SELECT name FROM student;
SELECT Name FROM student;
SELECT nAme FROM student;
```

### Alias names

By default, table aliases are case sensitive. You can specify an alias in any lettercase (upper, lower, or mixed), but if you use it multiple times in a statement, you must use the same lettercase each time. If the lower_case_table_names variable is non-zero, table aliases are not case sensitive.

### String values

Case sensitivity of a string value depends on whether it is a binary or non-binary string, and, for a non-binary string, on the collation of its character set. This is true for literal strings and the contents of string columns. For further information, see Section 3.1.2, “String Values.”

You should consider lettercase issues when you create databases and tables on a machine where case sensitive filenames if it is possible that you will someday move them to a machine where filenames are not case sensitive. Suppose that you create two tables named a and b on a Unix server where those names are treated differently. You would have problems moving the tables to a Windows machine, where a and b would not be distinguishable because names are not case sensitive. You would also have trouble replicating the tables from a Unix master server to a Windows slave server.

One way to avoid having case sensitivity become an issue is to pick a given lettercase and always create databases and tables using names in that lettercase. Then case of names won’t be a problem if you move a database to a different server. I recommend using lowercase. This will help also if you are using InnoDB tables, because InnoDB stores database and table names internally in lowercase.

To force creation of databases and tables with lowercase names even if not specified that way in CREATE statements, configure the server by setting the lower_case_table_names system variable. See Section 11.2.6, “Operating System Constraints on Database Object Names,” for more information.

Regardless of whether a database or table name is case sensitive on your system, you must refer to it using the same lettercase throughout a given query. That is not true for SQL keywords, function names, or column and index names, all of which may be referred to in varying lettercase style throughout a query. However, the query will be more readable if you use a consistent lettercase rather than mixed lettercase (SELECT Name FROM ...).

## 2.4 Character Set Support

MySQL supports multiple character sets, and character sets can be specified independently at the server, database, table, column, or string constant level. For example, if you want a table’s columns to use latin1 by default, but also to include a Hebrew column and a Greek column, you can do that. In addition, you can explicitly specify collations (sorting orders). It is possible to find out what character sets and collations are available, and to convert data from one character set to another.

This section provides general background on using MySQL’s character set support. Chapter 3, “Data Types,” provides more specific discussion of character sets, collations, binary versus non-binary strings, and how to define and work with character-based table columns. Chapter 12 discusses how to configure which character sets the server makes available.

MySQL character set support provides the following features:

- The server allows simultaneous use of multiple character sets.
- A given character set can have one or more collations. You can choose the collation most appropriate for your applications.

