

- 5. 在 Oracle 数据库中，对于带有动态参数的数据查询 WHERE 子句，应将 ______ 运算符用作赋值运算符。
  - a. :=
  - b. LIKE
  - c. =
  - d. @

- 6. 若要测试在 Oracle 数据库的 Object Browser 页面中构建的数据删除存储过程，可以 ______ 该存储过程以确保其正常工作。
  - a. Build
  - b. Test
  - c. Debug
  - d. Compile

- 7. 若要测试在 SQL Server 数据库的 Server Explorer 窗口中构建的数据更新存储过程，可以 ______ 该存储过程以确保其正常工作。
  - a. Build
  - b. Execute
  - c. Debug
  - d. Compile

- 8. 使用 UPDATE 命令更新 Oracle 数据库中的数据时，SET 列表中参数的数据类型应为 ______。
  - a. OleDbType
  - b. SqlDbType
  - c. OracleDbType
  - d. OracleType

- 9. 使用存储过程更新数据时，Command 对象的 CommandType 属性必须等于 ______。
  - a. CommandType.InsertCommand
  - b. CommandType.StoredProcedure
  - c. CommandType.Text
  - d. CommandType.Insert

- 10. 使用存储过程更新数据时，Command 对象的 CommandText 属性必须等于 ______。
  - a. CommandType.InsertCommand 的内容
  - b. CommandType.Text 的内容
  - c. Insert 命令的名称
  - d. 存储过程的名称

## III. 练习

- 1. 图 7.48 显示了在 SQL Server 数据库中开发的一个存储过程。请使用 Visual C#.NET 开发一段代码来调用该存储过程，以更新数据库中的一条记录。

- 2. 图 7.49 显示了一段使用 Visual C#.NET 开发的代码。该代码用于调用 Oracle 数据库中的存储过程以更新数据库中的一条记录。请使用 PL/SQL 语言在 Oracle 数据库中创建相关的存储过程。

- 3. 使用 Visual Studio.NET 和 ADO.NET 提供的工具和向导，为 AccessUpdateDeleteWizard 项目中的 Student 窗体执行数据更新操作（项目文件位于 DBProjects/Chapter 7 文件夹中，可从随书 FTP 站点找到，参见第 1 章）。

- 4. 使用运行时对象方法，利用项目 SQLUpdateDeleteRTOObject 为 Student 窗体完成数据更新查询（项目文件位于随书 FTP 站点的 DBProjects\Chapter 7 文件夹中，参见第 1 章）。

- 5. 使用存储过程，利用项目 OracleUpdateDeleteSP 为 Student 窗体向 Student 表完成数据更新查询（项目文件位于随书 FTP 站点的 DBProjects/Chapter 7 文件夹中，参见第 1 章）。

- 6. 使用存储过程，利用项目 OracleUpdateDeleteSP 为 Student 窗体向 Student 表完成数据删除查询（项目文件位于随书 FTP 站点的 DBProjects/Chapter 7 文件夹中，参见第 1 章）。强烈建议在删除记录后恢复这些已删除的记录。

提示：此数据删除操作涉及四个表：Student、LogIn、Course 和 StudentCourse 表。恢复顺序为：先从父表（Student 表）恢复记录，然后恢复所有其他表的所有其他记录。

```
CREATE OR REPLACE PROCEDURE dbo.UpdateStudent
(@Name IN VARCHAR(20),
@Major IN text,
@SchoolYear IN int,
@Credits IN float,
@Email IN text,
@StudentName IN VARCHAR(20))
AS
UPDATE Student SET name=@Name, major=@Major, schoolYear=@SchoolYear,
credits=@Credits, email=@Email
WHERE name=@StudentName
RETURN
```

图 7.48

```
string cmdString = "UpdateCourse";
int intInsert = 0;
OracleCommand oraCommand = new OracleCommand();
oraCommand.Connection = Connection;
oraCommand.CommandType = CommandType.StoredProcedure;
oraCommand.CommandText = cmdString;
oraCommand.Parameters.Add("Name", OracleType.Char).Value = ComboName.Text;
oraCommand.Parameters.Add("CourseID", OracleType.Char).Value = btCourseID.Text;
oraCommand.Parameters.Add("Course", OracleType.Char).Value = btCourse.Text;
oraCommand.Parameters.Add("Schedule", OracleType.Char).Value = txSchedule.Text;
oraCommand.Parameters.Add("Classroom", OracleType.Char).Value = txClassRoom.Text;
oraCommand.Parameters.Add("Credit", OracleType.Char).Value = txCredits.Text;
oraCommand.Parameters.Add("StudentID", OracleType.Char).Value = txID.Text;
oraCommand.ExecuteNonQuery();
intInsert = oraCommand.ExecuteNonQuery();
```

图 7.49

## 第 8 章

## 在 ASP.NET 中访问数据

在前几章中，我们对使用基于 Windows 的应用程序进行 Visual C#.NET 数据库编程进行了非常详细的讨论。从本章开始，我们将专注于使用基于 Web 的应用程序进行 Visual C#.NET 数据库编程。要开发基于 Web 的应用程序并允许用户通过 Internet 访问数据库，您需要了解一个重要组件：Active Server Pages.NET 或 ASP.NET。

本质上，ASP.NET 允许用户通过 Web 浏览器编写软件来访问数据库，而不是安装在其计算机上的独立程序。借助 ASP.NET，用户可以轻松创建和开发 ASP.NET Web 应用程序，并在服务器上作为服务器端项目运行。然后，用户可以向服务器发送请求以下载任何 Web 页，并通过 Web 浏览器访问数据库以检索、显示和操作数据。客户端与服务器之间通信所使用的实际语言是超文本标记语言 (HTML)。

- 完成本章后，您将能够：
  - 了解 ASP.NET Web 应用程序的结构和组件。
  - 了解 .NET Framework 的结构和组件。
  - 从数据库中选择数据并在 Web 页中显示数据。
  - 了解应用程序状态结构并实现它以存储全局变量。
  - 了解 AutoPostBack 属性并实现它以有效地与服务器通信。
  - 通过 Web 页从数据库中插入、更新和删除数据。
  - 使用存储过程通过 Web 应用程序对数据库执行数据操作。
  - 使用 LINQ to SQL 查询通过 Web 应用程序对数据库执行数据操作。
  - 在 Web 页中执行客户端数据验证。

为了帮助读者成功完成本章，首先我们需要详细讨论 ASP.NET。但是，理解 ASP.NET 的先决条件是 .NET Framework，因为 ASP.NET 是 .NET Framework 的一部分，换句话说，.NET Framework 是 ASP.NET 的基础。因此，我们首先需要详细讨论 .NET Framework。

### 8.1 什么是 .NET Framework？

.NET Framework 是一种模型，为在集成环境（如 Visual Studio.NET）中开发和执行不同应用程序提供基础。换句话说，.NET Framework 可以被视为一种系统，用于通过使用一组通用的工具和代码（如 Visual C#.NET 或 Visual Basic.NET）来集成和开发多个应用程序，例如 Windows 应用程序、Web 应用程序或 XML Web 服务。

.NET Framework 的当前版本是 3.5。基本上，.NET Framework 由以下组件组成：

- 公共语言运行库 - CLR（称为运行库）。运行库处理运行时服务，如语言集成、安全性和内存管理。在开发阶段，运行库提供简化开发所需的功能。
- 类库。类库为大多数常见任务（如数据访问、XML Web 服务开发以及 Web 和 Windows 窗体）提供可重用代码。

开发 .NET Framework 的主要目标是克服 Web 应用程序的若干限制，因为不同的客户端可能提供不同的客户端浏览器。为了解决这些限制，.NET Framework 提供了一种名为 Microsoft 中间语言 (MSIL) 的通用语言，该语言与语言和平台无关，并允许使用任何 .NET 语言开发的所有程序转换为这种 MSIL。MSIL 可以被公共语言运行库 (CLR) 识别，CLR 可以使用位于本地计算机或客户端上的即时编译器来编译和执行 MSIL 代码。

您通过使用 .NET Framework 提供的类库来访问 .NET Framework，并且您还可以通过使用 .NET Framework 提供的工具（如 Visual Studio.NET）来实现 .NET Framework。.NET Framework 提供的所有类库都位于不同的命名空间中。所有基于 .NET 的语言都访问相同的库。典型的 .NET Framework 模型如图 8.1 所示。

![](img/11be9e4dde15044cb2e8250d8afd8922_653_0.png)

图 8.1 .NET Framework 模型。

