
not separate this information into individual tables, we’d need to include author information with each entry in the Titles table. This would result in the database’s storing duplicate author information for authors who wrote multiple books. Often, it’s necessary to merge data from multiple tables into a single result. Referred to as joining the tables, this is specified by an INNER JOIN operator, which merges rows from two tables by matching values in columns that are common to the tables. The basic form of an INNER JOIN is:

```
SELECT columnName1, columnName2, ...
FROM table1
INNER JOIN table2
ON table1.columnName = table2.columnName
```

The ON clause of the INNER JOIN specifies the columns from each table that are compared to determine which rows are merged. For example, the following query produces a list of authors accompanied by the ISBNs for books written by each author:

```
SELECT FirstName, LastName, ISBN
FROM Authors
INNER JOIN AuthorISBN
ON Authors.AuthorID = AuthorISBN.AuthorID
ORDER BY LastName, FirstName
```

The query merges the FirstName and LastName columns from table Authors with the ISBN column from table AuthorISBN, sorting the result in ascending order by LastName and FirstName. Note the use of the syntax tableName.columnName in the ON clause. This syntax, called a qualified name, specifies the columns from each table that should be combined to join the tables. The “tableName.” syntax is required if the columns have the same name in both tables. The same syntax can be used in any SQL statement to distinguish columns in different tables that have the same name. In some systems, table names qualified with the database name can be used to perform cross-database queries. As always, the query can contain an ORDER BY clause. Figure 28.19 shows the results of the preceding query, ordered by LastName and FirstName. [Note: To save space, we split the result of the query into two columns, each containing the FirstName, LastName and ISBN columns.]

| FirstName | LastName | ISBN | FirstName | LastName | ISBN |
|---|---|---|---|---|---|
| Abbey | Deitel | 013705842X | Paul | Deitel | 0132151421 |
| Abbey | Deitel | 0132121360 | Paul | Deitel | 0132575663 |
| Harvey | Deitel | 0132152134 | Paul | Deitel | 0132662361 |
| Harvey | Deitel | 0132151421 | Paul | Deitel | 0132404168 |
| Harvey | Deitel | 0132575663 | Paul | Deitel | 0132121360 |
| Harvey | Deitel | 0132662361 | Paul | Deitel | 0132121360 |
| Harvey | Deitel | 0132404168 | Eric | Kern | 013705842X |
| Harvey | Deitel | 0134024168 | Michael | Morgano | 013705842X |
| Harvey | Deitel | 013705842X | Michael | Morgano | 0132121360 |
| Harvey | Deitel | 0132121360 | | | |
| Paul | Deitel | 0132152134 | | | |

Fig. 28.19 Sampling of authors and ISBNs for the books they have written in ascending order by LastName and FirstName.

**Software Engineering Observation 28.4** If a SQL statement includes columns with the same name from multiple tables, the statement must precede those column names with their table names and a dot (e.g., Authors.AuthorID).

**Common Programming Error 28.5** Failure to qualify names for columns that have the same name in two or more tables is an error.

### 28.4.5 INSERT Statement

The INSERT statement inserts a row into a table. The basic form of this statement is

```
INSERT INTO tableName ( columnName1, columnName2, ..., columnNameN )
VALUES ( value1, value2, ..., valueN )
```

where tableName is the table in which to insert the row. The tableName is followed by a comma-separated list of column names in parentheses (this list is not required if the INSERT operation specifies a value for every column of the table in the correct order). The list of column names is followed by the SQL keyword VALUES and a comma-separated list of values in parentheses. The values specified here must match the columns specified after the table name in both order and type (e.g., if columnName1 is supposed to be the FirstName column, then value1 should be a string in single quotes representing the first name). Always explicitly list the columns when inserting rows. If the table's column order changes or a new column is added, using only VALUES can cause an error. The INSERT statement

```
INSERT INTO Authors ( FirstName, LastName )
VALUES ( 'Sue', 'Red' )
```

inserts a row into the Authors table. The statement indicates that values are provided for the FirstName and LastName columns. The corresponding values are 'Sue' and 'Red'. We do not specify an AuthorID in this example because AuthorID is an autoincremented column in the Authors table. For every row added to this table, the DBMS assigns a unique AuthorID value that is the next value in the autoincremented sequence (i.e., 1, 2, 3 and so on). In this case, Sue Red would be assigned AuthorID number 6. Figure 28.20 shows the Authors table after the INSERT operation. [Note: Not every database management system supports autoincremented columns. Check the documentation for your DBMS for alternatives to autoincremented columns.]

| AuthorID | FirstName | LastName |
| :--- | :--- | :--- |
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 4 | Michael | Morgano |
| 5 | Eric | Kern |
| 6 | Sue | Red |

**Fig. 28.20** Sample data from table Authors after an INSERT operation.

### Common Programming Error 28.6

It's normally an error to specify a value for an autoincrement column.

### Common Programming Error 28.7

SQL delimits strings with single quotes ('). A string containing a single quote (e.g., O'Malley) must have two single quotes in the position where the single quote appears (e.g., 'O''Malley'). The first acts as an escape character for the second. Not escaping single-quote characters in a string that's part of a SQL statement is a SQL syntax error.

### 28.4.6 UPDATE Statement

An UPDATE statement modifies data in a table. Its basic form is

```
UPDATE tableName
SET columnName1 = value1, columnName2 = value2, ..., columnNameN = valueN
WHERE criteria
```

where tableName is the table to update. The tableName is followed by keyword SET and a comma-separated list of column name/value pairs in the format columnName = value. The optional WHERE clause provides criteria that determine which rows to update. Though not required, the where clause is typically used, unless a change is to be made to every row. The UPDATE statement

```
UPDATE Authors
SET LastName = 'Black'
WHERE LastName = 'Red' AND FirstName = 'Sue'
```

updates a row in the Authors table. The statement indicates that LastName will be assigned the value Black for the row in which LastName is equal to Red and FirstName is equal to Sue. [Note: If there are multiple rows with the first name "Sue" and the last name "Red," this statement will modify all such rows to have the last name "Black."] If we know the AuthorID in advance of the UPDATE operation (possibly because we searched for it previously), the WHERE clause can be simplified as follows:

```
WHERE AuthorID = 6
```

Figure 28.21 shows the Authors table after the UPDATE operation has taken place.

| AuthorID | FirstName | LastName |
|---|---|---|
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 4 | Michael | Morgano |
| 5 | Eric | Kern |
| 6 | Sue | Black |

Fig. 28.21 Sample data from table Authors after an UPDATE operation.

### 28.4.7 DELETE Statement

A SQL DELETE statement removes rows from a table. Its basic form is

```
DELETE FROM tableName WHERE criteria
```

where tableName is the table from which to delete. The optional WHERE clause specifies the criteria used to determine which rows to delete. If this clause is omitted, all the table's rows are deleted. The DELETE statement

```
DELETE FROM Authors WHERE LastName = 'Black' AND FirstName = 'Sue'
```

deletes the row for Sue Black in the Authors table. If we know the AuthorID in advance of the DELETE operation, the WHERE clause can be simplified as follows:

```
WHERE AuthorID = 5
```

Figure 28.22 shows the Authors table after the DELETE operation has taken place.

| AuthorID | FirstName | LastName |
|---|---|---|
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 4 | Michael | Morgano |
| 5 | Eric | Kern |

Fig. 28.22 Sample data from table Authors after a DELETE operation.

## 28.5 Instructions for Installing MySQL and MySQL Connector/J

MySQL Community Edition is an open-source database management system that executes on many platforms, including Windows, Linux, and Mac OS X. Complete information about MySQL is available from www.mysql.com. The examples in Sections 28.8–28.9 manipulate MySQL databases using MySQL 5.5.8—the latest release at the time of this writing.

### Installing MySQL

To install MySQL Community Edition on Windows, Linux or Mac OS X, see the installation overview for your platform at:

- Windows: dev.mysql.com/doc/refman/5.5/en/windows-installation.html
- Linux: dev.mysql.com/doc/refman/5.5/en/linux-installation-rpm.html
- Mac OS X: dev.mysql.com/doc/refman/5.5/en/macosx-installation.html

Carefully follow the instructions for downloading and installing the software on your platform. The downloads are available from:

```
dev.mysql.com/downloads/mysql/
```
