```
db.setDatabaseName("mydatabase.db");

if (!db.open()) {
    qDebug() << "Error: connection with database failed";
} else {
    qDebug() << "Database: connection ok";
}
```

In this example, we create a QSqlDatabase object and set the database driver to "QSQLITE." We then specify the database name as "mydatabase.db." Finally, we attempt to open the connection using the open() function. If the connection is successful, we print a success message; otherwise, we display an error message.

# Connection Parameters

The specific connection parameters required depend on the database backend you're connecting to. Here's a general overview of common parameters:

+   * **Driver**: The name of the database driver (e.g., "QSQLITE," "QPSQL," "QMYSQL," "QOCI").
+   * **Hostname**: The hostname or IP address of the database server. For embedded databases like SQLite, this might be an empty string or a file path.