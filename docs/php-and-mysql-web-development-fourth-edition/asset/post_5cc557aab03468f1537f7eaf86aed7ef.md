
- One or more of the following options to require that the connection be established with certain characteristics:
  - CIPHER 'str': The connection must be established with 'str' as its encryption cipher.
  - ISSUER 'str': The client certificate must have 'str' as the certificate issuer value.
  - SUBJECT 'str': The client certificate must have 'str' as the certificate subject value.

If you give more than one of these options, they may optionally be separated by AND. The order of the options doesn't matter.

The WITH clause, if given, is used to specify that the account is able to grant other accounts the privileges that it holds itself, and to place limits on the account's resource consumption. The allowable options are shown in the following list. You may specify more than one option; their order does not matter.

- GRANT OPTION: This account can grant its own privileges to other accounts, including the right to grant privileges.
- MAX_CONNECTIONS_PER_HOUR n: The account can make n connections to the server per hour.
- MAX_QUERIES_PER_HOUR n: The account can issue n statements per hour.
- MAX_UPDATES_PER_HOUR n: The account can issue n statements that modify data per hour.
- MAX_USER_CONNECTIONS n: The account can make a maximum of n simultaneous connections to the server. This option was introduced in MySQL 5.0.3.

For MAX_CONNECTIONS_PER_HOUR, MAX_QUERIES_PER_HOUR, and MAX_UPDATES_PER_HOUR, a value of 0 means “no limit.” For MAX_USER_CONNECTIONS, a value of 0 means that the value of the max_user_connections system variable applies.

The following statements demonstrate some ways in which the GRANT statement can be used. See Section 12.4.2, “Granting Privileges,” for other examples. See Section 13.3, “Setting Up Secure Connections,” for information on enabling SSL. In each case, no IDENTIFIER clause is given because it is assumed that the account has already been created and assigned a password with CREATE USER.

- Enable paul to access all tables in the sampdb database from any host. The following two statements are equivalent because omitting the hostname part of an account identifier is equivalent to specifying % as the hostname:
  - GRANT ALL ON sampdb.* TO 'paul';
  - GRANT ALL ON sampdb.* TO 'paul'@'%';

- Grant an account read-only privileges for the tables in the menagerie database. The lookonly user can connect from any host in the xyz.com domain:
  `GRANT SELECT ON menagerie.* TO 'lookonly'@'%.xyz.com';`

- Grant an account full privileges, but only for the member table in the sampdb database. The member_mgr user can connect from a single host:
  `GRANT ALL ON sampdb.member TO 'member_mgr'@'boa.snake.net';`

- Grant an account superuser privileges, including the ability to grant privileges to other users. The user must connect from the local host:
  `GRANT ALL ON *.* TO 'superuser'@'localhost' WITH GRANT OPTION;`

- Grant an anonymous user full access to the menagerie database:
  `GRANT ALL ON menagerie.* TO ''@'localhost';`

- Grant an account full access to the privatedb database, but require that connections be made via SSL with a valid X509 certificate:
  `GRANT ALL ON privatedb.* TO 'paranoid'@'%.mydomain.com' REQUIRE X509;`

- Grant an account limited access such that it can issue only 100 statements per hour, of which at most 10 may be updates:
  `GRANT ALL ON test.* TO 'caleb'@'localhost' WITH MAX_QUERIES_PER_HOUR 100 MAX_UPDATES_PER_HOUR 10;`

## HANDLER

```
HANDLER tbl_name OPEN [[AS] alias_name]
HANDLER tbl_name READ
{FIRST | NEXT}
[WHERE where_condition] [limit_clause]
HANDLER tbl_name READ index_name
{FIRST | NEXT | PREV | LAST | < | <= | = | >= | >} (expr_list)
[WHERE where_condition] [limit_clause]
HANDLER tbl_name CLOSE
```

HANDLER provides a low-level interface to the MyISAM and InnoDB storage engines that bypasses the optimizer and accesses table contents directly. To access a table through the HANDLER interface, first use HANDLER ... OPEN to open it. The table remains available for use until you issue a HANDLER ... CLOSE statement to close it explicitly or until the connection terminates. While the table is open, use HANDLER ... READ to access the table's contents.

HANDLER provides no protection against concurrent updates. It does not lock the table, so it's possible for the table to be modified while HANDLER has it open, and there is no guarantee that the modifications will be reflected in the rows that you read from the table.

## INSERT

```
INSERT [DELAYED | LOW_PRIORITY | HIGH_PRIORITY] [IGNORE] [INTO]
tbl_name [(col_list)]
VALUES (values_list) [, (...)] ...
[ON DUPLICATE KEY UPDATE col_name=expr [, col_name=expr] ...]
```

```
INSERT [DELAYED | LOW_PRIORITY | HIGH_PRIORITY] [IGNORE] [INTO]
tbl_name SET col_name=expr [, col_name=expr] ...
[ON DUPLICATE KEY UPDATE col_name=expr [, col_name=expr] ...]
```

```
INSERT [LOW_PRIORITY | HIGH_PRIORITY] [IGNORE] [INTO]
tbl_name [(col_list)]
SELECT ...
[ON DUPLICATE KEY UPDATE col_name=expr [, col_name=expr] ...]
```

Inserts rows into an existing table tbl_name and returns the number of rows inserted. INSERT syntax has three forms.

The first form of INSERT requires a VALUES() list that specifies all values to be inserted. If no col_list is given, the VALUES() list must specify one value for each column in the table. If a col_list is given consisting of one or more comma-separated column names, one value per column must be specified in the VALUES() list. Columns not named in the column list are set to their default values. Multiple value lists may be specified, allowing multiple rows to be inserted using a single INSERT statement.

```
INSERT INTO absence (student_id, date) VALUES(14, '2008-11-03'),(34,NOW());
```

The col_list and VALUES() list may be empty, which can be used as follows to create a row for which all columns are set to their default values:

```
INSERT INTO t () VALUES();
```

The second form of INSERT inserts columns named in the SET clause to the values given by the corresponding expressions. Columns not named are set to their default values.

```
INSERT INTO absence SET student_id = 14, date = '2008-11-03';
INSERT INTO absence SET student_id = 34, date = NOW();
```

The word DEFAULT may be used in a VALUES() list or SET clause to set a column to its default value explicitly without knowing what the default value is. More generally, to refer to a column's default value in expressions, you can use DEFAULT(col_name). The following statement sets the column i to 0 if its default value is NULL and to 1 otherwise:

```
INSERT INTO t SET i = IF(DEFAULT(i) IS NULL, 1, 0);
```

The third form of INSERT inserts into tbl_name the rows retrieved by the SELECT statement. The rows must contain as many columns as are in tbl_name, or as many columns as are named in col_list if a column list is specified. When a column list is specified, any columns not named in the list are set to their default values.

```
INSERT INTO score (student_id, score, event_id)
SELECT student_id, 100 AS score, 15 AS event_id FROM student;
```

You cannot select rows using a subquery from the same table into which you are inserting them.

If strict SQL mode is in effect when an INSERT executes, it is an error to omit a column that has no DEFAULT clause in its definition or to specify its value by using DEFAULT. If inserting a row would result in a duplicate key value in a unique index, INSERT terminates in error and no more rows are inserted. Adding IGNORE causes such rows not to be inserted and no error occurs. In strict SQL mode, IGNORE also causes data conversion errors that otherwise would terminate the statement to be treated as non-fatal warnings. Columns are set to the nearest legal value in this case.

The ON DUPLICATE KEY UPDATE clause applies for rows that would result in a duplicate-key violation for a unique-valued index. With this clause, the INSERT is converted to an UPDATE that modifies the column of the existing row using the column assignments following the UPDATE keyword. If an update did occur, the rows-affected count returned by INSERT is 2 rather than 1.

The DELAYED, LOW_PRIORITY, and HIGH_PRIORITY options affect execution scheduling:

- DELAYED causes the rows to be placed into a queue for later insertion, and the statement returns immediately so that the client may continue on without waiting. However, in this case, LAST_INSERT_ID() will not return the auto_increment value for any auto_increment column in the table. DELAYED inserts work for MyISAM, MEMORY, ARCHIVE, and (as of MySQL 5.1.19) BLACKHOLE tables. DELAYED is ignored for INSERT INTO ... ON DUPLICATE KEY UPDATE. As of MySQL 5.0.42/5.1.19, DELAYED is ignored if mixed with stored functions or triggers such that an INSERT refers to stored functions that access tables or triggers or the INSERT is invoked within a stored function or trigger.
- LOW_PRIORITY causes the statement to be deferred until no clients are reading from the table.
- HIGH_PRIORITY causes the effect of the --low-priority-updates server option to be canceled for a single statement. (If the server is started with this option, it lowers the priority of INSERT and other update statements.) HIGH_PRIORITY also prevents the INSERT from being performed concurrently with SELECT statements if it otherwise would be.

The LOW_PRIORITY and HIGH_PRIORITY options are effective only for storage engines that use table-level locking, such as MyISAM, MEMORY, and MERGE.
