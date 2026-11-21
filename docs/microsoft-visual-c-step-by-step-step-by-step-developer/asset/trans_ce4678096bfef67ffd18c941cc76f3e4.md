

| 类别 | 运算符 | 说明 | 结合性 |
|---|---|---|---|
| 乘法 | * / % | 乘法<br>除法<br>求余（取模） | 左 |
| 加法 | + - | 加法<br>减法 | 左 |
| 关系 | < <= > >= | 小于<br>小于或等于<br>大于<br>大于或等于 | 左 |
| 相等 | == != | 等于<br>不等于 | 左 |
| 条件 AND | && | 条件 AND | 左 |
| 条件 OR | || | 条件 OR | 左 |
| 赋值 | = | 将右操作数赋给左操作数并返回所赋的值 | 右 |

请注意，&& 运算符和 || 运算符的优先级不同：&& 高于 ||。

## 模式匹配

C# 8.0 包含新的模式匹配功能。模式扩展了许多 C# 语句的决策功能。它们还可以使您的代码比以前更加简洁易读。

模式匹配使用 is 运算符。解释布尔表达式模式匹配的最简单方法是通过另一个示例。以下语句仅当 percent 变量的值大于或等于 0 且 percent 的值小于或等于 100 时，才将值 true 赋给布尔变量 validPercentage：

```
bool validPercentage;
int percent = ... ;
validPercentage = (percent >= 0) && (percent <= 100);
```

模式匹配使您能够将表达式简化为：

```
validPercentage = (percent is >= 0 and <= 100);
```

is 运算符与布尔运算符 and（称为合取模式运算符）和布尔运算符 or（称为析取模式运算符）一起使用。您不能将 && 或 || 与 is 一起使用。此外，模式匹配仅将单个变量与模式匹配。例如，以下代码尝试对两个变量 dancingAbility 和 singingAbility 进行求值，但无法工作（无法编译）：

```
canMoveToNextStage = (dancingAbility is >= 7 and singingAbility is >= 7);
```

C# 模式匹配还提供 not 运算符用于与 is 一起使用。它类似于 ! 运算符，但仅适用于模式。以下代码显示了确定 percent 变量中的值是否在 0 到 100 范围内的另一种方法：

```
validPercentage = (percent is not < 0 and not > 100);
```

## 使用 if 语句进行决策

在方法中，当您希望根据布尔表达式的结果在执行两个不同语句之间进行选择时，可以使用 if 语句。

## 了解 if 语句语法

if 语句的语法如下（if 和 else 是 C# 关键字）：

```
if ( booleanExpression )
    statement-1;
else
    statement-2;
```

如果 booleanExpression 的值为 true，则运行 statement-1；否则，运行 statement-2。else 关键字及其后的 statement-2 是可选的。如果没有 else 子句且布尔表达式的值为 false，则执行继续执行 if 语句后面的任何代码。

注意 布尔表达式必须用括号括起来。否则，代码将无法编译。

例如，以下是一个 if 语句，用于递增表示秒表秒针的变量。（目前忽略分钟。）如果 seconds 变量的值为 59，则将其重置为 0；否则，使用 ++ 运算符将其递增：

```
int seconds;
...
if (seconds == 59)
    seconds = 0;
else
    seconds++;
```

## 仅限布尔表达式！

if 语句中的表达式必须用括号括起来。此外，表达式必须是布尔表达式。在某些其他语言（尤其是 C 和 C++）中，您可以编写整数表达式，编译器会静默地将整数值转换为 true（非零）或 false（0）。C# 不支持此行为，如果您编写此类表达式，编译器会报告错误。

如果您在 if 语句中意外指定赋值运算符 (=) 而不是相等性测试运算符 (==)，则 C# 编译器会识别您的错误并拒绝编译您的代码，如以下示例所示：

```
int seconds;
...
if (seconds = 59) // compile-time error
...
if (seconds == 59) // ok
```

意外赋值是 C 和 C++ 程序中另一种常见的错误来源，它们会静默地将所赋的值（59）转换为布尔表达式（任何非零值都被视为 true），结果是 if 语句后面的代码每次都会执行。顺便说一句，您可以将布尔变量用作 if 语句的表达式，尽管它仍必须用括号括起来，如以下示例所示：

```
bool inWord;
...
if (inWord == true) // ok, but not commonly used
...
if (inWord) // more common and considered better style
```

## 使用块对语句进行分组

请注意，前面所示的 if 语句语法在 if ( booleanExpression ) 后指定一个语句，在 else 关键字后指定一个语句。但是，有时您希望在布尔表达式为 true 时执行多个语句。

您可以将语句分组到新方法中，然后调用新方法，但更简单的解决方案是将语句分组到块中。块只是一组位于左花括号和右花括号之间的语句序列。

在以下示例中，两个将 seconds 变量重置为 0 并递增 minutes 变量的语句被分组到块中，如果 seconds 的值等于 59，则整个块将执行：

```
int seconds = 0;
int minutes = 0;
...
if (seconds == 59)
{
    seconds = 0;
    minutes++;
}
else
{
    seconds++;
}
```

> 重要 如果省略花括号，C# 编译器仅将第一个语句（seconds = 0;）与 if 语句关联。编译程序编译程序时，后续语句（minutes++;）不会被编译器识别为 if 语句的一部分。此外，当编译器到达 else 关键字时，它不会将其与前面的 if 语句关联，而是会报告语法错误。因此，最佳实践是始终在块中定义 if 语句每个分支的语句，即使块只包含一个语句。如果您以后想要添加更多代码，这可能会为您省去一些麻烦。

块还会启动一个新作用域。您可以在块内定义变量，但它们将在块结束时消失。以下代码片段说明了这一点：

```
if (...) {
    int myVar = 0;
    // ... // myVar can be used here
} // myVar disappears here
else
{
    // myVar cannot be used here
    ...
} // myVar cannot be used here
```

## 级联 if 语句

您可以将 if 语句嵌套在其他 if 语句中。这样，您可以将一系列布尔表达式链接在一起，它们会逐个测试，直到其中一个的值为 true。

在以下示例中，如果 day 的值为 0，则第一个测试的值为 true，并且 dayName 被赋值为字符串 "Sunday"。如果 day 的值不是 0，则第一个测试失败，控制权传递到 else 子句，该子句运行第二个 if 语句并将 day 的值与 1 进行比较。第二个 if 语句仅在第一个测试为 false 时执行。同样，第三个 if 语句仅在第一个和第二个测试均为 false 时执行，依此类推。

```
if (day == 0)
{
    dayName = "Sunday";
}
else if (day == 1)
{
    dayName = "Monday";
}
else if (day == 2)
{
    dayName = "Tuesday";
}
else if (day == 3)
{
    dayName = "Wednesday";
}
else if (day == 4)
{
    dayName = "Thursday";
}
else if (day == 5)
{
    dayName = "Friday";
}
else if (day == 6)
{
    dayName = "Saturday";
}
else
{
    dayName = "unknown";
}
```

在以下练习中，您将编写一个使用级联 if 语句来比较两个日期的方法。

## 编写 if 语句

- 1. 启动 Microsoft Visual Studio 2022，如果它尚未运行。
- 2. 打开选择解决方案，它位于您的文档文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 4\\ Selection 文件夹中。
- 3. 在“调试”菜单上，选择“开始调试”。

Visual Studio 2022 生成并运行应用程序。窗体显示两个名为 firstDate 和 secondDate 的 DatePicker 控件。它们分别标记为 First 和 Second。

![](img/9e8943a8ec32fe260d556824a524bdf0_150_0.png)

- 4. 选择“比较”。

窗口下半部分的框中会出现以下文本：

```
firstDate == secondDate : False
firstDate <= secondDate : True
firstDate < secondDate : False
firstDate >= secondDate : False
firstDate > secondDate : False
firstDate == secondDate : True
```

