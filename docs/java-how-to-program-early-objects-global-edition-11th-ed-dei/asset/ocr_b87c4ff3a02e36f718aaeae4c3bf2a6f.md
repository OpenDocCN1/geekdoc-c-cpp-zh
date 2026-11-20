the number of columns in the ResultSet. If an exception occurs, the catch in lines 77–79 prints a stack trace and line 81 returns 0 as the default number of columns.

# ResultSetTableModel Method getColumnName

Method getColumnName (lines 85–100) returns the name of the column in the model's underlying ResultSet. Line 93 uses ResultSetMetaData method getColumnName to obtain the column name from the ResultSet. If an exception occurs, the catch in lines 95–97 prints a stack trace and line 99 returns the empty string as the default column name.

# ResultSetTableModel Method getRowCount

Method getRowCount (lines 103–110) returns the number of rows in the model's underlying ResultSet. When method setQuery (lines 134–154) performs a query, it stores the number of rows in variable numberOfRows.

# ResultSetTableModel Method getValueAt

Method getValueAt (lines 113–131) returns the Object in a particular row and column of the model's underlying ResultSet. Line 123 uses ResultSet method absolute to position the ResultSet's cursor to a specific row. Line 124 uses ResultSet method getObject to obtain the Object in a specific column of the current row. If an exception occurs, the catch in lines 126–128 prints a stack trace and line 130 returns an empty string as the default value.

# ResultSetTableModel Method setQuery

Method setQuery (lines 134–154) executes the query it receives as an argument to obtain a new ResultSet (line 143). Line 146 gets the ResultSetMetaData for the new ResultSet. Line 149 uses ResultSet method last to position the ResultSet cursor at the last row in the ResultSet. (Note: This can be slow if the table contains many rows.) Line 150 uses ResultSet method getRow to obtain the row number for the current row in the ResultSet. Line 153 invokes method FireTableStructureChanged (inherited from class AbstractTableModel) to notify any JTable using this ResultSetTableModel object as its model that the structure of the model has changed. This causes the JTable to repopulate its rows and columns with the new ResultSet data. Method setQuery throws any exceptions that occur in its body back to the application that invoked setQuery.

# ResultSetTableModel Method disconnectFromDatabase

Method disconnectFromDatabase (lines 157–172) implements an appropriate termination method for class ResultSetTableModel. A class designer should provide a public method that clients of the class must invoke explicitly to free resources that an object has used. In this case, method disconnectFromDatabase closes the ResultSet, Statement and Connection (lines 161–163). Clients of the ResultSetTableModel class should always invoke this method when ResultSetTableModel is no longer needed. Before the method releases resources, line 158 verifies whether the app is currently connected to the database. If not, the method returns. Method disconnectFromDatabase sets connectedToDatabase to false (line 169) to ensure that clients do not use an instance of ResultSetTableModel after that instance has already been terminated. The other methods in class ResultSetTableModel each throw an IllegalStateException if connectedToDatabase is false.