

![](img/855329d412afe94041d9d66af91073f1_749_0.png)

## 图 20-4

Visual Studio 将创建一个 App_Data 文件夹并将您的数据库放在其中。现在双击您的数据库并添加两个表，首先是表 20-1 中所示的 Customers 表。

## 表 20-1: Customers

| 列名 | 类型 | 描述 |
|---|---|---|
| CustomerID | Int | 客户的唯一标识 |
| Name | Varchar (50) | 客户姓名 |
| PhoneNumber | Varchar (50) | 客户电话号码 |
| EMailAddress | Varchar (50) | 客户电子邮件地址 |
| Address | Varchar (50) | 客户地址 |
| City | Varchar (50) | 客户所在城市 |
| State | Varchar (50) | 客户所在州 |

有了客户表后，我们还将添加一个 Issues 表来跟踪客户的问题。这将构建一个基本的问题跟踪数据库。按表 20-2 所示添加 Issues 表的结构。

## 表 20-2: Issues

| 列名 | 类型 | 描述 |
|---|---|---|
| IssueID | Int | 问题的唯一标识 |
| CustomerID | Int | 问题所属客户的 ID |
| IssueDate | DateTime | 问题日期 |
| ResolvedDate | DateTime | 问题解决日期 |
| Description | Varchar (5000) | 问题描述 |
| Resolution | Varchar (5000) | 问题解决方案 |

有了表后，我们还可以使用以下脚本在 Issues 和 Customers 表之间添加外键：

```
/* To prevent any potential data loss issues,
you should review this script in detail before running it outside the context of the database designer.*/
BEGIN TRANSACTION
SET QUOTED_IDENTIFIER ON
SET ARITHABORT ON
SET NUMERIC_ROUNDABORT OFF
SET CONCAT_NULL_YIELDS_NULL ON
SET ANSI_NULLS ON
SET ANSI_PADDING ON
SET ANSI_WARNINGS ON
COMMIT
BEGIN TRANSACTION
GO
COMMIT
BEGIN TRANSACTION
GO
ALTER TABLE dbo_Issues_Customers ADD CONSTRAINT
    FK_Issues_Customers_ForeignKey
    (
    CustomerID
    ) REFERENCES dbo.Customers
    (
    CustomerID
    ) ON UPDATE NO ACTION
    ON DELETE NO ACTION
GO
COMMIT
```

有了表后，我们需要向其中插入一些数据，因此请使用以下脚本生成数据：

```
Insert Into Customers (Name,PhoneNumber,EmailAddress,Address,City,State,Zip)
Values ('ACME Corp.','(123) 123-1234','jonathan@acme.com','123 Main Street','Beverly Hills','CA','90210')
Insert Into Customers (Name,PhoneNumber,EmailAddress,Address,City,State,Zip)
Values ('East Coast Computers','(311) 123-1235','johnathan@acme.com','123 Broadway','New York','NY','10249')
Insert Into Issues (CustomerID,IssueDate,ResolvedDate,Description)
Values (1,GetDate(),null,'I can\'t login into my program')
Insert Into Issues (CustomerID,IssueDate,ResolvedDate,Description)
Values (1,GetDate(),'5/5/GetDate()','What is a mouse?')
Insert Into Issues (CustomerID,IssueDate,ResolvedDate,Description)
Values (1,GetDate(),null,'My computer is slow')
Insert Into Issues (CustomerID,IssueDate,ResolvedDate,Description)
Values (1,GetDate() - 10,GetDate() - 9,'My computer came in how do I open the box?')
Insert Into Issues (CustomerID,IssueDate,ResolvedDate,Description)
Values (2,GetDate(),null,'My computer is saying I need Silverlight, what do I do?')
Insert Into Issues (CustomerID,IssueDate,ResolvedDate,Description)
Values (2,GetDate() - 5,GetDate() - 4,'How do I hook up my internet connection?')
```

有了数据后，我们可以在本章剩余部分中使用它。右键单击 ASP.NET 项目，添加新项，选择 ADO.NET 实体数据模型，并将其命名为 CustomersIssueModel.edmx，如图 20-5 所示。

![](img/855329d412afe94041d9d66af91073f1_751_0.png)

## 图 20-5

当实体数据模型向导出现时，选择“从数据库生成”并单击“下一步”。当系统要求您选择数据库连接时，请选择我们之前创建的 ProVB_DB.mdf，并将连接字符串的名称输入为 CustomerIssueEntities。选择“下一步”。当“选择数据库对象”对话框出现时，选中“表”，并在模型命名空间文本框中输入 CustomerIssuesEntitiesModel，如图 20-6 所示。

单击“完成”。您刚刚创建了第一个 ADO.NET 实体数据模型。请参见图 20-7。

![](img/855329d412afe94041d9d66af91073f1_751_1.png)

## 图 20-6

![](img/855329d412afe94041d9d66af91073f1_751_2.png)

## 图 20-7

如您所见，表名称已转换为表名称的单数形式，并根据外键自动创建到其他表的链接。此模型足以从服务器端代码访问数据库，但现在我们必须创建一个 ADO.NET 数据服务，以便 Silverlight 也可以访问此数据。为此，向 ASP.NET 应用程序添加 ADO.NET 数据服务项。这将创建以下代码：

```
Imports System.Data.Services
Imports System.Data.Services.Common
Imports System.Linq
Imports System.WebServiceModel.Web

Public Class WebDataService1
    ' TODO: replace [[class name]] with your data class name
    Inherits DataService(Of [class name])

    ' This method is called only once to initialize service-wide policies.
    Public Shared Sub InitializeService(ByVal config As DataServiceConfiguration)
        ' TODO: set rules to indicate which entity sets and service operations
        ' are visible, updatable, etc.
        ' Examples:
        ' config.SetEntitySetAccessRule("MyEntityset", EntitySetRights.AllRead)
        ' config.SetServiceOperationAccessRule("MyServiceOperation",
        ServiceProtocolVersion.All)
        config.DataServiceBehavior.MaxProtocolVersion =
            DataServiceProtocolVersion.V2
    End Sub
End Class
```

代码存在错误，并且包含多个待办注释。我们需要将类设置为继承 DataService(Of CustomerIssueEntities) 以便其能够编译。我们还需要设置 ADO.NET 数据服务的安全性，因此最终代码版本应如下所示：

```
Imports System.Data.Services
Imports System.Data.Services.Common
Imports System.Linq
Imports System.WebServiceModel.Web

Public Class WebDataService1
    ' TODO: replace [[class name]] with your data class name
    Inherits DataService(Of CustomerIssueEntities)

    ' This method is called only once to initialize service-wide policies.
    Public Shared Sub InitializeService(ByVal config As DataServiceConfiguration)
        config.SetEntitySetAccessRule("**", EntitySetRights.AllRead)
        config.SetServiceOperationAccessRule("**", ServiceOperationRights.All)
        config.DataServiceBehavior.MaxProtocolVersion =
            DataServiceProtocolVersion.V2
    End Sub
End Class
```

从安全设置可以看出，您可能不希望在生产应用程序中这样做，而应使其比这更安全。

您刚刚创建了第一个 REST API，它不仅可以被 Silverlight 访问，还可以被 PHP、ASP.NET 等其他 Web 技术访问。ADO.NET 数据服务最棒的地方在于，它会获取您的模型并创建一个基于标准的 API，几乎任何 Web 开发人员都可以使用。要查看实际运行情况，请将 WebDataService1.svc 设置为 Web 项目的启动页并运行项目。您将看到以下 XML：

```
<?xml version="1.0" encoding="utf-8" standalone="yes" ?>
<service xml:base="http://localhost:38587/WebDataService1.svc/"
xmlns:atom="http://www.w3.org/2005/Atom"
xmlns:app="http://www.w3.org/2007/app">
<workspace>
  <atom:title>Default</atom:title>
  <collection href="Customers">
    <atom:title>Customers</atom:title>
  </collection>
  <collection href="Issues">
    <atom:title>Issues</atom:title>
  </collection>
</workspace>
```

这表明 ADO.NET 数据服务中有两个集合，因此，例如，您可以导航到 WebDataService1.svc/Customers，这将返回 Customers 表中的所有客户并返回以下 XML：

```
<?xml version="1.0" encoding="iso-8859-1" standalone="yes"?>
<feed xml:base="http://localhost:38588/WebDataService1.svc/"
  xmlns:d="http://schemas.microsoft.com/ado/2007/08/dataservices/"
  xmlns:m="http://schemas.microsoft.com/ado/2007/08/dataservices/metadata"
  xmlns="http://www.w3.org/2005/Atom">
  <id>http://localhost:38588/WebDataService1.svc/Customers</id>
  <title type="text">Customers</title>
  <updated>2009-11-21T01:47:49Z</updated>
  <entry>
    <id>http://localhost:38588/WebDataService1.svc/Customers(1)</id>
    <title type="text">Customer</title>
    <updated>2009-11-21T01:47:49Z</updated>
    <author>
      <name />
    </author>
    <link rel="edit" title="Customer" href="Customers(1)" />
    <link
      rel="http://schemas.microsoft.com/ado/2007/08/dataservices/related/Issues"
      type="application/atom+xml;type=feed" title="Issues" href="Customers(1)/Issues" />
    <category term="CustomerIssueEntitiesModel.Customer"
      scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/scheme" />
    <content type="application/xml">
      <m:properties>
        <d:CustomerID m:type="Edm.Int32">1</d:CustomerID>
        <d:CompanyName m:null="true" />
        <d:PhoneNumber>(123) 123-1234</d:PhoneNumber>
        <d:EmailAddress>jonathan@acme.com</d:EmailAddress>
        <d:Address>123 Main Street</d:Address>
        <d:City>Beverly Hills</d:City>
        <d:Zip>90210</d:Zip>
      </m:properties>
    </content>
  </entry>
  <entry>
    <id>http://localhost:38588/WebDataService1.svc/Customers(2)</id>
    <title type="text">Customer</title>
    <updated>2009-11-21T01:47:49Z</updated>
    <author>
      <name />
    </author>
    <link rel="edit" title="Customer" href="Customers(2)" />
    <link
      rel="http://schemas.microsoft.com/ado/2007/08/dataservices/related/Issues"
      type="application/atom+xml;type=feed" title="Issues" href="Customers(2)/Issues" />
  </entry>
```

