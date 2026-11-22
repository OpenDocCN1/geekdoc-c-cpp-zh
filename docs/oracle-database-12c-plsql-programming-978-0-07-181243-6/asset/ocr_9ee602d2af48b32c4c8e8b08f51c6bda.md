+   - The INSERT, UPDATE, DELETE, and MERGE statements are multiple-row implicit cursors, although you can limit them to a single row.
+   - Cursors can be static or dynamic, and dynamic implicit cursors can include placeholders that are references to local variables.
+   - SELECT statement cursors can have formal parameters, like functions and procedures.
+   - Cursors support nested cursors, which are called subcursors.

# # Bulk Statements

Bulk statements let you select, insert, update, or delete large data sets in tables or views. You use the BULK COLLECT statement with SELECT statements and the FORALL statement to insert, update, or delete large data sets.

Table 5-8 lists and describes the two bulk collection attributes. The “INSERT Statements” subsection under “FORALL Statements” section illustrates how to use the %BULK_ROWCOUNT attribute.

This section explains how to use the BULK COLLECT INTO and FORALL statements. The first subsection discusses the uses of and differences between parallel scalar collections and record collections. The subsequent “FORALL Statements” subsection explains how you can use bulk INSERT, UPDATE, and DELETE statements. While initially shown to you in the “INSERT Statement” section, the last subsection shows you how to use the %BULK_ROWCOUNT (i) and %BULK_EXCEPTIONS (i) bulk collection attributes.

# # BULK COLLECT INTO Statements

The BULK COLLECT INTO statement lets you select a column of data and insert it into Oracle collection data types. You can use a BULK COLLECT statement inside a SQL statement or as part of a FETCH statement. A SQL statement bulk collection uses an implicit cursor, while a FETCH statement works with an explicit cursor. You cannot limit the number of rows returned when performing bulk collection in an implicit cursor. The FETCH statement lets you append the LIMIT statement to set the maximum number of rows read from the cursor at a time. You can use any standard or user-defined PL/SQL data type as the target of an implicit cursor statement.

| Bulk Attribute | Description |
| :--- | :--- |
| %BULK_EXCEPTIONS (i) | Lets you see whether or not a row encountered an error during a bulk INSERT, UPDATE, or DELETE statement. You access these statistics by putting them in range FOR loop statements. |
| %BULK_ROWCOUNT (i) | Lets you see whether or not an element is altered by a bulk INSERT, UPDATE, or DELETE statement. You access these statistics by putting them in range FOR loop statements. |

TABLE 5-8. Bulk Collection Attributes