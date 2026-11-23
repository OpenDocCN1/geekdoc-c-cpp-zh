

注意 局部函数在第 13 章“使用 C# 进行函数式编程”中有说明。

当你调用 SqlCommand 对象的 ExecuteReader 方法时，将返回一个 SqlDataReader。请注意，SqlDataReader 在使用后需要被释放。还要注意，此次 SqlConnection 对象在方法结束时未被显式释放。将参数 CommandBehavior.CloseConnection 传递给 ExecuteReader 方法，会在关闭读取器时自动关闭连接。如果你未提供此设置，仍然需要关闭连接。

从数据读取器读取记录时，Read 方法在 while 循环中被调用。第一次调用 Read 方法会将光标移动到返回的第一条记录。再次调用 Read 时，光标将定位到下一条记录——如果有记录可用。如果下一位置没有可用资源，Read 方法将返回 false。在访问列值时，会调用不同的 GetXXX 方法，例如 GetInt32、GetString 和 GetDateTime。这些方法是强类型的，因为它们返回所需的特定类型，例如 int、string 和 DateTime。传递给这些方法的索引对应于 SQL SELECT 语句返回的列，因此即使数据库结构发生变化，索引也保持不变。使用强类型的 GetXXX 方法时，需要注意数据库返回 null 的值；在这种情况下，如果返回值类型，GetXXX 方法会抛出异常。在检索到的数据中，ReleaseDate 可以为 null。为了避免这种情况发生异常，C# 条件语句 ?: 用于配合 SqlDataReader.IsDBNull 方法检查值是否为 null。在这种情况下，null 被赋给可空 DateTime。只有当值不为 null 时，才通过 GetDateTime 方法访问 DateTime（代码文件 CommandSamples/Program.cs）：

```csharp
public static void ExecuteReader(string title)
{
    //...
    var connection = new SqlConnection(GetConnectionString());
    var command = new SqlCommand(GetBookQuery(), connection);
    var parameter = new SqlParameter("Title", SqlDbType.NVarChar, 50)
    {
        Value = title
    };
    command.Parameters.Add(parameter);
    connection.Open();
    using (SqlDataReader reader =
        command.ExecuteReader(CommandBehavior.CloseConnection))
    {
        while (reader.Read())
        {
            int id = reader.GetInt32(0);
            string bookTitle = reader.GetString(1);
            string publisher = reader.GetString(2);
            DateTime? releaseDate = reader.IsDBNull(3) ? (DateTime?)null : reader.GetDateTime(3);
            DateTime fromTime = reader.GetDateTime(4);
            Console.WriteLine($"{id}.{bookTitle,-40} {publisher,-15} " +
                $"{releaseDate:d}");
        }
    }
}
```

当你运行应用程序并将标题 Professional C# 传递给 ExecuteReader 方法时，你将看到以下输出：

| 编号 | 标题 | 出版社 | 发布日期 |
|---|---|---|---|
| 1015. | Professional C# 7 and .NET Core 2.0 | Wrox Press | 4/2/2018 |
| 1. | Professional C# 6 and .NET Core 1.0 | Wrox Press | 4/11/2016 |
| 11. | Professional C# 5.0 and .NET 4.5.1 | Wrox Press | 2/9/2014 |
| 12. | Professional C# 2012 and .NET 4.5 | Wrox Press | 10/18/2012 |
| 9. | Professional C# 4 and .NET 4 | Wrox Press | 3/8/2010 |
| 8. | Professional C# 2008 | Wrox Press | 5/24/2008 |
| 18. | Professional C# 2005 with .NET 3.0 | Wrox Press | 6/12/2007 |
| 12. | Professional C# 2005 | Wrox Press | 11/7/2005 |
| 6. | Professional C# 3rd Edition | Wrox Press | 12/1/2006 |
| 10. | Professional C# 2nd Edition | Wrox Press | 6/26/2002 |
| 1010. | Professional C# Web Services | Wrox Press | 12/1/2001 |
| 102. | Professional C# (Beta 2 Edition) | Wrox Press | 6/1/2001 |

使用 SqlDataReader 时，除了使用类型化的 GetXXX 方法外，还可以使用返回对象的非类型化索引器。使用此方式时，需要将其转换为相应的类型：

```csharp
int id = (int)reader[0];
string bookTitle = (string)reader[1];
DateTime? releaseDate = (DateTime?)reader[3];
```

SqlDataReader 的索引器还允许使用字符串而不是 int 来传递列名。这是这些不同选项中最慢的方法，但可能满足你的需求。与进行服务调用所花费的时间相比，访问索引器所需的额外时间可以忽略不计：

```csharp
int id = (int)reader["id"];
string bookTitle = (string)reader["Title"];
string publisher = (string)reader["Publisher"];
DateTime? releaseDate = (DateTime?)reader["ReleaseDate"];
```

## 调用存储过程

使用命令对象调用存储过程，只需定义存储过程的名称，为过程的每个参数添加定义，然后使用上一节介绍的方法之一执行命令即可。

以下示例调用存储过程 GetBooksByPublisher 以获取某个出版商的所有图书。该存储过程接收一个参数以返回请求图书的记录：

```sql
CREATE PROCEDURE [ProcSharp].[GetBooksByPublisher]
@publisher nvarchar(50)
As
SELECT [id], [Title], [Publisher], [ReleaseDate] FROM [ProcSharp].[Books]
WHERE [Publisher] = @publisher ORDER BY [ReleaseDate]
```

要调用存储过程，将 SqlCommand 对象的 CommandText 设置为存储过程的名称，并将 CommandType 设置为 CommandType.StoredProcedure。除此之外，命令的调用方式与你之前看到的类似。参数是使用 SqlCommand 对象的 CreateParameter 方法创建的，但你也可以使用其他方法来创建之前使用的参数。对于参数，将填充 SqlDbType、ParameterName 和 Value 属性。由于存储过程返回记录，因此通过调用 ExecuteReader 方法来调用它（代码文件 Commands/Samples/Program.cs）：

```csharp
private static void StoredProcedure(string publisher)
{
    using (var connection = new SqlConnection(GetConnectionString()))
    {
        SqlCommand command = connection.CreateCommand();
        command.CommandText = "[ProcSharp].[GetBooksByPublisher]";
        command.CommandType = CommandType.StoredProcedure;
        SqlParameter p1 = command.CreateParameter();
        p1.SqlDbType = SqlDbType.NVarChar;
        p1.ParameterName = "@Publisher";
        p1.Value = publisher;
        command.Parameters.Add(p1);
        connection.Open();
        using (SqlDataReader reader = command.ExecuteReader())
        {
            while (reader.Read())
            {
                int recursionLevel = (int)reader["lvl"];
                string title = (string)reader["Title"];
                string pub = (string)reader["Publisher"];
                DateTime releaseDate = (DateTime)reader["ReleaseDate"];
                Console.WriteLine("{0} - {1} ({2:d})", title, pub, releaseDate);
            }
        }
    }
}
```

当你运行应用程序并将出版商 Wrox Press 传递时，你将得到如下所示的结果：

Professional C# (Beta 2 Edition) - Wrox Press; 6/1/2001
Beginning C# - Wrox Press; 9/15/2001
Professional C# Web Services - Wrox Press; 12/1/2001
Professional C# 2nd Edition - Wrox Press; 3/28/2002
Beginning Visual C# - Wrox Press; 8/20/2002
Professional ADO.NET 2 with SQL Server 2005 - Wrox Press; 10/1/2002
ASP to ASP.NET Migration Handbook - Wrox Press; 2/1/2003
Professional C# 3rd Edition - Wrox Press; 6/2/2004
Professional C# 2005 - Wrox Press; 11/7/2005
Beginning Visual C# 2005 - Wrox Press; 11/1/2005
Professional C# 2008 with .NET 3.5 - Wrox Press; 6/12/2007
Beginning Visual C# 2008 - Wrox Press; 5/5/2008
Professional C# 2008 - Wrox Press; 5/24/2008
Professional C# 4 and .NET 4 - Wrox Press; 3/8/2010
Beginning Visual C# 2010 - Wrox Press; 4/1/2010
Real World .NET, C#, and Silverlight - Wrox Press; 11/22/2011
Professional C# 2012 and .NET 4.5 - Wrox Press; 10/18/2012
Beginning Visual C# 2012 Programming - Wrox Press; 12/4/2012
Professional C# 5.0 and .NET 4.5.1 - Wrox Press; 2/9/2014
Professional C# 6 and .NET Core 1.0 - Wrox Press; 4/21/2016
Professional C# 7 and .NET Core 2.0 - Wrox Press; 4/12/2018

根据存储过程的返回值，你需要使用 ExecuteReader、ExecuteScalar 或 ExecuteNonQuery 来调用存储过程。

对于包含输出参数的存储过程，你需要指定 SqlParameter 的 Direction 属性。默认情况下，方向为 ParameterDirection.Input：

```csharp
var pOut = new SqlParameter();
pOut.Direction = ParameterDirection.Output;
```

## 异步数据访问

访问数据库可能需要一些时间。在这里，你不应该阻塞用户界面。ADO.NET 类除了提供同步方法外，还提供异步方法，从而提供基于任务的异步编程。以下代码片段与之前使用 SqlDataReader 的示例类似，但它使用了异步方法调用。连接通过 SqlConnection.OpenAsync 打开，读取器由方法 SqlCommand.ExecuteReaderAsync 返回，记录通过 SqlDataReader.ReadAsync 检索。使用所有这些方法，调用线程不会被阻塞，而是可以在获取结果之前执行其他工作（代码文件 AsyncSamples/Program.cs）：

```csharp
public static async Task Main()
{
    await ReadAsync("Wrox Press");
}
```

