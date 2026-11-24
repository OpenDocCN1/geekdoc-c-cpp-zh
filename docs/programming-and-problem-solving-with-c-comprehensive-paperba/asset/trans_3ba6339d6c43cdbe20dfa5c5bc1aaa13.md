

| Expression | Value | Reason |
| :--- | :--- | :--- |
| word1 == word2 | false | 它们在第一个字符上不相等。 |
| word1 > word2 | true | 'T' 在排序序列中位于 'S' 之后。 |
| word1 < "Tremble" | false | 第五个字符不匹配，且 "b" 在 "e" 之前。 |
| word2 == "Small" | true | 它们相等。 |
| "cat" < "dog" | 不可预测 | 操作数不能同时是 C 字符串。 |

在大多数情况下，字符串的排序对应于字母顺序。但是，当字符串包含大小写混合的字母时，我们可能会得到非字母顺序的结果。例如，在电话簿中，我们期望看到 MacAuley 排在 MacPherson 之前，但 ASCII 排序序列将所有大写字母放在小写字母之前，因此字符串 "MacPherson" 被比较为小于 "MacAuley"。要进行严格的字母顺序字符串比较，所有字符必须使用相同的大小写。在后面的章节中，我们将展示一个更改字符串大小写的算法。

如果比较两个长度不同的字符串，且比较结果在较短字符串结束之前都相等，那么较短的字符串被视为小于较长的字符串。例如，如果 word2 包含 "Small"，则表达式

```
word2 < "Smaller"
```

返回 true，因为字符串在第五个字符位置（即左侧字符串的末尾）之前相等，而右侧字符串更长。

### 快速检查

- 5.2.1 布尔逻辑的基础有哪两个值？（第 188 页）
- 5.2.2 编写一个布尔表达式，当变量 temperature 的值大于 32 时为真。（第 188–190 页）
- 5.2.3 在 C++ 中，bool 数据类型包含多少个值？（第 188 页）
- 5.2.4 逻辑表达式由什么组成？（第 188 页）
- 5.2.5 x 和 y 的哪些可能值会使以下布尔表达式求值为 false？（第 188–190 页）

  (x + 3) * 2 <= x * (y - 5)

## 5.3 If 语句

现在我们已经了解了如何编写逻辑表达式，让我们使用它们来改变程序中正常的控制流。if 语句是允许控制流分支的基本控制结构。有了它，我们可以提出问题并选择行动方案：如果存在某个条件，则执行一个操作，否则执行另一个操作。

在运行时，计算机仅根据被测试条件的结果执行两个操作中的一个。然而，我们必须在程序中包含两个操作的代码。为什么呢？因为，视情况而定，计算机可以选择执行其中任何一个。if 语句为我们提供了一种在程序中包含两个操作的方法，并为计算机提供了一种决定采取哪个操作的方式。

![](img/072322c3be4443731901ac3fb2a79d1a_220_0.png)

图 5.3 如果-那么-否则 控制流

### 如果-那么-否则 形式

在 C++ 中，if 语句有两种形式：_如果-那么-否则_ 形式和 _如果-那么_ 形式。让我们先看看如果-那么-否则。以下是其语法模板：

```
if Statement (the If-Then-Else form)

if ( Expression )
   Statement1A
else
   Statement1B
```

括号中的表达式可以是任何简单数据类型。几乎毫无例外，它将是一个逻辑（布尔）表达式；如果不是，其值将被隐式强制转换为类型 **布尔型**。在运行时，计算机对表达式求值。如果值为 **真**，计算机执行 Statement1A。如果表达式的值为 **假**，它执行 Statement1B。Statement1A 通常称为 _那么子句_；Statement1B 称为 _否则子句_。图 5.3 说明了如果-那么-否则 的控制流。在图中，Statement2 是整个 if 语句之后程序中的下一条语句。

请注意，C++ if 语句使用保留字 **如果** 和 **否则** 但不包含单词 _那么_。我们使用术语 _如果-那么-否则_，因为它对应于我们用英语表达事物的方式：“如果某事为真，_那么_ 执行此操作，_否则_ 执行那个操作。”

以下代码片段展示了如何在程序中编写 if 语句。观察那么子句和否则子句的缩进，这使得语句更易于阅读。还要注意 if 语句之后的语句的位置。

```
if (hours <= 40.0)
   pay = rate * hours;
else
   pay = rate * (40.0 + (hours - 40.0) * 1.5);
cout << pay;
```

就计算机指令而言，这段代码片段的意思是：“如果 **工时** 小于或等于 40.0，则计算正常工资，然后继续执行输出语句。但如果 **工时** 大于 40，则计算正常工资和加班工资，然后继续执行输出语句。”图 5.4 显示了此 if 语句的控制流。

![](img/072322c3be4443731901ac3fb2a79d1a_221_0.png)

如果-那么-否则 常用于检查输入的有效性。例如，在要求计算机按某个数据值进行除法之前，我们应该确保该值不为零。（即使是计算机也不能将某物除以零。如果你尝试，大多数计算机会停止程序的执行。）如果除数为零，你的程序应该打印一条错误消息。以下是代码：

```
if (divisor != 0)
    result = dividend / divisor;
else
    cout << "Division by zero is not allowed." << endl;
```

作为如果-那么-否则 的另一个示例，假设我们想确定字符串变量中字母 A 的第一次出现位置（如果有）和字母 B 的第一次出现位置（如果有）。回顾第 3 章，string 类具有一个名为 find 的成员函数，它返回找到项目的位置（如果未找到项目，则返回名为 string::npos 的常量）。以下程序输出此类搜索的结果，包括一次成功和一次不成功。

```
// This program demonstrates the string function find with
// one successful and one unsuccessful application.
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string myString = "CAT";
    int pos;
    pos = myString.find('A');
    if (pos == string::npos)
        cout << "No 'A' was found" << endl;
    else
        cout << "An 'A' was found in position " << pos << endl;
    pos = myString.find('B');
    if (pos == string::npos)
        cout << "No 'B' was found" << endl;
    else
        cout << "A 'B' was found in position " << pos << endl;
    return 0;
}
```

运行程序的结果如下：

![](img/072322c3be4443731901ac3fb2a79d1a_222_0.png)

在进一步探讨 if 语句之前，请再次查看如果-那么-否则 的语法模板。根据该模板，if 语句末尾没有分号。在我们迄今看到的所有程序片段中——工资计算、除以零和字符串搜索示例——每个 if 语句末尾似乎都有一个分号。实际上，这些分号属于这些示例中否则子句内的语句；赋值语句以分号结尾，输出语句也是如此。if 语句本身末尾没有分号。

### 块（复合语句）

在我们的除以零示例中，假设当除数等于零时，我们想做两件事：打印错误消息，并将名为 result 的变量设置为像 9999 这样的特殊值。我们需要在同一分支中使用两条语句，但语法模板似乎将我们限制为一条。

我们真正想做的是将否则子句转换为一系列语句。这很容易。回顾第 2 章，编译器将块（复合语句）

```
{
 :
```

视为单条语句。如果你在 if 语句的分支中将想要的一系列语句用一对 { } 包围，那么该系列语句就变成了一个单一的块。例如：

```
if (divisor != 0)
    result = dividend / divisor;
```

```
else
{
    cout << "Division by zero is not allowed." << endl;
    result = 9999;
}
```

如果 divisor 的值为 0，计算机既打印错误消息，又将 result 的值设置为 9999，然后再继续执行 if 语句之后的任何语句。

块可以用于如果-那么-否则 的两个分支，如下面的程序所示。

```
//////////////////////////////////////////////////////////
// Division program
// Dividend and divisor are prompted for and read.
// If divisor is 0, division is not performed;
// otherwise, division is performed and result is printed.
//////////////////////////////////////////////////////////
#include <iostream>
using namespace std;

int main()
{
    int dividend;
    int divisor;
    int result;
    cout << "Enter dividend and divisor" << endl;
    cin >> dividend >> divisor;

    if (divisor != 0)
    {
        result = dividend / divisor;
        cout << "Result is " << result << endl;
    }
    else
    {
        cout << "Division by zero is not allowed." << endl;
        result = 9999;
    }
    return 0;
}
```

以下是一个成功的示例：

```
Enter dividend and divisor
200.5
5
Result is 40
```

