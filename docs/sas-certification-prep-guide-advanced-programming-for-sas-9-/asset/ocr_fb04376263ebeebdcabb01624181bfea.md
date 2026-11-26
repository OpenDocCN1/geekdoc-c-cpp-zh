| Statement | Use to ... |
|---|---|
| RESET <option(s)>; | add to or change PROC SQL options without re-invoking the procedure |
| UPDATE expression; | modify data values in existing rows of a table or view |

You can learn more about these PROC SQL statements in the following chapters:

+   - "Combining Tables Horizontally Using PROC SQL" on page 86
+   - "Combining Tables Vertically Using PROC SQL" on page 132
+   - "Creating and Managing Tables Using PROC SQL" on page 175
+   - "Creating and Managing Indexes Using PROC SQL" on page 238
+   - "Creating and Managing Views Using PROC SQL" on page 260
+   - "Managing Processing Using PROC SQL" on page 278.

# Summary

# Contents

This section contains the following topics.

+   - "Text Summary" on page 77
+   - "Syntax" on page 79
+   - "Sample Programs" on page 79
+   - "Points to Remember" on page 80

# Text Summary

# Viewing SELECT Statement Syntax

The SELECT statement and its subordinate clauses are the building blocks that you use to construct all PROC SQL queries.

# Displaying All Columns

To display all columns in the order in which they are stored in the table, use an asterisk (*) in the SELECT clause. To write the expanded list of columns to the SAS log, use the FEEDBACK option in the PROC SQL statement.

# Limiting the Number of Rows Displayed

To limit the number of rows that PROC SQL displays as output, use the OUTOBS=n option in the PROC SQL statement.

# Eliminating Duplicate Rows from Output

To eliminate duplicate rows from your query results, use the keyword DISTINCT in the SELECT clause.