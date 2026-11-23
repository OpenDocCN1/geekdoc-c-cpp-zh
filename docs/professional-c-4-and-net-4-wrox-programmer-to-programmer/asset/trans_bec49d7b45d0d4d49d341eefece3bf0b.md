

如果在添加 x:Uid 特性后更改了 XAML 文件，可以使用 /t:checkUid 选项验证 x:Uid 特性的正确性。

现在可以编译项目以创建包含 x:Uid 特性的 BAML 代码，并使用工具提取此信息。

## 用于本地化的 LocBaml 工具

编译项目会创建包含 BAML 代码的卫星程序集。从此卫星程序集中，可以使用 System.Windows.Markup.Localizer 命名空间中的类提取需要本地化的内容。使用 Windows SDK 时，您会找到示例程序 LocBaml。该程序可用于从 BAML 提取本地化内容。您需要将可执行文件、带有默认内容的卫星程序集和 LocBaml.exe 复制到同一目录，并启动示例程序以生成包含本地化内容的 .csv 文件：

```
LocBaml /parse WPF:ApplicationUsingXAML:dictionaries.resources.dll /out: trans.csv
```

> 要在使用 .NET 4 生成的 WPF 应用程序中使用 LocBaml，该工具也必须使用 .NET 4 或更高版本生成。如果您有一个使用 .NET 2.0 生成的旧版 LocBaml 工具，则它无法加载 .NET 4 程序集。Windows SDK 包含该工具的源代码，因此您可以使用最新版本的 .NET 重新生成它。

您可以使用 Microsoft Excel 打开 .csv 文件并翻译其内容。以下是从 .csv 文件中提取的片段，列出了按钮的内容和资源字典中的消息：

```
WPFandXAMLResources.g_en-US.resources:localizationStrings.baml,
system:String_I:System:String:Content,None,True,True, English Message
WPFandXAMLResources.g_en-US.resources:window1.baml,
button1:System.Windows.Controls.ContentControl.Content,Button,True,True, ,
English Button
```

此文件包含以下字段：

- BAML 的名称
- 资源的标识符
- 资源的类别，用于指示内容的类型
- 一个布尔值，指示资源是否可用于翻译（可读）
- 一个布尔值，指示资源是否可修改以用于翻译（可修改）
- 本地化注释
- 资源的值

资源本地化后，您可以为新语言创建新目录（例如，de 表示德语）。目录结构遵循本章前面使用卫星程序集所示的相同约定。使用 LocBaml 工具，您可以创建包含翻译内容的卫星程序集：

```
LocBaml /generate WPFandXAMLResources.resources.dll /trans:de.csv /out: /de /cul:de-DE
```

现在，与 Windows Forms 应用程序中所示的设置线程区域性和查找卫星程序集的相同规则也适用于此。

如您所见，使用 XAML 字典进行本地化相当麻烦。这是缺点之一。幸运的是，不需要每天都这样做。有哪些优点？

- 可以将 XAML 文件中的本地化过程推迟到应用程序完成后再进行。不需要特殊标记或资源映射语法。本地化过程可以与开发过程分离。
- 在运行时，使用 XAML 资源字典非常高效。
- 可以使用 CSV 编辑器轻松进行本地化。

缺点如下：

- LocBaml 是 SDK 示例中包含的不受支持的工具。
- 本地化是一次性过程。很难对本地化进行更改。

## 自定义资源读取器

使用 .NET Framework 4 中包含的资源读取器，可以从资源文件和卫星程序集读取资源。如果要将资源放入其他存储（例如数据库）中，可以使用自定义资源读取器读取这些资源。

要使用自定义资源读取器，还需要创建自定义资源集和自定义资源管理器。不过，这并非困难的任务，因为可以从现有类派生自定义类。

对于示例应用程序，需要创建一个简单的数据库，其中只有一个表用于存储消息，并且每个受支持的语言都有一列。下表列出了列及其对应的值。

| 键 | 默认值 | DE | ES | FR | IT |
|---|---|---|---|---|---|
| Welcome | 欢迎 | Willkommen | Bienvenido | Bienvenue | Benvenuto |
| GoodMorning | 早上好 | Guten Morgen | Buenos días | Bonjour | Buona mattina |
| GoodEvening | 晚上好 | Guten Abend | Buenos noches | Bonsoir | Buona sera |
| ThankYou | 谢谢 | Danke | Gracias | Merci | Grazie |
| Goodbye | 再见 | Auf Wiedersehen | Adiós | Au revoir | Arrivederci |

对于自定义资源读取器，您需要创建一个包含三个类的组件库。这三个类分别是 DatabaseResourceReader、DatabaseResourceSet 和 DatabaseResourceManager。

### 创建 DatabaseResourceReader

使用 DatabaseResourceReader 类，定义两个字段：访问数据库所需的连接字符串以及读取器应返回的语言。这些字段在该类的构造函数中初始化。language 字段设置为传递给构造函数的 CultureInfo 对象所指定的区域性名称：

```
public class DatabaseResourceReader: IResourceReader
{
    private string connectionString;
    private string language;

    public DatabaseResourceReader(string connectionString,
        CultureInfo culture)
    {
        this.connectionString = connectionString;
        this.language = culture.Name;
    }
}
```

资源读取器必须实现 IResourceReader 接口。该接口定义了 Close() 和 GetEnumerator() 方法，用于返回 IDictionaryEnumerator，该枚举器返回资源的键和值。在 GetEnumerator() 的实现中，创建一个 Hashtable，用于存储特定语言的所有键和值。接下来，可以使用 System.Data.SqlClient 命名空间中的 SqlConnection 类访问 SQL Server 数据库。Connection.CreateCommand() 创建一个 SqlCommand() 对象，用于指定访问数据库中数据的 SQL SELECT 语句。如果 language 设置为 de，则 SELECT 语句为 SELECT [key], [de] FROM Messages。然后使用 SqlDataReader 对象从数据库读取所有值并将其放入 Hashtable 中。最后，返回 Hashtable 的枚举器。

> 有关使用 ADO.NET 访问数据的详细信息，请参见第 30 章“核心 ADO.NET”。

```
public System.Collections.IDictionaryEnumerator GetEnumerator()
{
    Dictionary<string, string> dict = new Dictionary<string, string>();

    SqlConnection connection = new SqlConnection(connectionString);
    SqlCommand command = connection.CreateCommand();
    if (String.IsNullOrEmpty(language))
        language = "Default";

    command.CommandText = "SELECT [key], [" + language + "] " +
        "FROM Messages";

    try
    {
        connection.Open();

        SqlDataReader reader = command.ExecuteReader();
        while (reader.Read())
        {
            if (reader.GetValue(0) != System.DBNull.Value)
            {
                dict.Add(reader.GetString(0).Trim(), reader.GetString(1));
            }
        }

        reader.Close();
    }
    catch (SqlException ex)
    {
        if (ex.Number != 207) // ignore missing columns in the database
            throw; // rethrow all other exceptions
    }
    finally
    {
        connection.Close();
    }
    return dict.GetEnumerator();
}

public void Close()
{
}
```

由于 IResourceReader 接口派生自 IEnumerable 和 IDisposable，因此还必须实现返回 IEnumerator 接口的 GetEnumerator() 方法和 Dispose() 方法：

```
public IEnumerator GetEnumerator()
{
    return this.GetEnumerator();
}

void IDisposable.Dispose()
{
}
```

### 创建 DatabaseResourceSet

DatabaseResourceSet 类可以使用基类 ResourceSet 的几乎所有实现。您只需要一个不同的构造函数，使用自定义资源读取器 DatabaseResourceReader 初始化基类。ResourceSet 的构造函数允许传递实现 IResourceReader 的对象；DatabaseResourceReader 满足此要求：

```
public class DatabaseResourceSet : ResourceSet
{
    internal DatabaseResourceSet(string connectionString, CultureInfo culture)
        : base(new DatabaseResourceReader(connectionString, culture))
    {
    }

    public override Type GetDefaultReader()
    {
        return typeof(DatabaseResourceReader);
    }
}
```

代码片段 DatabaseResourceReader/DatabaseResourceSet.cs

### 创建 DatabaseResourceManager

您需要创建的第三个类是自定义资源管理器。DatabaseResourceManager 派生自 ResourceManager 类，您只需实现一个新构造函数并重写 InternalGetResourceSet() 方法。

在构造函数中，创建一个新的 Dictionary<string, DatabaseResourceSet> 来存储所有查询的资源集，并将其设置为基类定义的 ResourceSets 字段：

```
public class DatabaseResourceManager : ResourceManager
{
    private string connectionString;
    private Dictionary<string, DatabaseResourceSet> resourceSets;

    public DatabaseResourceManager(string connectionString)
    {
        this.connectionString = connectionString;
        resourceSets = new Dictionary<string, DatabaseResourceSet>();
    }
}
```

代码片段 DatabaseResourceReader/DatabaseResourceManager.cs

ResourceManager 类中可用于访问资源的方法（例如 GetString() 和 GetObject()）会调用 InternalGetResourceSet() 方法来访问资源集，从中返回相应的值。

