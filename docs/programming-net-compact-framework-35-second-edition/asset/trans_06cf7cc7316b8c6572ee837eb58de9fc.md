
非常重要。历史上，数据库引擎始终提供了一种查询数据库架构信息的方法，例如表名、列名和数据类型，以及主键和外键的名称及其包含的列。

各数据库引擎的实现方式各不相同，主要是因为它们存储这些信息的内部机制因引擎而异。为了提高跨引擎兼容性，ANSI 标准委员会引入了一种用于查询架构信息的标准语法，即 INFORMATION_SCHEMA 视图。例如，使用此语法，你可以通过提交以下查询来获取数据库中的表名列表：

```
SELECT TABLE_NAME
FROM Information_Schema.TABLES
WHERE TABLE_TYPE = 'TABLE'
```

SQL Server CE 的架构查询功能与 SQL Server 及 ANSI 标准有显著差异。这是为了保持 SQL Server CE 较小的占用空间所必需的。许多与约束相关的 ANSI 标准表已被移除，并由一个更适合单用户数据库的单一表取代：MSysConstraints 表。例如，以下 ANSI 标准查询在提交到 SQL Server 时可获取外键信息；但在提交到 SQL Server CE 时会产生语法错误：

```
---***
---*** SQL Server version
---***
SELECT C.CONSTRAINT_NAME
    , PK.TABLE_NAME
    , PK.COLUMN_NAME
    , FK.TABLE_NAME
    , FK.COLUMN_NAME
FROM Information_Schema.REFERENTIAL_CONSTRAINTS C
JOIN Information_Schema.CONSTRAINT_COLUMN_USAGE PK
    ON PK.CONSTRAINT_NAME = C.UNIQUE_CONSTRAINT_NAME
JOIN Information_Schema.CONSTRAINT_COLUMN_USAGE FK
    ON FK.CONSTRAINT_NAME = C.CONSTRAINT_NAME
```

相反，必须在 SQL Server CE 中使用以下查询来获取外键信息：

```
---***
---*** SQL Server CE version
...***
SELECT C.CONSTRAINT_NAME
       , C.REFERENCED_TABLE_NAME
       , C.REFERENCED_COLUMN_NAME
       , C.TABLE_NAME
       , C.CONSTRAINT_COLUMN_NAME
FROM MSysConstraints C
WHERE C.CONSTRAINT_TYPE = 1
```

在 SQL Server CE 的世界中，架构查询是非常有用的工具。如第 8 章中所述，你的 SQL Server CE 数据库中的数据可能已从连接的数据库（例如 SQL Server）导入。在接收数据后，你可能需要确定架构信息。此外，当你将数据从 SQL Server CE 数据库移动到数据集时，你可能希望将数据库架构（例如约束和关系）复制到数据集中。

作为查询架构信息的示例，本书网站上 UtilData 项目中的 UtilData 类具有一个名为 BuildDataSet 的共享方法，它执行以下操作：

- 创建一个数据集
- 查找指定 SQL Server CE 数据库中的所有表
- 将其上传到数据集
- 查找指定 SQL Server CE 数据库中的所有约束
- 在数据集中创建相应的关系和约束
- 返回数据集

清单 6.10 展示了代码。

```
LISTING 6.10: Building a Data Set from a Database

public static DataSet BuildDataSet( string strDB )
{
    DataSet dsetWork;

    if ( ! File.Exists(strDB) ) { return(null ); }

    string strConn = "Data Source=" + strDB;
    SqlCeConnection connDB;
    connDB = new SqlCeConnection(strConn);
    connDB.Open();

    dsetWork = new DataSet("ourProduceCo");
```

```
SqlCeDataReader drdrTableNames;
drdrTableNames = GetTableNames(connDB);
while ( drdrTableNames.Read() )
{
    LoadTable(dsetWork,
            connDB,
            drdrTableNames.GetString(0));
}
drdrTableNames.Close();

LoadRelationships(dsetWork, connDB);

connDB.Close();

return dsetWork;
}
```

```
//**********************************************************************//
//                                                                     //
//  GENERIC ROUTINES                                                   //
//                                                                     //
```

```
public static SqlCeDataReader GetTableNames
    ( SqlCeConnection connDB )
{
    SqlCeCommand cmdDB =
        new SqlCeCommand(strGetTableNames, connDB);

    return cmdDB.ExecuteReader();
}
```

```
public static void LoadTable (DataSet dsetDB,
                              SqlCeConnection connDB,
                              string strTable)
{
    SqlCeCommand cmdDB =
        new SqlCeCommand(strGetTableRows + strTable, connDB);
    SqlCeDataAdapter daptProducts =
        new SqlCeDataAdapter(cmdDB);
    daptProducts.Fill(dsetDB, strTable);
}
```

```
public static SqlCeDataReader GetRelationships
    ( SqlCeConnection connDB )
{
    SqlCeCommand cmdDB =
        new SqlCeCommand(strGetRelationships, connDB);
    return cmdDB.ExecuteReader();
}
```

```
}
public static void LoadRelationships(
    DataSet dsetDB,
    SqlCeConnection connDB)
{
    // Retrieve foreign key information from the
    // database. For each foreign key, create a
    // relationship in the data set.

    // Create the GetRelationships command object.
    SqlCeCommand cmdDB =
        new SqlCeCommand(strGetRelationships, connDB);

    // Execute GetRelationships.
    SqlCeDataReader drdrRelationships;
    drdrRelationships = cmdDB.ExecuteReader();
    string strRelation;
    DataColumn dcolParent, dcolChild;

    while ( drdrRelationships.Read() )
    {
        // For each foreign key in the database
        // Extract and convert name, parent, child info.
        strRelation =
            drdrRelationships.GetString(0);
        dcolParent =
            dsetDB.Tables[drdrRelationships.GetString(1)]
            .Columns[drdrRelationships.GetString(2)];
        dcolChild =
            dsetDB.Tables[drdrRelationships.GetString(3)]
            .Columns[drdrRelationships.GetString(4)];

        // Add the relation to the data set.
        dsetDB.Relations.Add(
            strRelation, dcolParent, dcolChild);
    }
    drdrRelationships.Close();

    // Make each relationship a nested relationship.
    foreach( DataRelation drelForXML in dsetDB.Relations )
    {
        drelForXML.Nested = true;
    }
}
```

SqlServerCe 命名空间包含用于访问 Microsoft SQL Server CE 数据库的类。你需要一个连接和一个命令对象，以及 SqlCeDataReader 或 SqlCeDataAdapter 对象之一。数据读取器允许你一次只向应用程序检索一行，且仅限向前。数据集是一个驻留在内存中的数据库，允许以编程方式访问来自 SQL Server CE 数据库和其他来源的数据。它提供数据绑定和自动更新。有趣的是，所有这些观点对 Microsoft SQL Server 和 Microsoft SQL Server CE 都同样适用。但为其中一个编程与为另一个编程并不完全相同，正如我们即将看到的那样。

## 6.4 Microsoft SQL Server

如前所述，移动设备上有多种数据库可供选择，而台式机和服务器上则有更多种类的数据库。其中，Microsoft SQL Server 在设计时即内置对 .NET Compact Framework 应用程序的支持——它提供 SQL Server 数据库与 SQL Server CE 数据库之间的数据同步（这是第 8 章的主题）。.NET Compact Framework 还通过在 Windows CE 设备上运行的提供程序特定类，为应用程序提供对 SQL Server 数据库的访问。正如 .NET Compact Framework 中有用于访问 SQL Server CE 的 SqlCeConnection、SqlCeCommand 等类一样，也有用于访问 SQL Server 的 SqlConnection、SqlCommand 等类可供使用。

Microsoft SQL Server 提供程序特定的 ADO.NET 类位于 System.Data.SqlClient 命名空间中。由于提供程序特定类遵循通用规范，因此从应用程序访问 SQL Server 与访问 SQL Server CE 类似：你打开连接、提交命令、使用数据读取器处理返回的行，并使用数据适配器在数据集与数据之间传输数据。访问 SQL Server 时，ConnectionString 和 CommandText 属性中的文本可能更复杂，但这些类的属性和方法大多相同。

本章前面我们介绍了 SQL Server CE。我们无意为 SQL Server 提供同样详细的内容。SQL Server 是一个复杂得多的产品，它不在设备上运行，并且已在无数书籍和其他来源中进行过介绍。相反，
