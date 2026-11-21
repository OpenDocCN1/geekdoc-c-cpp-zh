
## 创建导航栏的常用 CSS 类和 HTML5 data 属性

| Class | Description |
| :--- | :--- |
| navbar | 创建一个在较小视口中折叠的响应式菜单栏。 |
| navbar-default | 带有边框的水平栏中对单个导航项进行样式设置。 |
| navbar-alignment | 将导航项对齐到右侧或左侧。示例：navbar-right。 |
| -header, -nav, -brand | 标识并设置导航栏的头部、主体和品牌信息的样式。 |
| -toggle, -collapse, collapsed, collapse | 标识并设置导航栏中折叠和切换部分的样式。 |
| Attribute | Description |
| data-toggle | 如果设置为“collapse”，则使导航栏可折叠。 |
| data-target | 标识将被更改的 HTML 元素。 |

### 桌面宽度下的默认导航栏和移动宽度下的折叠导航栏

![](img/5cb033197cf93d63092d2de16fc45438_386_0.png)

```html
<div class="container">
<nav class="navbar navbar-default">
<div class="container-fluid">
<div class="navbar-header">
<button type="button" class="navbar-toggle collapsed"
data-toggle="collapse" data-target="#mainMenu">
<span class="sr-only">Toggle navigation</span>
<span class="icon-bar"></span>
<span class="icon-bar"></span>
<span class="icon-bar"></span>
</button>
<a class="navbar-brand" href="Default.aspx">Halloween Store</a>
</div>
<div class="collapse navbar-collapse" id="mainMenu">
<ul class="nav navbar-nav">
<li class="active"><a href="Default.aspx">Home</a></li>
<li><a href="Products.aspx">Products</a></li>
<li><a href="Cart.aspx">Cart</a></li>
</ul>
<ul class="nav navbar-nav navbar-right">
<li><a href="ContactUs.aspx">Contact Us</a></li>
<li><a href="AboutUs.aspx">About Us</a></li>
</ul>
</div>
</div>
</nav>
...
</div>
```

图 10-14 如何使用默认导航栏

## 如何使用静态、固定和反向导航栏

除了在上一主题中了解的默认导航栏之外，您还可以创建图 10-15 所示的静态、固定和反向导航栏。静态导航栏是显示在页面顶部，并且在向下滚动页面时会滚出视野的导航栏。相比之下，固定导航栏可以显示在页面顶部或底部，并且始终可见，即使在滚动时也是如此。与默认导航栏不同，默认导航栏跨越包含它们的元素的宽度，而静态和固定导航栏跨越视口的宽度。

静态和固定导航栏都可以像上一图所示一样设置为默认导航栏的样式，或设置为反向导航栏的样式。反向导航栏只是具有深色背景色和浅色前景色的导航栏，而不是浅色背景色和深色前景色。

本图中的表格显示了可用于创建所有三种导航栏的一些 Bootstrap CSS 类。随后的示例展示了静态导航栏、固定在屏幕底部的导航栏以及固定在屏幕底部的反向导航栏。

关于静态导航栏最需要注意的是，其 nav 元素被编码为页面容器 div 元素的同级元素，并且位于该 div 元素之前。相比之下，默认导航栏和固定导航栏的 nav 元素被编码为容器 div 的子元素。

将导航栏固定到屏幕顶部或底部时最需要知道的是，通常需要调整页面 body 元素的填充。如果不这样做，导航栏可能会覆盖页面顶部或底部的内容。例如，在本图中，body 下方已添加了 70 像素的填充。50 像素用于容纳导航栏的高度，另外 20 像素用于在页面内容和导航栏之间提供空间。

请注意，静态、固定或反向导航栏的其余 HTML 与上一图中默认导航栏所示相同。但是，在创建静态或固定导航栏时，您可能希望为 nav 元素内的 div 元素使用 container 类而不是 container-fluid 类。这是因为 container 类提供额外的左侧和右侧填充，为屏幕右侧的滚动条留出空间。您可以在本图的第二个示例中看到其工作原理。

虽然本图和上一图中的示例应该能让您有一个良好的开端，但您应该知道，导航栏的功能远不止此处所展示的内容。例如，您可以添加品牌图像、按钮、搜索表单等。有关更多信息，请参阅 Bootstrap 文档。

### 创建导航栏的更多 CSS 类

| Class | Description |
| :--- | :--- |
| navbar-static-top | 使导航栏的宽度与视口相同；当用户向下滚动时，它会滚出屏幕。 |
| navbar-fixed-top | 即使在用户滚动时，也使导航栏停留在屏幕顶部。除非在 body 顶部添加填充，否则它会覆盖其他内容。 |
| navbar-fixed-bottom | 即使在用户滚动时，也使导航栏停留在屏幕底部。除非在 body 底部添加填充，否则它会覆盖其他内容。 |
| navbar-inverse | 通过反转默认颜色来修改导航栏的外观。 |

### 显示在屏幕顶部的静态导航栏

![](img/5cb033197cf93d63092d2de16fc45438_388_0.png)

```
<nav class="navbar navbar-default navbar-static-top">...</nav>
<div class="container">...</div>
```

### 固定在屏幕底部的导航栏

![](img/5cb033197cf93d63092d2de16fc45438_388_1.png)

```
<div class="container">
<nav class="navbar navbar-default navbar-fixed-bottom">...</nav>
...
</div>
```

### 设置底部填充的规则集

```
body { padding-bottom: 70px; }
```

### 固定在屏幕底部的反向导航栏

![](img/5cb033197cf93d63092d2de16fc45438_388_2.png)

```
<nav class="navbar navbar-inverse navbar-fixed-bottom">...</nav>
```

## 如何使用 Bootstrap 主题

如您所知，您可以使用自定义样式覆盖 Bootstrap 提供的样式。在许多情况下，仅此就足以使您的网页看起来符合您的要求。但您也可以使用多种不同的主题覆盖 Bootstrap 样式，这些主题为网页上的元素提供备选样式。您将在接下来的两个主题中学习如何操作。

### 如何使用 bootstrap-theme 样式表

如第 3 章所述下载 Bootstrap NuGet 包时，会向 Content 文件夹添加四个 CSS 文件。这些文件在图 10-16 的表格中显示。到目前为止，您只使用了主 bootstrap 样式表。但是，您也可以使用 bootstrap-theme 样式表为页面上的元素应用额外样式。例如，在本图中，您可以看到在不使用和使用此样式表时警报的显示方式。虽然这里可能难以分辨，但 bootstrap-theme 样式表会为警报应用渐变效果，使其具有 3D 效果。要了解此样式表应用的样式的更多信息，可以参阅本图顶部显示的 URL 处的文档。

需要注意的是，bootstrap-theme 样式表并不取代主样式表。相反，它会增强主样式表。因此，您必须在主样式表的 link 标记之后编写其 link 标记。然后，如果您想覆盖任一 Bootstrap 样式表，请在它们之后编写指向您自己自定义样式表的 link 标记。您可以在本图的示例中看到其工作原理。

在下一图中，您将学习如何将第三方主题与 Bootstrap 配合使用。使用这些主题之一时，您应该知道 bootstrap-theme 样式表可能会干扰它们。因此，使用第三方主题时不应使用此样式表。

### bootstrap-theme 样式表文档的 URL

http://getbootstrap.com/examples/theme/

### 随 Bootstrap NuGet 包下载的 CSS 文件

| File | Description |
| --- | --- |
| bootstrap.css | 主 Bootstrap 样式表。 |
| bootstrap.min.css | 主 Bootstrap 样式表的压缩版本。 |
| bootstrap-theme.css | 可选的 Bootstrap 样式表，包含增强样式，例如按钮和警报的 3D 效果。 |
| bootstrap-theme.min.css | Bootstrap 主题样式表的压缩版本。 |

### 如何将 bootstrap-theme 样式表添加到网页中

```
<link href="Content/bootstrap.min.css" rel="stylesheet" />
<link href="Content/bootstrap-theme.min.css" rel="stylesheet" />
<link href="Content/site.css" rel="stylesheet" />
```

### 主样式表和 bootstrap-theme 样式表应用于警报的样式

![](img/5cb033197cf93d63092d2de16fc45438_390_0.png)

### 说明

- bootstrap-theme 样式表会随 Bootstrap NuGet 包自动下载。
- bootstrap-theme 样式表添加诸如渐变之类的样式，为警报和按钮提供 3D 效果。通常，主 Bootstrap 样式表的默认样式足以满足您的项目需求。
- 如果使用 bootstrap-theme 样式表，请务必将其 link 标记编码在主 Bootstrap 样式表标记之后，并在您自己的样式表标记之前。
- 如果使用下一图中所述的自定义主题，则不应使用 bootstrap-theme 样式表。

