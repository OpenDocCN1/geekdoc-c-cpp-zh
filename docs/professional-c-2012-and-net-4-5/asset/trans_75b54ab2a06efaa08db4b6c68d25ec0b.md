

运行应用程序时，HTML 代码将与母版页和内容页合并，如图 40-6 所示。

## 从内容页定义母版页内容

使用占位符和内容控件来定义页面内容是一个非常强大的选项。但是，有时您只需要替换母版页中的几个项目，或更改一些内容。您可以通过使用页面对象的 Master 属性，从内容页访问其母版页。

以下代码片段通过使用 Page 的 Master 属性（返回 MasterPage 对象），然后使用 FindControl 方法来确定应设置内容的位置，从母版页访问名为 LabelBottom 的 Label 控件：

```
protected void Page_Load(object sender, EventArgs e)
{
    Label label = Master.FindControl("LabelBottom") as Label;
    if (label != null)
        label.Text = "Hello from the content page";
}
```

与您在跨页面回发的强类型访问中所见类似，母版页也支持强类型访问。接下来，使用母版页代码隐藏文件 Company.Master.cs，定义了属性 LabelBottomText，以允许对 LabelBottom 控件的 Text 属性进行读写访问：

```
public string LabelBottomText
{
    get
    {
        return LabelBottom.Text;
    }
    set
    {
        LabelBottom.Text = value;
    }
}
```

要定义强类型母版页，可以将 MasterType 指令应用于内容页：

```
<%@ Page Title="" Language="C#" MasterPageFile="~/Company.Master"
    AutoEventWireup="true" CodeBehind="ReserveRoom.aspx.cs"
    Inherits="Meeting.ReserveRoom" %>
<%@ MasterType VirtualPath="~/Company.Master" %>
```

现在访问母版页的代码可以简化为直接使用定义的属性：

```
protected void Page_Load(object sender, EventArgs e)
{
    Master.LabelBottomText = "Hello from the content page";
}
```

![](img/9fdff676649c44eb6299d9627f96c2c3_1313_0.png)

图 40-6

> 注意 如果内容页应使用多个母版页，也可以对母版页进行强类型访问。为此，可创建一个从 MasterPage 类派生的自定义基类，以定义内容页所需的属性。使用 MasterType 指令引用母版页以进行强类型访问时，可以使用 TypeName 属性代替 VirtualPath。

## 导航

让我们添加一些导航内容，以便在 Web 应用程序的不同页面之间导航。ASP.NET 提供了可与 Menu 和 SiteMapPath 控件一起使用的站点地图。

### 站点地图

Web 应用程序的结构可以在站点地图文件中描述。要创建站点地图，Visual Studio 2012 提供了一个站点地图项模板，用于创建名为 Web.sitemap 的文件。以下代码显示了示例站点地图文件：siteMap 是根元素，可以包含 siteMapNode 元素的层次结构。siteMapNode 定义其访问的 url 的属性、与菜单一起显示的 title 以及用于工具提示的 description：

```
<?xml version="1.0" encoding="utf-8" ?>
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >
    <siteMapNode url="~/Default.aspx" title="Home"
        description="Professional C# 2012 Demo Web Application">
        <siteMapNode url="MeetingRoom.aspx" title="Meeting Rooms" description="**" >
            <siteMapNode url="~/ReserveRoom.aspx" title="Reserve a Room" />
            <siteMapNode url="~/CancelRoom.aspx" title="Cancel a Room" />
        </siteMapNode>
        <siteMapNode url="~/Accounts.aspx" title="Accounts">
            <siteMapNode url="~/RegisterUser.aspx" title="Register User" description="**" />
        </siteMapNode>
    </siteMapNode>
</siteMap>
```

除了示例中使用的属性外，siteMapNode 还提供本地化和角色支持。对于本地化，使用 resourceKey 来指定用于菜单标题和工具提示的资源。roles 属性用于指定仅允许属于指定角色的用户访问。

> 注意 本地化资源在第 28 章中介绍。

> 注意 ASP.NET 站点地图与爬虫用于查找网站链接的 XML 站点地图不同。ASP.NET 站点地图是导航控件使用的数据源，它与 ASP.NET 的某些功能（如数据绑定）配合良好。它无法直接从客户端访问。相反，XML 站点地图可从客户端访问，并为爬虫使用不同的语法，该语法在 http://www.sitemaps.org 上说明。

### Menu 控件

Web 站点地图由 Menu 控件使用。要为 Menu 控件填充内容，只需添加 SiteMapDataSource。默认情况下，SiteMapDataSource 使用名为 web.sitemap 的站点地图文件。Menu 控件通过 DataSourceID 属性引用数据源（代码文件 Company.Master）：

```
<div class="left">
<asp:ContentPlaceHolder ID="leftContent" runat="server">
<asp:Menu ID="Menu1" runat="server" DataSourceID="SiteMapDataSource1" >
</asp:Menu>
<asp:SiteMapDataSource ID="SiteMapDataSource1" runat="server" />
</asp:ContentPlaceHolder>
</div>
```

> 注意 站点地图基于提供程序模型，类似于 Membership、Roles 和 Profiles。您还可以创建从基类 SiteMapProvider 派生的自定义提供程序。XmlSiteMapProvider 是 .NET Framework 中唯一的具体站点地图提供程序。XmlSiteMapProvider 从基类 StaticSiteMapProvider 派生，而 StaticSiteMapProvider 又从 SiteMapProvider 派生。您可以在第 39 章“Core ASP.NET”中阅读更多有关 ASP.NET 提供程序模型的内容。

Menu 控件如图 40-7 所示。默认情况下，该控件使用 ul、li 和 a 元素创建 HTML 列表内容。结果完全可自定义。RenderingMode 属性可以设置为 List 或 Table，分别创建列表或表元素；项目可以静态或动态显示；可以使用 Orientation 属性配置水平或垂直显示；并且可以设置颜色、样式和 CSS 类。

![](img/9fdff676649c44eb6299d9627f96c2c3_1315_0.png)

### Menu 路径

SiteMapPath 控件是一个面包屑控件，用于指示当前位置，并提供如何在树中返回的信息：

```
<div class="top">
<asp:ContentPlaceHolder ID="topContent" runat="server">
<asp:SiteMapPath ID="SiteMapPath1" runat="server"></asp:SiteMapPath>
</asp:ContentPlaceHolder>
</div>
```

图 40-8 显示了 Web 页面“预订房间”上的 SiteMapPath 控件。

![](img/9fdff676649c44eb6299d9627f96c2c3_1315_1.png)

## 验证用户输入

ASP.NET Web Forms 包含多个验证控件，可在客户端和服务器上提供验证。在客户端验证输入只是为了用户方便，因为他可以更快地看到验证结果，而无需将数据发送到服务器。但是，您永远不能信任来自客户端的输入，需要在服务器上再次验证数据。

### 使用验证控件

为了演示验证的实际效果，本节创建了 ValidationDemo.aspx 页面。最初，此页面包含两个 Label 控件、两个 TextBox 控件（名为 textName 和 textEmail）以及一个 Button 控件。用户需要输入姓名和电子邮件地址，后者应进行验证。可用于此场景的验证控件是 RequiredFieldValidator 和 RegularExpressionValidator。

所有验证控件都派生自基类 BaseValidator，因此具有 ControlToValidate 属性（需要设置为验证控件所覆盖的 TextBox 控件）和 ErrorMessage 属性（定义在输入无效时显示的文本）。以下代码片段显示了连接到 TextBox 控件的验证控件，并设置了 ErrorMessage 属性。名为 TextEmail 的 TextBox 控件有两个验证控件：一个 RequiredFieldValidator 和一个关联的 RegularExpressionValidator。使用 RegularExpressionValidator 时，设置 ValidationExpression 属性以验证电子邮件地址是否有效。图 40-9 所示的正则表达式编辑器包含一组预定义的正则表达式，其中一个是 Internet 电子邮件地址。当然，您也可以添加自定义正则表达式。

| 姓名： | <asp:TextBox ID="TextName" runat="server"></asp:TextBox> <asp:RequiredFieldValidator ID="RequiredFieldValidator1" runat="server" ControlToValidate="TextName" ErrorMessage="Name required"></asp:RequiredFieldValidator> |
|---|---|
| 电子邮件： | <asp:TextBox ID="TextEmail" runat="server"></asp:TextBox> <asp:RequiredFieldValidator ID="RequiredFieldValidator2" runat="server" ControlToValidate="TextEmail" Display="Dynamic" ErrorMessage="Email required"></asp:RequiredFieldValidator> <asp:RegularExpressionValidator ID="RegularExpressionValidator1" runat="server" ControlToValidate="TextEmail" Display="Dynamic" ErrorMessage="Please enter an email" ValidationExpression="\w+([-+.']\w+)*@\w+([-.]\w+)*\.\w+([-.]\w+)*"></asp:RegularExpressionValidator> |
| | <asp:Button ID="Button1" runat="server" Text="Register" /> |

在图 40-10 中，未输入姓名且电子邮件地址无效。因此，应用了两个验证控件：与 TextName 控件关联的 RequiredFieldValidator 和与 TextEmail 控件关联的 RegularExpressionValidator。将显示这两个验证控件的错误消息。对于连接到 TextEmail 控件的 RequiredFieldValidator，Display 属性设置为 Dynamic。这是必要的，以便将 RequiredFieldValidator 的错误消息排列在 RequiredFieldValidator 的位置。否则，该空间将为空。

![](img/9fdff676649c44eb6299d9627f96c2c3_1316_0.png)

![](img/9fdff676649c44eb6299d9627f96c2c3_1316_1.png)

### 使用验证摘要

如果不希望将错误消息与输入控件一起显示，而是希望在页面上显示摘要信息，您只需添加

