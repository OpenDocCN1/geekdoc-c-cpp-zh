If you want to run ordinary SQL commands with the default semicolon, you should reenable the default SQL terminator:

```
SET SQLTERMINATOR ON
```

The obvious benefit of the WITH clause is that it runs once and can be used multiple times in the scope of the query. Likewise, you can embed functions that have a local scope to a single query. Why use a WITH clause when you can use the global temporary table? Tom Kyte has answered that question in his Ask Tom column (http://asktom.oracle.com), explaining more or less that the optimizer can merge a WITH clause with the rest of the statement, while a global temporary table can't.

# PL/SQL-Specific Data Types Allowed in SQL

The ability to pass Oracle-specific PL/SQL data types is a great feature in Oracle Database 12c. There is one trick to making it work: you have to declare the local variable inside the stored program and then use the local variable in an embedded SQL statement.

Let's demonstrate this feature with a PL/SQL collection and both a named PL/SQL block and an unnamed PL/SQL block. Demonstrating how it works is a five-step process. A sixth step shows you how to fail, which should save you time and explain why pipelined table functions are still needed in Oracle Database 12c.

The first step creates a bodiless type_defs package. A bodiless package has only type and cursor definitions in a package specification. You set up a bodiless package when you want to share types and cursors among other program units.

The following package specification creates only a single PL/SQL-only associative array, which is a sparsely indexed collection:

```
SQL> CREATE OR REPLACE PACKAGE type_defs IS
2   TYPE plsql_table IS TABLE OF VARCHAR2(20)
3   INDEX BY BINARY_INTEGER;
4   END type_defs;
5  /
```

The second step creates a honeymooner table with an identity column and a person column. The person column matches the scalar data type of the associative array, and we'll use the data from the table to populate the PL/SQL associative array.

The definition of the table is

```
SQL> CREATE TABLE honeymooner
2   ( honeymooner_id NUMBER GENERATED ALWAYS AS IDENTITY
3   , person VARCHAR2(20) );
```

The third step inserts four rows into the honeymooner table:

```
SQL> INSERT INTO honeymooner (person) VALUES ('Ralph Kramden');
SQL> INSERT INTO honeymooner (person) VALUES ('Alice Kramden');
SQL> INSERT INTO honeymooner (person) VALUES ('Edward Norton');
SQL> INSERT INTO honeymooner (person) VALUES ('Thelma Norton');
```

The first three steps create a bodiless plsql_table package, create a honeymooner table, and seed the honeymooner table with four rows. The fourth step creates an implicit_convert