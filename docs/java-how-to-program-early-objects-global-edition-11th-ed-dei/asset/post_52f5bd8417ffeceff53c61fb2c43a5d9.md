
```java
63             return Object.class; // if problems occur above, assume type Object
64          }
65
66          // get number of columns in ResultSet
67          public int getColumnCount() throws IllegalStateException {
68             // ensure database connection is available
69             if (!connectedToDatabase) {
70                throw new IllegalStateException(
71                   "Not Connected to Database");
72             }
73
74             // determine number of columns
75             try {
76                return metaData.getColumnCount();
77             } // end try
78             catch (SQLException sqlException) {
79                sqlException.printStackTrace();
80             } // end catch
81
82             return 0; // if problems occur above, return 0 for
83          } // number of columns
84
85          // get name of a particular column in ResultSet
86          public String getColumnName(int column) throws
87             IllegalStateException {
88             // ensure database connection is available
89             if (!connectedToDatabase) {
90                throw new IllegalStateException(
91                   "Not Connected to Database");
92             }
93
94             // determine column name
95             try {
96                return metaData.getColumnName(column + 1);
97             } // end try
98             catch (SQLException sqlException) {
99                sqlException.printStackTrace();
100             } // end catch
101
102             return ""; // if problems, return empty string for
103          } // column name
104
105          // return number of rows in ResultSet
106          public int getRowCount() throws IllegalStateException {
107             // ensure database connection is available
108             if (!connectedToDatabase) {
109                throw new IllegalStateException(
110                   "Not Connected to Database");
111             }
112
113             return numberOfRows;
114          }
115
116          // obtain value in particular row and column
117          public Object getValueAt(int row, int column)
118             throws IllegalStateException {
// ensure database connection is available
if (!connectedToDatabase) {
    throw new IllegalStateException("Not Connected to Database");
}

// obtain a value at specified ResultSet row and column
try {
    resultSet.absolute(row + 1);
    return resultSet.getObject(column + 1);
}
catch (SQLException sqlException) {
    sqlException.printStackTrace();
}

return ""; // if problems, return empty string object
}

// set new database query string
public void setNewDatabase(String query)
    throws SQLException, IllegalStateException {
    // ensure database connection is available
    if (!connectedToDatabase) {
        throw new IllegalStateException("Not Connected to Database");
    }
    // Specify query and execute it
    resultSet = statement.executeQuery(query);
    // obtain metadata for ResultSet
    metaData = resultSet.getMetaData();
    // determine number of rows in ResultSet
    resultSet.last(); // move to last row
    numberOfRows = resultSet.getRow(); // get row number
    fireTableStructureChanged(); // notify JTable that model has changed
}

// close Statement and Connection
public void disconnectFromDatabase() {
    if (connectedToDatabase) {
        // close Statement and Connection
        try {
            resultSet.close();
            statement.close();
            connection.close();
        }
        catch (SQLException sqlException) {
            sqlException.printStackTrace();
        }
    }
}
```

### Fig. 24.25 | A TableModel that supplies ResultSet data to a JTable. (Part 4 of 5.)

```java
finally { // update database connection status
   connectedToDatabase = false;
}
}
}
```

### Fig. 24.25 | A TableModel that supplies ResultSet data to a JTable. (Part 5 of 5.)

## ResultSetTableModel Constructor

The ResultSetTableModel constructor (lines 29–43) accepts four String arguments—the URL of the database, the username, the password and the default query to perform. The constructor throws any exceptions that occur back to the application that created the ResultSetTableModel object, so that the application can determine how to handle the exception (e.g., report an error and terminate the application). Line 32 establishes a connection to the database. Lines 35–36 invoke Connection method createStatement to create a Statement object. This example uses a version of createStatement that takes two arguments—the result set type and the result set concurrency. The result set type (Fig. 24.26) specifies whether the ResultSet’s cursor is able to scroll in both directions or forward only and whether the ResultSet is sensitive to changes made to the underlying data.

> Portability Tip 24.2
> Some JDBC drivers do not support scrollable ResultSets. In such cases, the driver typically returns a ResultSet in which the cursor can move only forward. For more information, see your database driver documentation.

> Common Programming Error 24.8
> Attempting to move the cursor backward through a ResultSet when the database driver does not support backward scrolling causes a SQLFeatureNotSupportedException.

| ResultSet constant | Description |
| :--- | :--- |
| TYPE_FORWARD_ONLY | Specifies that a ResultSet’s cursor can move only in the forward direction (i.e., from the first to the last row in the ResultSet). |
| TYPE_SCROLL_INSENSITIVE | Specifies that a ResultSet’s cursor can scroll in either direction and that the changes made to the underlying data during ResultSet processing are not reflected in the ResultSet unless the program queries the database again. |
| TYPE_SCROLL_SENSITIVE | Specifies that a ResultSet’s cursor can scroll in either direction and that the changes made to the underlying data during ResultSet processing are reflected immediately in the ResultSet. |

### Fig. 24.26 | ResultSet constants for specifying ResultSet type.

ResultSets that are sensitive to changes reflect those changes immediately after they’re made with methods of interface ResultSet. If a ResultSet is insensitive to changes, the query that produced the ResultSet must be executed again to reflect any changes made. The result set concurrency (Fig. 24.27) specifies whether the ResultSet can be updated with ResultSet’s update methods. This example uses a ResultSet that is scrollable, insensitive to changes and read-only. Line 42 (Fig. 24.25) invokes method setQuery (lines 134–154) to perform the default query.

| ResultSet static concurrency constant | Description |
| :--- | :--- |
| CONCUR_READ_ONLY | Specifies that a ResultSet can’t be updated—changes to the ResultSet contents cannot be reflected in the database with ResultSet’s update methods. |
| CONCUR_UPDATABLE | Specifies that a ResultSet can be updated (i.e., changes to its contents can be reflected in the database with ResultSet’s update methods). |

### Fig. 24.27 ResultSet constants for specifying result properties.

**Portability Tip 24.3**
Some JDBC drivers do not support updatable ResultSets. In such cases, the driver typically returns a read-only ResultSet. For more information, see your database driver documentation.

**Common Programming Error 24.9**
Attempting to update a ResultSet when the database driver does not support updatable ResultSets causes SQLFeatureNotSupportedExceptions.

ResultSetTableModel Method getColumnClass (lines 46–64) returns a Class object that represents the superclass of all objects in a particular column. The JTable uses this information to configure the default cell renderer and cell editor for that column in the JTable. Line 54 uses ResultSetMetaData method getColumnClassName to obtain the fully qualified class name for the specified column. Line 57 loads the class and returns the corresponding Class object. If an exception occurs, the catch in lines 59–61 prints a stack trace and line 63 returns Object.class—the Class instance that represents class Object—as the default type. [Note: Line 54 uses the argument column + 1. Like arrays, JTable row and column numbers are counted from 0. However, ResultSet row and column numbers are counted from 1. Thus, when processing ResultSet rows or columns for use in a JTable, it’s necessary to add 1 to the row or column number to manipulate the appropriate ResultSet row or column.]

ResultSetTableModel Method getColumnCount (lines 67–82) returns the number of columns in the model’s underlying ResultSet. Line 75 uses ResultSetMetaData method getColumnCount to obtain
