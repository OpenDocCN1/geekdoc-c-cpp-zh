

## 关于定位的全部内容

相对定位是 HTML 使用的默认定位类型。你可以将相对定位想象成在棋盘上摆放棋子：棋子从左到右排列，当到达棋盘边缘时，移到下一行。将 display 样式属性设置为 block 值的元素会自动放置在新行上，而内联元素则紧挨着前一个元素放置在同一行上。例如，<p> 和 <div> 标签被视为块级元素，而 <span> 标签被视为内联元素。

CSS 支持的另一种定位类型称为绝对定位，因为它使你能够设置页面上 HTML 内容的精确位置。虽然绝对定位让你可以明确指定元素出现的位置，但该位置仍然相对于页面上的任何父元素。换句话说，绝对定位使你能够相对于父元素的区域指定元素矩形区域的确切位置，这与相对定位有很大不同。

有了在页面上随意放置元素的自由，你可能会遇到重叠问题，即一个元素占据了另一个元素使用的空间。没有什么能阻止你指定元素的绝对位置使它们重叠。在这种情况下，CSS 依赖于每个元素的 z-index 来确定哪个元素在顶部，哪个元素在底部。你将在本章后面了解更多关于元素 z-index 的内容。现在，让我们来看看如何控制样式规则使用相对定位还是绝对定位。

特定样式规则使用的定位类型（相对或绝对）由定位属性决定，该属性可以具有以下两个值之一：relative 或 absolute。在指定定位类型后，你可以使用以下属性提供具体位置：

- left—左侧位置偏移量
- right—右侧位置偏移量
- top—顶部位置偏移量
- bottom—底部位置偏移量

你可能认为这些位置属性仅适用于绝对定位，但实际上它们适用于两种定位类型。在相对定位下，元素的位置被指定为相对于元素原始位置的偏移量。因此，如果将元素的 left 属性设置为 25px，则元素的左侧将从其原始（相对）位置向右移动 25 像素。另一方面，绝对位置是相对于应用样式的元素的父元素指定的。因此，在绝对定位下将元素的 left 属性设置为 25px，则元素的左侧将出现在父元素左侧边缘右侧 25 像素处。另一方面，使用相同值的 right 属性将定位元素，使其右侧位于父元素右侧边缘右侧 25 像素处。

让我们回到颜色块示例来展示定位的工作原理。在清单 10.1 中，四个颜色块指定了相对定位。如图 10.4 所示，这些块是垂直定位的。

图 10.4 颜色块垂直定位，一个叠在另一个上面。

![](img/dc3540d1870e97001a88e6a215b15714_222_0.png)

## 清单 10.1 使用四个颜色块展示相对定位

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Positioning the Color Blocks</title>
```

## 清单 10.1 续

```
<style type="text/css">
div {
    position:relative;
    width:250px;
    height:100px;
    border:5px solid #000;
    color:black;
    font-weight:bold;
    text-align:center;
}
div#div1 {
    background-color:red;
}
div#div2 {
    background-color:green;
}
div#div3 {
    background-color:blue;
}
div#div4 {
    background-color:yellow;
}
</style>
</head>
<body>
<div id="div1">DIV #1</div>
<div id="div2">DIV #2</div>
<div id="div3">DIV #3</div>
<div id="div4">DIV #4</div>
</body>
</html>
```

`<div>` 元素本身的样式表条目将 `<div>` 元素的 position 样式属性设置为 relative。由于其余样式规则继承自 `<div>` 样式规则，它们继承了相对定位。事实上，其他样式规则之间的唯一区别是它们具有不同的背景颜色。

请注意在图 10.4 中，`<div>` 元素一个接一个地显示，这正是你使用相对定位时所期望的。但为了使事情更有趣（这正是我们在这里要做的），你可以将定位更改为 absolute 并明确指定颜色的位置。在清单 10.2 中，样式表条目已更改为使用绝对定位来排列颜色块。

## 清单 10.2 使用颜色块的绝对定位

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Positioning the Color Blocks</title>
<style type="text/css">
div {
position:absolute;
width:250px;
height:100px;
border:5px solid #000;
color:black;
font-weight:bold;
text-align:center;
}
div#div1 {
background-color:red;
left:0px;
top:0px;
}
div#div2 {
background-color:green;
left:75px;
top:25px;
}
div#div3 {
background-color:blue;
left:150px;
top:50px;
}
div#div4 {
background-color:yellow;
left:225px;
top:75px;
}
</style>
</head>
<body>
<div id="div1">DIV #1</div>
<div id="div2">DIV #2</div>
<div id="div3">DIV #3</div>
<div id="div4">DIV #4</div>
</body>
</html>
```

此样式表将 position 属性设置为 absolute，这是样式表使用绝对定位所必需的。此外，每个继承的 <div> 样式规则都设置了 left 和 top 属性。但是，这些规则的位置设置为使元素相互重叠显示，如图 10.5 所示。

![](img/dc3540d1870e97001a88e6a215b15714_225_0.png)

现在我们在谈论布局了！图 10.5 展示了绝对定位如何使你能够将元素精确地放置在想要的位置。它还揭示了安排元素相互重叠是多么容易。你可能好奇网页浏览器在元素重叠时如何知道绘制哪些元素在顶部。下一节将介绍如何控制堆叠顺序。

## 控制堆叠方式

在某些情况下，你希望仔细控制网页上元素相互重叠的方式。z-index 样式属性使你能够设置元素相互堆叠的顺序。虽然 z-index 这个名称听起来有点奇怪，但它指的是第三个维度（Z）的概念，该维度指向计算机屏幕内部，除了横向（X）和纵向（Y）的两个维度之外。另一种思考 z-index 的方式是将其视为杂志堆中单本杂志的相对位置。堆顶附近的杂志比堆底较低的杂志具有更高的 z-index。同样，具有较高 z-index 的重叠元素会显示在具有较低 z-index 的元素之上。

> **注意**
> 无论你为样式规则设置什么 z-index 值，使用该规则显示的元素始终会出现在其父元素之上。

z-index 属性用于设置一个数值，该数值指示样式规则的相对 z-index。分配给 z-index 的数字仅相对于样式表中的其他样式规则有意义，这意味着为单个规则设置 z-index 属性并不意味着什么。另一方面，如果你为应用于重叠元素的多个样式规则设置 z-index，则具有较高 z-index 值的元素将出现在具有较低 z-index 值的元素之上。

清单 10.3 包含颜色块样式表和 HTML 的另一个版本，它使用 z-index 设置来改变元素的自然重叠。

## 清单 10.3 使用 z-index 改变颜色块示例中元素的显示方式

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Positioning the Color Blocks</title>
<style type="text/css">
div {
position:absolute;
width:250px;
height:100px;
border:5px solid #000;
color:black;
font-weight:bold;
text-align:center;
}
div#d1 {
background-color:red;
left:0px;
top:0px;
z-index:0;
}
div#d2 {
background-color:green;
left:75px;
top:25px;
z-index:3;
}
div#d3 {
background-color:blue;
left:150px;
top:50px;
z-index:2;
}
div#d4 {
```

