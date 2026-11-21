

- 4. 向 Program.cs 类添加以下方法：

```csharp
private static void ExceptionTest()
{
    StreamReader sr = null;
    try
    {
        sr = File.OpenText(@"c:\data.txt");
        Console.WriteLine(sr.ReadToEnd());
    }
    catch (FileNotFoundException fnfe)
    {
        Console.WriteLine(fnfe.Message);
    }
    catch(Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
}
```

- 5. 使用记事本或 Visual Studio 在 c: 驱动器上创建一个文本文件 ("data.txt")。可以在其他位置创建文件，但如果这样做，请记住修改程序中的文件位置。

- 6. 在文件中写入一些文本。

- 7. 将项目设置为启动项目。单击“调试” > “启动但不调试”或按 Ctrl+F5。

- 8. 您将看到文本文件的内容显示在命令窗口中。按任意键关闭控制台窗口。

- 9. 删除 data.txt 文件并再次运行程序。这次，您将收到 FileNotFoundException 错误，并且相关消息将在输出窗口中显示。

> 在 ExceptionTest 方法中，不要更改两个 catch 块的顺序。更具体的异常需要列在通用异常之前；否则，您将收到编译错误。

要处理异常，请将可能导致异常的语句括在 try 块中。然后添加 catch 块来处理一个或多个异常。在此示例中，除了处理更具体的 FileNotFoundException 异常外，我们还使用带有 Exception 的 catch 块来捕获所有其他异常。catch 块的异常类型名称必须包含在括号内，以及可选的参数名称（以提供对异常对象的访问）。捕获异常时执行的语句必须包含在花括号 ({}) 中。

当发生异常时，代码执行将停止。运行时会查找封闭的 try 块，然后检查该块的 catch 列表，寻找与异常类型匹配或是该类型基类的 catch 语句。当运行时找到匹配的 catch 块时，它会执行该块，然后继续正常代码执行。如果 try 块下列出的第一个 catch 块未捕获引发的异常，控制将移动到下一个 catch 块，依此类推。如果异常未在 catch 列表中处理，运行时会检查调用代码中的下一个 try 块和 catch 语句，并对调用堆栈的其余部分继续此操作。到达调用堆栈末尾时，如果未找到 catch 块，.NET 运行时的默认行为是终止应用程序。

> try 块必须至少关联一个 catch 块或一个 finally 块。

## 使用 try-catch-finally

finally 块与 try 块关联使用。无论是否抛出异常，finally 块始终会执行。finally 块通常用于编写清理代码。

当发生异常时，通常意味着异常发生后的一些代码行未执行。这可能会使程序处于脏乱或不稳定的状态。您可以使用 finally 语句来保证始终执行某些清理代码。这可能涉及关闭连接、释放资源或将值设置为预期值。如果只需要清理而不需要其他异常处理，finally 块可以紧跟在 try 块之后。更常见的是，finally 块跟在最后一个 catch 块之后，以便也可以处理异常。让我们看看以下练习中的代码：

### 使用 TRY-CATCH-FINALLY

### 准备工作。要使用 try-catch-finally，请执行以下步骤：

- 1. 创建一个名为 TryCatchFinally 的新控制台应用程序项目。

- 2. 向 Program.cs 文件添加以下 using 指令：
  using System.IO;

- 3. 向 Program.cs 类的 Main 方法添加以下代码：
  TryCatchFinallyTest();

- 4. 向 Program.cs 类添加以下方法：

```csharp
private static void TryCatchFinallyTest()
{
    StreamReader sr = null;
    try
    {
        sr = File.OpenText(@"c:\data.txt");
        Console.WriteLine(sr.ReadToEnd());
    }
    catch (FileNotFoundException fnfe)
    {
        Console.WriteLine(fnfe.Message);
    }
    catch (Exception ex)
    {
        Console.WriteLine(ex.Message);
    }
    finally
    {
        if (sr != null)
        {
            sr.Close();
        }
        Console.WriteLine("The finally block ran");
    }
}
```

- 5. 使用记事本或 Visual Studio 在 c: 驱动器上创建一个文本文件 ("data.txt")。可以在其他位置创建文件，但如果这样做，请记住修改程序中的文件位置。

- 6. 在文件中写入一些文本。

- 7. 将项目设置为启动项目。单击“调试” > “启动但不调试”或按 Ctrl+F5。

- 8. 您将看到文本文件的内容显示在命令窗口中。按任意键关闭控制台窗口。

- 9. 删除 data.txt 文件并再次运行程序。这次您将收到 FileNotFoundException 错误，并且适当的消息将在输出窗口中显示。

在此练习中，程序确保在操作完成时关闭 StreamReader 对象并释放任何资源。无论是否抛出异常，finally 块中的代码都会执行。

## 了解基本应用程序设置

### .NET Framework 中应用程序设置的作用是什么？1.1

您的应用程序可能需要提供从一个安装到另一个安装可能会更改的设置。例如，如果您的应用程序连接到数据库，您可能希望在指定数据库位置时具有灵活性。如果在编译时硬编码数据库位置，用户将无法在运行时更改位置。但是，您可以使用 .NET Framework 应用程序设置来存储可配置的设置，并使程序在运行时更加灵活。

设置在基于 XML 的设置文件中指定。您可以在应用程序编译后更改这些设置。当应用程序启动时，它会动态读取设置数据以在运行时更改其行为。

<configuration> 元素是每个配置文件中必需的根元素。每个配置文件必须包含且只能包含一个根元素。

<configuration> 元素还可以包含其他元素，例如 <appSettings> 和 <connectionStrings>。<appSettings> 部分包含自定义应用程序设置，而 <connectionStrings> 指定数据库连接字符串的集合。

这两个部分都使用 add、remove 或 clear 标记来控制提供给应用程序的值。

对于 Web 应用程序，您将应用程序设置存储在名为 web.config 的文件中。对于其他应用程序（包括控制台应用程序、Windows 窗体应用程序和 Windows Presentation Foundation (WPF) 应用程序），应用程序设置在 app.config 文件中指定。

App.config 应用程序设置未加密。您绝不应在应用程序配置文件中存储敏感数据（例如密码）。

App.config 是一个基于 XML 的配置文件，用于在运行时更改应用程序的行为。

app.config 文件用于存储您不希望直接包含在应用程序代码中的任何数据。app.config 文件中的设置以 XML 数据形式存储。app.config 文件可以存储应用程序特定设置和用户特定设置。

应用程序特定设置由 <appSettings> 元素表示。当应用程序编译为 .exe 文件时，应用程序特定设置存储在 app.exe.config 文件中，其中 app.exe 是应用程序可执行文件的名称。部署应用程序时，必须将 app.exe.config 文件与应用程序一起部署在应用程序可执行文件所在的同一文件夹中。

以下练习将向您展示如何从 app.config 文件使用应用程序设置。

## 使用 APP.CONFIG 文件

### 准备工作。要从 app.config 文件使用应用程序设置，请执行以下步骤：

- 1. 创建一个名为 AppConfig 的新控制台应用程序项目。

- 2. 单击“项目” > “添加新项”，然后选择“应用程序配置文件”模板。将文件命名为 app.config。

- 3. 向 app.config 文件添加以下 XML：

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
<appSettings>
<add key="LogFile" value="c:\Logs\App.log"/>
<add key="AdminEmail" value="admin@microsoft.com"/>
</appSettings>
<connectionStrings>
<add name="prodServer"
connectionString="server=ProdServer;database=northwind;
Integrated Security=SSPI;Persist Security Info=False"/>
</connectionStrings>
</configuration>
```

- 4. 按如下方式修改 Main 方法的代码：

```csharp
static void Main(string[] args)
{
string logFile = ConfigurationManager.
AppSettings["LogFile"];
string adminEmail = ConfigurationManager.
AppSettings["AdminEmail"];
string connString = ConfigurationManager.
ConnectionStrings["prodServer"].ConnectionString;
Console.WriteLine("LogFile: {0}", logFile);
Console.WriteLine("AdminEmail: {0}", adminEmail);
Console.WriteLine("connection string: {0}",
connString);
}
```

- 5. 单击“项目” > “添加引用”。将显示“添加引用”对话框。

