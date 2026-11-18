

虽然其中几个项目是呈现性的（例如，white、style1、msnormal），但其他项目构成了 HTML5 规范中包含的元素（footer、nav、header）。

那么，为什么要使用这些新元素呢？HTML5 允许你为内容赋予语义含义，因此，例如，如果页面上有导航，可以使用 nav 元素，因为该元素为其内容提供了含义。

## 初学者食谱：使用 header 元素创建网站页眉

让我们从典型网页的顶部开始。

header 元素通常是网页上的第一个元素，通常包含徽标、网站名称或主站点导航等内容。它在一个页面上可以使用多次，如将讨论的那样，它可用于特定部分的导航，而不仅仅是整个页面。搜索表单或目录等内容可以包含在 header 元素中。以下是一个基本示例：

```
<header>
  <img alt="HTML5 Cookbook logo" src="logo.png" />
  <h1><a href="http://*">HTML5 Cookbook</a></h1>
</header>
```

如 HTML5 规范所述，header 元素可以包含导航辅助功能，因此图 1.2 中的元素可以使用包含徽标、主导航链接和搜索表单的 header 进行标记。但取决于网站的设计，这可能意味着你需要在 header 外部标记 nav，这也是可以的。

header 元素的可能内容如下，其中几项在图 1.2 中显示：

- 徽标
- 网站名称/标题
- 网站副标题
- 搜索表单
- 主导航

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_35_0.png)

图 1.2 带有站点标题、徽标、搜索和导航区域的典型 header 元素

每个页面不限于只有一个 header 元素，它也不必位于页面顶部。如我们将在后文详细说明，如果页面上有多个标题，可以考虑将这些标题放在 header 元素中。你也可以在一个页面上使用多个 h1 标签，因此可能会出现类似清单 1.2 的情况（你将在本章后面了解 article 元素）。

### 清单 1.2 在一个页面上使用多个 header

```
<article>
<header>
<h1><a href="#*">Chapter 1</a></h1>
<p>11.11.2011</p>
</header>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames
ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget,
tempor sit amet, ante.</p>
</article>
<article>
<header>
<h1><a href="#*">Chapter 2</a></h1>
<p>11.12.2011</p>
</header>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames
ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget,
tempor sit amet, ante.</p>
</article>
<article>
<header>
<h1><a href="#*">Chapter 3</a></h1>
<p>11.13.2011</p>
</header>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac
turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget,
tempor sit amet, ante.</p>
</article>
```

清单 1.2 中的代码将生成图 1.3 所示的显示效果。

你也可以在 header 元素中放置作者和日期。但是，HTML5 规范建议作者信息更适合 footer 元素。

如果 header 元素中只有一个标题（h1-h6），则无需使用 header；单独使用 h1-h6 即可。

### 第 1 章

11.11.2011

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor sit amet, ante. Donec eu libero sit amet quam egestas semper. Aenean ultricies mi vitae est. Mauris placerat eleifend leo. Quisque sit amet est et sapien ullamcorper pharetra. Vestibulum erat wisi, condimentum sed, commodo vitae, ornare sit amet, wisi. Aenean fermentum, elit eget tincidunt condimentum, eros ipsum rutrum orci, sagittis tempus lacus enim ac dui. Donec non enim in turpis pulvinar facilisis. Ut felis. Praesent dapibus, neque id cursus faucibus, tortor neque egestas augue, eu vulputate magna eros eu erat. Aliquam erat volutpat. Nam dui mi, tincidunt quis, accumsan porttitor, facilisis luctus, metus

### 第 2 章

11.12.2011

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor sit amet, ante.

### 第 3 章

11.13.2011

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor sit amet, ante.

图 1.3 一个页面上的多个 header 元素（未应用样式）

## 初学者食谱：使用 hgroup 元素分组标题

使用另一个新的 HTML5 元素 hgroup 元素，你可以为 header 元素添加更多信息。

此元素用于分组多个相关的 h1–6 标题。因此，如果你的网站有副标题，可以使用清单 1.3 中所示的元素，它会生成图 1.4 中的布局。虽然这是一个有用的分组选项，但 hgroup 主要用于告诉文档大纲（我们将在后面讨论）哪个标题最重要。在清单 1.3 中，文档大纲将排除除最高级别标题外的所有标题，在此例中为 h1。

### 清单 1.3 排除除 h1 外的所有标题

```
<header>
<hgroup>
<h1><a href="*#">HTML5 Cookbook</a></h1>
<h2>Delicious HTML5 recipes</h2>
</hgroup>
</header>
```

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_38_0.png)

在清单 1.3 中，h2 与 h1 的内容相关，因此在此示例中可以使用 hgroup。如果只有一个 h1-h6 标题，则无需使用 hgroup。

## 初学者食谱：使用 nav 元素创建导航

顾名思义，nav 元素用于导航内容。它用于链接到站点内的其他页面或页面的其他部分（例如目录）。

nav 最常见的用途是网站的主导航。通常使用无序列表来编写导航代码，如清单 1.4 所示。

### 清单 1.4 标记导航的传统方式

```html
<ul id="nav">
<li><a href="*">Home</a></li>
<li><a href="*">About</a></li>
<li><a href="*">Meet the team</a></li>
<li><a href="*">News</a></li>
<li><a href="*">Contact</a></li>
</ul>
```

在 HTML5 中创建 nav 元素时，此代码变化不大。图 1.5 的代码将类似于清单 1.5 中所示的内容。

### 清单 1.5 HTML5 中的导航标记

```html
<nav>
<ul>
<li><a href="*">Home</a></li>
<li><a href="*">About</a></li>
<li><a href="*">Meet the team</a></li>
<li><a href="*">News</a></li>
<li><a href="*">Contact</a></li>
</ul>
</nav>
```

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_39_0.png)

图 1.5 站点范围内的导航，位于 nav 元素内

你也可以将 nav 放在 header 中，如清单 1.6 所示，因为 header 允许介绍性和导航性内容。但是，它不必位于 header 中，有时其位置可能取决于样式问题。在页面底部的 footer 中看到导航菜单也很常见，有时会复制主站点导航。

### 清单 1.6 header 元素内的 nav 元素

```
<header>
<h1>My super HTML5 site!</h1>
<nav>
<ul>
<li><a href="*">Home</a></li>
<li><a href="*">About</a></li>
<li><a href="*">News</a></li>
<li><a href="*">Contact us</a></li>
</ul>
</nav>
</header>
```

不需要将页面上的所有链接都放在 nav 元素中。HTML5 规范警告称，只有“主要导航”块才被认为适合 nav 元素。

在新闻或博客网站上，常见的做法是在侧边栏中放置指向文章和其他页面的链接。清单 1.7 中的标记用于生成图 1.6 所示的元素。

### 清单 1.7 单个 nav 元素中的多个导航组

```
<nav>
<h2>Shared</h2>
<ul>
<li><a href="*">Pellentesque habitant</a></li>
<li><a href="*">Morbi tristique senectus</a></li>
```

