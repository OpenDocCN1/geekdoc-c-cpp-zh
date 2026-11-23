

在此示例中，关联的表是 Person.Contact，由 Target 属性指示。Event 属性定义触发器应何时发生；此处，事件字符串设置为 FOR INSERT，这意味着当在 Users 表中插入新行时触发器将启动。

属性 SqlContext.TriggerContext 返回类型为 SqlTriggerContext 的对象中的触发器上下文。SqlTriggerContext 类提供三个属性：

- ColumnsUpdated 返回一个布尔数组，用于标记每个更改的列
- EventData 包含以 XML 格式表示的更新的新数据和原始数据
- TriggerAction 返回 TriggerAction 类型的枚举，用于标记触发器的原因

以下代码在继续之前比较触发器上下文的 TriggerAction 是否设置为 TriggerAction.Insert。

触发器可以访问临时表；例如，在以下代码清单中访问了 INSERTED 表。使用 INSERT、UPDATE 和 DELETE SQL 语句时，将创建临时表。INSERT 语句创建 INSERTED 表；DELETE 语句创建 DELETED 表。使用 UPDATE 语句时，同时使用 INSERTED 和 DELETED 表。临时表具有与触发器关联的表相同的列。SQL 语句 SELECT Username, Email FROM INSERTED 用于访问用户名和电子邮件，并检查电子邮件地址的语法是否正确。SqlCommand.ExecuteRow() 返回表示为 SqlDataRecord 的行。从数据记录中读取用户名和电子邮件。使用常规类 RegEx，与 IsMatch() 方法一起使用的表达式检查电子邮件地址是否符合有效的电子邮件语法。如果不符合，将引发异常且记录不会被插入，因为事务中会发生回滚：

```
using System;
using System.Data.SqlClient;
using System.Text.RegularExpressions;
using Microsoft.SqlServer.Server;

public partial class Triggers
{
    [SqlTrigger(Name = "InsertContact", Target="Person.Contact",
    Event="FOR INSERT")]
    public static void InsertContact()
    {
        SqlTriggerContext triggerContext = SqlContext.TriggerContext;
        if (triggerContext.TriggerAction == TriggerAction.Insert)
        {
            var connection = new SqlConnection("Context Connection=true");
            var command = new SqlCommand();
            command.Connection = connection;
            command.CommandText = "SELECT EmailAddress FROM INSERTED";
            connection.Open();
            string email = (string)command.ExecuteScalar();
            connection.Close();

            if (!Regex.IsMatch(email,
                @"^([\w-\.]+@([\w-]+\.)+[\w-]{2,4})?$"))
            {
                throw new FormatException("Invalid email");
            }
        }
    }
}
```

## 使用触发器

使用 Visual Studio 2010 部署，可以将触发器部署到数据库。您可以使用 CREATE TRIGGER 命令手动创建触发器：

```
CREATE TRIGGER InsertContact ON Person.Contact
FOR INSERT
AS EXTERNAL NAME Demo.Triggers.InsertContact
```

尝试向 Users 表插入带有错误电子邮件的行时，将引发异常，且插入操作不会执行。

## XML 数据类型

SQL Server 的主要编程功能之一是 XML 数据类型。在较旧版本的 SQL Server 中，XML 数据存储在字符串或 blob 中。现在 XML 是一种受支持的数据类型，允许您将 SQL 查询与 XQuery 表达式相结合以在 XML 中搜索。XML 数据类型可用作变量、参数、列或 UDF 的返回值。

使用 Microsoft Office，可以将 Word 和 Excel 文档存储为 XML。Word 和 Excel 还支持使用自定义 XML 架构，其中仅存储内容（而非呈现）为 XML。Office 应用程序的输出可以直接存储在 SQL Server 中，其中可以在此数据内进行搜索。当然，自定义 XML 数据也可以存储在 SQL Server 中。

> 不要将 XML 类型用于关系数据。如果要搜索某些元素，并且数据的架构已明确定义，则以关系方式存储这些元素可使数据访问速度更快。如果数据是层次结构且某些元素是可选的并可能随时间变化，则存储 XML 数据具有许多优势。

## 带有 XML 数据的表

创建带有 XML 数据的表与为列选择 XML 数据类型一样简单。以下 CREATE TABLE SQL 命令创建 Exams 表，其中包含也是主键的 ID 列、Number 列以及类型为 XML 的 Info 列：

```
CREATE TABLE [dbo].[Exams] (
    [ID] [int] IDENTITY(1,1) NOT NULL,
    [Number] [int] IDENTITY(100, 10) NOT NULL,
    [Info] [xml] NOT NULL,
    CONSTRAINT [PK_Exams] PRIMARY KEY CLUSTERED
    (
        [ID] ASC
    ) ON [PRIMARY]
) ON [PRIMARY]
```

为进行简单测试，表中填充了以下数据：

```
INSERT INTO Exams values('70-502',
'<Exam Name="70-502">
<Title>TS: Microsoft .NET Framework 3.5, Windows Presentation Foundation
Application Development</Title>
<Certification Name="MCTS Windows Presentation Foundation Application Development"
Status="Core" />
<Certification Name="MCTS Web Applications" Status="Core" />
<Certification Name="MCTS Distributed Applications" Status="Core" />
<Course>6460</Course>
<Topic>Building a WPF Application</Topic>
<Topic>Building a User Interface</Topic>
<Topic>Adding and Managing Content</Topic>
<Topic>Binding to Data Sources</Topic>
<Topic>Customizing Appearance</Topic>
<Topic>Configuring and Deploying WPF Applications</Topic>
</Exam>'
)

INSERT INTO Exams values ('70-562',
'<Exam Number="70-562">
<Title>Microsoft .NET Framework 3.5, ASP.NET Application Development</Title>
<Certification Name="MCTS .NET Framework ASP.NET Applications" Status="Core" />
<Course>2310</Course>
<Course>6463</Course>
<Course>6464</Course>
<Topic>Configuring and Deploying Web Applications</Topic>
<Topic>Creating and Creating Server Controls</Topic>
<Topic>Working with Data and Services</Topic>
<Topic>Troubleshooting and Debugging Web Applications</Topic>
<Topic>Working with ASP.NET AJAX and Client-Side Scripting</Topic>
<Topic>Targeting Mobile Devices</Topic>
<Topic>Programming Web Applications</Topic>
</Exam>'
)

INSERT INTO Exams values ('70-561',
'<Exam Number="70-561">
<Title>Microsoft .NET Framework 3.5, ADO.NET Application Development</Title>
<Certification Name="MCTS .NET ADO.NET Applications" Status="Core" />
<Course>2310</Course>
<Course>6464</Course>
<Topic>Selecting and Updating Data</Topic>
<Topic>Selecting and Querying Data</Topic>
<Topic>Modifying Data</Topic>
<Topic>Synchronizing Data</Topic>
<Topic>Working with Disconnected Data</Topic>
<Topic>Object Relational Mapping by Using The Entity Framework</Topic>
</Exam>'
)
```

## 读取 XML 值

您可以使用 ADO.NET 和 SqlDataReader 对象读取 XML 数据。SqlDataReader 方法 GetSqlXml() 返回一个 SqlXml 对象。SqlXml 类具有一个名为 Value 的属性，用于返回完整的 XML 表示，以及一个 CreateReader() 方法，用于返回 XmlReader 对象。

XmlReader 的 Read() 方法在 while 循环中重复，以逐节点读取。在输出中，仅关心属性 Number 的值以及元素 Title 和 Course 的值。将读取器定位的节点与相应的 XML 元素名称进行比较，并将相应的值写入控制台：

```
using System;
using System.Data;
using System.Data.SqlClient;
using System.Data.SqlTypes;
using System.Text;
using System.Xml;

class Program
{
    static void Main()
    {
        string connectionString =
            @"server=(local);database=ProCSharp;trusted_connection=true";
        var connection = new SqlConnection(connectionString);
        command = connection.CreateCommand();
        command.CommandText = "SELECT Id, Number, Info FROM Exams";
        connection.Open();
        var reader = command.ExecuteReader(CommandBehavior.CloseConnection);
        while (reader.Read())
        {
            SqlXml xml = reader.GetSqlXml(2);
            XmlReader xmlReader = xml.CreateReader();
            StringBuilder courses = new StringBuilder("Course(s): ", 40);
            while (xmlReader.Read())
            {
                if (xmlReader.Name == "Exam" && xmlReader.IsStartElement())
                {
                    Console.WriteLine("Exam: {0}", xmlReader.GetAttribute("number"));
                }
                else if (xmlReader.Name == "Title" && xmlReader.IsStartElement())
                {
                    Console.WriteLine("Title: {0}", xmlReader.ReadString());
                }
                else if (xmlReader.Name == "Course" && xmlReader.IsStartElement())
                {
                    courses.AppendFormat("{0} ", xmlReader.ReadString());
                }
            }
            xmlReader.Close();
            Console.WriteLine(courses.ToString());
            Console.WriteLine();
            reader.Close();
        }
    }
}
```

运行应用程序后，您将得到如下所示的输出：

Exam: 70-502
Title: TS: Microsoft .NET Framework 3.5, Windows Presentation Foundation Application Development
Course(s): 6460

Exam: 70-562
Title: TS: Microsoft .NET Framework 3.5, ASP.NET Application Development
Course(s): 2310 6463

Exam: 70-561
Title: TS: Microsoft .NET Framework 3.5, ADO.NET Application Development
Course(s): 2310 6464

除了使用 XmlReader 类之外，您还可以将完整的 XML 内容读入 XmlDocument 类，并使用 DOM 模型解析元素。SelectSingleNode() 方法需要一个 XPath 表达式并返回一个 XmlNode 对象。XPath 表达式 //Exam 在完整的 XML 树中查找 Exam XML 元素。返回的 XmlNode 对象可用于读取表示元素的子节点。访问 Number 属性的值以将考试编号写入控制台，然后访问 Title 元素并将 Title 元素的内容写入控制台，同时还将所有 Course 元素的内容写入控制台：

```
string connectionString =
    @"server=(local);database=SqlServerSampleDb;trusted_connection=true";
var connection = new SqlConnection(connectionString);
command = connection.CreateCommand();
command.CommandText = "SELECT Id, Number, Info FROM Exams";
```

