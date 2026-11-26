

### 图 11.11 创建嵌套导航列表（但样式尚不完善）。

![](img/3870a92c21cd6c467f898ec70773caaf_250_0.png)

为确保两组列表项都能获得适当的样式，请确保样式表选择器清晰地指示列表的层次结构。为此，请对第一级列表使用 #nav ul 和 #nav ul li 等条目，对第二级列表使用 #nav ul ul 和 #nav ul ul li 等条目。清单 11.4 显示了生成图 11.12 中所示菜单的新版本样式表条目和 HTML。

### 清单 11.4 列表中的多级垂直导航

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>About Us</title>
<style type="text/css">
body {
 font: 12pt Verdana, Arial, Georgia, sans-serif;
}
#nav {
 width:150px;
 float:left;
 margin-top:12px;
 margin-right:18px;
}
#content {
 width:550px;
 float:left;
}
#nav a {
    text-decoration: none;
}
#content a {
    text-decoration: none;
    font-weight: bold;
}
#nav ul {
    list-style: none;
    margin: 12px 0px 0px 0px;
    padding: 0px;
}
#nav ul li {
    border-bottom: 1px solid #ffffff;
}
#nav ul li a:link, #nav ul li a:visited {
    font-size: 10pt;
    font-weight: bold;
    display: block;
    padding: 3px 3px 3px 3px;
    background-color: #628794;
    color: #ffffff;
}
#nav ul li a:hover, #nav ul li a:active {
    font-size: 10pt;
    font-weight: bold;
    display: block;
    padding: 3px 3px 3px 3px;
    background-color: #6A64A8;
    color: #900000;
}
#nav ul ul {
    margin: 0px;
    padding: 0px;
}
#nav ul ul li {
    border-bottom: none;
}
#nav ul ul li a:link, #nav ul li a:visited {
    font-size: 8pt;
    font-weight: bold;
    display: block;
    padding: 3px 0px 3px 19px;
    background-color: #628794;
    color: #ffffff;
}
#nav ul ul li a:hover, #nav ul li a:active {
    font-size: 8pt;
    font-weight: bold;
    display: block;
    padding: 3px 0px 3px 18px;
    background-color: #6A64A8;
    color: #000000;
}
</style>
</head>

<body>
<div id="nav">
<ul>
<li><a href="#">Mission</a></li>
<li><a href="#">History</a></li>
<li><a href="#">Executive Team</a></li>
<ul>
<li><a href="#">&raquo; CEO</a></li>
<li><a href="#">&raquo; CFO</a></li>
<li><a href="#">&raquo; COO</a></li>
<li><a href="#">&raquo; Other Minions</a></li>
</ul>
</li>
<li><a href="#">Contact Us</a></li>
</ul>
</div>
<div id="content">
<h1>About Us</h1>
<p>On the introductory pages of main sections, it can be useful
to repeat the secondary navigation and provide more context,
such as:</p>
<ul>
<li><a href="#">Mission</a>: Learn more about our corporate
mission and philanthropic efforts.</li>
<li><a href="#">History</a>: Read about our corporate history
and learn how we grew to become the largest widget maker
in the country.</li>
<li><a href="#">Executive Team</a>: Our team of executives makes
the company run like a well-oiled machine (also useful for
mixing metaphors).</li>
<li><a href="#">Contact Us</a>: Here you can find multiple
methods for contacting us (and we really do care what you
have to say.</li>
</ul>
</div>
</body>
</html>
```

设置垂直导航样式的方式仅受您自身创造力的限制。您可以使用颜色、外边距、内边距、背景图片以及任何其他有效的 CSS 来创建非常灵活且易于修改的垂直导航。如果您在搜索引擎中输入 CSS 垂直导航，将找到成千上万个示例——它们都基于您在本章中学到的简单原则。

![](img/3870a92c21cd6c467f898ec70773caaf_253_0.png)

### 图 11.12 使用 CSS 创建两级垂直导航

## 使用 CSS 创建水平导航

导航课程始于垂直导航，因为当导航仍然看起来像您可能在纸上垂直书写的项目列表（如购物清单）时，将列表转换为导航的概念更容易理解。创建水平导航时，您仍然使用 HTML 列表元素，但不再为 <ul> 和 <li> 都使用 display 属性的 inline 值来实现垂直显示，而是改用 block 值。事情真的就这么简单。

清单 11.5 展示了一个带有水平导航的页面的起点。该包包含两个主要的 <div> 元素：一个用于页头，一个用于内容。页头 <div> 包含一个并排浮动的徽标 <div> 和导航 <div>。导航 <div> 中出现的列表对列表和列表项都将 display 属性设置为 inline。您可以在图 11.13 中看到这些元素及其位置。

### 清单 11.5 从列表创建基本水平导航

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>ACME Widgets LLC</title>
<style type="text/css">
body {
    font: 12pt Verdana, Arial, Georgia, sans-serif;
}
#header {
    width: auto;
}
#logo {
    float:left;
}
#nav {
    float:left;
}
#nav ul {
    list-style: none;
    display: inline;
}
#nav li {
    display: inline;
}
#content {
    width: auto;
    float: left;
    clear: left;
}
#content a {
    text-decoration: none;
    font-weight: bold;
}
</style>
</head>
<body>
<div id="header">
<div id="logo">
<img src="acmewidgets.jpg" alt="ACME Widgets LLC" />
</div>
<div id="nav">
<ul>
<li><a href="#">About Us</a></li>
<li><a href="#">Products</a></li>
<li><a href="#">Support</a></li>
<li><a href="#">Press</a></li>
</ul>
</div>
</div>
<div id="content">
<p><strong>ACME Widgets LLC</strong> is the greatest widget-maker
in all the land.</p>
<p>Don't believe us? Read on...</p>
<ul>
<li><a href="#">About Us</a>: We are pretty great.</li>
<li><a href="#Products">Our products are the best.</a></li>
<li><a href="#Support">Support</a>: It is unlikely you will need support, but we provide it anyway.</li>
<li><a href="#Press">Press</a>: Read what others are saying (about how great we are).</li>
</ul>
</div>
</body>
</html>
```

![](img/3870a92c21cd6c467f898ec70773caaf_255_0.png)

### 图 11.13 使用内联列表元素创建功能性（但不一定美观）的水平导航

修改此列表的显示完全通过 CSS 实现；HTML 本身中的内容结构已经设定。要实现所需的显示效果，请使用以下 CSS。首先，修改 id 为 nav 的 <div>，使其具有特定宽度、显示背景颜色和边框，并使用 85 像素的顶部外边距（以便它显示在徽标底部附近）。

```
#nav {
	float:left;
	margin: 85px 0px 0px 0px;
	width: 400px;
	background-color: #628794;
	border: 1px solid black;
}
```

<ul> 的定义与清单 11.5 中相同，只是 margin 和 padding 有所更改：

```
#nav ul {
	margin: 0px;
	padding: 0px;
	list-style: none;
	display: inline;
}
```

<li> 的定义与清单 11.5 中相同，只是它被赋予了 1.8em 的 line-height 值：

```
#nav li {
display: inline;
line-height: 1.8em;
}
```

链接样式与垂直导航中使用的相似；这些条目具有不同的 padding 值，但颜色和字体大小保持不变：

```
#nav ul li a:link, #nav ul li a:visited {
font-size: 10pt;
font-weight: bold;
text-decoration: none;
padding: 7px 10px 7px 10px;
background-color: #628794;
color: #ffffff;
}
```

```
#nav ul li a:hover, #nav ul li a:active {
font-size: 10pt;
font-weight: bold;
text-decoration: none;
padding: 7px 10px 7px 10px;
background-color: #6a6a48;
color: #000000;
}
```

将这些样式组合在一起，即可生成图 11.14 中所示的显示效果。

当用户将鼠标悬停在导航元素上时，背景和文本颜色的变化方式与用户在垂直导航菜单上悬停鼠标时相同。同样，如同您对垂直导航菜单所做的那样，您可以使用嵌套列表在水平菜单中创建下拉功能。自己试试吧！

