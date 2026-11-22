

## 从循环中跳出

有办法跳出长时间运行且看似无限的循环。你可以在循环过程中使用 `break` 语句立即退出，并继续执行循环后的第一条语句。以下是使用 `break` 的简单示例：

```
while (true) {
  n++;
  if (values[n] == 1) break;
}
```

虽然 `while` 语句被设置为无限循环，但 `if` 语句会检查数组的相应值，如果发现值为 1，则退出循环。

当 JavaScript 解释器遇到 `break` 语句时，它会跳过循环的其余部分，并从循环结束处的右大括号后的第一条语句继续执行脚本。你可以在任何类型的循环中使用 `break` 语句，无论是否为无限循环。如果发生错误或满足其他条件，这提供了一种简单的退出方式。

## 继续循环

还有一个 JavaScript 语句可帮助你控制循环的执行。`continue` 语句会跳过循环的其余部分，但与 `break` 不同，它会继续执行循环的下一次迭代。以下是一个简单示例：

```
for (i=1; i<=20; i++) {
  if (score[i]==0) continue;
  document.write("Student number " + i + ", Score: "
    + score[i] + "<br>");
}
```

此脚本使用 `for` 循环打印 20 名学生的成绩，这些成绩存储在 `score` 数组中（此处未显示）。`if` 语句用于检查值为 0 的成绩。脚本假设成绩为 0 表示学生未参加考试，因此会继续循环而不打印该成绩。

## 遍历对象属性

JavaScript 中还有另一种循环类型。`for..in` 循环不如普通 `for` 或 `while` 循环灵活，但它专门用于对对象的每个属性执行操作。

例如，内置的 navigator 对象包含描述用户浏览器的属性。你可以使用 for..in 来显示此对象的属性：

```
for ( i in navigator ) {
    document.write("<p>Property: " + i + "<br>");
    document.write("Value: " + navigator[i] + "</p>");
}
```

与普通 for 循环一样，这种循环使用索引变量（示例中的 i）。在每次循环迭代中，该变量都会设置为对象的下一个属性。这使得在需要检查或修改对象的每个属性时变得容易。

## 使用数组和循环

要运用你对循环的了解，你将创建一个使用循环处理数组的脚本。在阅读此脚本时，试着想象如果没有 JavaScript 的循环功能会有多么困难。

这个简单的脚本会提示用户输入一系列名称。输入所有名称后，它将以编号列表的形式显示名称列表。要开始脚本，请初始化一些变量：

```
var names = new Array();
var i = 0;
```

names 数组将存储用户输入的名称。你不知道会输入多少个名称，因此不需要为数组指定维度。i 变量将在循环中用作计数器。

接下来，使用 prompt 语句提示用户输入一系列名称。使用循环为每个名称重复提示。你希望用户至少输入一个名称，因此 do 循环非常合适：

```
do {
    next = prompt("Enter the Next Name", "");
    if (next > "") {
        names[i] = next;
        i = i + 1;
    }
} while (next > "");
```

此循环会提示输入名为 next 的字符串。如果输入了名称且不为空白，则将其存储为 names 数组中的下一项。然后递增 i 计数器。循环会重复，直到用户未输入名称或在提示对话框中单击“取消”。

接下来，你的脚本可以显示输入的名称数量：

```
document.write("<h2>" + (names.length) + " names entered</h2>");
```

此语句显示 names 数组的 length 属性，并用二级标题标签包围以强调。

接下来，脚本应按输入顺序显示所有名称。由于名称在数组中，for..in 循环是一个不错的选择：

```
document.write("<ol>");
for (i in names) {
    document.write("<li>" + names[i] + "</li>");
}
document.write("</ol>");
```

这里有一个 for..in 循环，它遍历 names 数组，将计数器 i 依次分配给每个索引。然后脚本在打开和关闭的 <li> 标签之间打印名称，作为有序列表中的一项。在循环之前和之后，脚本会打印开始和结束的 <ol> 标签。

你现在拥有创建可用脚本所需的一切。清单 8.11 显示了此示例的 HTML 文件，清单 8.12 显示了 JavaScript 文件。

## 清单 8.11 提示输入名称并显示它们的脚本 (HTML)

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Loops Example</title>
</head>
<body>
<h2>Loops Example</h2>
<p>Enter a series of names and JavaScript will display them
in a numbered list.</p>
<script type="text/javascript" src="loops.js"></script>
</body>
</html>
```

## 清单 8.12 提示输入名称并显示它们的脚本 (JavaScript)

```
// create the array
names = new Array();
var i = 0;
// Loop and prompt for names
do {
    next = prompt("Enter the Next Name", "");
    if (next != "") {
    names[i] = next;
}
i = i + 1 ;
} while (next > " ") ;
document.write("<h2>" + names.length + " names entered</h2>");
// display all of the names
document.write("<ol>");
for (i in names) {
document.write("<li>" + names[i] + "</li>");
}
document.write("</ol>");
```

要尝试此示例，请将 JavaScript 文件保存为 loops.js，然后在浏览器中加载 HTML 文档。系统会一次提示你输入一个名称。输入几个名称，然后单击“取消”以表示已完成。图 8.8 显示了最终结果在浏览器中的样子。

![](img/fd1a045802321d7c8ab685a617971216_251_0.png)

**图 8.8**

名称示例的输出。

## 摘要

在本章中，你学习了 JavaScript 的几个重要特性。首先，你学习了如何使用函数来分组 JavaScript 语句，以及如何调用函数并使用它们返回的值。接下来，你学习了 JavaScript 的面向对象特性——使用构造函数定义对象、创建对象实例，以及处理属性、属性值和方法。

作为这些面向对象特性的示例，我们更深入地了解了 JavaScript 内置的 Math 和 Date 对象，你了解了比你想知道的更多关于随机数的内容。

你还学习了控制脚本流程的两种方法。你学习了如何使用 if 语句来评估条件表达式并做出反应。你还学习了使用 ?: 运算符的条件表达式简写形式，以及用于处理多个条件的 switch 语句。你还了解了 JavaScript 的循环功能，使用 for、while 和 do..while 循环，以及如何使用 break 和 continue 语句进一步控制循环。

这些结构不仅在 JavaScript 中很重要，而且与其他编程语言（包括 PHP）中发现的结构非常相似（在某些情况下甚至完全相同）。这些相似之处在接下来的几章中会很快显现出来。

## 问答

Q. JavaScript 中的许多对象，例如 DOM 对象，包含父对象和子对象。我可以在自定义对象定义中包含子对象吗？
A. 可以。只需为子对象创建一个构造函数，然后在父对象中添加一个与之对应的属性。例如，如果你创建了一个 Nicknames 对象来存储卡片文件示例中某人的多个昵称，你可以将其作为子对象添加到 Card 对象的构造函数中：this.nick = new Nicknames();

Q. 我可以创建自定义对象的数组吗？
A. 可以。首先，像往常一样创建对象定义，并定义一个具有所需元素数量的数组。然后为每个数组元素分配一个新对象（例如，cardarray[1] = new Card();）。你可以使用循环一次性将对象分配给整个数组。

Q. 我可以修改对象的所有属性吗？
A. 对于自定义对象，可以——但这因内置对象和 DOM 对象而异。例如，你可以使用 length 属性来查找字符串的长度，但它是只读属性，无法修改。

