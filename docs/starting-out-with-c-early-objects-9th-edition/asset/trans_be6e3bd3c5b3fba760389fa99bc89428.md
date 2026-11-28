

### 程序 2-5（续）

### 程序输出

```
The following items were top sellers
during the month of June:
Computer games
Coffee
Aspirin
```

> 注意：endl 中的最后一个字符是小写字母 L，而不是数字 1。

每次 cout 遇到 endl 流操纵符时，它都会将输出推进到下一行的开头，以便后续打印。该操纵符可以插入发送到 cout 的字符流中的任何位置，只要它位于双引号之外即可。请注意，endl 也用于输出的最后一行末尾。

使后续输出开始于新行的第二种方法是在正在输出的字符串中插入 \n。程序 2-6 就是这样做的。

### 程序 2-6

```
1 // Another well-adjusted printing program
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7     cout << "The following items were top sellers\n";
8     cout << "during the month of June:\n";
9     cout << "Computer games\nCoffee";
10    cout << "\nAspirin\n";
11    return 0;
12 }
```

### 程序输出

```
The following items were top sellers
during the month of June:
Computer games
Coffee
Aspirin
```

\n 是转义序列的一个示例。转义序列由反斜杠字符 (\) 后跟一个控制字符组成，用于控制输出的显示方式。C++ 中有许多转义序列。换行转义序列 (\n) 只是其中之一。

当 cout 在字符串中遇到 \n 时，它不会在屏幕上打印它。相反，它将其解释为一条特殊命令，将输出光标推进到下一行。您可能已经注意到，插入转义序列比插入 endl 需要更少的敲击次数。这就是为什么有些程序员更喜欢它的原因。

转义序列使您能够对程序输出信息的方式进行更大程度的控制。表 2-2 列出了其中一些。

### 表 2-2 常见转义序列

| 转义序列 | 名称 | 描述 |
| :--- | :--- | :--- |
| \n | 换行 | 导致光标移至下一行，以便后续打印。 |
| \t | 水平制表符 | 导致光标跳过到下一个制表位。 |
| \a | 警报 | 导致计算机发出蜂鸣声。 |
| \b | 退格 | 导致光标回退（即向左移动）一个位置。 |
| \r | 回车 | 导致光标移至当前行开头，而不是下一行。 |
| \\ | 反斜杠 | 导致打印一个反斜杠。 |
| \' | 单引号 | 导致打印一个单引号。 |
| \" | 双引号 | 导致打印一个双引号。 |

初学 C++ 的学生常犯的一个错误是，在尝试编写转义序列时使用正斜杠 (/) 而不是反斜杠 (\)。这行不通。例如，请看下面这行代码。

```
cout << "Four score/nAnd seven/nYears ago./n"; // Error!
```

因为程序员不小心写成了 /n 而不是 \n，cout 会在屏幕上直接显示 /n 字符，而不是开始新的一行输出。这段代码会产生以下输出：

```
Four score/nAnd seven/nYears ago./n
```

另一个常见的错误是忘记将 \n 放在引号内。例如，以下代码无法编译。

```
cout << "Good" << \n; // Error!
cout << "Morning" << \n; // This code will not compile.
```

我们可以通过将 \n 序列放在字符串字面量中来纠正代码，如下所示：

```
cout << "Good\n"; // This will work.
cout << "Morning\n";
```

重要的是不要将反斜杠 (\) 与正斜杠 (/) 混淆。转义序列必须以反斜杠开头，放在引号内，并且反斜杠与控制字符之间不能有空格。

在字符串中键入转义序列时，您键入两个字符（一个反斜杠后跟另一个字符）。但是，转义序列在内存中存储为单个字符。例如，请考虑以下字符串字面量：

```
"One\nTwo\nThree\n"
```

图 2-2 中的图表将此字符串分解为其各个字符。请注意，每个 \n 转义序列都被视为一个字符。

### 图 2-2

![](img/b0fd593dc94af7459b788a558d2ae110_70_0.png)

## 2.3 #include 指令

**概念：** #include 指令会将另一个文件的内容插入到程序中。

现在是扩展我们对 #include 指令讨论的好时机。以下行出现在每个示例程序的顶部附近。

```
#include <iostream>
```

如前所述，任何使用 cout 对象的程序都必须包含 iostream 头文件。这是因为 cout 不是 C++ 语言“核心”的一部分。具体来说，它是输入-输出流库的一部分。iostream 头文件包含描述 iostream 对象的信息。如果没有它，编译器将不知道如何正确编译使用 cout 的程序。

预处理器指令不是 C++ 语句。它们是发送给预处理器的命令，预处理器在编译器之前运行（因此得名“预处理器”）。预处理器的工作是以一种对程序员更方便的方式设置程序。

例如，任何使用 cout 对象的程序都必须包含 iostream 文件中发现的大量设置信息。程序员可以将所有这些信息输入到程序中，但这会非常耗时。另一种方法是使用编辑器将其“剪切并粘贴”到程序中，但这仍然效率低下。解决方案是让预处理器自动插入 iostream 的内容。

> 警告！不要在预处理器指令末尾使用分号。因为预处理器指令不是 C++ 语句，所以不需要分号。事实上，在许多情况下，如果预处理器指令以分号结尾，会导致错误。

一个 #include 指令必须包含您希望在程序中包含的文件名。预处理器会在遇到 #include 指令的位置，将该文件的全部内容插入到程序中。编译器实际上看不到 #include 指令。相反，它看到的是预处理器插入的代码，就好像程序员在那里输入了一样。

头文件中包含的代码是 C++ 代码。通常，它描述像 cout 这样的复杂对象。稍后您将学习创建自己的头文件。

## 检查点

- 2.3 以下 cout 语句包含错误。

  cout << "red\n" << "blue\n" << "yellow\n" << "green";

  纠正它，使其显示一个颜色列表，每行一个项目。

- 2.4 以下代码行在屏幕上会显示什么输出？

  cout << "The works of Wolfgang\ninclude the following";
  cout << "InThe Turkish March" << endl;
  cout << "and Symphony No. 40 ";
  cout << "in G minor." << endl;

- 2.5 在纸上编写一个程序，在第一行显示您的姓名，第二行显示您的街道地址，第三行显示您的城市、州和邮政编码，第四行显示您的电话号码。通过输入、编译和运行程序来测试您的程序。

## 2.4 变量和赋值语句

**概念：** 变量代表计算机内存中的存储位置。可以通过使用赋值语句将值存储在其中。

计算机编程中变量的概念与数学中变量的概念有些不同。在编程中，如您在第 1 章中所学，变量是用于存储数据的命名存储位置。变量允许您在计算机内存中存储和处理数据。它们提供了对 RAM 的“接口”。可以通过使用赋值语句将值存储在变量中。程序 2-7 有一个变量和两个赋值语句。

```
Program 2-7

1 // This program has a variable.
2 #include <iostream>
3 using namespace std;
4
5 int main()
6 {
7    int number;
8
9    number = 5;
10   cout << "The value of number is " << number << endl;
11
12   number = 7;
13   cout << "Now the value of number is " << number << endl;
14
15   return 0;
16 }

(program continues)
```

