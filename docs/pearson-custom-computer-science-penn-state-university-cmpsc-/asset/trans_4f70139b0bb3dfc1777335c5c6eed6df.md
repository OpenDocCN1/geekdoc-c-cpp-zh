

单词 int 代表“整数”。它表示函数在执行完毕时向操作系统发送一个整数值。

虽然大多数 C++ 程序包含多个函数，但每个 C++ 程序都必须有一个名为 main 的函数。它是程序的起点。如果你在阅读他人的 C++ 程序并想找到程序的起点，只需查找名为 main 的函数即可。

> 注意：C++ 是区分大小写的语言。这意味着它将大写字母视为与其小写对应字母完全不同的字符。在 C++ 中，函数 main 的名称必须全部使用小写字母编写。C++ 不将 "Main" 视为与 "main" 相同，也不将 "INT" 视为与 "int" 相同。这适用于所有 C++ 关键字。

第 6 行包含一个单独的字符：

```
{
```

这称为左花括号，或起始花括号，与函数 main 的开始相关联。构成函数的所有语句都包含在一组花括号内。如果你从起始花括号往下数第三行，就会看到结束花括号。两个花括号之间的所有内容都是函数 main 的内容。

> 警告！请确保程序中的每个起始花括号都有对应的结束花括号！

在起始花括号之后，你会看到第 7 行中的以下语句：

```
cout << "Programming is great fun!";
```

简单来说，这一行在屏幕上显示一条消息。你将在本章后面了解更多关于 cout 和 << 运算符的内容。消息 "Programming is great fun!" 将不带引号打印出来。在编程术语中，引号内的一组字符称为字符串字面量或字符串常量。

> 注意：这是程序中唯一会在屏幕上打印内容的行。其他行，如 #include <iostream> 和 int main()，是程序框架所必需的，但它们不会产生任何屏幕输出。程序是计算机的一组指令。如果要在屏幕上显示内容，必须为此目的使用编程语句。

行末是一个分号。正如句号标志着句子的结束，分号标志着 C++ 中完整语句的结束。注释会被编译器忽略，因此注释末尾不需要分号。预处理器指令，如 #include 语句，仅在行末结束，永远不需要分号。函数的开头，如 int main()，不是完整语句，因此那里也不需要放置分号。

关于在哪里放置分号的规则可能看起来完全不清楚。与其现在担心这个，不如专注于学习程序的各个部分。你很快就会掌握在哪里应该和不应该使用分号的感觉。

第 8 行读取：

```
return 0;
```

这在程序完成时将整数值 0 发送回操作系统。值 0 通常表示程序成功执行。

第 9 行包含结束花括号：

```
}
```

这个花括号标志着 main 函数的结束。由于 main 是该程序中唯一的函数，它也标志着程序的结束。

在示例程序中，你遇到了几组特殊字符。表 1 简要总结了它们的用法。

## Table 1 特殊字符

| 字符 | 名称 | 描述 |
| :--- | :--- | :--- |
| // | 双斜杠 | 标记注释的开始。 |
| # | 井号 | 标记预处理器指令的开始。 |
| < > | 起始和结束尖括号 | 与 #include 指令一起使用时，用于括起文件名。 |
| ( ) | 起始和结束圆括号 | 用于命名函数，如 int main() |
| { } | 起始和结束花括号 | 用于括起一组语句，如函数的内容。 |
| " " | 起始和结束引号 | 用于括起一串字符，如要在屏幕上打印的消息。 |
| ; | 分号 | 标记完整编程语句的结束。 |

## 检查点

- 以下 C++ 程序无法编译，因为行已被打乱。

```
int main()
}
// A crazy mixed up program
return 0;
#include <iostream>
cout << "In 1492 Columbus sailed the ocean blue.";
{
using namespace std;
```

当行正确排列时，程序应在屏幕上显示以下内容：

1492年，哥伦布航行于蓝色大海。

请按正确顺序重新排列行。通过在计算机上输入、编译和运行程序来测试它。

## 2 cout 对象

**概念：** 使用 cout 对象在计算机屏幕上显示信息。

在本节中，你将学习编写在屏幕上产生输出的程序。程序可以显示的最简单的屏幕输出类型是控制台输出，即纯文本。单词 console 是一个旧的计算机术语。它源于计算机操作员通过在终端上打字与系统交互的时代。终端由简单的屏幕和键盘组成，被称为控制台。

在现代计算机上，运行 Windows 或 Mac OS X 等图形操作系统时，控制台输出通常显示在图 1 所示的窗口中。在 C++ 中，你使用 cout 对象来生成控制台输出。（你可以将单词 cout 理解为控制台输出。）

### 图 1 控制台窗口

![](img/ea048bc65e8ee21d98a0fbb890f80641_37_0.png)

cout 被归类为流对象，这意味着它与数据流一起工作。要在屏幕上打印消息，你将一串字符发送到 cout。让我们看看程序 1 中的第 7 行：

```
cout << "Programming is great fun!";
```

请注意，<< 运算符用于将字符串 "Programming is great fun!" 发送到 cout。当 << 符号以这种方式使用时，它被称为流插入运算符。运算符右侧紧邻的项目被发送到 cout 并随后在屏幕上显示。

流插入运算符始终写为两个小于号，中间没有空格。因为你正在使用它将数据流发送到 cout 对象，你可以将流插入运算符视为必须指向 cout 的箭头。图 2 对此进行了说明。

程序 2 是编写同一程序的另一种方式。

![](img/ea048bc65e8ee21d98a0fbb890f80641_37_1.png)

```
cout << "Programming is great fun!";
   Think of the stream insertion operator as an
   arrow that points toward cout.
cout << "Programming is great fun!";
```

### 程序 2

```
// A simple C++ program
#include <iostream>
using namespace std;
int main()
{
    cout << "Programming is " << "great fun!";
    return 0;
}
```

### 程序输出

编程很有趣！

如你所见，流插入运算符可以用于向 cout 发送多个项目。此程序的输出与程序 1 的输出相同。程序 3 展示了完成同一任务的另一种方式。

### 程序 3

```
// A simple C++ program
#include <iostream>
using namespace std;
int main()
{
    cout << "Programming is ";
    cout << "great fun!";
    return 0;
}
```

### 程序输出

编程很有趣！

关于程序 3 需要理解的一个重要概念是，尽管输出被分成了两个编程语句，但该程序仍将在单行上显示消息。除非你另有规定，否则你发送到 cout 的信息将以连续流的形式显示。有时这会产生不理想的结果。程序 4 是一个示例。

实际输出的布局与源代码中字符串的排列完全不同。首先，请注意“sellers”和“during”之间，或 "June:" 和 "Computer" 之间没有显示空格。cout 会按发送的方式精确显示消息。如果要显示空格，它们必须出现在字符串中。

### 程序 4

```
// An unruly printing program
#include <iostream>
using namespace std;
int main()
{
    cout << "The following items were top sellers";
    cout << "during the month of June:";
    cout << "Computer games";
    cout << "Coffee";
    cout << "Aspirin";
    return 0;
}
```

### 程序输出

以下物品是六月的畅销商品：计算机游戏咖啡阿司匹林

其次，尽管输出在源代码中被分成五行，但它会输出为一长行。因为输出太长，无法在屏幕的一行中显示，所以在显示时会换行到第二行。输出之所以成为一长行，是因为 cout 不会自动开始新行，除非被指示这样做。有两种方法可以指示 cout 开始新行。第一种是向 cout 发送一个名为 endl 的流操纵符（读作 "end-line" 或 "end-L"）。程序 5 是一个示例。

### 程序 5

```
// A well-adjusted printing program
#include <iostream>
using namespace std;
int main()
{
    cout << "The following items were top sellers" << endl;
    cout << "during the month of June:" << endl;
    cout << "Computer games" << endl;
    cout << "Coffee" << endl;
    cout << "Aspirin" << endl;
    return 0;
}
```

### 程序输出

以下物品是六月的畅销商品
六月：
计算机游戏
咖啡
阿司匹林

