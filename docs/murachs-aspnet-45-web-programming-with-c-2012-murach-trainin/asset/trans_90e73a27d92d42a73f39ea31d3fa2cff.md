

## 使用传统 URL 的 web.sitemap 文件

```
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >

<siteMapNode url="~/Default.aspx" title="Home">

<siteMapNode url="~/Shopping.aspx" title="Shopping">
<siteMapNode url="~/Order.aspx" title="Order Products" />
<siteMapNode url="~/Cart.aspx" title="Shopping Cart" />
<siteMapNode url="~/Checkout.aspx" title="Check Out" />
</siteMapNode>

<siteMapNode url="~/Categories.aspx" title="Categories">
<siteMapNode url="~/Costumes.aspx" title="Costumes" />
<siteMapNode url="~/Masks.aspx" title="Masks" />
<siteMapNode url="~/Props.aspx" title="Props" />
</siteMapNode>

<siteMapNode url="~/Support.aspx" title="Support">
<siteMapNode url="~/CustomerService.aspx" title="Customer Service" />
<siteMapNode url="~/ProductSupport.aspx" title="Product Support" />
<siteMapNode url="~/Map.aspx" title="Site Map" />
</siteMapNode>

<siteMapNode url="~/About.aspx" title="About Us"></siteMapNode>
</siteMapNode>
</siteMap>
```

## 使用 ASP.NET 路由的 web.sitemap 文件

```
<siteMap xmlns="http://schemas.microsoft.com/AspNet/SiteMap-File-1.0" >

<siteMapNode url="/" title="Home">

<siteMapNode url="/Shopping" title="Shopping">
<siteMapNode url="/Shopping/Order" title="Order Products" />
<siteMapNode url="/Shopping/Cart" title="Shopping Cart" />
<siteMapNode url="/Shopping/Checkout" title="Check Out" />
</siteMapNode>

<siteMapNode url="/Categories" title="Categories">
<siteMapNode url="/Categories/Costumes" title="Costumes" />
<siteMapNode url="/Categories/Masks" title="Masks" />
<siteMapNode url="/Categories/Props" title="Props" />
</siteMapNode>

<siteMapNode url="/Support" title="Support">
<siteMapNode url="/Support/Service" title="Customer Service" />
<siteMapNode url="/Support/Product" title="Product Support" />
<siteMapNode url="/Support/Map" title="Site Map" />
</siteMapNode>

<siteMapNode url="/About" title="About Us"></siteMapNode>
</siteMapNode>
</siteMap>
```

## 展望

如果你尝试使用导航控件和 ASP.NET 路由，你会很快发现它们有多有用。你还会发现 TreeView、Menu 和 SiteMapPath 控件包含本章未介绍的许多属性。但是，这些属性中的大多数旨在让你更改导航控件的外观，而不是它们的行为。因此，一旦你掌握了使用这些控件的基础知识，学习如何使用其他属性来调整它们的外观就不应该有任何困难。

## 术语

- 站点导航
- 面包屑
- 站点地图数据源
- 垂直菜单
- 水平菜单
- 静态菜单
- 动态菜单
- ASP.NET 路由
- 查询字符串
- 友好 URL
- SEO（搜索引擎优化）
- SEO 友好 URL
- 路由
- 路由集合
- 静态路由
- 动态路由
- PRG（Post-Redirect-Get）模式

## 摘要

- ASP.NET 的站点导航功能通过提供站点地图数据源控件和三个导航控件，简化了为网站提供导航的任务。
- Menu 控件创建一个静态菜单以及动态菜单，当你将鼠标悬停在包含子菜单项的项上时，动态菜单会展开。TreeView 控件以树结构显示网站的页面。SiteMapPath 控件显示一系列链接（即面包屑），这些链接从网站的主页指向当前页面。
- web.sitemap 文件使用 XML 标记来定义应用程序页面的层次结构。使用站点导航控件时需要此文件。
- Menu 控件和 TreeView 控件使用绑定到 web.sitemap 文件的 SiteMapDataSource 控件。SiteMapPath 控件直接绑定到 web.sitemap 文件，因此不需要站点地图数据源。
- ASP.NET 路由允许你为网站创建友好 URL。路由可以与站点导航控件配合使用，但不是必须的。
- 使用 ASP.NET 路由时，必须在应用程序启动时定义网站的路由。路由是一个 URL 模式，可以是静态的或动态的。
- 你通过使用 RouteTable 类的静态 Routes 属性的 MapPageRoute 方法，将网站的路由映射到其物理文件。
- 你可以通过使用页面的 RouteData 集合从友好 URL 中检索参数。你还可以将 URL 参数与数据源控件一起使用。
- ASP.NET 路由可能会导致静态资源路径出现问题。你可以通过将文件路径设置为相对于根目录来纠正此问题。
- ASP.NET 路由还可能导致页面的 URL 与其显示的数据不同步。你可以通过使用 PRG（Post-Redirect-Get）模式来纠正此问题。

## 练习 11-1 修改 Navigation 应用程序

在本应用程序中，你将审查、修复和增强本章中介绍的 Navigation 应用程序。它将 ASP.NET 路由和友好 URL 与三个导航控件结合使用。

开始之前，请记住，仅此一个应用程序的本地数据库已更改，因此 Products 表中的 ProductID 列定义为 varchar(10)，而不是 char(10)。这意味着，如果你尝试使用任何其他应用程序使用的数据库来运行此应用程序，它将无法工作。

### 打开、运行并审查 Shopping Cart 应用程序

- 1. 打开 aspnet45_cs 目录中的 Ex11CartNavigation 网站。然后，审查你感兴趣的任何文件，例如 Global.asax、Web.sitemap 或 Site.master 文件。

- 2. 启动应用程序并测试网站的 Order 页面，以查看页面是否使用了友好 URL，无论你是在 Default.aspx 页面（主页）上选择产品，还是在 Order 页面的下拉列表中选择产品。

- 3. 使用菜单和站点地图路径访问网站的其他页面，并注意 Cart 页面的格式混乱。然后，转到 Order 页面并单击“Go to Cart”按钮，你会发现 Cart 页面的格式有所改善，但它不再有站点地图路径，且浏览器地址栏中的 URL 是传统 URL，而不是友好 URL。

### 修复 Cart 页面

- 4. 要修复 Cart 页面，你需要更改 Order 页面上“Go to Cart”按钮的 PostBackUrl 属性，使其使用页面的友好 URL。执行此操作，然后再次测试应用程序。

- 5. 这修复了页面的 URL，但格式仍然混乱。要修复此问题，请使用 ResolveUrl 方法来解析标识 Cart 页面 CSS 样式表的 URL。现在，测试该更改。

- 6. 在 Cart 页面上，单击“Continue Shopping”按钮，并注意你还需要修复该按钮的 PostBackUrl 属性。现在，测试该更改。

### 增强 Menu 控件

- 7. 使用主页上 Menu 控件的智能标记菜单访问自动格式对话框，并移除已应用到菜单的格式。然后，测试该更改并注意格式现在由主页的 CSS 文件处理。

- 8. 使用自动格式功能将菜单的格式更改为色彩丰富方案，并测试该更改。

- 9. 向 Menu 控件的“About Us”项添加两个子菜单项。第一个应为“Our Mission”，并转到根目录中名为 Mission.aspx 的页面。第二个应为“Our History”，并转到根目录中名为 History.aspx 的页面。要使用传统 URL 执行此操作，只需将这些项添加到 web.sitemap 文件中。现在，进行并测试这些更改。

- 10. 要将新菜单项与友好 URL 一起使用，你需要将路由添加到 global.asax 文件，然后更改 web.sitemap 文件以使其使用友好 URL。对于 Mission.aspx 文件，使用 About/Mission 作为友好 URL。对于 History.aspx 文件，使用 About/History 作为友好 URL。现在，进行并测试这些更改。

### 自己尝试

- 11. 如果你感兴趣，请继续尝试任何导航控件的格式或行为。完成后，关闭应用程序。

