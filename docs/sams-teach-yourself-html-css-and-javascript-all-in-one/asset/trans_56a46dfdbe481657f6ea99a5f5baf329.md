

## 第6章

### 使用表格显示信息

在本章中，你将学习如何构建HTML表格，用于控制网页内容中表格数据的间距、布局和外观。虽然可以使用CSS实现类似效果，但肯定有些时候表格是呈现信息的最佳方式，你会发现表格对于将信息排列成行和列非常有用。我还将解释设计师过去如何使用表格进行页面布局，以及为什么这并不总是最佳主意。在开始之前，请记住，表格只是将内容有序地排列成垂直列和水平行。

## 创建简单表格

表格由包含单个单元格的行组成。要创建表格，必须从<table>标签开始。当然，使用</table>标签结束表格。如果要为表格添加边框，请使用border属性来指定边框的宽度（以像素为单位）。边框大小为0或none（或完全省略border属性）会使边框不可见，如果你发现自己正在将表格用作页面布局工具（不推荐），这会很有用。

在放置好<table>标签后，接下来需要的是<tr>标签。<tr>标签创建一个表格行，该行在闭合</tr>之前包含一个或多个信息单元格。要创建这些单个单元格，请使用<td>标签（<td>代表table data）。将表格信息放置在<td>和</td>标签之间。单元格是一个矩形区域，可以包含任何文本、图像和HTML标签。表格中的每一行至少包含一个单元格。行内的多个单元格在表格中形成列。

## 本章你将学到：

- 如何创建简单表格
- 如何控制表格的大小
- 如何对齐内容并在表格中跨行和跨列

### 提示

阅读本章时，思考将文本排列成表格如何有助于你的网页内容。以下是一些需要牢记的具体想法：

- 表格最明显的应用是组织表格信息，例如姓名和数字的多列列表。
- 无论何时需要多列文本或图像，表格都是答案。

### 提示

某些样式属性使你能够对表格边框有更多控制。例如，你可以设置边框宽度（border-width）、样式（border-style）和颜色（border-color）。这些属性工作正常，但你必须将它们应用于每个表格元素，即使为表格行或表格单元格元素使用类，这也可能很麻烦。

构建表格还涉及一个基本标签。<th>标签的工作方式与<td>标签完全相同，只不过<th>表示该单元格是表格标题的一部分。大多数网络浏览器将<th>单元格中的文本呈现为居中和粗体。

你可以创建任意数量的单元格，但表格中的每一行应与其他行具有相同数量的列。清单6.1中显示的HTML代码使用了我迄今提到的四个表格标签来创建一个简单表格。图6.1显示了在网络浏览器中查看的结果页面。

## 清单6.1 使用<table>、<tr>、<td>和<th>标签创建表格

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Baseball Standings</title>
</head>

<body>
<h1>Baseball Standings</h1>
<table>
<tr>
<th>Team</th>
<th>W-L</th>
<th>Pct.</th>
</tr>
<tr>
<td>Los Angeles Dodgers</td>
<td>82-78</td>
<td>.512</td>
</tr>
<tr>
<td>San Diego Padres</td>
<td>79-81</td>
<td>.494</td>
</tr>
<tr>
<td>San Francisco Giants</td>
<td>75-85</td>
<td>.469</td>
</tr>
<tr>
<td>Colorado Rockies</td>
<td>68-92</td>
<td>.425</td>
</tr>
LISTING 6.1 Continued
<tr>
<td>Arizona Diamondbacks</td>
<td>40-43</td>
<td>.482</td>
<td>19-5.5</td>
</tr>
<tr>
<td>San Diego Padres</td>
<td>39-39</td>
<td>.500</td>
<td>162-62</td>
</tr>
</table>
</body>
</html>
```

### 提示

HTML会忽略单词和标签之间的额外空格。但是，如果你使用空格缩进<tr>和<td>标签（就像我在清单6.1中所做的那样），可能会发现HTML表格更易于阅读（且不易出现浪费时间的错误）。

![](img/dc3540d1870e97001a88e6a215b15714_117_0.png)

## 图6.1

清单6.1中的HTML代码创建一个包含六行和四列的表格。

示例中的表格包含棒球排名，非常适合排列成行和列——虽然有点单调。你将在本章中学习如何稍微美化一下。表格中的标题显示排名中的球队（Team）、胜场（W）、负场（L）和落后场次（GB）。

虽然我们没有对清单6.1中的HTML应用任何样式，但你可以在表格单元格中使用任何文本样式。但是，一个单元格中使用的样式或HTML标签不会延续到其他单元格，表格外部的标签在表格内也不适用。例如，考虑以下表格：

```
<p style="font-weight:bold">
<table>
<tr>
<td style="font-style:italic">hello</td>
<td>there</td>
</tr>
</table>
</p>
```

在此示例中，<p>标签用于围绕表格，以演示表格对外部标签免疫。单词there既不会是粗体也不会是斜体，因为表格外部的font-weight:bold样式或前一单元格的font-style:italic样式都不影响它。在此示例中，单词hello是斜体。

要将单词hello和there设为粗体，请将表格代码更改为：

```
<table style="font-weight:bold">
<tr>
<td style="font-style:italic">Hello</td>
<td>there</td>
</tr>
</table>
```

在此示例中，两个单词都是粗体，单词hello也是斜体。当然，你不必在表格级别应用样式。font-weight:bold样式同样可以轻松地应用于每个单元格；你可以在每个单元格中重复style="font-weight:bold"，或在样式表中创建一个类并在每个单元格中使用class="classname"——由你决定。

## 控制表格大小

当未指定表格宽度时，表格及其各个单元格的大小会自动扩展以适应你放入其中的数据。但是，你可以选择通过在<table>标签中使用width和/height样式来控制整个表格的确切大小。你还可以通过在各个<td>标签中放置width和height样式来控制每个单元格的大小。width和height样式可以指定为像素或百分比。例如，以下代码创建一个宽500像素、高400像素的表格：

```
<table style="width:500px; height:400px">
```

要使表格的第一个单元格占总表格宽度的20%，第二个单元格占表格宽度的80%，请键入以下内容：

> 注意
> 实际上存在width和height HTML属性，它们在转向XHTML时已被弃用，当你查看其他设计师的代码时，可能仍然会看到它们。这些属性在网络浏览器中仍然有效，但你应该使用width和height样式属性，因为它们代表了XHTML的适当用法。

```
<table style="width:100%">
<tr>
<td style="width:20%">skinny cell</td>
<td style="width:80%">fat cell</td>
</tr>
</table>
```

请注意，表格的大小设置为100%，这确保表格填充浏览器窗口的整个宽度。当你使用百分比而不是固定像素大小时，表格将自动调整大小以适应任何尺寸的浏览器窗口，同时保持你追求的美观平衡。在此示例中，表格内的两个单元格将自动调整大小，分别为总表格宽度的20%和80%。

在清单6.2中，清单6.1中的简单表格已扩展，以显示对表格单元格宽度的特定控制。

## 清单6.2 指定表格单元格宽度

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Baseball Standings</title>
</head>
<body>
<h1>Baseball Standings</h1>
<table>
<tr>
<th style="width:35px;"></th>
<th style="width:175px;">Teams</th>
<th style="width:25px;">W</th>
<th style="width:25px;">L</th>
<th style="width:25px;">Pct</th>
<th style="width:25px;">GB</th>
</tr>
<tr>
<td><img src="losangeles.gif" alt="Los Angeles Dodgers" /></td>
<td>Los Angeles Dodgers</td>
<td>82</td>
<td>68</td>
<td>--</td>
</tr>
<tr>
<td><img src="sanfrancisco.gif" alt="San Francisco Giants" /></td>
<td>San Francisco Giants</td>
<td>54</td>
</table>
</body>
</html>
```

