
是回文。

输入字符串：madam I'm adam

madam I'm adam

不是回文

提示：在循环中使用 substr 函数，从字符串末尾开始逐个提取并打印字符；同时，从字符串开头开始提取对应的字符与其进行比较。

使用提示消息、有意义的变量名、适当的缩进和恰当的注释。使用您自己的数据集彻底测试程序。

- 7. 你正在为一家公司工作，该公司正在从邮件消息文件中构建电子邮件列表。你的老板希望你编写一个程序，读取名为 mail.dat 的文件，并将包含 @ 符号的每个字符串输出到文件 addresses.dat。为此项目，字符串由 C++ 流读取器定义——即一系列非空白字符。给定以下数据

```
From: sharon@marzipan.edu
Date: Wed, 13 Aug 2003 17:12:33 EDT
Subject: Re: hi
To: john@meringue.com
John,
Dave's email is dave_smith@icing.org.
ttyl,
```

该程序将在文件 addresses.dat 中输出以下信息：

sharon@marzipan.edu
john@meringue.com
dave_smith@icing.org.

使用有意义的变量名、适当的缩进和恰当的注释。使用您自己的数据集彻底测试程序。

## 案例研究后续

- 1. 程序 **Acoustic** 的第一个版本会记住最高读数的读数编号。如果有多个读数具有相同的值，它只记住第一个。修改程序，使其记住这些值中的最后一个。*提示：* 只需向程序添加一个字符。

- 2. 程序 **Acoustic** 的第二个版本会跟踪读数中的最低低谷。如果有两个相等的低谷，它记住第一个。修改程序，使其记住最后一个。

- 3. 程序 **Acoustic** 中的循环是否使用了预读取？

- 4. 程序 **Acoustic** 中使用的是哪种循环，事件控制循环还是计数控制循环？

- 5. 案例研究的问题指出读数位于文件中。它们同样可以从键盘输入。修改修订后的程序，使值实时输入。

- 6. 你如何确定从文件输入数据还是从键盘输入数据更好？

- 7. 讨论如何为程序 **Acoustic** 制定测试计划。

## 7

## 其他控制结构

### 知识目标

- 了解如何为给定问题选择最合适的循环语句。
- 了解 Break 和 Continue 语句的用途。
- 熟悉专用的 C++ 运算符和表达式。

### 技能目标

*能够：*

- 为多分支问题编写 Switch 语句。
- 编写 Do-While 语句并将其与 While 语句进行对比。
- 编写 For 语句以实现计数控制循环。
- 将值从一种类型强制转换为另一种类型。

在前面的章节中，我们介绍了用于序列、选择和循环结构的 C++ 语句。在某些情况下，我们介绍了实现这些结构的多种方法。例如，选择可以通过 If-Then 结构或 If-Then-Else 结构来实现。If-Then 语句足以实现任何选择结构，但 C++ 提供 If-Then-Else 语句是为了方便，因为双向分支在编程中经常使用。

本章介绍了五条新语句，它们对编程来说同样非必需，但仍然很方便。其中，Switch 语句使编写具有多分支的选择结构更加容易。两条新的循环语句，For 和 Do-While，使编程某些类型的循环更加容易。另外两条语句，Break 和 Continue，是控制语句，用作更大循环和选择结构的一部分。

### 7.1 Switch 语句

Switch 语句是一种选择控制结构，允许我们列出任意数量的分支。换句话说，它是用于多分支的控制结构。Switch 类似于嵌套 If 语句。switch 表达式的值——即与分支上附加的标签匹配的表达式的值——决定执行哪个分支。例如，请看下面的语句：

switch 表达式 决定选择哪个 switch 标签的表达式。它不能是浮点表达式或字符串表达式。

```
switch (letter)
{
    case 'X' : Statement1;
    break;
    case 'L' :
    case 'M' : Statement2;
    break;
    case 'S' : Statement3;
    break;
    default : Statement4;
}
Statement5;
```

在此示例中，letter 是 switch 表达式。该语句的意思是：“如果 letter 是 'X'，则执行 Statement1 并跳出 Switch 语句，继续执行 Statement5。如果 letter 是 'L' 或 'M'，则执行 Statement2 并跳出到 Statement5。如果 letter 是 'S'，则执行 Statement3 并转到 Statement5。如果 letter 不是提到的任何字符，则执行 Statement4 并退出到 Statement5。” Break 语句会立即退出 Switch 语句。我们将很快看到如果省略 Break 语句会发生什么。

Switch 语句的语法模板如下

### Switch 语句语法模板

```
switch ( IntegralOrEnumExpression )
{
    SwitchLabel ... Statement
    ...
}
```

IntegralOrEnumExpression 是整型表达式——char、short、int、long、bool——或枚举类型（我们将在第 10 章讨论 enum）。语句前的可选 SwitchLabel 可以是 case 标签或 default 标签：SwitchLabel

```
{ case ConstantExpression :
    default :
```

在 case 标签中，ConstantExpression 是整型或枚举表达式，其操作数必须是字面量或命名常量。以下是常量整型表达式的示例（其中 CLASS_SIZE 是 int 类型的命名常量）：

- 3
- CLASS_SIZE
- 'A'
- 2 * CLASS_SIZE + 1

如果有必要，ConstantExpression 的数据类型将被强制转换以匹配 switch 表达式的类型。

在测试 letter 值的开头示例中，case 标签的形式如下：

```
case 'X' :
case 'L' :
case 'M' :
case 'S' :
```

正如该示例所示，单个语句前面可以有多个 case 标签。在给定的 Switch 语句中，每个 case 值只能出现一次。如果一个值出现多次，将导致语法错误。此外，Switch 语句中只能有一个 default 标签。

Switch 语句的控制流程如下。首先，对 switch 表达式求值。如果该值与 case 标签中的某个值匹配，控制权将分支到该 case 标签后面的语句。从那里开始，控制权顺序执行，直到遇到 Break 语句或 Switch 语句结束。如果 switch 表达式的值与任何 case 值都不匹配，则会发生两种情况之一。如果有 default 标签，控制权将分支到该标签后面的语句。如果没有 default 标签，则跳过 Switch 内的所有语句，控制权直接转到整个 Switch 语句后面的语句。

以下 Switch 语句根据学生的成绩打印适当的评论（grade 是 char 类型）：

```
{
    switch (grade)
    {
        case 'A' : cout << "Good Work";
                   break;
        case 'B' : cout << "Average Work";
                   break;
        case 'D' :
        case 'F' : cout << "Poor Work";
                   numberInTrouble++;
                   break; // Unnecessary, but a good habit
    }
}
```

请注意，最后的 Break 语句是不必要的。程序员通常仍然会包含它，因为如果已经存在 Break 语句，在末尾插入另一个 case 标签会更容易。

如果 grade 不包含指定的字符之一，则 Switch 内的任何语句都不会执行。除非 Switch 语句的前提是 grade 肯定是 'A'、'B'、'C'、'D' 或 'F' 之一，否则最好包含一个 default 标签以处理无效的成绩：switch (grade) {

```
    case 'A' : cout << "Good Work";
               break;
    case 'B' : cout << "Average Work";
               break;
    case 'C' : cout << "Average Work";
               break;
    case 'D' :
    case 'F' : cout << "Poor Work";
               numberInTrouble++;
               break;
    default : cout << grade << " is not a valid letter grade.";
              break;
}
```

每个 case 备选方案后都带有 Break 语句的 Switch 语句的行为与 If-Then-Else-If 控制结构完全相同。例如，我们的 Switch 语句等效于以下代码：
