

```cpp
ofstream output;
// Create a file
output.open("scores.txt");
// Write two lines
output << "John" << " " << "T" << " " << "Smith" << " " << 90 << endl;
cout << "Eric" << " " << "K" << " " << "Jones"
<< " " << 85 << endl;
output.close();
cout << "Done" << endl;
return 0;
}
```

由于 ofstream 类定义在 fstream 头文件中，第 2 行包含此头文件。第 7 行使用无参构造函数从 ofstream 类创建一个名为 output 的对象。第 10 行为 output 对象打开名为 scores.txt 的文件。如果文件不存在，则创建一个新文件。如果文件已存在，其内容将在没有警告的情况下被销毁。你可以使用流插入运算符（<<）向 output 对象写入数据，方式与向 cout 对象发送数据相同。第 13-16 行将字符串和数值写入 output，如图 13.1 所示。

![](img/a3e51f581794c1a71fc8822a36605679_517_0.png)

图 13.1 输出流将数据发送到文件。

close() 函数（第 18 行）必须用于关闭对象的流。如果未调用此函数，数据可能无法正确保存到文件中。

你可以使用以下构造函数打开输出流：

```cpp
ofstream output("scores.txt");
```

此语句等效于

```cpp
ofstream output;
output.open("scores.txt");
```

> **注意** 如果文件已存在，其内容将在没有警告的情况下被销毁。

> **注意** Windows 的目录分隔符是反斜杠 (\)。反斜杠是特殊转义字符，在字符串字面量中应写为 \\（参见表 4.5）。例如。

```cpp
output.open("c:\\example\\scores.txt");
```

> **备注** 绝对文件名依赖于平台。最好使用不带绝对驱动器号的 *相对文件名*。如果使用 IDE 运行 C++，可以在 IDE 中指定相对文件名的目录。例如，数据文件的默认目录与 Visual C++ 中的源代码位于同一目录。

## 13.2.2 从文件读取数据

`ifstream` 类可用于从文本文件读取数据。清单 13.2 演示了如何读取数据。该程序创建 `ifstream` 的实例，并从前一个示例中创建的文件 `scores.txt` 读取数据。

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

![](img/a3e51f581794c1a71fc8822a36605679_518_0.png)

由于 `ifstream` 类定义在 `fstream` 头文件中，第 2 行包含此头文件。

第 8 行为文件 `scores.txt` 从 `ifstream` 类创建一个名为 `input` 的对象。

你可以使用流提取运算符（`>>`）从 `input` 对象读取数据，方式与从 `cin` 对象读取数据相同。第 15 行和第 19 行从输入文件读取字符串和数值，如图 13.2 所示。

`close()` 函数（第 23 行）用于关闭对象的流。不必关闭输入文件，但这样做是一种良好做法，以释放文件占用的资源。

你可以使用以下构造函数打开输入流：

```cpp
ifstream input("scores.txt");
```

![](img/a3e51f581794c1a71fc8822a36605679_519_0.png)

图 13.2 输入流从文件读取数据。

此语句等效于

```cpp
ifstream input;
input.open("scores.txt");
```

> **注意** 要正确读取数据，你需要知道数据的存储方式。例如，如果文件中将 score 作为带小数点的 double 值存储，清单 13.2 中的程序将无法工作。

了解数据格式

## 13.2.3 测试文件是否存在

读取文件时如果文件不存在，程序将运行并产生错误结果。你的程序可以检查文件是否存在吗？可以。你可以在调用 open 函数后立即调用 fail() 函数。如果 fail() 返回 true，则表示文件不存在。

文件不存在？

```cpp
1 // Open a file
2 input.open("scores.txt");
3
4 if (input.fail())
5   cout << "File does not exist" << endl;
6   cout << "Exit program" << endl;
7
8 return 0;
9 }
```

检查文件操作

## 13.2.4 测试文件结束符

清单 13.2 从数据文件读取两行。如果你不知道文件中有多少行并想全部读取，如何识别文件结束符？你可以在输入对象上调用 eof() 函数来检测它，如清单 5.6 ReadAllData.cpp 中所述。但是，如果最后一个数字后有额外的空白字符，此程序将无法工作。要理解这一点，让我们看看图 13.3 中显示的包含数字的文件。请注意，最后一个数字后有一个额外的空白字符。

eof 函数

| 9 | 5 | . | 5 | 5 | 6 | 7 | 0 | 0 | . | 2 | 1 | . | 5 | 5 | w |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 | 3 | . | 3 | . | 3 | 1 | 2 | 1 | . | 9 | 8 | 5 | . | 6 |

空白字符

图 13.3 文件包含由空格分隔的数字。

如果使用以下代码读取所有数据并求和，最后一个数字将被添加两次。

```cpp
ifstream input("score.txt");

double sum = 0;
double number;
while (input.eof()) // Continue if not end of file
{
    input >> number; // Read data
    cout << number << " "; // Display data
    sum += number;
}
```

这是因为当读取最后一个数字 85.6 时，文件系统不知道它是最后一个数字，因为最后一个数字后有空白字符。因此，eof() 函数返回 false。当程序再次读取该数字时，eof() 函数返回 true，但变量 number 未更改，因为从文件中没有读取任何内容。变量 number 仍然包含值 85.6，该值再次被添加到 sum。

修复此问题有两种方法。一种是在读取数字后立即检查 eof() 函数。如果 eof() 函数返回 true，则退出循环，如以下代码所示：

```cpp
ifstream input("score.txt");

double sum = 0;
double number;
while (input.eof()) // Continue if not end of file
{
    input >> number; // Read data
    if (input.eof()) break;
    cout << number << " "; // Display data
    sum += number;
}
```

修复此问题的另一种方法是编写如下代码：

```cpp
while (input >> number) // Continue to read data until it fails
{
    cout << number << " "; // Display data
    sum += number;
}
```

语句 `input >> number` 实际上是调用一个运算符函数。运算符函数将在第 14 章介绍。如果读取了一个数字，此函数返回一个对象；否则返回 NULL。NULL 是常量值 0。当用作循环语句或选择语句中的条件时，C++ 会自动将其转换为布尔值 false。如果从输入流中没有读取数字，`input >> number` 返回 NULL 并且循环终止。

清单 13.3 给出了一个从文件读取数字并显示其和的完整程序。

### 清单 13.3 TestEndOfFile.cpp

```cpp
1 #include <iostream>
2 #include <fstream>
3 using namespace std;
4
5 int main()
6 {
7 // Open a file
8 ifstream input("score.txt");
```

包含 fstream 头文件

创建 input 对象

```cpp
if (input.fail())
{
    cout << "File does not exist" << endl;
    cout << "Exit program" << endl;
    return 0;
}

double sum = 0;
double number;
while (input >> number) // Continue if not end of file
{
    cout << number << " "; // Display data
    sum += number;
}
input.close();

cout << "\nSum is " << sum << endl;

return 0;
}
```

```
95.5 6 70.2 1.55 12 3.3 12.9 85.6
Total is 287.05
```

![](img/a3e51f581794c1a71fc8822a36605679_521_0.png)

程序在循环中读取数据（第 19-23 行）。循环的每次迭代读取一个数字并将其添加到 sum。当输入到达文件末尾时，循环终止。

## 13.2.5 让用户输入文件名

在前面的示例中，文件名是程序中硬编码的字符串字面量。在许多情况下，最好让用户在运行时输入文件名。清单 13.4 给出了一个示例，提示用户输入文件名并检查文件是否存在。

### 清单 13.4 CheckFile.cpp

```cpp
#include <iostream>
#include <fstream>
#include <string>

using namespace std;

int main()
{
    string filename;
    cout << "Enter a file name: ";
    cin >> filename;

    ifstream input(filename.c_str());

    if (input.fail())
        cout << filename << " does not exist" << endl;
    else
        cout << filename << " exists" << endl;

    return 0;
}
```

