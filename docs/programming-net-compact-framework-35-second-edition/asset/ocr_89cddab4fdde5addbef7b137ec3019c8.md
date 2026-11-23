very important. Historically, database engines have always provided a method for querying information about a database schema, such as the names of the tables, the names and data types of the columns, and the names and included columns of the primary keys and foreign keys.

The database engines all did this differently, mainly because their internal storage mechanisms for holding this information varied from engine to engine. To improve cross-engine compatibility, the ANSI Standards Committee introduced a standard syntax for querying schema information, known as the INFORMATION_SCHEMA views. For instance, using this syntax, you can query the database for a list of table names by submitting the following query:

```
SELECT TABLE_NAME
FROM Information_Schema.TABLES
WHERE TABLE_TYPE = 'TABLE'
```

SQL Server CE schema querying capability differs significantly from that of SQL Server and from the ANSI standard. This is necessary to maintain the smaller footprint of SQL Server CE. Many of the ANSI standard tables related to constraints have been removed and replaced by a single table that is more appropriate for a single-user database: the MSysConstraints table. For instance, the following ANSI standard query obtains foreign key information when submitted to SQL Server; but it yields a syntax error when submitted to SQL Server CE:

```
---***
---*** SQL Server version
---***
SELECT C.CONSTRAINT_NAME
    , PK.TABLE_NAME
    , PK.COLUMN_NAME
    , FK.TABLE_NAME
    , FK.COLUMN_NAME
FROM Information_Schema.REFERENTIAL_CONSTRAINTS C
JOIN Information_Schema.CONSTRAINT_COLUMN_USAGE PK
    ON PK.CONSTRAINT_NAME = C.UNIQUE_CONSTRAINT_NAME
JOIN Information_Schema.CONSTRAINT_COLUMN_USAGE FK
    ON FK.CONSTRAINT_NAME = C.CONSTRAINT_NAME
```

Instead, the following query must be used with SQL Server CE to obtain foreign key information:

```
---***
---*** SQL Server CE version
```