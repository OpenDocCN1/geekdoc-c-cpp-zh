

<siteMapNode siteMapFile="introduction.sitemap" />
<siteMapNode siteMapFile="chapters.sitemap" />
<siteMapNode siteMapFile="appendix.sitemap" />
</siteMapNode>
</siteMap>

子站点地图文件的内容会在根 web.sitemap 文件中链接出现的精确位置，注入到数据的最终树形表示中。如果需要，子站点地图文件可以位于子目录中。siteMapFile 属性分配的值是文件在当前应用程序上下文中的虚拟路径。

请注意，在这种情况下，所有站点地图文件都由同一个站点地图提供程序组件处理——即默认的 XmlSiteMapProvider 组件。在上一节中，我们研究了一种场景，即使用不同的提供程序来处理站点地图的不同部分。这两个功能并不互斥，最终，你可以拥有一个跨越多个 .sitemap 文件的默认站点地图文件，其中部分内容由不同的提供程序提供。在这种情况下，正如你所见，自定义提供程序的所有设置都必须在 web.config 文件中设置。

## 保护 ASP.NET 站点地图

大多数网站都要求只允许特定成员查看某些页面。你应该如何在站点地图中指定这一点？最有效且高效的方法是使用角色。基本上，你将站点地图中的每个节点与一组授权角色关联起来，ASP.NET 基础结构保证未经授权的用户绝不会通过站点地图查看该页面。这种方法的优势在于，你只需定义一次角色并将其映射到用户（出于安全目的和会员管理），然后也可以将其用于站点地图。

一项称为站点地图安全修剪的功能提供了一种基于安全角色隐藏站点地图中导航链接的方法。安全修剪在站点地图提供程序和单个节点上启用，为网站提供特定于用户的视图。不过，它仅做此一事。每当站点地图的内容通过 TreeView 和 Menu 等分层 UI 控件显示时，它就会从视图中隐藏链接。但是，它不会阻止用户通过在浏览器地址栏中键入 URL 或从其他页面跟随链接来访问页面。为了确保未经授权的用户不访问页面，你需要配置角色并将其绑定到连接用户的标识。（参见第 19 章，“ASP.NET 安全”。）

默认情况下，对 .sitemap 文件的非编程访问受到保护，并会导致禁止资源 ASP.NET 异常。如果你计划替换默认站点地图配置并使用带有自定义扩展名的文件，请注意这一点。在这种情况下，请确保通过 IIS 明确禁止访问这些文件。为了进一步提高安全性，请将 NETWORK SERVICE 或 ASPNET（即 ASP.NET 运行时帐户）对这些自定义站点地图文件的访问权限设置为只读。如果将站点地图存储在数据库中，请配置任何涉及的表，使其只能被最少数量的帐户访问，并拥有最小可能的权限集。

> 注意 过大的站点地图文件会占用大量内存和 CPU。除了可能造成性能下降外，这种情况在托管环境中还构成潜在的安全风险。通过限制网站站点地图的大小，你可以更好地保护站点免受拒绝服务攻击。

## 本地化站点地图信息

站点地图中有几个属性可以本地化。它们是 Title、Description 和所有自定义属性。你可以使用显式或隐式表达式来本地化属性。不过，首先，你应该通过向 `<siteMap>` 节点添加布尔属性来启用本地化：

```
<siteMap enableLocalization="true">
...
</siteMap>
```

本地化站点地图属性包括将属性与 $Resources 表达式绑定。你可以显式将属性绑定到全局资源，也可以将其隐式关联到由本地资源键生成的值。以下是显式表达式的示例：

```
<siteMap enableLocalization="true">
<siteMapNode
url="~/Homepage.aspx"
title="$Resources:MyLocalizations,HomePage" />
...
</siteMap>
```

显式表达式是一个 $Resources 表达式，它指向全局 .resx 文件，并从中按名称提取值。如果 MyLocalizations.resx 文件包含名为 HomePage 的条目，则将读取该值并将其分配给属性。如果不存在，则隐式表达式将接管。

隐式表达式从本地资源文件中获取值。可本地化的 `<siteMapNode>` 与资源键关联，其所有可本地化属性都在 RESX 文件中定义为以下模式命名的条目：

```
[resourceKey].[Attribute]
```

以下站点地图片段展示了如何使用隐式表达式：

```
<siteMap enableLocalization="true">
<siteMapNode
resourceKey="Home"
url="~/Homepage.aspx"
description="default"
title="default" />
...
</siteMap>
```

在这种情况下，资源文件的名称与 .sitemap 文件相同，并加上 .resx 扩展名。在默认情况下，它将是 web.sitemap.resx。此文件预期包含名为 Home.description 和 Home.title 的条目。如果这些条目存在，则将使用它们的值来确定 title 和 description 属性的值。在隐式表达式的情况下，.sitemap 文件中可本地化属性可能具有的值被视为默认值，以便在本地化资源文件出现问题时使用。

![](img/d5885b58b7e505fdf2c39c12f41dce6f_382_0.png)

> 注意 .resx 文件包含默认区域性的资源值。要为特定语言和区域性（例如法语）指定资源，必须将扩展名更改为 fr.resx，因为 fr 是法语区域性的标识符。大多数语言和区域性都存在类似的前缀。

## 本地化站点导航结构

如果你想将导航结构适应特定的区域性，该怎么办？不幸的是，Url 属性无法以与 Title 和 Description 属性相同的方式在站点地图中本地化。如果你想更改 URL，或者也许更改站点的结构，则需要为每个受支持的区域性创建一个独立的站点地图，并在配置文件中注册所有站点地图：

```xml
<sitemap defaultProvider="XmlSiteMapProvider">
  <providers>
    <add name="DefaultSiteMap"
      type="System.Web.XmlSiteMapProvider"
      siteMapFile="default.sitemap" />
    <add name="FrenchSiteMap"
      type="System.Web.XmlSiteMapProvider"
      siteMapFile="fr.sitemap" />
    ...
    <add name="ItalianSiteMap"
      type="System.Web.XmlSiteMapProvider"
      siteMapFile="it.sitemap" />
  </providers>
</sitemap>
```

基本上，你拥有同一类型（XmlSiteMapProvider）的多个提供程序，但它们处理的是不同的站点地图文件。以编程方式访问站点地图信息时，可以指定要使用的站点地图。（我稍后会详细说明这一点。）

![](img/d5885b58b7e505fdf2c39c12f41dce6f_382_1.png)

> 注意 只要你使用默认提供程序和 XML 站点地图提供程序，就可以像之前讨论的那样使用 .resx 文件来本地化站点地图。如果你使用自定义提供程序（例如数据库驱动的提供程序），则完全负责设置本地化机制。

## 测试页面

大多数情况下，网站是由开发人员和设计师在缺乏可用性专家大量协助的情况下规划和创建的。因此，网站可能看起来很棒且内容丰富，但对于真实用户来说，使用起来可能仍然很困难。设计师和开发人员显然是网站的高级用户，但网站的目标受众也是如此吗？任何可用性检查清单中的基本项目都必须是“在真实用户身上测试网站”。

除此之外，你还面临着确保每个页面都按预期运行并按预期响应用户请求的问题。这是测试的另一个方面——绝对是更偏向开发人员的一个方面。

为了有效地在真实用户身上测试网站并测试页面的功能，需要工具。帮助测试网页的工具是行业中一个热门的新领域。

## 测试页面逻辑

ASP.NET Web Forms 页面是由视图模板（ASPX）和代码隐藏类共同作用的结果。代码隐藏类负责页面要暴露的任何逻辑。测试代码隐藏类需要在编写代码时考虑可测试性，然后使用单元测试工具，例如 Microsoft Visual Studio 2010 中集成的 MSTest 环境。（在第 12 章“自定义控件”中，我将回到设计原则和可测试性。）

页面的逻辑还负责发送到浏览器的实际标记。这个标记是什么？它是相对静态的吗？还是富含 JavaScript 和动态行为？如果你认为页面的结构很简单或只是静态的，那么确保视图模板中将正确数据分配给服务器控件可能就足够了。从一堆单元测试中弄清楚这一点并不难。

如果页面的结构可能取决于运行时条件或参数而有所不同，那么你可能需要寻找一些有助于测试 Web 应用程序前端的工具。

## 测试页面的客户端行为

测试 Web 应用程序的前端超出了经典单元测试的范围，需要专用工具。在这方面，ASP.NET Web Forms 与 ASP.NET MVC 甚至 Java 或 PHP Web 应用程序并无太大区别。

你需要一个工具，允许你以编程方式定义典型用户操作序列，并观察生成的 DOM 树。换句话说，你想在用户执行给定的一系列操作时测试响应的布局和内容。

