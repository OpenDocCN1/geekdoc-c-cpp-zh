

### 清单 16.2 排序示例的 HTML 文档

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Array Sorting Example</title>
<script type="text/javascript" src="sort.js"></script>
</head>
<body>
<h1>Sorting String Arrays</h1>
<p>Enter two or more names in the field below,
and the sorted list of names will appear in the
text area.</p>
<form name="theform">
Name:
<input type="text" name="newname" size="20" />
<input type="button" name="addname" value="Add"
onclick="SortNames();" />
<br />
<h2>Sorted Names</h2>
<textarea cols="60" rows="10" name="sorted">
The sorted names will appear here.
</textarea>
</form>
</body>
</html>
```

由于脚本将位于单独的文档中，此文档头部的 `<script>` 标签使用 `src` 属性来包含名为 `sort.js` 的 JavaScript 文件。您将在下一步创建此文件。

此文档定义了一个名为 `theform` 的表单、一个名为 `newname` 的文本字段、一个名为 `addname` 的按钮以及一个名为 `sorted` 的文本区域。您的脚本将使用这些表单字段作为其用户界面。

清单 16.3 提供了排序过程所需的 JavaScript。

### 清单 16.3 排序示例的 JavaScript 文件

```
// initialize the counter and the array
var numnames=0;
var names = new Array();
function SortNames() {
    // Get the name from the text field
```

### 亲自尝试 对名称进行排序和显示（续）

### 清单 16.3（续）

```
document.theform.newname.value;
// Add the name to the array
names[numnames]=theName;
// Increment the counter
numnames++;
// Sort the array
names.sort();
document.theform.sorted.value=names.join('\n');
}
```

脚本首先使用 `var` 关键字定义两个变量：`numnames` 将是一个计数器，每添加一个名称就递增一次，而 `names` 数组将存储这些名称。

当您在文本字段中输入名称并单击按钮时，`onclick` 事件处理程序会调用 `SortNames` 函数。该函数将文本字段的值存储在名为 `theName` 的变量中，然后使用 `numnames` 作为索引将名称添加到 `names` 数组。接着，它递增 `numnames` 以准备下一个名称。

脚本的最后一部分对名称进行排序并显示它们。首先，使用 `sort()` 方法对 `names` 数组进行排序。接下来，使用 `join()` 方法合并名称，用换行符将它们分隔开，并在文本区域中显示。

要测试脚本，请将其保存为 `sort.js`，然后将之前创建的 `sort.html` 文件加载到浏览器中。然后，您可以添加一些名称并测试该脚本。图 16.2 显示了对多个名称进行排序后的结果。

### 图 16.2 名称排序示例的输出。

![](img/3870a92c21cd6c467f898ec70773caaf_350_0.png)

## 摘要

在本章中，您重点学习了变量以及 JavaScript 如何处理它们。您学习了如何命名变量、如何声明变量，以及局部变量和全局变量之间的区别。您还探索了 JavaScript 支持的数据类型以及如何在它们之间进行转换。

您还学习了 JavaScript 中更复杂的变量、字符串和数组，并了解了允许您对它们执行操作的功能，例如将字符串转换为大写或对数组进行排序。

在下一章中，您将继续学习 JavaScript 基础知识，深入了解另外两个关键特性：函数和对象。

## 问答

**问。** `var` 关键字的重要性是什么？我是否应该始终使用它来声明变量？

**答。** 您只需要在函数中使用 `var` 来定义局部变量。但是，如果您有任何不确定之处，始终使用 `var` 都是安全的。始终如一地使用它将帮助您保持脚本的组织性和无错误性。

**问.** 我是否有理由使用 `var` 关键字来创建与全局变量同名的局部变量？

**答.** 不是故意的。使用 `var` 的主要原因是避免与您可能不知道的全局变量发生冲突。例如，您将来可能会添加一个全局变量，或者可能会向页面添加另一个使用类似变量名的脚本。这在大型复杂脚本中更是一个问题。

**问.** 布尔变量有什么用？

**答.** 在脚本中，您通常需要一个变量来指示某事是否发生——例如，用户输入的电话号码格式是否正确。布尔变量非常适合此用途；它们在处理条件时也很有用，如您在第 18 章中将看到的。

**问.** 我可以在数组中存储其他类型的数据吗？例如，我可以有一个日期数组吗？

**答.** 当然可以。JavaScript 允许您在数组中存储任何数据类型。

**问.** 二维数组呢？

**答.** 这些是带有两个索引（如列和行）的数组。JavaScript 不直接支持这种类型的数组，但您可以使用对象来实现相同的效果。您将在下一章中了解更多关于对象的内容。

## 研习班

研习班包含测验问题和练习，以帮助您巩固对所学内容的理解。在查看随后的“答案”部分之前，请尝试回答所有问题。

## 测验

1. 以下哪项 *不是* 有效的 JavaScript 变量名？
- a. 2names
- b. first_and_last_names
- c. FirstAndLast

2. 如果语句 `var fig=2` 出现在函数中，它声明哪种类型的变量？
- a. 全局变量
- b. 局部变量
- c. 常量变量

3. 如果字符串 `test` 包含值 `The eagle has landed.`，那么 `test.length` 的值是多少？
- a. 4
- b. 21
- c. The

4. 使用相同的示例字符串，以下哪条语句将返回单词 `eagle`？
- a. `test.substring(4,9)`
- b. `test.substring(5,9)`
- c. `test.substring('eagle')`

5. JavaScript 表达式 `31 + " angry polar bears"` 的结果是什么？
- a. 错误消息
- b. 32
- c. "31 angry polar bears"

## 答案

- 1. a. `2names` 是一个无效的 JavaScript 变量名，因为它以数字开头。其他都是有效的，尽管它们可能不是命名的理想选择。

- 2. b. 因为变量在函数中声明，所以它是局部变量。`var` 关键字确保创建局部变量。

- 3. b. 字符串的长度为 21 个字符。

- 4. a. 正确的语句是 `test.substring(4, 9)`。请记住，索引从 0 开始，第二个索引不包含在内。

- 5. c. JavaScript 将整个表达式转换为字符串 `"31 angry polar bears"`。（无意冒犯北极熊，它们很少生气，也很少以如此庞大的群体出现。）

## 练习

- 修改清单 16.3 中的排序示例，在排序和显示之前将名称转换为全大写。

- 修改清单 16.3，在文本区域中显示带编号的名称列表。

## 第 17 章

### 使用 JavaScript 函数和对象

在本章中，您将学习本书余下部分将使用的另外两个关键 JavaScript 概念。首先，您将学习使用函数的详细信息，函数使您可以将任意数量的语句分组为一个块。这对于重复代码部分很有用，您还可以创建接受参数并返回值以供以后使用的函数。

函数使您可以分组代码部分，而对象使您可以分组数据——您可以使用它们来组合相关数据项和用于处理数据的函数。您将学习如何定义和使用对象及其方法，并将专门使用两个有用的内置对象：`Math` 和 `Date`。

### 使用函数

您迄今所见的脚本是简单的指令列表。浏览器从 `<script>` 标签之后的第一条语句开始，按顺序执行每条指令，直到到达 `</script>` 标签（或遇到错误）。

虽然这种方法对于短脚本很简单，但以这种方式编写的长脚本阅读起来可能会令人困惑。为了使您更容易组织脚本，JavaScript 支持函数，您在第 14 章“JavaScript 编程入门”中了解过函数。在本节中，您将学习如何定义和使用 JavaScript 函数。

### 定义函数

函数是可以视为单个单元的 JavaScript 语句组。要使用函数，必须先定义它。以下是函数定义的一个简单示例：

### 本章您将学习：

- 如何定义和调用函数
- 如何从函数返回值
- 如何定义自定义对象
- 如何使用对象属性和值
- 如何定义和使用对象方法
- 如何使用对象存储数据和相关函数
- 如何使用 `Math` 对象的方法
- 如何使用 `with` 处理对象
- 如何使用 `Date` 对象处理日期

