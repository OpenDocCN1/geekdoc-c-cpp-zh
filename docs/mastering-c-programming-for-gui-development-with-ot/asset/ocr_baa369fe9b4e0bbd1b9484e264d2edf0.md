+   - **Database Name**: The name of the database to connect to.
+   - **Username**: The username for authentication.
+   - **Password**: The password for authentication.
+   - **Port**: The port number on which the database server is listening.

Consult the Qt documentation for the specific driver you're using to obtain the complete list of supported connection parameters and their default values.

# Connection Management

Qt allows you to manage multiple database connections simultaneously within your application. Each connection is identified by a unique connection name. You can use the `QSqlDatabase::addDatabase()` function to create new connections and the `QSqlDatabase::database()` function to retrieve existing connections by their name.

```
C++

QSqlDatabase db1 = QSqlDatabase::addDatabase("QPSQL", "connection1");
// Set connection parameters for db1

QSqlDatabase db2 = QSqlDatabase::addDatabase("QMYSQL", "connection2");
// Set connection parameters for db2

// ... use db1 and db2 ...
```