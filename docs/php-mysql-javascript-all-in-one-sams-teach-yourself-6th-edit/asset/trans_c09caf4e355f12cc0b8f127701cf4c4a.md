

括号中的值指定用于分隔数组各部分的字符。在此示例中，使用了空格，最终得到字符串 John Q. Public。如果不指定字符，则使用逗号。

## 对字符串数组进行排序

JavaScript 还为数组提供了一个 sort 方法，用于返回按字母顺序排序的数组版本。例如，以下语句初始化一个包含四个姓名的数组并对其进行排序：

```
names[0] = "Public, John Q.";
names[1] = "Doe, Jane";
names[2] = "Duck, Daisy";
names[3] = "Mouse, Mickey";
sortnames = names.sort();
```

最后一条语句对 names 数组进行排序，并将结果存储在新数组 sortnames 中。

## 对数值数组进行排序

由于 sort 方法按字母顺序排序，因此它不适用于数值数组——至少不是你期望的那种方式。例如，如果数组包含数字 4、10、30 和 200，它会将它们排序为 10、200、30、4——相差甚远。幸运的是，有一个解决方案：你可以在 sort 方法的参数中指定一个函数，该函数用于比较数字。

以下代码可正确对数值数组进行排序：

```
function numbercompare(a, b) {
    return a-b;
}
numbers = new Array(30, 10, 200, 4);
sortnumbers = numbers.sort(numbercompare);
```

此示例定义了一个名为 numbercompare 的简单函数，用于相减两个数字。在 sort 方法中指定此函数后，数组将按正确的数值顺序排序：4、10、30、200。

## 注意

JavaScript 期望比较函数在 a 应排在 b 之前时返回负数，在两者相同时返回 0，在 a 应排在 b 之后时返回正数。这就是为什么对于数值排序，a-b 就是该函数所需的全部内容。

## 亲自试一试

## 对姓名进行排序并显示

为了更多地体验使用 JavaScript 的字符串和数组功能，你可以创建一个脚本，允许用户输入一系列姓名，然后以排序后的形式显示列表。

由于这是一个较大的脚本，你将创建单独的 HTML 和 JavaScript 文件。首先，sort.htm 文件将包含脚本所需的 HTML 结构和表单字段。清单 7.2 显示了 HTML 文档。

## 清单 7.2 排序示例的 HTML 文档

```
<!DOCTYPE html>

<html lang="en">
<head>
<title>Array Sorting Example</title>
<script type="text/javascript" src="sort.js"></script>
</head>

<body>
<h1>Sorting String Arrays</h1>
<p>Enter two or more names in the field below,
and the sorted list of names will appear in the
textarea.</p>
<form name="theform">
Name:
<input type="text" name="newname" size="20">
<input type="button" name="addname" value="Add"
onclick="SortNames(); ">
<br/>
</br>
<h2>Sorted Names</h2>
<textarea cols="60" rows="10" name="sorted">
The sorted names will appear here.
</textarea>
</form>
</body>
</html>
```

由于脚本将位于单独的文档中，因此此文档头部的 <script> 标签使用 src 属性来包含名为 sort.js 的 JavaScript 文件。你将接着创建此文件。

此文档定义了一个名为 theform 的表单、一个名为 newname 的文本字段、一个名为 addname 的按钮和一个名为 sorted 的文本区域。你的脚本将使用这些表单字段作为其用户界面。

清单 7.3 提供了排序过程所需的 JavaScript。

## 清单 7.3 排序示例的 JavaScript 文件

```
// initialize the counter and the array
var numbernames=0;
var names = new Array();
function SortNames() {
// Get the name from the text field
theName=document.theform.newname.value;
// Add the name to the array
names[numbernames]=theName;
// Increment the counter
numbernames++;
// Sort the array
names.sort();
document.theform.sorted.value=names.join("\n");
}
```

脚本首先使用 `var` 关键字定义两个变量：numbernames 是一个计数器，每添加一个姓名就递增一次，而 names 数组存储姓名。

当你在文本字段中输入姓名并单击按钮时，onclick 事件处理程序会调用 SortNames 函数。该函数将文本字段的值存储在变量 theName 中，然后使用 numbernames 作为索引将姓名添加到 names 数组。接着它递增 numbernames 以准备下一个姓名。

脚本的最后一部分对姓名进行排序并显示它们。首先，使用 sort() 方法对 names 数组进行排序。接下来，使用 join() 方法合并姓名，用换行符分隔，并在文本区域中显示它们。

要测试脚本，请将其另存为 sort.js，然后将先前创建的 sort.html 文件加载到浏览器中。然后，你可以添加一些姓名并测试脚本。图 7.2 显示了对多个姓名排序后的结果。

![](img/fd1a045802321d7c8ab685a617971216_210_0.png)

图 7.2 姓名排序示例的输出。

## 总结

在本章中，课程重点介绍了变量以及 JavaScript 如何处理变量。你学习了如何命名变量、如何声明变量，以及局部变量和全局变量之间的区别。你还探索了 JavaScript 支持的数据类型以及如何在它们之间进行转换。

你还学习了 JavaScript 中更复杂的变量类型——字符串和数组——并了解了用于对它们执行操作的功能，例如将字符串转换为大写和对数组进行排序。本章中的所有信息不仅作为基础 JavaScript 知识很有用，而且所涵盖的主题在概念上也类似于你将在本书后面的基础 PHP 章节中学习和实践的内容。

在下一章中，你将继续学习基础 JavaScript 知识，深入了解三个其他关键功能：函数、对象和流程控制。

## 问答

**问：** `var` 关键字的重要性是什么？我是否应该始终使用它来声明变量？

**答：** 你只需要在函数中使用 `var` 来定义局部变量。但是，如果你有任何不确定之处，使用 `var` 始终是安全的。始终如一地使用它将帮助你保持脚本井井有条且无错误。

**问：** 我是否有任何理由要使用 `var` 关键字来创建与全局变量同名的局部变量？

**答：** 不是故意的。使用 `var` 的主要原因是避免与你可能不知道的全局变量发生冲突。例如，你将来可能会添加一个全局变量，或者可能会向页面添加另一个使用类似变量名的脚本。这在大型复杂脚本中更是一个问题。

**问：** 布尔变量有什么用？

**答：** 在脚本中，你通常需要一个变量来指示某事是否发生——例如，用户输入的电话号码格式是否正确。布尔变量非常适合此用途；它们在处理条件时也很有用，如第 8 章所示。

**问：** 我可以在数组中存储其他类型的数据吗？例如，我可以有一个日期数组吗？

**答：** 当然可以。JavaScript 允许你在数组中存储任何数据类型。

**问：** 二维数组呢？

**答：** 这些是带有两个索引（例如列和行）的数组。JavaScript 不直接支持这种类型的数组，但你可以使用对象来存储更复杂的数据。

## 研讨会

研讨会包含测验问题和练习，帮助你巩固对所涵盖材料的理解。在查看后面的“答案”部分之前，请尝试回答所有问题。

## 测验

- 1. 以下哪项不是有效的 JavaScript 变量名？
  - A. 2names
  - B. first_and_last_names
  - C. FirstAndLast

- 2. 如果语句 var fig=2 出现在函数中，它声明哪种类型的变量？
  - A. 全局变量
  - B. 局部变量
  - C. 常量变量

- 3. 如果字符串 test 包含值 The eagle has landed.，那么 test.length 的值是多少？
  - A. 4
  - B. 21
  - C. The

- 4. 使用相同的示例字符串，以下哪条语句将返回单词 eagle？
  - A. test.substring(4,9)
  - B. test.substring(5,9)
  - C. test.substring("eagle")

- 5. JavaScript 表达式 31 + " angry polar bears" 的结果是什么？
  - A. 错误消息
  - B. 32
  - C. "31 angry polar bears"

## 答案

- 1. A. 2names 是一个无效的 JavaScript 变量名，因为它以数字开头。其他选项有效，尽管它们可能不是理想的名称选择。
- 2. B. 因为变量在函数中声明，所以它是局部变量。`var` 关键字确保创建局部变量。
- 3. B. 字符串的长度为 21 个字符。
- 4. A. 正确的语句是 test.substring(4, 9)。请记住，索引从 0 开始，且第二个索引不包含在内。
- 5. C. JavaScript 将整个表达式转换为字符串 "31 angry polar bears"。（无意冒犯北极熊，它们很少生气，也很少以如此大的群体出现。）

## 练习

- 修改清单 7.3 中的排序示例，在排序和显示之前将姓名转换为全大写。
- 修改清单 7.3，在文本区域中显示带编号的姓名列表。

