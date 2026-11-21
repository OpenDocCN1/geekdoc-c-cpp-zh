# The Query Builder

![](bbox=[0.126, 0.112, 0.683, 0.426])

# Description

+   • To display the Query Builder for the main query, select the table adapter that contains the query and then click on the ellipsis to the right of the CommandText property of the SelectCommand object in the Properties window.
+   • By default, the current table is displayed in the diagram pane. To add a related table to this pane, right-click in the pane, select Add Table, and select the table from the dialog box that's displayed. Then, a join is added to the query.
+   • To include a column in a query, click on the box to its left. Then, that column is added to the grid pane. Or, select all the columns by checking the * (All Columns) item.
+   • To create a calculated column, enter an expression in the Column column and then enter the name you want to use for the column in the Alias column.
+   • To sort the returned rows by one or more columns, select the Ascending or Descending option from the Sort Type column for those columns in the sequence you want them sorted. You can also use the Sort Order column to set the sort sequence.
+   • To specify selection criteria (like a specific value that the column must contain to be selected), enter the criteria in the Filter column.
+   • To use a column for sorting or for specifying criteria without including it in the query results, remove the check mark from the Output column.
+   • As you select columns and specify sort and selection criteria, the Query Builder builds the SQL statement and displays it in the SQL pane.
+   • To display the results of a query in the results pane, click the Execute Query button.
+   • When you accept the query, a dialog box will be displayed that asks if you want to update the Insert, Update, and Delete queries that are generated from the main query.