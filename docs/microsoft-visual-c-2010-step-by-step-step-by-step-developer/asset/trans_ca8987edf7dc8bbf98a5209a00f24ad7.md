

- 4. 将以下示例文本键入上方文本框：

```
inRange = (lo <= number) && (hi >= number);
```

- 5. 单击“Copy”：

该语句会原样复制到下方文本框中，且不会对 <、& 或 > 字符进行转换。

- 6. 关闭窗体，并返回到 Visual Studio 2010。

- 7. 在“代码和文本编辑器”窗口中显示 MainWindow.xaml.cs 的代码，并找到 copyOne 方法。

copyOne 方法会将其输入参数指定的字符复制到下方文本框中显示的文本末尾。目前，copyOne 包含一个只有一个默认操作的 switch 语句。在接下来的几个步骤中，你将修改此 switch 语句，以将在 XML 中具有特殊意义的字符转换为其 XML 映射。例如，“<”字符将被转换为字符串“&lt;”。

- 8. 在 switch 语句的左大括号之后、default 标签之前直接添加以下语句：

case '<':
    target.Text += "&lt;";
    break;

如果当前正在复制的字符是 <，此代码会将字符串“&lt;”追加到正在输出的文本中，以替代该字符。

- 9. 在你刚刚添加的 break 语句之后、default 标签之前向 switch 语句添加以下语句：

case '>':
    target.Text += "&gt;";
    break;
case '&':
    target.Text += "&amp;";
case '"':
    target.Text += "&quot;";
    break;
case '\'':
    target.Text += "&#39;";
    break;

> **注意** 单引号 (') 和双引号 (") 在 C# 和 XML 中都有特殊含义——它们用于界定字符和字符串常量。最后两个 case 标签中的反斜杠 (\) 是转义字符，它会导致 C# 编译器将这些字符视为文本而非界定符。

- 10. 在“调试”菜单上，单击“启动但不调试”。

- 11. 将以下文本键入上方文本框：

```
inRange = (lo <= number) && (hi >= number);
```

- 12. 单击“Copy”。

该语句会被复制到下方文本框中。这一次，每个字符都会经过 switch 语句中实现的 XML 映射。目标文本框显示以下文本：

```
inRange = (lo &lt;= number) &amp;&amp; (hi &gt;= number);
```

- 13. 尝试其他字符串，并验证所有特殊字符（<、>、&、" 和 '）均已正确处理。

- 14. 关闭窗体。

在本章中，你学习了布尔表达式和变量。你了解了如何在程序中使用 if 和 switch 语句配合布尔表达式进行决策，以及如何使用布尔运算符组合布尔表达式。

- 如果你想继续学习下一章，请保持 Visual Studio 2010 运行，并翻到第 5 章。
- 如果你想现在退出 Visual Studio 2010，请在“文件”菜单上单击“退出”。如果出现“保存”对话框，请单击“是”并保存项目。

## 第 4 章 快速参考

| 要执行的操作 | 操作方法 | 示例 |
|---|---|---|
| 确定两个值是否相等 | 使用 == 或 != 运算符。 | answer == 42 |
| 比较两个表达式的值 | 使用 <、<=、> 或 >= 运算符。 | age >= 21 |
| 声明布尔变量 | 使用 bool 关键字作为变量的类型。 | bool inRange; |
| 创建仅在两个其他条件都为 true 时才为 true 的布尔表达式 | 使用 && 运算符。 | inRange = (lo <= number) && (number <= hi); |
| 创建在两个其他条件中任一为 true 时为 true 的布尔表达式 | 使用 || 运算符。 | outOfRange = (number < to) || (hi < number); |
| 当条件为 true 时运行语句 | 使用 if 语句。 | if (inRange) process(); |
| 当条件为 true 时运行多个语句 | 使用 if 语句和块。 | `if (seconds == 59)<br>{<br>    seconds = 0;<br>    minutes++;<br>}` |
| 将不同语句与控制表达式的不同值关联 | 使用 switch 语句。 | `switch (current)<br>{<br>    case 0:<br>    ...<br>    break;<br>    case 1:<br>    ...<br>    break;<br>    default :<br>    ...<br>    break;<br>}` |

## 第 5 章

### 使用复合赋值和迭代语句

完成本章后，你将能够：

- 使用复合赋值运算符更新变量的值。
- 编写 while、for 和 do 迭代语句。
- 逐行执行 do 语句并观察变量值的变化。

在第 4 章“使用决策语句”中，你学习了如何使用 if 和 switch 构造有选择地运行语句。在本章中，你将了解如何使用各种迭代（或循环）语句反复运行一个或多个语句。编写迭代语句时，通常需要控制执行的迭代次数。你可以通过使用变量、在每次迭代时更新其值，并在变量达到特定值时停止过程来实现这一点。你还将了解在这些情况下应使用的特殊赋值运算符，以更新变量的值。

### 使用复合赋值运算符

你已经了解了如何使用算术运算符创建新值。例如，以下语句使用加号运算符 (+) 在控制台上显示比变量 answer 大 42 的值：

```
Console.WriteLine(answer + 42);
```

你还了解了如何使用赋值语句更改变量的值。以下语句使用赋值运算符将 answer 的值更改为 42：

```
answer = 42;
```

如果要向变量的值添加 42，可以组合使用赋值运算符和加法运算符。例如，以下语句向 answer 添加 42。该语句运行后，answer 的值比之前大 42：

```
answer = answer + 42;
```

虽然此语句有效，但你可能永远看不到经验丰富的程序员这样写代码。向变量添加值非常常见，因此 C# 允许你使用 += 运算符以简写方式执行此任务。要向 answer 添加 42，可以编写以下语句：

```
answer += 42;
```

你可以使用此快捷方式将任何算术运算符与赋值运算符组合，如下表所示。这些运算符统称为复合赋值运算符。

| 不要这样写 | 这样写 |
|---|---|
| variable = variable * number; | variable *= number; |
| variable = variable / number; | variable /= number; |
| variable = variable % number; | variable %= number; |
| variable = variable + number; | variable += number; |
| variable = variable - number; | variable -= number; |

> 提示 复合赋值运算符与简单赋值运算符共享相同的优先级和右结合性。

+= 运算符也适用于字符串；它将一个字符串追加到另一个字符串的末尾。例如，以下代码在控制台上显示“Hello John”：

```
string name = "John";
string greeting = "Hello ";
greeting += name;
Console.WriteLine(greeting);
```

不能在字符串上使用任何其他复合赋值运算符。

> 注意 在将变量递增或递减 1 时，请使用递增 (++) 和递减 (--) 运算符，而不是复合赋值运算符。例如，将
> count += 1;
> 替换为
> count++;

### 编写 while 语句

使用 while 语句可以在某个条件为 true 时反复运行语句。while 语句的语法如下：

```
while ( booleanExpression )
    statement
```

会对布尔表达式求值，如果为 true，则运行语句，然后再次对布尔表达式求值。如果表达式仍为 true，则重复该语句，然后再次对布尔表达式求值。此过程将持续到布尔表达式的求值结果为 false，此时 while 语句退出。执行随后继续执行 while 语句后的第一条语句。while 语句与 if 语句在语法上有许多相似之处（实际上，语法完全相同，仅关键字不同）：

- 表达式必须是布尔表达式。
- 布尔表达式必须写在括号内。
- 如果布尔表达式在首次求值时结果为 false，则语句不运行。
- 如果要在 while 语句的控制下执行两条或多条语句，必须使用大括号将这些语句分组为一个块。

以下是一个 while 语句示例，它将 0 到 9 的值写入控制台：

```
int i = 0;
while (i < 10)
{
    Console.WriteLine(i);
    i++;
}
```

所有 while 语句都应在某个点终止。初学者常见的错误是忘记包含一条语句，以使布尔表达式最终求值为 false 并终止循环，这会导致程序永久运行。在示例中，i++ 语句执行此角色。

> 注意 while 循环中的变量 i 控制其执行的迭代次数。这是一种常见惯用法，执行此角色的变量有时称为哨兵变量。

在以下练习中，你将编写一个 while 循环，以一次一行地遍历文本文件的内容，并将每一行写入窗体中的文本框。

### 编写 while 语句

- 1. 使用 Microsoft Visual Studio 2010，打开 WhileStatement 项目，该项目位于你“文档”文件夹中的 \\Microsoft Press\\Visual CSharp Step By Step(Chapter 5)\\WhileStatement 文件夹中。
- 2. 在“调试”菜单上，单击“启动但不调试”。

Visual Studio 2010 生成并运行该应用程序。该应用程序是一个简单的文本文件查看器，你可以使用它来选择文本文件并显示其内容。

