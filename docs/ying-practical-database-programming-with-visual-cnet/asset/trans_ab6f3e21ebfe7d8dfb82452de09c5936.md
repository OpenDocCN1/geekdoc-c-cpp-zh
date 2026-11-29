

## 作业

### I. 判断题

- 1. 客户端与服务器之间通信所使用的实际语言是 HTML。
- 2. ASP.NET 和 .NET Framework 是两种不同的模型，为 Web 编程提供开发环境。
- 3. .NET Framework 由公共语言运行库（称为运行库）和一组类库组成。
- 4. 你通过使用 .NET Framework 提供的类库来访问 .NET Framework，并且你也可以使用 .NET Framework 提供的工具（如 Visual Studio.NET）来实现 .NET Framework。
- 5. ASP.NET 3.5 是构建在 .NET Framework 3.5 之上的编程框架，用于构建 Web 应用程序。
- 6. ASP.NET 的基本组件是 Web 窗体。Web 窗体是用户在浏览器中查看的 Web 页面，一个 ASP.NET Web 应用程序可以包含一个或多个 Web 窗体。
- 7. Web 窗体是运行在服务器端的动态页面，当用户通过客户端浏览器查看时，它可以访问服务器资源。
- 8. 与传统 Web 页面类似，ASP.NET 3.5 Web 页面只能在客户端运行脚本。
- 9. 你添加到 Web 窗体的控件将在 Web 服务器上运行，当用户通过客户端浏览器请求该 Web 页面时。
- 10. 为了允许列表框控件在 Web 页面运行时响应用户单击，该列表框的 AutoPostBack 属性必须设置为 False。

### II. 选择题

- 1. 当用户从客户端浏览器发送请求以请求 Web 页面时，服务器需要构建该表单并以 ______ 语言格式将其发送回用户的浏览器。
    - a. ASP.NET
    - b. .NET Framework
    - c. XML
    - d. HTML
- 2. 一旦客户端浏览器接收到请求的 Web 页面，客户端与服务器之间的连接就是 ______。
    - a. 仍然活跃
    - b. 已终止
    - c. 不活跃
    - d. 要么活跃要么不活跃
- 3. 当 Web 应用程序运行时，用任何基于 .NET 的语言开发的程序都会转换为 CLR 可识别的 ______ 代码，CLR 可以使用即时编译器编译和执行 MSIL 代码。
    - a. Visual Studio.NET
    - b. Visual Basic.NET
    - c. Microsoft Intermediate Language (MSIL)
    - d. C#
- 4. ASP.NET Web 应用程序的终端文件是一个 ______ 文件。
    - a. 动态链接库 (dll)
    - b. MSIL
    - c. XML
    - d. HTML
- 5. 由于 Web 页面经常由服务器刷新，必须使用 ______ 来存储全局变量。
    - a. Global.asax 文件
    - b. Default.aspx 文件
    - c. 配置文件
    - d. 应用程序状态功能
- 6. 在 Web 应用程序中显示消息框需要使用 ______ 方法。
    - a. MessageBox.Show()
    - b. MessageBox.Display
    - c. Java script alert()
    - d. Response.Write()
- 7. 与使用 Form_Load 作为第一个事件方法的基于 Windows 的应用程序不同，基于 Web 的应用程序使用 ______ 作为第一个事件方法。
    - a. Start_Page
    - b. Page_Load
    - c. First_Page
    - d. Web_Start
- 8. 要从关系数据库中删除数据，必须先从 ______ 表中删除数据，然后才能从 ______ 表中删除目标数据。
    - a. 主表，次表
    - b. 父表，子表
    - c. 父表，父表
    - d. 子表，父表
- 9. 为了允许 SQL Server 数据库引擎从子表中删除所有相关记录，外键关系对话框的 INSERT And UPDATE Specifications 框中的 Delete Rule 项必须设置为 ______。
    - a. 无操作
    - b. 级联
    - c. 默认
    - d. 空
- 10. 要在运行的 Web 页面上显示任何消息，必须使用 ______ 方法。
    - a. MessageBox.Show()
    - b. Response()
    - c. Response.Redirect()
    - d. Response.Write()

```
protected void Page_Load(object sender, EventArgs e)
{
    if (((OracleConnection)Application["oraConnection"]).State != ConnectionState.Open)
        ((OracleConnection)Application["oraConnection"]).Open();

    if (IsPostBack)
    {
        ComboName.Items.Add("Ying Bai");
        ComboName.Items.Add("Satish Bhalla");
        ComboName.Items.Add("Steve Johnson");
        ComboName.Items.Add("Jenny King");
        ComboName.Items.Add("Alice Brown");
        ComboName.Items.Add("Bobby Angles");
        ComboName.Items.Add("Jeff Henry");
    }
}
```

图 8.77 Page_Load 方法的代码。

### III. 练习题

- 1. 写一段文字来回答并解释以下问题：
    - a. 什么是 ASP.NET？
    - b. ASP.NET Web 应用程序的主要组件是什么？
    - c. ASP.NET Web 应用程序是如何执行的？
- 2. 假设我们想根据 student_id = 'H10210' 从示例数据库 CSE_DEPT 的 Student 表中删除一条记录。列出所有删除步骤和删除查询，包括从子表和父表中删除数据。
- 3. 图 8.77 显示了在 Page_Load() 方法中开发的一段代码。解释 if (IsPostBack) 块的功能。
- 4. 添加一个 Web 页面并开发代码，以在 SQLWebUpdateDelete 项目中执行 Student 页面的数据删除（项目文件可位于随书 FTP 站点的 DBProjects\Chapter 8 文件夹中（参见第 1 章））。
- 5. 添加一个名为 UpdateCourse 的 Web 页面，并开发代码，以在 OracleWebUpdateDelete 项目中执行 Course Form 页面的课程更新操作（该项目可位于随书 FTP 站点的 DBProjects\Chapter 8 文件夹中（参见第 1 章））。
- 6. 开发一个名为 Student.aspx 的 Web 页面，并使用 OracleWebUpdateDelete 项目创建一个存储过程，以从 Student 表中删除一条记录（该项目可位于随书 FTP 站点的 DBProjects\Chapter 8 文件夹中（参见第 1 章））。强烈建议在删除这些记录后将其恢复。

## ASP.NET Web 服务

在上一章中，我们对 ASP.NET Web 应用程序进行了非常详细的讨论。在本章中，我们将专注于另一个与 ASP.NET 相关的主题——ASP.NET Web 服务。

与 ASP.NET Web 应用程序不同，在 ASP.NET Web 应用程序中，用户需要通过客户端浏览器向服务器发送请求以获取所需信息，而 ASP.NET Web 服务则通过 Web 服务器上安装的一组方法，提供了一种自动方式来搜索、识别并返回用户所需的信息，这些方法可以通过 Internet 由计算机程序（而非用户）访问。ASP.NET Web 应用程序与 ASP.NET Web 服务之间的另一个重要区别在于，后者不提供任何图形用户界面（GUI），用户需要自己创建这些 GUI 以通过 Internet 访问 Web 服务。

完成本章后，你将能够：

- 了解 ASP.NET Web 服务的结构和组件，例如简单对象访问协议 (SOAP)、Web 服务描述语言 (WSDL) 和统一描述、发现和集成 (UDDI)。
- 为 Web 服务创建正确的 SOAP 命名空间，以使用户文档中使用的名称和标识符唯一。
- 创建合适的安全组件来保护 Web 方法。
- 构建专业的 ASP.NET Web 服务项目以访问我们的示例数据库并获取所需信息。
- 构建客户端应用程序以提供 GUI 来使用 Web 服务。
- 构建专业的 ASP.NET Web 服务项目以访问我们的示例数据库并向其中插入新信息。
- 构建专业的 ASP.NET Web 服务项目以访问我们的示例数据库并更新和删除其中的信息。

为了帮助读者成功完成本章，首先我们需要对 ASP.NET Web 服务及其组件进行详细讨论。

### 9.1 Web 服务及其组件

本质上，Web 服务可以被视为安装在 Web 服务器上的一组方法，这些方法可以通过 Internet 由安装在客户端计算机上的计算机程序调用。这些方法可用于定位并返回计算机程序所需的目标信息。Web 服务不需要使用浏览器或 HTML，因此 Web 服务有时也被称为应用程序服务。

为了有效地查找、识别并返回计算机程序所需的目标信息，Web 服务需要以下组件：

- 1. XML (Extensible Markup Language)
- 2. SOAP (Simple Object Access Protocol)
- 3. UDDI (Universal Description, Discovery, and Integration)
- 4. WSDL (Web Services Description Language)

下面将讨论每个组件的功能：

XML 是一种基于文本的数据存储语言，它使用一系列标记来定义和存储数据；也就是说，所谓的标记用于对应用程序之间交换的数据进行“标记”。然后，这些标记的数据可以被不同的应用程序识别和使用，而不会出现任何问题。如你所知，Web 服务平台是 XML + HTTP（超文本传输协议），而 HTTP 协议是最流行的 Internet 协议。但是，XML 提供了一种可以在不同平台和编程语言之间使用的语言，以表达复杂的消息和功能。为了使 Web 服务中使用的代码能够被不同平台和编程语言开发的应用程序识别，XML 被用于 Web 服务中的编码，以逐行构建它们。

SOAP 是一种用于应用程序之间通信的通信协议。本质上，SOAP 是一种基于 XML 的简单协议，用于帮助在不同平台和语言中开发的应用程序通过 HTTP 交换信息。因此，SOAP 是一种与平台无关且与语言无关的协议，这意味着它可以由任何操作系统和任何编程语言运行。也就是说，SOAP 充当载体，在应用程序之间传输数据或请求。每当向 Web 服务器发出请求 Web 服务的请求时，该请求首先被封装为 SOAP 消息，并通过 Internet 发送到 Web 服务器。因此，当 Web 服务将目标信息返回给客户端时，返回的信息也被封装为 SOAP 消息，并通过 Internet 发送到客户端浏览器。

WSDL 是一种基于 XML 的语言，用于描述 Web 服务及其访问方式。在 WSDL 术语中，每个 Web 服务被定义为一个抽象端点或端口，每个 Web 方法被定义为一个抽象操作。每个操作或方法可以包含一些在应用程序之间传输的 SOAP 消息。每条消息都是使用 SOAP 协议构建的，当客户端发出请求时。WSDL 定义了 Web 服务方法在 SOAP 消息中格式化的两种样式：远程过程调用 (RPC) 和文档。RPC 和文档样式的消息都可以用于使用 RPC 与 Web 服务进行通信。

单个端点可以包含一组 Web 方法，该组方法可以定义为称为端口类型的抽象操作集。因此，WSDL 是一种 XML 格式，用于描述作为在 SOAP 上运行的一组端点的网络服务。

