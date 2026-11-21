

## 具有三个站点导航控件的页面

![](img/5851b0288f4f8850a77a096ee3768af3_364_0.png)

## ASP.NET 导航控件

| 控件 | 说明 |
| :--- | :--- |
| TreeView | 提供站点结构的分层视图。用户可以单击节点旁边的图标来展开或折叠节点。必须绑定到 SiteMapDataSource 控件。 |
| Menu | 创建水平或垂直菜单。必须绑定到 SiteMapDataSource 控件。 |
| SiteMapPath | 显示从应用程序根页面（主页）到当前页面的链接列表。不需要绑定到 SiteMapDataSource 控件。 |
| SiteMapDataSource | 将导航控件连接到 web.sitemap 文件指定的站点层次结构。位于工具箱的 Data 组中。 |

## 描述

- ASP.NET 在工具箱的 Navigation 组中提供 TreeView、Menu 和 SiteMapPath 控件。它还在工具箱的 Data 组中提供 SiteMapDataSource 控件。
- 网站的导航结构由名为 web.sitemap 的 XML 文件定义，该文件位于应用程序的根文件夹中。在使用任何导航控件之前，必须先创建此文件。

## 如何创建 web.sitemap 文件

在使用任何站点导航控件之前，必须在应用程序的根目录中创建 web.sitemap 文件。此文件使用 XML 定义构成应用程序的页面的层次结构。

如图 11-2 所示，可以通过选择 WEBSITE→添加新项命令并从模板列表中选择站点地图，将 web.sitemap 文件添加到应用程序中。然后，可以使用文本编辑器编辑此文件的内容。

web.sitemap 文件包含两种类型的 XML 元素：siteMap 和 siteMapNode。siteMap 元素是 XML 文件的根元素，在文件中应仅出现一次。通常不需要修改此元素。

相比之下，需要为要包含在导航控件中的网站中的每个页面创建 siteMapNode 元素。在 siteMapNode 元素中，指定页面的 URL（相对于应用程序的根文件夹）、作为菜单、站点路径或树中链接显示的页面标题，以及用作工具提示的页面描述。

要指示站点地图中页面的层次结构，需要嵌套 siteMapNode 元素。文件应仅包含一个表示站点主页的顶级 siteMapNode 元素。然后，可以在该 siteMapNode 的开始和结束标记之间嵌套其他元素。在每个 siteMapNode 元素中，URL 必须是唯一的。这意味着网站中的每个页面在站点地图中只能出现一次。

但是请注意，不必将网站中的所有页面都包含在站点地图文件中。相反，应仅包含希望通过站点导航控件提供的页面。例如，如果站点使用两页结账流程，可能不希望将第二个结账页面包含在站点地图文件中。这样，用户可以从菜单或树视图控件访问第一个结账页面，但无法访问第二个结账页面。

为了展示站点地图文件的工作原理，此图显示了图 11-1 中控件使用的 web.sitemap 文件的开头。如果将此文件中的 siteMapNode 元素与 TreeView 控件中列出的项进行比较，可以看到 siteMapNode 元素的嵌套如何指定站点的层次结构。

## siteMapNode 元素的属性

| 属性 | 说明 |
| :--- | :--- |
| Url | 页面的 URL，每个元素的值必须唯一。 |
| Title | 页面在菜单中显示的文本。 |
| Description | 页面的工具提示。 |

## 如何创建 web.sitemap 文件

- 选择 WEBSITE→添加新项命令，从可用模板列表中选择站点地图，然后单击添加。

## 从站点地图模板创建的 web.sitemap 文件

```
<?xml version="1.0" encoding="utf-8" ?>
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >
  <siteMapNode url="" title="" description="">
    <siteMapNode url="" title="" description="" />
    <siteMapNode url="" title="" description="" />
  </siteMapNode>
</siteMap>
```

## 图 11-1 控件使用的 web.sitemap 文件的开头

```
<?xml version="1.0" encoding="utf-8" ?>
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >
  <siteMapNode url="~/Default.aspx" title="Home"
    description="Home page.">
    <siteMapNode url="~/Shopping.aspx" title="Shopping"
      description="Shop for your favorite products.">
      <siteMapNode url="~/Order.aspx" title="Order Products"
        description="Order a product.">
      </siteMapNode>
    </siteMapNode>
    <siteMapNode url="~/Cart.aspx" title="Shopping Cart"
      description="View your shopping cart.">
    </siteMapNode>
    <siteMapNode url="~/Checkout1.aspx" title="Check Out"
      description="Complete your purchase.">
    </siteMapNode>
  </siteMapNode>
  <siteMapNode url="~/Categories.aspx" title="Categories"
    description="View our products by category">
    <siteMapNode url="~/Costumes.aspx" title="Costumes"
      ...
    ...
  </siteMapNode>
</siteMap>
```

## 描述

- web.sitemap 文件包含描述 ASP.NET 应用程序导航层次结构的 XML。
- 要创建站点地图，需要将 siteMapNode 元素嵌套在其他 siteMapNode 元素中。但是，不必将网站的所有页面都包含在站点地图中。

## 如何创建 SiteMapDataSource 控件

图 11-3 显示了如何创建 SiteMapDataSource 控件。一种方法是将此控件从工具箱的 Data 组拖动到页面。另一种方法是单击 TreeView 或 Menu 控件的智能标记，然后从出现的菜单中选择新建数据源。这将打开此图中所示的数据源配置向导对话框。然后，可以选择站点地图并单击确定以创建站点地图数据源。

要自定义站点地图数据源的行为，可以使用此图中列出的属性。例如，ShowStartingNode 属性确定 web.sitemap 文件中最高级别的 siteMapNode 元素是否包含在菜单或树中。通常，对于 TreeView 控件，将此属性保留为默认值 True；对于 Menu 控件，将其设置为 False。

StartFromCurrentNode 和 StartingNodeUrl 属性允许将 TreeView 或 Menu 控件绑定到站点地图的一部分。如果为 StartFromCurrentNode 属性指定 True，菜单或树将从当前页面开始。结果，树或菜单中将仅显示当前页面的子页面。StartingNodeUrl 属性允许选择站点地图中的任何节点作为菜单或树的起始节点。

## 数据源配置向导对话框

![](img/5851b0288f4f8850a77a096ee3768af3_368_0.png)

## 创建 SiteMapDataSource 控件的两种方法

- 将控件从工具箱的 Data 组拖动到页面。
- 单击 TreeView 或 Menu 控件的智能标记，然后在选择数据源下拉列表中选择新建数据源。

## SiteMapDataSource 控件的常用属性

| 属性 | 说明 |
|---|---|
| StartingNodeUrl | SiteMapDataSource 控件应将其用作起始节点的节点的 URL。 |
| ShowStartingNode | 设置为 False 以省略起始节点。默认值为 True。 |
| StartFromCurrentNode | 设置为 True 以从当前节点开始导航。默认值为 False，即从 web.sitemap 文件中指定的根节点开始导航。 |

## 默认的 SiteMapDataSource 控件

```
`<asp:SiteMapDataSource ID="SiteMapDataSource1" runat="server" />`
```

## 指定起始级别的 SiteMapDataSource 控件

```
`<asp:SiteMapDataSource ID="SiteMapDataSource1" runat="server" StartingNodeUrl="Categories.aspx" />`
```

## 描述

- 使用 SiteMapDataSource 控件将 TreeView 或 Menu 控件绑定到 web.sitemap 文件定义的导航结构。

