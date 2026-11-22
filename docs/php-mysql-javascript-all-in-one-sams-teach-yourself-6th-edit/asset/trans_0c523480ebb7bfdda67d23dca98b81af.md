

位于底部。你将在本课后面了解更多关于元素 z-index 的信息。现在，让我们来看看如何精确控制样式规则是使用相对定位还是绝对定位。

特定样式规则使用的定位类型（相对或绝对）由 position 属性决定，该属性可取以下四个值之一：

- static—根据内容的正常流进行默认定位
- relative—元素相对于其正常位置定位，使用下面讨论的偏移属性
- absolute—元素相对于其最近的祖先元素定位，如果没有祖先元素，则根据页面的正常流定位
- fixed—元素相对于视口固定定位——这种定位类型用于随页面滚动的图片（仅为示例）

指定定位类型后，使用以下属性提供具体位置：

- left—左侧位置偏移
- right—右侧位置偏移
- top—顶部位置偏移
- bottom—底部位置偏移

你可能认为这些位置属性仅适用于绝对定位，但实际上它们也适用于相对定位和固定定位。例如，在相对定位下，元素的位置被指定为相对于元素原始位置的偏移量。因此，如果将元素的 left 属性设置为 25px，则元素的左侧将从其原始（相对）位置向右移动 25 像素。另一方面，绝对位置是相对于应用样式的祖先元素指定的。因此，在绝对定位下将元素的 left 属性设置为 25px 时，元素的左侧将出现在祖先元素左侧边缘右侧 25 像素处。另一方面，使用相同值的 right 属性将定位元素，使其右侧位于祖先元素右侧边缘右侧 25 像素处。

让我们回到颜色块示例，看看定位是如何工作的。在清单 3.1 中，四个颜色块指定了相对定位。如图 3.4 所示，这些块垂直定位。

### 清单 3.1 使用四个颜色块展示相对定位

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Positioning the Color Blocks</title>
<style type="text/css">
div {
position: relative;
width: 250px;
height: 100px;
border: 5px solid #000;
color: black;
font-weight: bold;
text-align: center;
}
div#d1 {
background-color: #ff0000;
}
div#d2 {
background-color: #00ff00;
}
div#d3 {
background-color: #0000ff;
}
div#d4 {
background-color: #ffff00;
}
</style>
</head>
<body>
<div id="d1">DIV #1</div>
<div id="d2">DIV #2</div>
<div id="d3">DIV #3</div>
<div id="d4">DIV #4</div>
</body>
</html>
```

`<div>` 元素本身的样式表条目将 `<div>` 元素的 `position` 样式属性设置为 `relative`。由于其余样式规则继承自 `<div>` 样式规则，它们继承了相对定位。事实上，其他样式规则之间的唯一区别在于它们具有不同的背景颜色。

请注意，在图 3.4 中，`<div>` 元素一个接一个地显示，这正是你使用相对定位时所期望的。但为了使事情更有趣（这也是我们在这里的目的），你可以将定位更改为绝对定位，并明确指定颜色的位置。在清单 3.2 中，样式表条目已更改为使用绝对定位来排列颜色块。

### 清单 3.2 使用颜色块的绝对定位

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Positioning the Color Blocks</title>
<style type="text/css">
div {
    position: absolute;
    width: 250px;
    height: 100px;
    border: 5px solid #000;
    color: black;
    font-weight: bold;
    text-align: center;
}
div#d1 {
    background-color: #ff0000;
    left: 0px;
    top: 0px;
}
div#d2 {
background-color: #00ff00;
left: 75px;
top: 25px;
}
div#d3 {
background-color: #0000ff;
left: 150px;
top: 50px;
}
div#d4 {
background-color: #ffff00;
left: 225px;
top: 75px;
}
</style>
<body>
<div id="d1">DIV #1</div>
<div id="d2">DIV #2</div>
<div id="d3">DIV #3</div>
<div id="d4">DIV #4</div>
</body>
</html>
```

![](img/fd1a045802321d7c8ab685a617971216_98_0.png)

图 3.4 颜色块垂直定位，一个叠在另一个上面。

![](img/fd1a045802321d7c8ab685a617971216_99_0.png)

图 3.5 颜色块使用绝对定位显示。

此样式将 position 属性设置为 absolute，这是样式表使用绝对定位所必需的。此外，为每个继承的 `<div>` 样式规则设置了 left 和 top 属性。但是，这些规则中的每一个的位置都设置为使元素相互重叠显示，如图 3.5 所示。

现在我们在谈论布局了！图 3.5 显示绝对定位如何使你能够将元素精确放置在想要的位置。它还揭示了安排元素以使其重叠是多么容易。你可能好奇网页浏览器在元素重叠时如何知道绘制哪些元素在顶部。下一节将介绍如何控制堆叠顺序。

## 控制堆叠方式

在某些情况下，你希望仔细控制网页上元素之间重叠的方式。z-index 样式属性使你能够设置元素相互堆叠时的顺序。z-index 这个名称听起来可能有点奇怪，但它指的是第三个维度（Z）的概念，该维度指向计算机屏幕内部，除了屏幕上横向（X）和纵向（Y）的两个维度之外。另一种思考 z-index 的方法是考虑一叠杂志中单本杂志的相对位置。靠近堆叠顶部的杂志比堆叠下方的杂志具有更高的 z-index。同样，z-index 值较高的重叠元素会显示在 z-index 值较低的元素之上。

z-index 属性用于设置一个数值，以指示样式规则的相对 z-index。分配给 z-index 的数字仅相对于样式表中的其他样式规则有意义，这意味着为单个规则设置 z-index 属性并不意味着太多。另一方面，如果你为应用于重叠元素的多个样式规则设置 z-index，则 z-index 值较高的元素会显示在 z-index 值较低的元素之上。

> 注意
> 无论你为样式设置什么 z-index 值，使用该规则显示的元素始终会显示在其父元素之上。

清单 3.3 包含颜色块样式表和 HTML 的另一个版本，该版本使用 z-index 设置来更改元素的自然重叠。

### 清单 3.3 在颜色块示例中使用 z-index 更改元素的显示

```
<!DOCTYPE html>

<html lang="en">
<head>
<title>Positioning the Color Blocks</title>
<style type="text/css">
div {
   position: absolute;
   width: 250px;
   height: 100px;
   border: 5px solid #000;
   color: black;
   font-weight: bold;
   text-align: center;
}

div#d1 {
   background-color: #ff0000;
   left: 0px;
   top: 0px;
   z-index: 0;
}

div#d2 {
   background-color: #00ff00;
   left: 75px;
   top: 25px;
   z-index: 3;
}

div#d3 {
   background-color: #0000ff;
   left: 150px;
   top: 50px;
   z-index: 2;
}

div#d4 {
   background-color: #ffff00;
   left: 225px;
   top: 75px;
   z-index: 1;
}
</style>
</head>
<body>
<div id="d1">DIV #1</div>
<div id="d2">DIV #2</div>
<div id="d3">DIV #3</div>
<div id="d4">DIV #4</div>
</body>
</html>
```

此代码与你在清单 3.2 中看到的代码的唯一区别是，在每个编号的 div 样式类中添加了 z-index 属性。请注意，第一个编号的 div 的 z-index 设置为 0，这应该使其在 z-index 方面成为最低的元素，而第二个 div 具有最高的 z-index。图 3.6 显示了使用此样式表显示的颜色块页面，这清楚地表明 z-index 如何影响显示的内容，并使仔细控制元素重叠成为可能。

![](img/fd1a045802321d7c8ab685a617971216_102_0.png)

图 3.6 使用 z-index 更改颜色块的显示。

尽管示例显示的是简单的 `<div>` 元素颜色块，但 z-index 样式属性可以影响任何 HTML 内容，包括图片。

## 管理文本流

现在你已经看到了将元素相对于其他元素放置或将它们绝对放置的一些示例，是时候重新审视元素周围的内容流了。概念上的当前行是一条用于在页面上放置元素的不可见线。这条线与页面上元素的流有关；当元素在页面上横向和纵向并排排列时，它就会发挥作用。元素流的一部分是页面上的文本流。当你将文本与其他元素（例如图片）混合时，控制文本围绕这些其他元素的流动方式非常重要。

以下是一些可让你控制文本流的样式属性：

- float—确定文本围绕元素的流动方式
- clear—停止围绕元素的文本流
- overflow—控制当元素太小无法容纳所有文本时的文本溢出

