
修改是将 Web 引用替换为我们新开发的 Web 服务 WebServiceOracleUpdateDelete 的新 Web 引用类。

按照以下修改步骤完成这些更改。

- 1. 从基于 Windows 或基于 Web 的客户端项目中删除旧的 Web 引用。您需要先删除 Web 引用对象，然后才能从当前项目中删除 Web_Reference 文件夹。
- 2. 使用“添加 Web 引用”对话框添加新的 Web 引用。运行所需的 Web 服务项目，从该运行中的 Web 服务项目复制 URL，并将其粘贴到客户端项目中“添加 Web 引用”对话框的 URL 框中。
- 3. 更改客户端项目中所有数据组件使用的 Web 引用名称。更改所有项目文件的命名空间。
- 4. 更改 Web 引用中位于基类的名称。
- 5. 更改 Web 引用中所有 Web 方法的名称。

两个已完成的客户端项目（基于 Windows 的 WinClientOracleUpdateDelete 和基于 Web 的 WebClientOracleUpdateDelete）可在随附 FTP 站点的 DBProjects/Chapter 9 文件夹中找到（参见第 1 章）。

基于 Windows 的项目 WinClientOracleUpdateDelete 中可能存在的一个 bug 是配置文件 app.config 中有一些重复的 setting 标记。一个是 <sectionGroup> 下的重复 section 标记，另一个是 <WinClientOracleUpdateDelete.Properties.Settings> 下的 setting 标记。请记住，在这两个标记中只允许有一个 section 和一个 setting 标记。如果发现重复项，请删除重复的 section 和 setting 标记。

## 9.14 章节摘要

本章详细讨论和分析了 Web 服务的结构和组件。与 ASP.NET Web 应用程序不同，在 ASP.NET Web 应用程序中，用户需要通过客户端浏览器向服务器发送请求以获取所需信息，而 ASP.NET Web 服务则提供了一种自动方式，通过安装在 Web 服务器上的一组方法来搜索、识别并返回用户所需的信息，这些方法可以通过 Internet 由计算机程序（而非用户）访问。ASP.NET Web 应用程序与 ASP.NET Web 服务之间的另一个重要区别在于，后者不提供任何图形用户界面 (GUI)，用户需要自己创建这些 GUI 以通过 Internet 访问 Web 服务。

本文讨论并使用了两种流行的数据库（SQL Server 和 Oracle），用于三对示例 Web 服务项目，包括：

- * WebServiceSQLSelect 和 WebServiceOracleSelect
- * WebServiceSQLInsert 和 WebServiceOracleInsert
- * WebServiceSQLUpdateDelete 和 WebServiceOracleUpdateDelete

每个 Web 服务包含不同的 Web 方法，可用于通过 Internet 访问不同的数据库并执行所需的数据操作，例如 Select、Insert、Update 和 Delete。为了使用这些 Web 服务，本章还开发了不同的 Web 服务客户端项目。上述每种 Web 服务都讨论并构建了基于 Windows 和基于 Web 的 Web 服务客户端项目。总共，本章开发了 18 个项目，包括 Web 服务项目和相关的 Web 服务客户端项目。所有项目均已调试和测试，并可在任何 Windows 兼容的操作系统上运行，例如 Windows 95、98、2000、XP、Vista 和 Windows 7。

## 作业

### I. 判断题

- 1. Web 服务可以被视为安装在 Web 服务器上的一组方法，可以通过 Internet 由安装在客户端计算机上的计算机程序调用。
- 2. Web 服务不需要使用浏览器或 HTML，因此 Web 服务有时也被称为应用程序服务。
- 3. XML 是一种基于文本的数据存储语言，它使用一系列标记来定义和存储数据。
- 4. SOAP 是一种基于 XML 的通信协议，用于不同应用程序之间的通信。因此，SOAP 是一种平台相关且语言相关的协议。
- 5. WSDL 是一种基于 XML 的语言，用于描述 Web 服务及其访问方式。在 WSDL 术语中，每个 Web 服务被定义为抽象端点或端口，每个 Web 方法被定义为抽象操作。
- 6. UDDI 是一种基于 XML 的目录，供企业在 Internet 上列出自身。该目录的目标是使公司能够在 Web 上互相找到，并使其系统能够为电子商务实现互操作。
- 7. 代码隐藏页是 Web 服务中最重要的文件，因为与构建 Web 服务相关的所有 Visual Basic .NET 代码都位于此页上，我们的主要编码开发将集中在此页上。
- 8. SOAP 消息中使用的名称和标识符可以相同。换句话说，这些名称和标识符可以是任何其他消息所使用的相同名称和标识符。
- 9. 单个 Web 服务可以包含多个不同的 Web 方法。
- 10. 如果您在本地计算机上使用该服务，则无需将 Web 服务部署到开发服务器。但是，如果您希望其他用户通过 Internet 访问您的 Web 服务，则必须将其部署到生产服务器。

### II. 选择题

- 1. Web 服务用于有效地______计算机程序所需的目标信息：
  - a. 查找
  - b. 查找、识别和返回
  - c. 识别
  - d. 返回

- 2. Web 服务的四个基本组件是______。
  - a. IIS、Internet、客户端和服务器
  - b. 端点、端口、操作和类型
  - c. asmx、web.config、asmx.vb 和 Web_Reference
  - d. XML、SOAP、WSDL 和 UDDI

- 3. XML 用于______应用程序之间传输的数据。
  - a. 标记
  - b. 重建
  - c. 接收
  - d. 解释

- 4. SOAP 用于将以 XML 格式标记的数据______为表示 SOAP 协议的消息。
  - a. 组织
  - b. 构建
  - c. 包装和打包
  - d. 发送

- 5. WSDL 用于将具体网络协议和消息格式映射到抽象端点，并______以 WSDL 文档格式提供的 Web 服务。
  - a. 说明
  - b. 描述
  - c. 提供
  - d. 检查

- 6. UDDI 用于______可供用户和企业使用的所有 Web 服务。
  - a. 列出
  - b. 显示
  - c. a 和 b 都是
  - d. 以上都不是

- 7. 与基于 Web 的应用程序不同，Web 服务项目不提供______。
  - a. 开始页
  - b. 配置文件
  - c. 代码隐藏页
  - d. 图形用户界面

- 8. 每个 Web 服务必须位于唯一的______中，以便用户可以访问它。
  - a. 计算机
  - b. 服务器
  - c. 服务器中的 SOAP 文件
  - d. 服务器中的命名空间

- 9. 要通过基于 Windows 或基于 Web 的客户端项目使用 Web 服务，先决条件是向客户端项目添加一个______。
  - a. 连接
  - b. Web 引用
  - c. 引用
  - d. 代理类

- 10. Web 服务的运行结果以______格式表示，因为每个 Web 服务都不提供图形用户界面 (GUI)。
  - a. XML
  - b. HTTP
  - c. HTML
  - d. Java 脚本

### III. 练习

- 1. 写一段话来回答并解释以下问题：
  - a. 什么是 ASP.NET Web 服务？
  - b. ASP.NET Web 服务的主要组件是什么？
  - c. ASP.NET Web 服务是如何执行的？

- 2. 假设我们有一个 Web 服务项目，主服务页面包含以下语句：

    ```
    <%@ WebService Language="C#" CodeBehind="~/App_Code/testWeb.cs" Class="testWeb" %>
    ```

    - a. 此 Web 服务的名称是什么？
    - b. 此 Web 服务的代码隐藏页的名称和位置是什么？
    - c. 此页面的内容是否与此 Web 服务的 WSDL 文件相关？

- 3. 假设我们已开发一个名为 WebServiceSQLSelect 的 Web 服务，其中包含一个 Web 方法 GetStudent()，该方法有一个输入参数 student_name，并返回六个学生信息，例如 student_id、gpa、credits、major、schoolYear 和 email。请列出开发基于 Windows 的客户端项目以使用该 Web 服务的步骤。

- 4. 将问题 3 中的 Web 方法 GetSQLStudent() 添加到我们的 Web 服务 WebServiceSQLSelect 中，并开发代码以通过我们的示例 SQL Server 数据库 CSE_DEPT 执行学生数据查询。项目文件位于站点 ftp://ftp.wiley.com/public/sci_tech_med/practical_database 的 DBProjects/Chapter 9 文件夹中。

- 5. 开发一个基于 Windows 的 Web 服务客户端项目 WinClientSQLStudent 以使用问题 4 中开发的 Web 服务，即使用新的 Web 方法 GetSQLStudent()。
    提示：参考位于站点 ftp://ftp.wiley.com/public/sci_tech_med/practical_database 的 DBProjects/Chapter 9 文件夹中的项目 WinClientSQLSelect。实际上，您可以向该项目的主窗体窗口添加一些控件，并向相关方法添加一些代码来完成此任务。

- 6. 开发一个基于 Web 的 Web 服务客户端项目 WebClientSQLStudent 以使用练习 4 中开发的 Web 服务，即使用新的 Web 方法 GetSQLStudent()。
    提示：参考位于站点 ftp://ftp.wiley.com/public/sci_tech_med/practical_database 的 DBProjects/Chapter 9 文件夹中的项目 WebClientSQLSelect。实际上，您可以向该项目的主页面窗口添加一些控件，并向相关方法添加一些代码来完成此任务。
