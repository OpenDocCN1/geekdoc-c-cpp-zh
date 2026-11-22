

PQerrorMessage(conn));
PQfinish(conn);
return 1;
}

// ... (execute queries and retrieve results)

PQfinish(conn);
return 0;
}

在这段代码中，我们首先调用 `PQconnectdb` 来与 PostgreSQL 服务器建立连接。`PQconnectdb` 的参数是一个由空格分隔的 key=value 对字符串。键是选项名，值是选项值。

## 执行查询

建立连接后，我们可以使用 `PQexec` 函数执行 SQL 查询：

C:

```
PGresult *res = PQexec(conn, "CREATE TABLE Cars(Id INT, Name TEXT, Price INT)");
if (PQresultStatus(res) != PGRES_COMMAND_OK) {
    fprintf(stderr, "CREATE TABLE failed: %s", PQerrorMessage(conn));
    PQclear(res);
    PQfinish(conn);
    return 1;
}

PQclear(res);
```

在这段代码中，我们正在创建一个名为 "Cars" 的新表。如果查询因任何原因失败，我们会打印错误消息并关闭连接。

## 检索结果

执行 SELECT 查询后，我们可以使用 `PQgetvalue` 函数检索结果：

C:

```
res = PQexec(conn, "SELECT * FROM Cars");

if (PQresultStatus(res) != PGRES_TUPLES_OK) {
    fprintf(stderr, "SELECT failed: %s", PQerrorMessage(conn));
    PQclear(res);
    PQfinish(conn);
    return 1;
}

int rows = PQntuples(res);

for(int i=0; i<rows; i++) {
    printf("%s\n", PQgetvalue(res, i, 0));
}

PQclear(res);
```

在这段代码中，我们正在执行一个 SELECT 查询以检索 "Cars" 表中的所有行。然后我们调用 `PQntuples` 来获取结果集中的行数。我们可以使用 `PQgetvalue` 从结果集中检索每一行，它返回一个表示行中字段的字符串。

## 关闭连接

最后，在完成数据库操作后，我们使用 `PQfinish` 函数关闭连接：

C:

```
PQfinish(conn);
```

这是使用 C 语言和 libpq 库连接 PostgreSQL 数据库的基本概述。你还可以做更多事情，包括预处理语句、错误处理等。不过，这应该能为你在 C 程序中使用 PostgreSQL 数据库提供一个良好的起点。请始终记住检查函数的返回值并处理可能发生的任何错误。

## 3.9.3 SQLite 数据库

在本章中，我们将探讨如何使用 C 编程语言连接 SQLite 数据库。SQLite 是一个 C 库，提供轻量级的基于磁盘的数据库。它不需要单独的服务器进程，并允许使用 SQL 查询语言的非标准变体来访问数据库。

### 设置 SQLite

在开始编写代码之前，我们需要安装 SQLite 库。这通常可以通过系统的包管理器完成。例如，在基于 Debian 的系统（如 Ubuntu）上，你可以使用以下命令：

bash:

```
sudo apt-get install libsqlite3-dev
```

### 建立连接

安装库后，我们可以开始编写 C 程序。第一步是包含必要的头文件并建立与 SQLite 数据库的连接：

C:

```
#include <stdio.h>
#include <sqlite3.h>

int main() {
    sqlite3 *db;
    char *err_msg = 0;

    int rc = sqlite3_open("test.db", &db);

    if (rc != SQLITE_OK) {
        fprintf(stderr, "Cannot open database: %s\n", sqlite3_errmsg(db));
        sqlite3_close(db);

        return 1;
    }

    // ... (execute queries and retrieve results)

    sqlite3_close(db);

    return 0;
}
```

在这段代码中，我们首先调用 `sqlite3_open` 来建立与 SQLite 数据库的连接。`sqlite3_open` 的参数是 SQLite 数据库的文件名（UTF-8）和指向 SQLite 数据库句柄的指针。

### 执行查询

建立连接后，我们可以使用 `sqlite3_exec` 函数执行 SQL 查询：

C:

```
char *sql = "CREATE TABLE Cars(Id INT, Name TEXT, Price INT);"
    "INSERT INTO Cars VALUES(1, 'Audi', 52642);"
    "INSERT INTO Cars VALUES(2, 'Mercedes', 57127);"
    "INSERT INTO Cars VALUES(3, 'Skoda', 9000);"
    "INSERT INTO Cars VALUES(4, 'Volvo', 29000);";

rc = sqlite3_exec(db, sql, 0, 0, &err_msg);

if (rc != SQLITE_OK ) {
    fprintf(stderr, "SQL error: %s\n", err_msg);
    sqlite3_free(err_msg);
    sqlite3_close(db);

    return 1;
}
```

在这段代码中，我们正在创建一个名为 "Cars" 的新表并向其中插入一些数据。如果查询因任何原因失败，我们会打印错误消息并关闭连接。

### 检索结果

执行 SELECT 查询后，我们可以使用回调函数检索结果：

C:

```
int callback(void *NotUsed, int argc, char **argv, char **azColName) {
   NotUsed = 0;

   for (int i = 0; i < argc; i++) {
      printf("%s = %s\n", azColName[i], argv[i] ? argv[i] : "NULL");
   }

   printf("\n");
   return 0;
}

char *sql = "SELECT * FROM Cars";

rc = sqlite3_exec(db, sql, callback, 0, &err_msg);

if (rc != SQLITE_OK ) {
   fprintf(stderr, "Failed to select data\n");
   fprintf(stderr, "SQL error: %s\n", err_msg);

   sqlite3_free(err_msg);
   sqlite3_close(db);

   return 1;
}
```

在这段代码中，我们正在执行一个 SELECT 查询以检索 "Cars" 表中的所有行。然后我们使用 SQL 查询和回调函数调用 `sqlite3_exec`。查询返回的每条记录都会调用回调函数。回调函数的参数是一个 void 指针、结果中的列数、表示行中字段的字符串数组以及表示列名的字符串数组。

### 关闭连接

最后，在完成数据库操作后，我们使用 `sqlite3_close` 函数关闭连接：

C:

```
sqlite3_close(db);
```

这是使用 C 语言和 SQLite 库连接 SQLite 数据库的基本概述。你还可以做更多事情，包括预处理语句、错误处理等。不过，这应该能为你在 C 程序中使用 SQLite 数据库提供一个良好的起点。请始终记住检查函数的返回值并处理可能发生的任何错误。

## 3.9.4 MongoDB 数据库

在本章中，我们将探讨如何使用 C 编程语言连接 MongoDB 数据库。MongoDB 是一个源代码可用的跨平台面向文档的数据库程序。作为 NoSQL 数据库程序，MongoDB 使用类似 JSON 的文档，带有可选的架构。

### 设置 MongoDB C 驱动程序

在开始编写代码之前，我们需要安装 MongoDB C 驱动程序。这通常可以通过系统的包管理器完成。例如，在基于 Debian 的系统（如 Ubuntu）上，你可以使用以下命令：

bash:

```
sudo apt-get install libmongoc-1.0-0
```

### 建立连接

安装库后，我们可以开始编写 C 程序。第一步是包含必要的头文件并建立与 MongoDB 服务器的连接：

C:

```
#include <bson/bson.h>
#include <mongoc/mongoc.h>
#include <stdio.h>

int main() {
    mongoc_client_t *client;
    mongoc_database_t *database;
    mongoc_collection_t *collection;
    bson_error_t error;
    bson_oid_t oid;
    bson_t *doc;

    mongoc_init ();

    client = mongoc_client_new ("mongodb://localhost:27017/?appname=connect-example");
    database = mongoc_client_get_database (client, "mydb");
    collection = mongoc_client_get_collection (client, "mydb", "mycoll");

    // ... (execute queries and retrieve results)

    bson_destroy (doc);
    mongoc_collection_destroy (collection);
    mongoc_database_destroy (database);
    mongoc_client_destroy (client);

    mongoc_cleanup ();

    return 0;
}
```

在这段代码中，我们首先调用 `mongoc_client_new` 来与 MongoDB 服务器建立连接。`mongoc_client_new` 的参数是一个表示 MongoDB URI 的字符串。

### 执行查询

建立连接后，我们可以使用 `mongoc_collection_insert_one` 函数执行 SQL 查询：

C:

```
doc = bson_new ();
bson_oid_init (&oid, NULL);
```

