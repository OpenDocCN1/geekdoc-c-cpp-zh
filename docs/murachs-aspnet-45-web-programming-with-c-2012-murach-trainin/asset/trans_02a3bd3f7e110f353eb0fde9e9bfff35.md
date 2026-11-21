

## 主页中 form 元素的 aspx 代码

```
<form id="form1" runat="server">
    <aside>
        <nav>
            <asp:Menu ID="Menu1" runat="server" DataSourceID="SiteMapDataSource1"
                DynamicHorizontalOffset="2" StaticSubMenuIndent="10px"
                BackColor="#F7F6F3" Font-Names="Verdana" Font-Size="0.8em"
                ForeColor="#7C6F57">
                <StaticSelectedStyle BackColor="#5D7B9D" />
                <StaticMenuItemStyle HorizontalPadding="5px" VerticalPadding="2px" />
                <StaticHoverStyle BackColor="#7C6F57" Font-Bold="True"
                    ForeColor="White" />
                <DynamicHoverStyle BackColor="#7C6F57" Font-Bold="True"
                    ForeColor="White" />
                <DynamicMenuStyle BackColor="#F7F6F3" />
                <DynamicSelectedStyle BackColor="#5D7B9D" />
                <StaticHoverStyle BackColor="#7C6F57" Font-Bold="True"
                    ForeColor="White" />
                <StaticSelectedStyle BackColor="#5D7B9D" />
                <DynamicHoverStyle BackColor="#7C6F57" Font-Bold="True"
                    ForeColor="White" />
                <StaticSelectedStyle BackColor="#5D7B9D" />
                <DynamicMenuStyle BackColor="#F7F6F3" />
                <DynamicSelectedStyle BackColor="#5D7B9D" />
                <DynamicHoverStyle BackColor="#7C6F57" Font-Bold="True"
                    ForeColor="White" />
                <StaticSelectedStyle BackColor="#5D7B9D" />
                <VerticalPadding="2px"/>
            </asp:Menu>
            <asp:SiteMapDataSource ID="SiteMapDataSource1" runat="server"
                ShowStartingNode="False" />
        </nav>
    </aside>
    <section>
        <asp:SiteMapPath ID="SiteMapPath1" runat="server" Font-Names="Verdana"
            Font-Size="0.8em" PathSeparator=" : ">
            <CurrentNodeStyle Font-Names="#333333" ;> <CurrentNodeStyle>
            <NodeStyle Font-Bold="True" ForeColor="#7C6F57" />
            <PathSeparatorStyle Font-Bold="True" ForeColor="#5D7B9D" />
            <PathSeparatorStyle>
            <RootNodeStyle Font-Bold="True" ForeColor="#5D7B9D" />
            <RootNodeStyle>
        </asp:SiteMapPath>
    </section>
    <asp:ContentPlaceHolder id="formPlaceholder" runat="server">
        <asp:ContentPlaceHolder>
    </section>
</form>
```

## 描述

- 导航控件必须放置在 form 元素内。
- Menu 和 SiteMapPath 控件的样式是由 AutoFormat 功能中提供的 Professional 方案生成的。
- 将 AutoFormat 功能生成的样式移至 skin 和 CSS 文件中是一种良好做法。

## 如何使用 ASP.NET 路由

ASP.NET 路由是一项功能，可让你为网站的页面使用友好 URL。该功能提供多种优势，可以与网站导航控件配合使用，也可以单独使用。

### ASP.NET 路由和友好 URL 简介

如第 1 章所学，URL 由多个部分组成，包括协议、域名、路径和文件名。同样，如第 8 章所学，在网站页面之间传递数据的一种方法是使用 URL 编码，将查询字符串编码在 URL 末尾。图 11-7 中的第一个示例对此进行了说明。

相比之下，使用 ASP.NET 路由时，页面之间传递的数据将成为友好 URL 的一部分。本图中的第二个示例对此进行了说明。此处，参数为 cat01，用于标识数据库中具有该 ID 的网站产品。

友好 URL 的主要优势之一是改进搜索引擎优化（SEO）。这就是为什么友好 URL 有时被称为 SEO 友好 URL。SEO 的改进之所以发生，是因为所有使用友好 URL 的页面都会被搜索引擎存档。相比之下，大多数搜索引擎不会存档传统 URL 中的查询字符串。

例如，在本图中，带查询字符串的传统 URL 为：http://halloweenstore.com/Order.aspx?ProductID=cat01 但是，大多数搜索引擎只会存档其中的这部分：http://halloweenstore.com/Order.aspx

相比之下，所有友好 URL 都会被存档。

友好 URL 还能使用户受益，因为它们更易于阅读和记忆。例如，你可以想象客户将本图中的第二个 URL 输入浏览器地址栏，但很难想象他会输入第一个 URL。

友好 URL 的第三个优势是，它们让 Web 开发人员可以组织物理文件，而无需担心网站的导航结构。相比之下，使用传统 URL 时，物理文件必须反映导航结构。例如，如果你希望 Costumes 页面位于 Categories 页面的子菜单中，则必须将 Categories.aspx 文件放在根目录中，并将 Costumes.aspx 文件放在 Categories 目录中。

本图中的两个页面和表格展示了友好 URL 的工作原理。在表格中，你可以看到友好 URL 与网站的目录结构无关。例如，不存在包含 Costumes 页面的 Categories 目录。相反，Categories.aspx 和 Costumes.aspx 文件都位于根目录中。同样，不存在名为 Shopping 且包含 Order 页面的目录。相反，Order.aspx 文件位于根目录中。最后，不存在 cat01 或 hippie01 的目录。相反，它们是添加到 URL 末尾的产品 ID。

## 购物车应用程序中的友好 URL

![](img/5851b0288f4f8850a77a096ee3768af3_376_0.png)

**带查询字符串参数的 URL**

```
http://halloweenstore.com/Order.aspx?ProductId=cat01
```

**带相同参数的友好 URL**

```
http://halloweenstore.com/Shopping/Order/cat01
```

### 友好 URL 的优势

- 它们改进搜索引擎优化，因为带参数的友好 URL 会被搜索引擎存档。
- 用户更易于阅读和记忆。
- 它们允许开发人员使用不依赖于网站目录结构的 URL。

### 购物车应用程序中的友好 URL 及其实际文件路径

| 友好 URL | 实际文件路径 |
| :--- | :--- |
| /Categories/ | /Categories.aspx |
| /Categories/Costumes | /Costumes.aspx |
| /Shopping/Order/cat01 | /Order.aspx |
| /Shopping/Order/hippie01 | /Order.aspx |

## 如何创建路由集合

ASP.NET 路由框架使 ASP.NET 应用程序中的友好 URL 成为可能。该路由框架最初是为 ASP.NET MVC 开发的，但从 ASP.NET 3.5 开始，它也可用于 Web Forms 项目。

要使用路由框架，必须首先映射应用程序的路由。路由是标识页面的 URL 模式，路由可以是静态的，也可以是动态的。区别在于，静态路由始终相同，例如 Shopping/Cart，而动态路由至少包含一个表示 URL 参数的占位符，例如 Shopping/Order/cat01。

要映射应用程序的路由，请使用 RouteTable 类的 Routes 属性。该属性是一个 RouteCollection 对象，用于存储应用程序的所有路由。要向此集合添加路由，请使用 Routes 属性（RouteCollection 对象）的 MapPageRoute 方法。

该方法的常用参数在图 11-8 的表格中总结。前三个参数是静态路由所必需的，但所有五个参数都可用于动态路由。要为第五个参数提供默认值，需要创建一个 RouteValueDictionary 对象并为其赋值。

本图说明了为应用程序创建路由集合的标准过程。在此，你可以看到映射路由的代码始于 global.asax 文件中的 Application_Start 事件处理程序。但是，要使其正常工作，必须导入 System.Web.Routing 命名空间。

事件处理程序中的典型代码只是调用名为 RegisterRoutes 的方法，并将 RouteTable 类的 Routes 属性作为参数传递给该方法。然后，在 RegisterRoutes 方法中，使用 Routes 属性的 MapPageRoute 方法来映射路由。在此示例中，RegisterRoutes 方法编写在 global.asax 文件中，但也可以在单独的类中。

但是，请注意，RegisterRoutes 方法应首先执行 Routes 属性的 Ignore 方法。这会告诉路由框架忽略 ASP.NET 使用的任何 .axd 资源文件。这样，ASP.NET 路由就不会干扰其他 ASP.NET 功能。此代码行在 ASP.NET MVC 项目中默认出现，并且必须位于任何映射代码之前。

在 RegisterRoutes 方法的下一条语句中，你可以看到如何编码静态路由。它由路由名称、路由的友好 URL 以及路由映射到的物理文件的 URL 组成。在此示例中，Shopping/Cart 是友好 URL，它将调用应用程序根目录中的 Cart.aspx 文件。

相比之下，此方法中的最后一条语句用于动态路由。在此，友好 URL 包含一个名为 productID 的参数，该参数用大括号括起来，并映射到根目录中的 Order.aspx 文件。然后，第五个参数为此参数提供空字符串的默认值。为此，它创建一个新的 RouteValueDictionary 对象，以 productID 为键，空字符串为值。因此，当调用路由且未向其传递值时，空字符串即为该参数的默认值。

