

```csharp
public void UpdateReservation(Reservation reservation)
{
    using (RoomReservationEntities data = new RoomReservationEntities())
    {
        data.Reservations.Attach(reservation);
        data.ObjectStateManager.ChangeObjectState(reservation,
        EntityState.Modified);
        data.SaveChanges();
    }
}
```

使用 ObjectDataSource，您可以定义方法来从 RoomReservationFactory 类中选择、更新、插入和删除数据，如图 40-24 所示。然后，数据源可以像以前使用 EntityDataSource 一样使用。

![](img/9fdff676649c44eb6299d9627f96c2c3_1326_0.png)

## 图 40-24

## 安全

ASP.NET Web 应用程序的另一个重要方面是使用身份验证和授权。在上一章中，已讨论了成员资格和角色 API。本章介绍在可用 Web 服务器控件的帮助下调用这些 API。

## 启用窗体身份验证

您可以通过从 Visual Studio 2012 启动 ASP.NET 配置工具来配置窗体身份验证。启动此工具还会创建 aspnetdb 数据库，如您在 `web.config` 文件中的连接字符串所见：

```
<connectionStrings>
    <clear />
    <add name="LocalSqlServer" connectionString="data source=(localDB)\\v11.0;
        Integrated Security=SSPI;AttachDBFilename=|DataDirectory|\\aspnetdb.mdf"
        providerName="System.Data.SqlClient" />
</connectionStrings>
```

使用此工具更改为 Internet 身份验证会添加身份验证配置，其中 mode 属性设置为 Forms。如果只允许授权用户，默认情况下，如果用户未经过身份验证，则请求文件 `login.aspx`。

```
<authorization>
    <deny users="?" />
</authorization>
<authentication mode="Forms" />
```

## 登录控件

除了 `Login.aspx` 页面外，还需要用于输入用户名和密码的控件，以及可能用于记住密码的复选框。登录控件提供了所有这些功能：

```
<asp:Login ID="Login1" runat="server" />
```

该控件使用多个 Label 控件显示用户信息、两个 TextBox 控件供用户输入、一个用于启用记住密码的 CheckBox、验证器控件，以及一个用于提交登录信息的 Button，该按钮使用预定义的 Elegant 格式（见图 40-25）。

![](img/9fdff676649c44eb6299d9627f96c2c3_1327_0.png)

## 图 40-25

要自定义登录控件，请设置其属性——例如，标题文本以及应为用户名和密码显示的文本，以及是否应显示“记住我”复选框。有几种预定义的样式方案可提供不同的外观。当然，您也可以使用自定义 CSS 对结果进行样式设置。如果这些格式设置不够，可以使用 LayoutTemplate 进行完全自定义。只有基本 UI 控件的 ID 必须保持不变。

单击“登录”按钮时，将触发 LoggingIn、LoggedIn 和 LoginError 事件。如果未添加事件处理程序，登录控件已使用 Membership.ValidateUser 方法验证用户。

> NOTE 成员资格 API 在第 39 章和第 22 章“安全”中介绍。

要允许使用示例应用程序注册匿名用户，将创建一个名为 anonymous 的子目录。该子目录包含一个允许匿名用户的 web.config 文件。此设置会替代父目录中 web.config 文件的设置：

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>
	<system.web>
		<authorization>
			<allow users="?" />
		</authorization>
	</system.web>
</configuration>
```

该子目录包含 ASP.NET 页面 RegisterUser.aspx，该页面仅在 form 元素中包含 CreateUserWizard 控件。CreateUserWizard 是一个简单的控件，用于询问用户创建新帐户所需的所有信息。图 40-26 显示了该控件的默认输出。

```
<asp:CreateUserWizard ID="CreateUserWizard1" runat="server">
	<WizardSteps>
		<asp:CreateUserWizardStep runat="server" />
		<asp:CompleteWizardStep runat="server" />
	</WizardSteps>
</asp:CreateUserWizard>
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1328_0.png)

## AJAX

Ajax 可通过异步回发和动态客户端网页操作来增强 Web 应用程序的用户界面。Ajax 术语由 Jesse James Garrett 创造，是 Asynchronous JavaScript and XML 的缩写。

> NOTE Ajax 不是首字母缩写词，因此不大写为 AJAX。但是，在产品名称 ASP.NET AJAX 中它是大写的，这是 Microsoft 对 Ajax 的实现，如“什么是 ASP.NET AJAX？”部分所述。

按定义，Ajax 涉及 JavaScript 和 XML。但是，Ajax 编程还需要使用其他技术，例如 HTML、CSS 和文档对象模型 (DOM)。如今，XML 不总是与 Ajax 一起用于在客户端和服务器之间传输数据。相反，JSON（JavaScript 对象表示法）被用作替代方案。与 XML 相比，它的开销更小。

当然，Ajax 最重要的部分是 XMLHttpRequest API。自 Internet Explorer 5 起，IE 就支持 XMLHttpRequest API 作为客户端和服务器之间执行异步通信的手段。这最初由 Microsoft 引入，作为通过 Internet 访问 Exchange 服务器上存储的电子邮件的技术，产品名为 Outlook Web Access。从那以后，它已成为 Web 应用程序中执行异步通信的标准方式，是 Ajax 启用的 Web 应用程序的核心技术。Microsoft 对此 API 的实现称为 XMLHTTP，它通过通常称为 XMLHttpRequest 协议的协议进行通信。

Ajax 还需要服务器端代码来处理部分回发和整页回发。这可以包括服务器控件事件的事件处理程序和 Web 服务。图 40-27 显示了这些技术在 Ajax Web 浏览器模型中如何配合使用，与“传统”Web 浏览器模型形成对比。

在 Ajax 之前，前一表中列出的前四种技术（HTML、CSS、DOM 和 JavaScript）被用于创建所谓的动态 HTML (DHTML) Web 应用程序。这些应用程序之所以引人注目，有两个原因：它们提供了更好的用户界面，并且通常只适用于一种 Web 浏览器。

## “传统”Web 浏览器模型

![](img/9fdff676649c44eb6299d9627f96c2c3_1329_0.png)

## Ajax Web 浏览器模型

![](img/9fdff676649c44eb6299d9627f96c2c3_1329_1.png)

## 图 40-27

自 DHTML 以来，标准有所改进，Web 浏览器对标准的遵循程度也有所提高。但是，仍然存在差异，Ajax 解决方案必须考虑到这些差异。这意味着大多数开发人员实施 Ajax 解决方案的速度相当缓慢。只有随着更抽象的 Ajax 框架（例如 ASP.NET AJAX）的出现，创建 Ajax 启用的网站才成为企业级开发的可行选择。

## 什么是 ASP.NET AJAX？

ASP.NET AJAX 是 Microsoft 对 Ajax 框架的实现，专门针对 ASP.NET Web Forms 开发人员。它是核心 ASP.NET Web Forms 功能的一部分。专门针对 ASP.NET AJAX 的网站是 http://ajax.asp.net，您可以在其中找到文档、论坛和示例代码，无论您使用哪个版本的 ASP.NET，都可能会发现这些内容很有用。

ASP.NET AJAX 提供以下功能：

- 服务器端框架，使 ASP.NET 网页能够响应部分页面回发操作
- ASP.NET 服务器控件，使实现 Ajax 功能变得容易
- HTTP 处理程序，使 ASP.NET Web 服务能够在部分页面回发操作中使用 JSON 序列化与客户端代码进行通信
- Web 服务，使客户端代码能够访问 ASP.NET 应用程序服务，包括身份验证和个性化服务
- 用于创建 ASP.NET AJAX 启用的 Web 应用程序的网站模板
- 客户端 JavaScript 库，为 JavaScript 语法提供多项增强，以及简化实现 Ajax 功能的代码

这些服务器控件和使其成为可能的服务器端框架统称为 ASP.NET Extensions。ASP.NET AJAX 的客户端部分称为 AJAX Library。ASP.NET

