

## 构建 borderMaker.html 页面

borderMaker.html 页面包含一个非常典型的表单，其中包含大部分主要的输入元素。该表单的代码如下：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Border Maker</title>
<style type = "text/css">
h1, h2, h3 {
    text-align:center;
}
textarea, button {
    display: block;
    margin-left: auto;
    margin-right: auto;
    margin-bottom: 1em;
}
table {
    margin-left: auto;
    margin-right: auto
}
</style>
</head>
<body>
<h1>Border Maker</h1>
<h3>Demonstrates how to read HTML form elements</h3>
<form method = "post"
    action = "borderMaker.php">
<div id = "input">
<h3>Text to modify</h3>
<textarea name = "basicText"
rows = "10"
cols = "40">
Four score and seven years ago our fathers brought forth on this
continent a new nation, conceived in liberty and dedicated to the
proposition that all men are created equal. Now we are engaged in a
great civil war, testing whether that nation or any nation so
conceived and so dedicated can long endure.
</textarea>
</div>
<table border = "2">
<tr>
<td><h3>Border style</h3></td>
<td colspan = "2"><h3>Border Size</h3></td>
</tr>
<tr>
<td>
<select name = "borderStyle">
<option value = "ridge">ridge</option>
<option value = "groove">groove</option>
<option value = "double">double</option>
<option value = "inset">inset</option>
<option value = "outset">outset</option>
</select>
</td>
</tr>
<tr>
<td>
<select size = "5"
name = "borderSize">
<option value = "1">1</option>
<option value = "2">2</option>
<option value = "3">3</option>
<option value = "5">5</option>
<option value = "10">10</option>
</select>
</td>
</tr>
<tr>
<td>
<input type = "radio"
name = "sizeType"
value = "px"
checked = "checked" />pixels<br />
<input type = "radio"
name = "sizeType"
value = "pt" />points<br />
<input type = "radio"
name = "sizeType"
value = "cm" />centimeters<br />
<input type = "radio"
name = "sizeType"
value = "in" />inches<br />
</td>
</tr>
</table>
<div>
<button type = "submit">
show me
</button>
</div>
</form>
</body>
</html>
```

borderMaker.html 页面旨在与名为 borderMaker.php 的 PHP 程序交互，你可以通过检查 action 属性来看出来。请注意，我为每个 option 元素添加了 value 属性，且单选按钮都有相同的 name 但不同的 value。当你的程序注定要被另一个程序读取时，value 属性变得非常重要。最后，提交按钮至关重要，因为在用户提交表单之前，不会发生任何有趣的事情。

![](img/0491b556bd59d854a92ff3f00714cc3a_67_0.png)

我在这个特定示例中没有包含复选框。我会在第 3 章，“使用条件和函数控制你的代码”中向你展示复选框的工作原理，因为你需要条件语句来处理它们。条件语句允许你的程序做出选择。

## 读取表单元素

borderMaker.php 程序期望来自 borderMaker.html 的输入。当用户提交 HTML 表单时，PHP 程序会生成类似图 2.14 所示的结果。

通常，你在 HTML 表单中使用哪种类型的元素并不重要。PHP 解释器只需查看每个元素的 name 和 value。当信息到达服务器时，所使用的输入元素类型已不再重要。PHP 会自动为每个表单元素创建一个对应的变量。该变量的值即为元素的值。borderMaker.php 中使用的代码说明了这一点：

![](img/0491b556bd59d854a92ff3f00714cc3a_68_0.png)

图 2.14 borderMaker.php 代码对表单上的各种输入元素做出反应。

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Your Output</title>
</head>
<body>
<h1>Your Output</h1>
<div style = "text-align: center">
<?php
//retrieve all the variables
$basicText = filter_input(INPUT_POST, "basicText");
$borderSize = filter_input(INPUT_POST, "borderSize");
$sizeType = filter_input(INPUT_POST, "sizeType");
$borderStyle = filter_input(INPUT_POST, "borderStyle");

$theStyle = <<<HERE
"border-width:borderSize$sizeType;
border-style:borderStyle;
border-color:green"
HERE;

print "<div style = $theStyle>";
print $basicText;
print "</div>";

?>
</div>
</body>
</html>
```

对于文本框和文本区域，用户直接输入值。在 borderMaker.html 中，有一个名为 basicText 的文本区域。PHP 解释器会创建一个名为 $basicText 的变量。输入到该文本框中的任何内容（默认情况下是葛底斯堡演说的前几行）都将成为 $basicText 变量的值。

提示 请注意，如果你独立运行此程序（而不先运行 HTML 页面），你会得到一个空白屏幕，并且可能会出现一些 HTML 错误，因为 PHP 程序期望找到不存在的变量。PHP 程序通常直接从 HTML 程序运行。我会在第 3 章中向你展示一个消除此问题的绝妙技巧，在那里你将学习如何构建在需要时自行创建表单的 PHP 程序。

## 读取选择元素

请回顾，下拉列表和列表框都是使用 select 对象创建的。该对象有一个 name 属性。列表框中的每个可能选项都是一个 option 对象。每个 option 对象都有一个 value 属性。

select 对象的 name 将成为变量名。例如，borderMaker.html 有两个 select 对象：borderSize 和 borderStyle。PHP 程序必须检索两个对应的变量：$borderSize 和 $borderStyle。由于用户无法在 select 对象中输入值，因此它可以返回的值必须编码在表单的结构本身中。用户选择的哪个 option 的值，就会作为相应变量的值发送到 PHP 程序。例如，如果用户选择 groove 作为边框样式，则 $borderStyle 变量的值为“groove”。

## 现实世界中的应用

option 的 value 不一定非要是用户在表单上看到的内容。如果你想向用户显示一件事，但向服务器发送另一件事，这种“隐藏值”就非常有用。例如，你可能希望用户从多种颜色中进行选择。在这种情况下，你可能希望创建一个列表框，向用户显示多种颜色名称，但每个 option 对象对应的 value 属性可能是实际的十六进制值。在线购物环境中也使用类似的技巧，你可能允许用户按名称选择商品，但与该商品关联的值可能是其目录编号，在数据库环境中更易于处理。

你可以在列表框中启用多选。在这种情况下，变量包含一个响应列表。虽然管理此列表并不困难，但这属于另一章的内容（具体来说是第 4 章，“循环和数组”）。目前，请专注于单选列表框样式。

## 读取单选按钮组

CSS 允许开发者使用多种度量单位来指定尺寸。这是单选按钮组的理想位置，因为任何时候只有一个度量单位是合适的。尽管 borderMaker.html 页面上有四个不同的单选按钮，其 name 为 sizeType，但 PHP 程序只会提取一个 $sizeType 变量。所选选项关联的值将成为 $sizeType 变量的值。请注意，与 option 元素一样，单选按钮的 value 可能与其旁边显示的文本不同。还要记住，最好为一个单选按钮设置 checked 属性，以确保变量始终有值。

