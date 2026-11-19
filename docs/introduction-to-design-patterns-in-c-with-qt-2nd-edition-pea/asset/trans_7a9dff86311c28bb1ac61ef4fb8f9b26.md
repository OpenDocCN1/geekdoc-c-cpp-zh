

- 3. 在什么情况下可以使用 `QTimer` 代替 `QThread`？为什么要这样做？
- 4. 函数是线程安全（thread safe）是什么意思？
- 5. 哪个类可以在非 GUI 线程中使用？`QImage` 还是 `QPixmap`？
- 6. 函数是可重入（reentrant）是什么意思？
- 7. 如何让非 GUI 线程进入事件循环？
- 8. 在不使用额外线程的情况下，如何在执行长时间运行的循环时保持 GUI 响应？

## Database Programming

本章介绍 Qt SQL 类的功能，以 SQLite 作为示例后端。

> **学习结构化查询语言（SQL）？**
>
> 不要费心去读任何声称是“标准” SQL 的书来学习 SQL。最好的参考手册是你所选数据库服务器软件的参考指南，因为每个服务器支持略有不同的语法和数据类型。幸运的是，除了创建表和其他 DDL 查询之外，QSql 应用程序编程接口（API）使 SQL 值与 `qvariant` 之间的映射变得相当容易。当你使用过不止一个数据库时，你应该要么寻找一个抽象层（取决于编写得有多好，它可能最终成为一个阻碍层），要么为最小公约数（SQLite）编写 SQL。

Qt 提供一个与 JDBC 类似的平台中立数据库接口。它为每个可以连接的特定数据库需要一个 **驱动程序**。要针对特定数据库构建驱动程序，必须提供该数据库及其库的开发头文件。你可以使用 Qt 连接到多种不同的 SQL 数据库，包括 Oracle、PostgreSQL 和 Sybase SQL。在接下来的示例中，我们已在 Linux 上使用 MySQL 和 SQLite 测试了我们的代码。

[1] Java 数据库连接 API

如果你使用 Qt SQL 开发新东西，我们建议使用 SQLite 语法，因为它

- 1. 是开源的
- 2. 随 Qt 一起提供
- 3. 不需要从源代码构建 Qt、构建插件或设置独立服务器
- 4. 将每个数据库映射到磁盘上的单个文件
- 5. 支持大多数其他系统上可用的 SQL 子集

SQLite 是一个进程内、零配置的数据库库。它不作为独立服务器运行。为了并发性、可靠性、更高性能、更快的启动/关闭以及更小的内存需求，建议你改为连接到外部数据库进程，例如 MySQL。但 SQLite 可能足以用于简单的实验和学习 SQL。

## 其他驱动程序怎么样？

![](img/12fdd2321a174fc4308428425c32fe0d_570_0.png)

有关更多信息，请参阅 Qt SQL 驱动程序² 文档页面。

## 已支持哪些驱动程序？

![](img/12fdd2321a174fc4308428425c32fe0d_570_1.png)

要了解当前 Qt 版本可用哪些驱动程序：

- 1. 运行 $QTDIR/demos/sqlbrowser，你可以在初始连接设置对话框的组合框中看到驱动程序列表，如图 18.1 所示。
- 2. 从代码中调用 QSqlDatabase::drivers()。

![](img/12fdd2321a174fc4308428425c32fe0d_571_0.png)

## 图 18.1 Sql Browser 连接设置对话框

> **提示**
>
> 如果你希望完全与 SQL 隔离并直接将对象映射到持久存储，你可能会对 Code Synthesis ODB 感兴趣，它是一个支持 Qt 类型的开源对象关系映射层。

## 18.1 QSqlDatabase：从 Qt 连接到 SQL

QSqlDatabase 这个类名有些误导。它不表示磁盘上的数据库，而是表示与数据库的连接。这个类更好的名称将是 `QSqlConnection`。

最初连接到数据库服务器需要以下信息：驱动程序类型、主机名、用户名、密码和数据库名称，如示例 18.1 所示。对于 SQLite，你只需要一个文件名，它被传递给 `QSqlDatabase::setDatabaseName()`。

连接（即 `QSqlDatabase` 的实例）最初通过静态 `QSqlDatabase::addDatabase()` 创建。该实例可以给定一个可选的连接名称，并可以稍后使用该名称再次检索。默认连接可以使用 `QSqlDatabase::database()` 方法重复使用。

3 http://www.codesynthesis.com/products/odb/

### 示例 18.1 src/sql/testprepare/testprepare.cpp

```
[ . . . ]

void testPrepare::testPrepare() {
    QSqlDatabase db = QSqlDatabase::addDatabase("QMYSQL");
    db.setHostName("localhost");
    db.setUserName("amarok");
    db.setPassword("amarok");
    db.setDatabaseName("amarok");
    QVERIFY(db.open());
}
```

### 数据定义语言（DDL）语句：定义表

每个数据库都有一组 **表**。更改表定义的查询语句称为 DDL 语句。表非常像 `struct` 数组，其中每个数据成员对应一个列，每个对象大致对应表中的一行或 **记录**。要定义表，我们必须描述记录的样子。这意味着描述每个列，列也可以被视为字段、属性或数据成员。示例 18.2 在 SQL 中定义了一个名为 `MetaData` 的表。

### 示例 18.2 src/libs/sqldmetadata/metadatatable.cpp

```
[ . . . ]

bool MetaDataTable::createMetaDataTable() {
    QSqlDatabase db = DbConnectionSettings::lastSaved();
    if (m_driver == "QMYSQL") {
        m_createTableSql = QSqlString("CREATE TABLE if not exists %1 ("
            "TrackTitle text, Artist text, "
            "AlbumTitle text, TrackTime integer, TrackNumber integer, "
            "Genre varchar(30), Preference integer, Comment text, "
            "FileName varchar(255) PRIMARY KEY, INDEX(Genre) ) "
            "DEFAULT CHARSET utf8").arg(m_tableName);
    } else m_createTableSql = QSqlString("CREATE TABLE IF NOT EXISTS %1 ("
        "TrackTitle text, Artist text, AlbumTitle text, "
        "TrackTime integer, TrackNumber integer, Genre varchar(30), "
        "Preference integer, Comment text, FileName varchar(255) "
        "PRIMARY KEY)").arg(m_tableName);
    QSqlQuery q(m_createTableSql(db));
    if (!q.isActive()) {
        qDebug() << "Create Table Fail: " << q.lastError().text()
            << q.lastQuery();
    }
    return false;
}
db.commit();
return true;
}
```

1 在 SQLite3 上进行了测试。

我们根据使用的 QSqlDriver 有不同的 SQL 创建字符串。
我们想要支持的每个额外数据库都必须单独测试，因为 SQL 语法可能因服务器而异。例如，我们最初在 MySQL 中使用 time 作为 TrackTime 列的类型，但我们将其更改为 integer^4，以便可以同时对两个数据库使用相同的架构。

打开数据库连接后，我们使用一个名为 QSqlQuery 的强大类，它具有名为 exec() 的成员函数。

### 18.1.2 预处理语句：插入行

使用 QSqlQuery，有两种方法来执行 SQL 语句：

- 1. QSqlQuery.exec(QString)
- 2. QSqlQuery.prepare(QSqlString)

exec(QString) 速度较慢，因为它要求服务器解析每个 SQL 语句。
**预处理语句**更安全，因为你不需要转义字符串。它们也更快，尤其是在使用不同参数值反复执行相同的 SQL 语句时。SQL 驱动程序只需要解析查询字符串一次。

示例 18.3 展示了使用预处理语句插入或更新行。我们在这里使用命名参数，但也可以使用 addBindValue 和形式为 :1、:2 等的位置参数。MySQL 中可插入或更新一行的单个操作的 SQL 语法与 SQLite 略有不同，因此我们又有两个不同的插入字符串。

4 请注意与 C++ 类型名称的差异。

### 示例 18.3 src/libs/sqlmetadata/metadatatable.cpp

```
[ . . . ]

MetaDataTable::MetaDataTable(QObject* parent)
    : QObject(parent), m_tableName("MetaData") {
    setObjectName(m_tableName);
    m_mdl = Abstract::MetaDataLoader::instance();
    m_driver = DbConnectionSettings::lastSaved().driverName();
    Q_ASSERT(createMetaDataTable());
}

QString preparedQuery = "INSERT into MetaData"
    " (Artist, TrackTitle, AlbumTitle, TrackNumber, TrackTime, "
    "Preference, FileName, Comment) VALUES (:artist, :title, :album, "
    ":track, :time, :genre, :filename, :comment) "
    "ON DUPLICATE KEY UPDATE Preference=VALUES(Preference), "
    "Genre=VALUES(Genre), AlbumTitle=VALUES(AlbumTitle), "
    "TrackTitle=VALUES(TrackTitle), TrackNumber=VALUES(TrackNumber), "
    "Artist=VALUES(Artist), COMMENT=VALUES(Comment);";
if (m_driver == "QSQLITE") {
    preparedQuery = "INSERT or REPLACE into MetaData"
        " (Artist, TrackTitle, AlbumTitle, TrackNumber, TrackTime, "
        "Genre, Preference, FileName, Comment)"
        " VALUES (:artist, :title, :album, :track, :time, :genre, "
        ":preference, :filename, :comment);";
}

bool prepSuccess = m_insertQuery.prepare(preparedQuery);
if (!prepSuccess) {
    qDebug() << "Prepare fail: " << m_insertQuery.lastError().text()
             << m_insertQuery.lastQuery();
    abort();
}
}
```

1 在 MySQL5 上进行了测试。

在某些情况下，Qt SQL 驱动程序可能不支持服务器端预处理查询，但使用 Qt SQL 时，你仍然可以使用预处理查询进行客户端字符转义，这是插入数据或处理用户提供数据的最安全方式。预处理语句可以保护你免受 SQL 注入攻击和其他可能的解析错误，并且应该比每次执行时都需要解析的常规查询更快。

示例 18.4 展示了预处理语句的使用。首先，我们为每个列在查询上调用 bindValue()，然后调用 exec()。

