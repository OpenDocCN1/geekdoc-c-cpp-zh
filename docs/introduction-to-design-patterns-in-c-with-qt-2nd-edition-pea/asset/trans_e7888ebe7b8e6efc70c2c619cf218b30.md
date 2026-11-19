

## EXAMPLE 18.4 src/libs/sqlmetadata/metadatatable.cpp

```
[ . . . ]

bool MetaDataTable::insert(const MetaDataValue &ft) {
    using namespace DbUtils;

    QSqlDatabase db = DbConnectionSettings::lastSaved();
    QSqlRecord record = db.record(m_tableName);
    if (record.isEmpty() && &createMetadataTable()) {
        qDebug() << " unable to create metadata: "
                 << db.lastError().text();
        return false;
    }

    m_insertQuery.bindValue(":artist", ft.artist());
    m_insertQuery.bindValue(":title", ft.trackTitle());
    m_insertQuery.bindValue(":album", ft.albumFile());
    m_insertQuery.bindValue(":track", ft.trackNumber());
    QTime t = ft.trackTime();
    int secs = QTime().secsTo(t);
    m_insertQuery.bindValue(":time", secs);
    m_insertQuery.bindValue(":genre", ft.genre());
    m_insertQuery.bindValue(":filename", ft.fileName());
    int pref = ft.preference().intValue();
    m_insertQuery.bindValue(":preference", pref);
    m_insertQuery.bindValue(":comment", ft.comment());

    bool retVal = m_insertQuery.exec();

    if (!retVal) {
        qDebug() << m_insertQuery.lastError().text()
                 << m_insertQuery.lastQuery();
        abort();
    }

    emit inserted(ft);
    return retVal;
}
```

由此可见，Qt SQL 并未提供一种可让你在不同数据库引擎之间“一次编写，到处运行”的方式。而且，尽管可以将列映射到属性，但你仍需编写对象-关系映射代码，并必须在不同服务器上进行测试。

### 18.2 查询与结果集

在示例 18.4 中，我们将行插入到 MetaData 表中。在此应用程序中，我们尝试将可能需要在 MetaData SQL 表上执行的所有 SQL 操作都封装在一个名为 MetaDataTable 的类中。示例 18.5 展示了一个以 QStringList 形式返回的简单查询。

```
EXAMPLE 18.5 src/libs/sqlmetadata/metadatatable.cpp

[ . . . ]

QStringList MetaDataTable::genres() const {
    QSqlList sl;
    QSqlDatabase db = DbConnectionSettings::lastSaved();
    QSqlQuery q("SELECT DISTINCT Genre from MetaData");
    if (!q.isActive()) {
        qDebug() << "Query Failed: " << q.lastQuery()
            << q.lastError().text();
    } else while (q.next()) {
        sl << q.value(0).toString();
    }
    return sl;
}
```

当我们想要返回一行数据时，在 API 中以何种方式呈现最为合适？
我倾向于返回带有 getter 和 setter 的对象，但究竟应该是堆上的 MetaDataObject 还是栈上的 MetaDataValue 尚有争议。如果你从这里返回指向堆对象的指针，就需要考虑之后由谁拥有并负责删除它们。示例 18.6 展示了另一种方法，即将 QObject 转换为其基础值类型并返回。

```
EXAMPLE 18.6 src/libs/sqlmetadata/metadatatable.cpp

[ . . . ]

MetaDataValue MetaDataTable::findRecord(QString fileName) {
    using namespace DbUtils;
    QFileInfo fi(fileName);
    MetaDataObject f;
    if (!fi.exists()) return f;
    QString abs = fi.absoluteFilePath();
    QSqlDatabase db = DbConnectionSettings::lastSaved();
    QString qs = QString("select * from %1 where FileName = \"%2\"")
        .arg(m_tableName).arg(escape(abs));
    QSqlQuery findQuery(qs);
    if (!findQuery.isActive()) {
        qDebug() << "Query Failed: " << findQuery.lastQuery()
                 << findQuery.lastError().text();
        return f;
    }

    if (!findQuery.first()) return f;
    QSqlRecord rec = findQuery.record();
    for (int i=rec.count() - 1; i >= 0; --i) {
        QSqlField field = rec.field(i);
        QString key = field.name();
        QVariant value = field.value();
        if (key == "Preference") {
            int v = value.toInt();
            Preference p(v);
            f.setPreference(p);
        } else if (key == "TrackTime") {
            QTime trackTime;
            trackTime = trackTime.addSecs(value.toInt());
            f.setTrackTime(trackTime);
        } else {
            f.setProperty(key, value);
        }
    }
    return f;
}
```

- 1 按值返回 QObject？别忘了，MetaDataValue 是这个特定 QObject 的基类。
- 2 QObject 中的属性映射到表中的列名/字段值！
- 3 SQLite 没有时间类型，因此必须将其存储为 int。
- 4 对其他列使用 QObject setProperty。
- 5 从即将销毁的本地栈 QObject 创建一个值类型。

在此示例中，我们创建一个栈上的 `MetaDataObject` 用于设置属性。然后我们 *按值* 返回它，因此会返回一个临时的 `MetaDataValue`。这说明派生对象可以隐式转换为基类类型。³

### 18.3 数据库模型

图 18.2 显示了用于连接到 `QTableView` 的具体模型类。

![](img/12fdd2321a174fc4308428425c32fe0d_578_0.png)

### 图 18.2 SQL 表模型

如果你想显示在调用示例 18.4 后创建的表，使用 `QSqlTableModel` 只需五行代码。

### EXAMPLE 18.7 src/libs/tests/testsqlmetadata/testsqlmetadata.cpp

```
[ ... ]

void TestSqlMetaData::showTable() {
    QSqlTableModel model;
    model.setTable("MetaData");
    model.select();
    QTableView *view = new QTableView;
    view->setModel(&model);
    view->setItemDelegate(new SimpleDelegate(view));
}
```

示例 18.7 中摘录的测试用例会扫描你选择的目录（由环境变量 TESTTRACKS 设置），并将找到的每个 mp3 文件的元数据添加到表模型中。它包含在我们 [dist] 目录的源代码 tarball 中。

### 18.4 复习问题

- 1. Qt 在所有平台上都包含哪种数据库？
- 2. 如何确定你的 Qt 版本支持哪些数据库？
- 3. QSqlDatabase 是对什么的抽象：文件、连接、用户还是表？
- 4. DDL 查询与常规查询有什么区别？
- 5. 为什么优先使用预处理查询而不是常规查询？
- 6. 类 QSqlDatabase 的更好名称是什么？
- 7. 如果数据库驱动程序的 hasFeature(QSqlDriver::PreparedQueries) 返回 false，可以使用预处理查询吗？
- 8. 非 DDL 查询可以修改表行吗？

## 第二部分

## C++ 语言参考

*本页故意留空*

## 类型与表达式

本章旨在深入理解 C++ 的强类型系统以及表达式的求值和转换方式。

此处我们正式定义一些一直在使用的术语。**运算符**是对操作数执行计算并返回结果的特殊函数。**操作数**是提供给运算符的参数。

运算符可以被视为普通函数，只不过你可以使用中缀运算符符号（例如，+、-、*、/ 等）来调用其中一些。因此，除了较长的函数调用语法（例如，str3 = operator+(str1, str2); ）之外，你还可以使用更易读的中缀语法（例如，str3 = str1 + str2; ）。

一个**表达式**可以由单个操作数、夹杂着运算符的多个操作数，或带有参数的函数组成。每个表达式都有一个类型和一个值。该值通过将运算符（和/或函数）的定义应用于操作数（和/或参数）来获得。

### 19.1 运算符

运算符按其主要用途可大致分为以下几类：

- 赋值运算符 =, +=, -=, *=, ...
- 算术运算符 +, -, *, /, %
- 关系运算符 <, <=, >, >=, ==, !=
- 逻辑运算符 &&, ||, !
- 位运算符 &, |, ^, ~, <<, >>
- 内存管理运算符 new, delete, sizeof
- 指针和访问运算符 *, &, ., ->, ->*, [ ], ()
- 作用域解析运算符 ::
- 杂项运算符 条件 (? :), 逗号 (,)

如表 19.1 所示，C++ 标准定义了某些关键字，它们充当部分运算符符号的别名。

| 运算符 | 别名 |
| :--- | :--- |
| && | and |
| & | bitand |
| &= | and_eq |
| || | or |
| | | bitor |
| |= | or_eq |
| ^ | xor |
| ^= | xor_eq |
| ! | not |
| != | not_eq |
| ~ | compl |

运算符对内置类型具有预定义的含义，但并非所有运算符都为所有内置类型定义。

