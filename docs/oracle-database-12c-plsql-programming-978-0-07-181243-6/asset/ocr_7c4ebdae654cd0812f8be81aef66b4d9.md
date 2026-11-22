The generic prototype for an INSERT statement is confusing when it tries to capture both the VALUES clause and the result set from a query. Therefore, I've opted to provide two generic prototypes. The first uses the VALUES clause:

![](bbox=[0.106, 0.172, 0.146, 0.185])

```
INSERT
INTO table_name
[( column1, column2, column3, ...)]
VALUES
( value1, value2, value3, ...);
```

Notice that the prototype for an INSERT statement with the result set from a query doesn't use the VALUES clause at all. A parsing error occurs when the VALUES clause and query both occur in an INSERT statement.

The second prototype uses a query and excludes the VALUES clause. The subquery may return one to many rows of data. The operative rule is that all columns in the query return the same number of rows of data, because query results should be rectangles—rectangles made up of one to many rows of columns. Here's the prototype for an INSERT statement that uses a query:

![](bbox=[0.106, 0.402, 0.146, 0.415])

```
INSERT
INTO table_name
[( column1, column2, column3, ...)]
( SELECT value1, value2, value3, ... FROM table_name WHERE ...);
```

A query, or SELECT statement, returns a SELECT list. The SELECT list is the list of columns, and it's evaluated by position and data type. The SELECT list must match the definition of the table or the override signature provided.

Default signatures present a risk of data corruption through insertion anomalies, which occur when you enter bad data in tables. Mistakes transposing or misplacing values can occur more frequently with a default signature, because the underlying table structure can change. As a best practice, always use named notation by providing the optional list of values; this should help you avoid putting the right data in the wrong place.

![](bbox=[0.096, 0.632, 0.146, 0.672])

**TIP** *Inserts should always rely on named notation to help you avoid adding data in the wrong columns.*

The following subsections provide examples that use the default and override syntax for INSERT statements in Oracle databases. The subsections also cover multiple-table INSERT statements and a RETURNING INTO clause, which is an extension of the ANSI SQL standard. Oracle uses the RETURNING INTO clause to manage large objects, to return auto-generated identity column values, and to support some of the features of Oracle's dynamic SQL. Note that Oracle also supports a bulk INSERT statement, which is covered in Chapter 5 because it requires knowledge of PL/SQL.

# Insert by Values

Inserting by the VALUES clause is the most common type of INSERT statement. It's most useful when interacting with single-row inserts. You typically use this type of INSERT statement when