# Case-Sensitive Table and Column Names

Oracle Database 10g introduced the quoted identifier delimiter. This lets you define case-sensitive table and column names in the database. The only problem with case-sensitive table and column names is that you can only query them with special handling. You must know the correct case and enclose case-sensitive table and column names inside two quoted identifiers—double-quotation symbols.

You can create tables with all case-sensitive column names, all case-insensitive column names, or a mix of both. The case of table and column names is found in the USER_TAB_COLUMNS view or, if you enjoy DBA privileges, the ALL_TAB_COLUMNS and DBA_TAB_COLUMNS views.

The following creates a table with a case-sensitive table name, two case-sensitive column names, and one case-insensitive column name:

```
CREATE TABLE "CaseSensitive"
( "CaseSensitiveId" NUMBER
, "CaseSensitive" VARCHAR2(30)
, case_insensitive VARCHAR2(30) );
```

After you insert and commit the row, you can then query the record delimiting any case-sensitive column and table names inside double quotes (the quoted identifier). This query demonstrates the technique:

```
SELECT "CaseSensitiveId"
, "CaseSensitive"
, case_insensitive
FROM "CaseSensitive";
```

You can view the table definition by querying the TABLE_NAME and COLUMN_NAME columns from the USER_TAB_COLUMNS view. You would use the following syntax to query the database catalog view:

```
SELECT table_name, column_name
FROM user_tab_columns
WHERE table_name = 'CaseSensitive';
```

You'll find that the stored definition is a mix of case sensitive and case insensitive, as shown here:

| TABLE_NAME | COLUMN_NAME |
|---|---|
| CaseSensitive | CASE_INSENSITIVE |
| CaseSensitive | CaseSensitive |
| CaseSensitive | CaseSensitiveId |

Double quotes must delimit case-sensitive strings, and case-insensitive strings can be delimited by double quotes when you use uppercase text for their values.