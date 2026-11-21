

## 需要注意的语法要点：

- switch 关键字充当运算符。示例中的测量变量和模式匹配块（花括号之间的代码）是操作数。
- 模式匹配块中的每一行包含一个模式和一个用于求值的表达式。字符序列 => 分隔这两个元素。
- 每个模式/表达式对之间用逗号分隔。没有 break 语句。
- 模式遵循前面描述的 if 语句中模式的相同语法。
- 如果模式与 switch 运算符的第一个操作数匹配，则计算 => 右侧的表达式。
- switch 表达式必须捕获第一个操作数中可能出现的每个值。在运行时，如果操作数没有匹配的模式，您将收到错误消息 "The switch expression does not handle all possible values of its input type (it is not exhaustive)"。您可以使用下划线字符作为兜底，以匹配先前未处理的任何情况。

switch 表达式还支持 switch 语句不提供的一系列情况。随着您继续阅读本书，将看到许多这类示例。

## 使用 switch 表达式

1. 返回上一练习中使用的 SwitchStatement 解决方案。
2. 找到 CopyOne 方法。它当前如下所示：

```
private void CopyOne(char current)
{
    switch (current)
    {
        case '<':
            target.Text += "&lt;";
            break;
        case '>':
            target.Text += "&gt;";
            break;
        case '&':
            target.Text += "&amp;";
            break;
        case '"':
            target.Text += "&quot;";
            break;
        case '\'':
            target.Text += "&#39;";
            break;
        default:
            target.Text += current;
            break;
    }
}
```

3. 删除整个 switch 语句，并用以下代码中以粗体显示的 switch 表达式替换它：

```
private void CopyOne(char current)
{
    target.Text += current switch
    {
        '<' => "&lt;",
        '>' => "&gt;",
        '&' => "&amp;",
        '"' => "&quot;",
        '\'' => "&#39;",
        '\\' => "&#92;",
        _ => current
    };
}
```

此 switch 表达式执行模式匹配，以确定要追加到屏幕上显示的输出的值。请注意，末尾的兜底情况使用下划线字符 (_) 作为匹配模式。另外，不要忘记在语句末尾添加分号。

此表达式比先前使用的 switch 语句更简洁、更易读。

4. 在“调试”菜单上，选择“开始调试”。
5. 在上方框中键入以下文本：

```
inRange = (lo <= number) && (hi >= number);
```

6. 选择“复制”。然后验证程序的功能与之前完全相同。
7. 返回 Visual Studio 并停止调试。

## 摘要

在本章中，您了解了布尔表达式和变量。您了解了如何在程序中使用 if 和 switch 语句中的布尔表达式来做出决策，并使用布尔运算符组合了布尔表达式。

- 如果要继续学习下一章，请保持 Visual Studio 2022 运行，并转到第 5 章“使用复合赋值和迭代语句”。
- 如果要立即退出 Visual Studio 2022，请在“文件”菜单上选择“退出”。如果出现保存对话框，请选择“是”并保存项目。

## 快速参考

| 要 | 执行此操作 |
| :--- | :--- |
| 确定两个值是否等效 | 使用 == 运算符或 != 运算符。例如：answer == 42 |
| 比较两个表达式的值 | 使用 <、<=、> 或 >= 运算符。例如：age >= 21 |
| 声明布尔变量 | 使用 bool 关键字作为变量的类型。例如：bool inRange; |
| 创建仅在两个条件均为 true 时才为 true 的布尔表达式 | 使用 && 运算符。例如：inRange = (lo <= number) && (number <= hi); |
| 创建在两个条件中任一为 true 时为 true 的布尔表达式 | 使用 || 运算符。例如：outOfRange = (number < lo) || (hi < number); |
| 如果条件为 true，则运行语句 | 使用 if 语句。例如：if (inRange) process(); |
| 如果条件为 true，则运行多个语句 | 使用 if 语句和块。例如：if (seconds == 59) { seconds = 0; minutes++; } |
| 将不同语句与控制表达式的不同值关联 | 使用 switch 语句。例如：switch (current) { case 0: ... break; case 1: ... break; default : ... break; } |
| 根据控制表达式的不同值向变量赋值 | 使用 switch 表达式。例如：string result = current switch { < 0 => "below zero", 0 => "zero", > 0 and < 100 => "between zero and a hundred", _ => "greater than a hundred" }; |

## 使用复合赋值和迭代语句

完成本章后，您将能够：

- 使用复合赋值运算符更新变量的值。
- 编写 while、for 和 do 迭代语句。
- 逐步执行 do 语句，并观察变量值的变化。

第 4 章“使用决策语句”演示了如何使用 if 和 switch 构造有选择地运行语句。在本章中，您将了解如何使用各种迭代（或循环）语句反复运行一个或多个语句。

编写迭代语句时，通常需要控制要执行的迭代次数。可以通过使用变量、在每次迭代时更新其值，并在变量达到特定值时停止过程来实现此目的。为帮助简化此过程，您将首先了解在这些情况下应使用的特殊赋值运算符，以更新变量的值。

## 使用复合赋值运算符

您已经了解了如何使用算术运算符创建新值。例如，以下语句使用加号运算符 (+) 向控制台显示比变量 answer 大 42 的值：

```
Console.WriteLine(answer + 42);
```

您还了解了如何使用赋值语句更改变量的值。以下语句使用赋值运算符 (=) 将 answer 的值更改为 42：

```
answer = 42;
```

如果要将 42 添加到变量的值，可以组合赋值运算符和加号运算符。例如，以下语句将 42 添加到 answer。运行此语句后，answer 的值比之前大 42：

```
answer = answer + 42;
```

虽然此语句有效，但您可能永远看不到经验丰富的程序员编写这样的代码。将值添加到变量非常常见，因此 C# 提供了一种使用 += 运算符以简写方式执行此任务的方法。因此，例如，要将 42 添加到 answer，可以编写以下语句：

```
answer += 42;
```

您可以使用此表示法将任何算术运算符与赋值运算符组合，如下表所示。这些运算符统称为复合赋值运算符。

| 不要这样写 | 这样写 |
|---|---|
| variable = variable * number; | variable *= number; |
| variable = variable / number; | variable /= number; |
| variable = variable % number; | variable %= number; |
| variable = variable + number; | variable += number; |
| variable = variable - number; | variable -= number; |

> 提示 复合赋值运算符与简单赋值运算符 (=) 共享相同的优先级和右结合性。

+= 运算符也适用于字符串；它将一个字符串追加到另一个字符串的末尾。例如，以下代码在控制台上显示 "Hello John"：

```
string name = "John";
string greeting = "Hello " ;
greeting += name;
Console.WriteLine(greeting);
```

不能在字符串上使用任何其他复合赋值运算符。

> 提示 递增或递减变量值 1 时，请使用递增 (++) 和递减 (--) 运算符，而不是复合赋值运算符。例如，将 count += 1; 替换为 count++;。

