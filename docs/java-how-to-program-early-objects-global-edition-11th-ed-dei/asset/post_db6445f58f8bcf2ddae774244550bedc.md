
and FirstName. Note the use of the syntax tableName.columnName in the ON clause. This syntax, called a qualified name, specifies the columns from each table that should be compared to join the tables. The “tableName.” syntax is required if the columns have the same name in both tables. The same syntax can be used in any SQL statement to distinguish columns in different tables that have the same name. In some systems, table names qualified with the database name can be used to perform cross-database queries. As always, the query can contain an ORDER BY clause. Figure 24.19 shows the results of the preceding query, ordered by LastName and FirstName.

> Common Programming Error 24.2 Failure to qualify names for columns that have the same name in two or more tables is an error. In such cases, the statement must precede those column names with their table names and a dot (e.g., Authors.AuthorID).

| FirstName | LastName | ISBN | FirstName | LastName | ISBN |
|---|---|---|---|---|---|
| Abbey | Deitel | 0132212360 | Harvey | Deitel | 0273776843 |
| Abbey | Deitel | 0133570924 | Harvey | Deitel | 1292019360 |
| Abbey | Deitel | 027379339X | Paul | Deitel | 0273793284 |
| Abbey | Deitel | 0273793284 | Paul | Deitel | 0273776819 |
| Abbey | Deitel | 0273776819 | Paul | Deitel | 0132212360 |
| Abbey | Deitel | 0273764020 | Paul | Deitel | 0133570924 |
| Harvey | Deitel | 0132212360 | Paul | Deitel | 027379339X |
| Harvey | Deitel | 0133570924 | Paul | Deitel | 0273793292 |
| Harvey | Deitel | 1292018194 | Paul | Deitel | 013208371X |
| Harvey | Deitel | 0273764020 | Paul | Deitel | 0273793306 |
| Harvey | Deitel | 027379339X | Paul | Deitel | 0273776843 |
| Harvey | Deitel | 0273793292 | Paul | Deitel | 1292019360 |
| Harvey | Deitel | 013208371X | Paul | Deitel | 1292018194 |
| Harvey | Deitel | 0273793306 | Paul | Deitel | 0273764020 |
| Harvey | Deitel | 0273793284 | Michael | Morgano | 0132212360 |
| Harvey | Deitel | 0273776819 | Dan | Quirk | 013208371X |

Fig. 24.19 | Sampling of authors and ISBNs for the books they have written in ascending order by LastName and FirstName.

## 24.4.5 INSERT Statement

The INSERT statement inserts a row into a table. The basic form of this statement is

```
INSERT INTO tableName (columnName1, columnName2, ..., columnNameN) VALUES (value1, value2, ..., valueN)
```

where tableName is the table in which to insert the row. The tableName is followed by a comma-separated list of column names in parentheses (this list is not required if the INSERT operation specifies a value for every column of the table in the correct order). The list of column names is followed by the SQL keyword VALUES and a comma-separated list of values in parentheses. The values specified here must match the columns specified after the table name in both order and type (e.g., if columnName1 is supposed to be the FirstName column, then value1 should be a string in single quotes representing the first name). Always explicitly list the columns when inserting rows. If the table’s column order changes or a new column is added, using only VALUES may cause an error. The INSERT statement

```
INSERT INTO Authors (FirstName, LastName)
VALUES ( 'Sue' , 'Red' )
```

inserts a row into the Authors table. The statement indicates that values are provided for the FirstName and LastName columns. The corresponding values are 'Sue' and 'Red'. We do not specify an AuthorID in this example because AuthorID is an autoincrement column in the Authors table. For every row added to this table, the DBMS assigns a unique AuthorID value that is the next value in the autoincremented sequence (i.e., 1, 2, 3 and so on). In this case, Sue Red would be assigned AuthorID number 6. Figure 24.20 shows the authors table after the INSERT operation. [Note: Not every database management system supports autoincremented columns. Check the documentation for your DBMS for alternatives to autoincremented columns.]

![](img/4280821619cd5e3c795c4b5e26f298e0_1116_0.png)

![](img/4280821619cd5e3c795c4b5e26f298e0_1116_1.png)

| AuthorID | FirstName | LastName |
|---|---|---|
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 4 | Dan | Quirk |
| 5 | Michael | Morgano |
| 6 | Sue | Red |

Fig. 24.20 | Sample data from table Authors after an INSERT operation.

## 24.4.6 UPDATE Statement

An UPDATE statement modifies data in a table. Its basic form is

```
UPDATE tableName
SET columnName1 = value1, columnName2 = value2, ..., columnNameN = valueN
WHERE criteria
```

where tableName is the table to update. The tableName is followed by keyword SET and a comma-separated list of columnName = value pairs. The optional WHERE clause provides criteria that determine which rows to update. Though not required, the WHERE clause is typically used, unless a change is to made to every row. The UPDATE statement

```
UPDATE Authors
SET LastName = 'Black'
WHERE LastName = 'Red' AND FirstName = 'Sue'
```

updates a row in the Authors table. The statement indicates that LastName will be assigned the value Black for the row where LastName is Red and FirstName is Sue. [Note: If there are multiple matching rows, this statement will modify all such rows to have the last name 'Black'.] If we know the AuthorID in advance of the UPDATE operation (possibly because we searched for it previously), the WHERE clause can be simplified as follows:

```
WHERE AuthorID = 6
```

Figure 24.21 shows the Authors table after the UPDATE operation has taken place.

| AuthorID | FirstName | LastName |
|---|---|---|
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 4 | Dan | Quirk |
| 5 | Michael | Morgano |
| 6 | Sue | Black |

Fig. 24.21 | Sample data from table Authors after an UPDATE operation.

## 24.4.7 DELETE Statement

A SQL DELETE statement removes rows from a table. Its basic form is

```
DELETE FROM tableName WHERE criteria
```

where tableName is the table from which to delete. The optional WHERE clause specifies the criteria used to determine which rows to delete. If this clause is omitted, all the table's rows are deleted. The DELETE statement

```
DELETE FROM Authors
WHERE LastName = 'Black' AND FirstName = 'Sue'
```

deletes the row for Sue Black in the Authors table. If we know the AuthorID in advance of the DELETE operation, the WHERE clause can be simplified as follows:

```
WHERE AuthorID = 6
```

Figure 24.22 shows the Authors table after the DELETE operation has taken place.

| AuthorID | FirstName | LastName |
|---|---|---|
| 1 | Paul | Deitel |
| 2 | Harvey | Deitel |
| 3 | Abbey | Deitel |
| 4 | Dan | Quirk |
| 5 | Michael | Morgano |

Fig. 24.22 | Sample data from table Authors after a DELETE operation.

## 24.5 Setting Up a Java DB Database

This chapter’s examples use the pure Java database Java DB, which is installed with Oracle’s JDK on Windows, macOS and Linux. Before you can execute this chapter’s applications, you must set up in Java DB the books database that’s used in Sections 24.6–24.8 and the addressbook database that’s used in Section 24.9.

For this chapter, you’ll be using the embedded version of Java DB. This means that the database you manipulate in each example must be located in that example’s folder. This chapter’s examples are located in two subfolders of the ch24 examples folder— books_examples and addressbook_example. Java DB may also act as a server that can receive database requests over a network, but that is beyond this chapter’s scope.

## JDK Installation Folders

The Java DB software is located in the db subdirectory of your JDK’s installation directory. The directories listed below are for Oracle’s JDK 8 update 112:

- 32-bit JDK on Windows: C:\Program Files (x86)\jdk1.8.0_112
- 64-bit JDK on Windows: C:\Program Files\Java\jdk1.8.0_112
- macOS: /Library/Java/JavaVirtualMachines/jdk1.8.0_112.jdk/Contents/Home
- Ubuntu Linux: /usr/lib/jvm/java-8-oracle

For Linux, the install location depends on the installer you use and possibly the version of Linux that you use. We used Ubuntu Linux for testing purposes.

Depending on your platform, the JDK installation folder’s name might differ if you’re using a different JDK version. In the following instructions, you should update the JDK installation folder’s name based on the JDK version you’re using.

## Java DB Configuration

Java DB comes with several files that enable you to configure and run it. Before executing these files from a command window, you must set the environment variable JAVA_HOME to refer to the JDK’s exact installation directory listed above (or the location where you in-

1. If you’re using JDK 9 with this chapter, see the note in Section 24.1 about downloading and installing Apache Derby. You’ll also need to update the instructions in Section 24.5, based on Apache Derby’s installation folder on your computer.
