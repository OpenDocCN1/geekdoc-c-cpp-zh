

多行注释以正斜杠后跟星号（/*）开始，并以星号后跟正斜杠（*/）结束：

```
/*
* this is a comment
none of this will
be parsed by the
PHP engine
*/
```

代码注释（就像 HTML 和 JavaScript 以及任何非 PHP 内容一样）会被 PHP 引擎忽略，不会导致停止脚本执行的错误。

## 代码块和浏览器输出

在上一节中，你学会了如何使用 PHP 开始和结束标签随意进入和退出 HTML 模式。在后续章节中，你将了解如何根据可控的决策过程（即流程控制语句，JavaScript 和 PHP 都存在该语句）向用户呈现不同的输出。尽管本书后续将详细讨论两种语言中的流程控制，但我在此使用一个基本示例，继续讲解如何轻松地混合 PHP 和 HTML。

想象一个脚本，仅在某个条件为真时输出一个值表，而在条件为假时不输出任何内容。清单 5.3 展示了一个使用 if 语句代码块构建的简化 HTML 表格。

### 清单 5.3 当条件为真时 PHP 显示文本

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>More PHP Embedded Inside HTML</title>
<style type="text/css">
table, tr, th, td {
	border: 1px solid #000;
	border-collapse: collapse;
	padding: 3px;
}
th {
	font-weight: bold;
}
</style>
</head>
<body>
<?php
$some_condition = true;
if ($some_condition) {
    echo "<table>";
    echo "<tr><th colspan=\"3\">";
    Today's Prices
    </th></tr>
    <tr><td>14.00</td><td>32.00</td><td>71.00</td></tr>
    </table>";
}
?>
</body>
</html>
```

如果 $some_condition 的值为真，则会打印表格。为提高可读性，我们将输出拆分为多行，并用一个 echo 语句包围，同时使用反斜杠转义 HTML 输出中使用的任何引号。

将这些行放入名为 embedcondition.php 的文本文件中，并将该文件放置在 Web 服务器的文档根目录中。当你通过 Web 浏览器访问此脚本时，它应该看起来如图 5.4 所示。

![](img/fd1a045802321d7c8ab685a617971216_151_0.png)

**图 5.4**
embedcondition.php 的输出。

这种编码方式本身没有问题，但你可能会发现，在代码块内部切换回 HTML 模式会让代码更易读。清单 5.4 正是这样做的。

### 清单 5.4 在代码块内返回 HTML 模式

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>More PHP Embedded Inside HTML</title>
<style type="text/css">
table, tr, th, td {
	border: 1px solid #000;
	border-collapse: collapse;
	padding: 3px;
}
th {
	font-weight: bold;
}
</style>
</head>
<body>
<?php
$some_condition = true;
if ($some_condition) {
?>
<table>
<tr><th colspan="3">Today's Prices</th></tr>
<tr><td>14.00</td><td>32.00</td><td>71.00</td></tr>
</table>
<?php
}
?>
</body>
</html>
```

这里需要注意的是，切换到 HTML 模式仅在 if 语句的条件满足时才会发生。像这样在 PHP 和 HTML 模式之间切换，可以节省转义引号或将输出包装在 echo 语句中的时间和精力。然而，这种方法从长远来看可能会影响代码的可读性，尤其是当脚本变得更大时。

## 摘要

在本章中，你学习了将 PHP 用作服务器端脚本语言的概念，并使用 phpinfo() 函数生成了你所使用服务器的 PHP 配置值列表。你使用文本编辑器创建了一个简单的 PHP 脚本，并学习了可用于开始和结束 PHP 代码块的标签。

你学习了如何使用 `echo` 和 `print` 语句向浏览器发送数据，并将 HTML 和 PHP 结合在同一个脚本中。你还探讨了一种使用 PHP 开始和结束标签配合条件代码块的技术，这是在 HTML 中嵌入 PHP 的另一种方法。

本书的前五章通过向你介绍交互式网站的概念以及使用 HTML、JavaScript 和 PHP 开发 Web 内容时的基本概念，为创建 Web 应用程序奠定了基础。PHP 语言及其在应用程序后端（服务器端）而非前端（你的 Web 浏览器）上的使用，使其成为三者中较为复杂的一种。然而，PHP 和 JavaScript 在基础和语法上有许多相似之处，因此在本章之后我们将暂时将重点转回 JavaScript，然后再回到 PHP 来构建交互式和动态应用程序。

## 问答

Q. **最佳的开始和结束标签是什么？**
A. 这很大程度上是个人偏好的问题。为保证可移植性，推荐使用标准标签（`<?php` 和 `?>`）。

Q. **创建 PHP 代码时应避免使用哪些编辑器？**
A. 不要使用用于打印格式化文本的文字处理器（例如 Microsoft Word）。即使你使用此类编辑器以纯文本格式保存文件，隐藏字符也可能混入你的代码中。

Q. **什么时候应该给代码添加注释？**
A. 同样，这是个人偏好的问题。一些简短的脚本即使在长时间间隔后再次查看也能自行解释。对于任何长度或复杂度的脚本，你都应该给代码添加注释。代码中的注释从长远来看通常能为你节省时间和减少挫败感。

## 研习班

研习班旨在帮助你回顾所学内容，并开始将知识付诸实践。

## 测验

- 1. 浏览你网站的人能否读取你已成功安装的 PHP 脚本的源代码？

- 2. 以下是否是一个可无错误运行的有效 PHP 脚本？如果是，浏览器中会显示什么？

```
<?php echo "Hello World!" ?>
```

- 3. 以下是否是一个可无错误运行的有效 PHP 脚本？如果是，浏览器中会显示什么？

```
<?php
// I learned some PHP!
?>
```

## 答案

- 1. 不，用户只会看到你脚本的输出。

- 2. 不，这段代码会产生错误，因为 echo 语句没有以分号结束。

- 3. 是的，这段代码可以无错误运行。但是，它在浏览器中不会产生任何输出，因为 PHP 开始和结束标签内的唯一代码是一个 PHP 注释，将被 PHP 引擎忽略。因此，不会呈现任何输出。

## 练习

- 1. 熟悉创建、上传和运行 PHP 脚本的过程。特别是，创建你自己的“Hello World”脚本。向其中添加 HTML 代码以及额外的 PHP 代码块

## 第 6 章

### 了解动态网站和 HTML5 应用程序

### 本章你将学到：

- 如何概念化不同类型的动态内容
- 如何使用 JavaScript 显示随机文本
- W3C DOM 标准如何使动态页面更易于控制
- 标准 DOM 对象的基础：`window`、`document`、`history` 和 `location`
- 如何处理 DOM 节点、父节点、子节点和同级节点
- 如何访问和使用 DOM 节点的属性
- 如何访问和使用 DOM 节点方法
- 如何使用 JavaScript 控制元素定位
- 如何使用 JavaScript 隐藏和显示元素
- 如何使用 JavaScript 在页面中添加和修改文本
- 如何使用 JavaScript 和用户事件更改图像
- 如何使用开发者工具调试 HTML、CSS 和 JavaScript
- 如何开始考虑将所有部分组合在一起以创建 HTML5 应用程序

术语_动态_指某种活跃的事物，或能激励他人变得活跃的事物。动态网站是将交互性融入其功能和设计，同时也能激励用户采取行动（例如阅读更多内容、购买产品等）的网站。在本章中，你将了解可使网站变得动态的交互类型，包括服务器端和客户端脚本的相关信息（以及后者的一些实际示例）。

本章还将帮助你更好地理解文档对象模型（即 DOM），它是 Web 浏览器中文档的结构化框架。使用 JavaScript 对象、方法和其他功能（除基本 HTML 之外），你可以控制 DOM 以开发丰富的用户体验。了解不同技术后，你将使用 JavaScript 和 DOM 知识在页面加载时显示随机引语，并根据用户交互加载和交换图像。最后，在学习了 HTML、CSS 和 JavaScript 组合的至少关键字和基本概念后，你将了解在创建 HTML5 应用程序时所存在的可能性。

