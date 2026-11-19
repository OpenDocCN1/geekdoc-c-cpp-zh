

## 12.34（减法测验）重写清单 5.1 RepeatSubtractionQuiz.cpp，如果用户再次输入相同答案，则提醒用户。提示：使用 vector 存储答案。以下是示例运行：

![](img/ee1edca5e149dc7b6a059a942086b278_514_0.png)

```
What is 4 - 3? 4 <Enter>
Wrong answer. Try again. What is 4 - 3? 5 <Enter>
Wrong answer. Try again. What is 4 - 3? 4 <Enter>
You already entered 4
Wrong answer. Try again. What is 4 - 3? 1 <Enter>
You got it!
```

## 12.35（代数：完全平方数）编写一个程序，提示用户输入一个整数 m，并找到最小的整数 n，使得 m * n 是一个完全平方数。（提示：将 m 的所有最小因子存储到 vector 中。n 是 vector 中出现奇数次的因子的乘积。例如，考虑 m = 90，将因子 2、3、3、5 存储在 vector 中。2 和 5 在 vector 中出现奇数次。因此，n 是 3、5。以下是示例运行：

![](img/ee1edca5e149dc7b6a059a942086b278_514_1.png)

```
Enter an integer m: 1500 <Enter>
The smallest number n for m * n to be a perfect square is 15
m * n is 22500
```

![](img/ee1edca5e149dc7b6a059a942086b278_514_2.png)

```
Enter an integer m: 63 <Enter>
The smallest number n for m * n to be a perfect square is 7
m * n is 441
```

## 12.36（游戏：四连棋）使用 vectors 重写编程练习 8.22 中的四连棋游戏。

## 文件输入和输出

### 目标

- 使用 `ofstream` 进行输出（§13.2.1）和使用 `ifstream` 进行输入（§13.2.2）。
- 测试文件是否存在（§13.2.3）。
- 测试文件末尾（§13.2.4）。
- 让用户输入文件名（§13.2.5）。
- 以所需格式写入数据（§13.3）。
- 使用 `getline`、`get` 和 `put` 函数读写数据（§13.4）。
- 使用 `fstream` 对象读写数据（§13.5）。
- 以指定模式打开文件（§13.5）。
- 使用 `eof()`、`fail()`、`bad()` 和 `good()` 函数测试流状态（§13.6）。
- 理解文本 I/O 和二进制 I/O 的区别（§13.7）。
- 使用 `write` 函数写入二进制数据（§13.7.1）。
- 使用 `read` 函数读取二进制数据（§13.7.2）。
- 使用 `reinterpret_cast` 运算符将原始类型值和对象转换为字节数组（§13.7）。
- 读写数组和对象（§§13.7.3–13.7.4）。
- 使用 `seekp` 和 `seekg` 函数移动文件指针以进行随机文件访问（§13.8）。
- 打开文件以同时进行输入和输出以更新文件（§13.9）。

## 13.1 简介

你可以使用 `ifstream`、`ofstream` 和 `fstream` 类中的函数从文件读取/写入数据。

存储在变量、数组和对象中的数据是临时的；程序终止时会丢失。要永久存储程序中创建的数据，必须将其保存在永久存储介质（如磁盘）上的文件中。文件可以传输，并可由其他程序稍后读取。第 4.11 节“简单文件输入和输出”介绍了涉及数值的简单文本 I/O。本章详细介绍 I/O。

C++ 提供了 `ifstream`、`ofstream` 和 `fstream` 类用于处理和操作文件。这些类定义在 `<fstream>` 头文件中。`ifstream` 类用于从文件读取数据，`ofstream` 类用于向文件写入数据，`fstream` 类可用于读取和写入文件中的数据。

C++ 使用术语 `stream` 来描述数据流。如果它流向你的程序，则该流称为 `输入流`。如果它从你的程序流出，则称为 `输出流`。C++ 使用对象来读取/写入数据流。为方便起见，输入对象称为 `输入流`，输出对象称为 `输出流`。

你已经在程序中使用了输入流和输出流。`cin`（控制台输入）是用于从键盘读取输入的预定义对象，`cout`（控制台输出）是用于向控制台输出字符的预定义对象。这两个对象定义在 `<iostream>` 头文件中。在本章中，你将学习如何从文件读取/写入数据。

- 输入流
- 输出流
- cin 流
- cout 流

## 13.2 文本 I/O

文本文件中的数据可以由文本编辑器读取。

本节演示如何执行简单的文本输入和输出。

每个文件都放在文件系统的某个目录中。绝对文件名包含带有完整路径和驱动器号的文件名。例如，`c:\\examples\\scores.txt` 是 Windows 操作系统上文件 `scores.txt` 的绝对文件名。这里 `c:\\example` 被称为该文件的 `目录路径`。绝对文件名依赖于机器。在 UNIX 上，绝对文件名可能是 `/home/liang/example/scores.txt`，其中 `/home/liang/example` 是文件 `scores.txt` 的目录路径。

`相对文件名` 相对于其当前工作目录。相对文件名的完整目录路径被省略。例如，`scores.txt` 是一个相对文件名。如果其当前工作目录是 `c:\\example`，则绝对文件名将是 `c:\\examples\\scores.txt`。

- 绝对文件名
- 目录路径
- 相对文件名

### 13.2.1 将数据写入文件

`ofstream` 类可用于将原始数据类型值、数组、字符串和对象写入文本文件。清单 13.1 演示了如何写入数据。该程序创建 `ofstream` 的一个实例，并向文件 `scores.txt` 写入两行。每行包含名（字符串）、中间名首字母（字符）、姓（字符串）和分数（整数）。

### 清单 13.1 TextFileOutput.cpp

```cpp
#include <iostream>
#include <fstream>

using namespace std;

int main()
{
    ofstream output;

    // Create a file
    output.open("scores.txt");

    // Write two lines
    output << "John" << " " << "T" << " " << "Smith" << " " << 90 << endl;
    output << "Eric" << " " << "K" << " " << "Jones"
    << " " << 85 << endl;

    output.close();

    cout << "Done" << endl;

    return 0;
}
```

由于 `ofstream` 类定义在 `fstream` 头文件中，第 2 行包含此头文件。

第 7 行使用无参构造函数从 `ofstream` 类创建一个名为 output 的对象。第 10 行为 output 对象打开名为 scores.txt 的文件。如果文件不存在，则创建一个新文件。如果文件已存在，其内容将在没有警告的情况下被销毁。

你可以使用流插入运算符 (<<) 向 output 对象写入数据，就像向 cout 对象发送数据一样。第 13–16 行将字符串和数值写入 output，如图 13.1 所示。

### 图 13.1 输出流将数据发送到文件。

必须使用 close() 函数（第 18 行）关闭对象的流。如果未调用此函数，数据可能无法正确保存在文件中。

你可以使用以下构造函数打开输出流：
ofstream output("scores.txt");

此语句等价于

```cpp
ofstream output;
output.open("scores.txt");
```

> **注意** 如果文件已存在，其内容将在没有警告的情况下被销毁。

> **注意** Windows 的目录分隔符是反斜杠 (\)。反斜杠是特殊转义字符，在字符串字面量中应写为 \\（参见表 4.5）。例如，

```cpp
output.open("c:\\example\\scores.txt");
```

> **注释**
> 绝对文件名依赖于平台。最好使用不带绝对驱动器号的 *相对文件名*。如果使用 IDE 运行 C++，可以在 IDE 中指定相对文件名的目录。例如，数据文件的默认目录与 Visual C++ 中的源代码位于同一目录。

### 13.2.2 从文件读取数据

`ifstream` 类可用于从文本文件读取数据。清单 13.2 演示了如何读取数据。该程序创建 `ifstream` 的一个实例，并从前一个示例中创建的文件 scores.txt 读取数据。

### 清单 13.2 TextFileInput.cpp

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
    ifstream input("scores.txt");

    // Read data
    string firstName;
    char mi;
    string lastName;
    int score;

    input >> firstName >> mi >> lastName >> score;
    cout << firstName << " " << mi << " " << lastName << " "
        << score << endl;

    input >> firstName >> mi >> lastName >> score;
    cout << firstName << " " << mi << " " << lastName << " "
        << score << endl;

    input.close();

    cout << "Done" << endl;

    return 0;
}
```

```
John T Smith 90
Eric K Jones 85
Done
```

由于 `ifstream` 类定义在 `fstream` 头文件中，第 2 行包含此头文件。

第 8 行从 `ifstream` 类为文件 `scores.txt` 创建一个名为 `input` 的对象。

你可以使用流提取运算符 (`>>`) 从 `input` 对象读取数据，就像从 `cin` 对象读取数据一样。第 15 行和第 19 行从输入文件读取字符串和数值，如图 13.2 所示。

`close()` 函数（第 23 行）用于关闭对象的流。不必关闭输入文件，但这样做是一种良好的做法，以释放文件占用的资源。

你可以使用以下构造函数打开输入流：

```cpp
ifstream input("scores.txt");
```

