

第二种，也是更常见的一种形式，以两个斜杠（//）开始，并延伸至该行程序的末尾：

```
string idNumber; // Identification number of the aircraft
```

编译器会忽略两个斜杠之后的任何内容。

编写带有完整注释的程序是良好的编程风格。注释应出现在程序开头，以解释程序的功能：

```
// This program computes the weight and balance of a Beechcraft
// Starship-1 airplane, given the amount of fuel, number of
// passengers, and weight of luggage in fore and aft storage.
// It assumes that there are two pilots and a standard complement
// of equipment, and that passengers weigh 170 pounds each.
```

注释的另一个好位置是在常量和变量声明中，注释说明每个标识符的用途。此外，注释应介绍长程序中的每个主要步骤，并解释任何不寻常或难以阅读的内容（例如，冗长的公式）。

重要的是要使注释简洁，并在程序中安排它们，使它们易于看到并且清楚它们指代什么。如果注释太长或挤占程序中的语句，它们会使程序更难以阅读——这与你的初衷恰恰相反！

- 2.1.1 每个 C++ 程序都必须包含的一个函数的名称是什么？（第 44 页）
- 2.1.2 元语言的用途是什么？（第 47 页）
- 2.1.3 什么是数据类型？（第 50 页）
- 2.1.4 使用以下语法模板来判断字符串 "C++ 6th edition" 是否是有效的 "Sentence"。（第 47–48 页）
  Sentence
  { Letter
    Digit
    ...
    Space
    + } ?
- 2.1.5 以下哪些是有效的 C++ 标识符？（第 49–50 页）
  Hello Bob 6th-edition C++ maximum all_4_one
- 2.1.6 变量声明和常量声明之间的唯一区别是保留字 const 位于声明之前。正确还是错误？（第 55–56 页）
- 2.1.7 附录 A 中列出的保留字不能用作标识符。正确还是错误？（第 49 页）
- 2.1.8 编写一条语句，将字母 "A" 赋给 char 变量 initial。（第 57–60 页）

- 2.1.9 以下语句将什么值存储在变量 `name` 中？（第 57–60 页）
  `name = "Alexander" + " Q. " + "Smith";`
- 2.1.10 编写一条语句，将变量 `name` 中的值发送到流 `cout`。（第 60–62 页）
- 2.1.11 以下语句打印什么内容，给定在练习 2.1.10 中分配给 `name` 的值？（第 60–62 页）
  `cout << name << " Jr." << endl;`
- 2.1.12 在 C++ 中编写注释的两种方式是什么？（第 62–63 页）

## 2.2 程序构造

我们已经了解了 C++ 程序的基本元素：标识符、声明、变量、常量、表达式、语句和注释。现在让我们看看如何将这些元素组织成一个程序。如前所述，C++ 程序由函数组成，其中一个函数必须命名为 `main`。程序还可以包含位于任何函数之外的声明。程序的语法模板如下：

![](img/072322c3be4443731901ac3fb2a79d1a_91_0.png)

函数定义由函数头和函数体组成，函数体由左花括号和右花括号界定：

![](img/072322c3be4443731901ac3fb2a79d1a_91_1.png)

下面是一个只包含一个函数（即 `main` 函数）的程序示例：

```
// ************************************************
// PrintName program
// This program prints a name in two different formats
// ************************************************
#include <iostream>        // For cout, endl
#include <string>

using namespace std;

const string FIRST = "Herman";   // Person's first name
const string LAST = "Smith";     // Person's last name
const char   MIDDLE = 'G';       // Person's middle initial

int main()
{
   string firstLast;   // Name in first-last format
   string lastFirst;   // Name in last-first format

   firstLast = FIRST + " " + LAST;
   cout << "Name in first-last format is " << firstLast << endl;

   lastFirst = LAST + ", " + FIRST + ", ";
   cout << "Name in last-first-initial format is ";
   cout << lastFirst << MIDDLE << '.' << endl;

   return 0;
}
```

程序以一段注释开头，解释程序的功能。注释后立即出现以下几行：

```
#include <iostream>
#include <string>
using namespace std;
```

#include 行指示 C++ 系统将名为 iostream 和 string 的文件的内容插入到我们的程序中。第一个文件包含 C++ 将值输出到诸如 cout 之类的流所需的信息。第二个文件包含关于程序员定义的数据类型 string 的信息。我们将在本章稍后讨论这些 #include 行和 using 语句的用途。

接下来是一个声明部分，我们在其中定义常量 FIRST、LAST 和 MIDDLE。注释解释每个标识符的用途。程序的其余部分是 main 函数的函数定义。第一行是函数头：保留字 int、函数名，然后是左括号和右括号。（括号告诉编译器 main 是函数的名称，而不是变量或命名常量。）函数体包括两个变量 firstLast 和 lastFirst 的声明，后跟一系列可执行语句。编译器将这些可执行语句翻译成机器语言指令。在程序的执行阶段，这些指令将被执行。

3. 与我们之前的示例程序一样，我们本可以在 main 内部声明这些常量。这里我们将它们放在 main 之前，作为所谓的全局声明的示例。我们将在后续章节中回到这个主题。

我们的 main 函数通过返回 0 作为函数值来结束：

```
return 0;
```

回想一下，main 在执行完成时向操作系统返回一个整数值。这个整数值称为退出状态。在大多数计算机系统上，你返回退出状态 0 以表示程序成功完成；否则，你返回一个非零值。以下是程序的输出。

![](img/072322c3be4443731901ac3fb2a79d1a_93_0.png)

注意我们如何在 PrintName 程序中使用间距，以便他人易于阅读。我们使用空行将语句分组为相关组，并缩进 main 函数的整个函数体。编译器不要求我们以这种方式格式化程序；我们这样做只是为了使其更易读。我们将在第 3 章中详细介绍程序格式化。

### 块（复合语句）

函数体是块（或复合语句）的一个示例。这是块的语法模板：

### 块

![](img/072322c3be4443731901ac3fb2a79d1a_93_1.png)

块只是由一对 { } 包围（界定）的零个或多个语句的序列。

现在我们可以将函数定义重新定义为函数头后跟一个块：

### 函数定义

![](img/072322c3be4443731901ac3fb2a79d1a_93_2.png)

在后续章节中，当我们学习如何编写 main 以外的函数时，我们将详细定义函数头的语法。对于 main 函数，函数头只是

```
int main()
```

以下是语句的语法模板，仅限于本章讨论的 C++ 语句：

### 语句

![](img/072322c3be4443731901ac3fb2a79d1a_94_0.png)

语句可以是空的（空语句）。空语句只是一个分号（;），如下所示：

```
;
```

它在执行时什么也不做；执行只是继续到下一条语句。空语句不常用。

正如语法模板所示，语句也可以是声明、可执行语句，甚至是一个块。最后一个术语意味着你可以在允许单个语句的任何地方使用整个块。在我们介绍分支和循环结构语法的后续章节中，这一事实非常重要。

我们经常使用块，尤其是作为其他语句的一部分。省略一对 { } 会显著改变程序的含义和执行。这就是为什么我们总是缩进块内的语句——缩进使块在长而复杂的程序中易于识别。

请注意，在块和语句的语法模板中，没有提到分号——然而 PrintName 程序包含许多分号。如果你回顾常量声明、变量声明、赋值语句和输出语句的模板，你会发现每种语句末尾都需要一个分号。然而，块的语法模板在右花括号后没有分号。因此，C++ 中使用分号的规则非常简单：除了复合语句（块）之外，用分号终止每条语句。

关于块和语句的另一件事：根据语句的语法模板，声明被正式视为语句。因此，声明可以出现在可执行语句可以出现的任何地方。在块中，如果我们愿意，可以混合声明和可执行语句：

```
{
    char ch;
    ch = 'A';
    cout << ch;
    string str;
    str = "Hello";
    cout << str;
}
```

不过，我们更喜欢将声明放在一起，放在可执行语句开始之前：

