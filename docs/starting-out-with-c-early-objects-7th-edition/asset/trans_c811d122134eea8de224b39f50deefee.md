

| 文件模式标志 | 含义 |
| :--- | :--- |
| `ios::app` | 追加模式。如果文件已存在，其内容将被保留，所有输出都将写入文件末尾。默认情况下，如果文件不存在，该标志会导致文件被创建。 |
| `ios::ate` | 对文件的初始输出将在文件末尾进行。 |
| `ios::binary` | 二进制模式。当以二进制模式打开文件时，其内容将按内存中显示的样子精确写入磁盘。（默认模式为文本。） |
| `ios::in` | 输入模式。将从文件中读取信息。如果文件不存在，则不会创建文件，且打开操作将失败。 |
| `ios::out` | 输出模式。将向文件写入信息。默认情况下，如果文件已存在，其内容将被丢弃。 |
| `ios::trunc` | 如果文件已存在，其内容将被删除（截断）。这是 `ios::out` 使用的默认模式。 |

## 使用文件流构造函数打开文件

ifstream、ofstream 和 fstream 类都带有构造函数，可以接受文件名作为参数，打开文件并将其与流关联。这些模式标志会自动打开文件。这样就无需单独调用 open 成员函数。以下是一些示例：

```
ifstream infile("name.dat");
fstream iofile("name.dat", ios::in | ios::out);
```

## 测试文件操作错误

调用打开文件（例如 `infile.open("name.dat", ios::in);`）时，如果 name.dat 文件不存在，或者文件受写保护且您尝试打开该文件，则调用将失败。在尝试使用文件之前，您应该测试文件打开是否成功。测试文件打开操作是否成功的方法是在调用打开文件（或调用构造函数）后立即调用流对象的 fail 成员函数。如果打开操作成功，流对象的 fail 成员函数返回的值为 false（或零）；如果打开失败，则返回 true（或非零）。因此，如果打开失败，表达式 `infile.fail()` 将为 true。

```
ifstream infile("customer.dat", ios::in);
```

```
if (infile.fail())
{
    cout << "The customer.dat file could not be opened";
    exit(1);
}
```

其他文件操作（例如尝试读取或写入文件）可能因各种硬件相关原因而失败。例如，磁盘驱动器可能出错，磁盘可能已满，或磁盘驱动器可能发生故障。同样，如果文件中没有更多数据可读，则尝试读取文件将失败。如果在 I/O 操作期间遇到文件结束条件，eof 成员函数将返回 true。例如，可以使用如下代码检测打开文件失败的情况：

```
if ((infile = fopen("customer.dat", "r")) == NULL)
{
    cout << "The customer.dat file could not be opened";
    exit(1);
}
```

此代码将检测以输入方式打开文件失败的情况并终止程序。

## 测试文件末尾

测试文件末尾是通过调用 eof 成员函数来完成的，如您在第 3 章中所学。但是，当使用提取运算符时，eof 函数并不是确定何时停止从文件读取的最佳方法。取决于文件中的最后一个数据项后面是否有换行符，使用 eof 检查文件末尾会导致要么遗漏文件中的最后一个数据项，要么读取两次最后一个数据项。确定何时停止从文件读取的更好方法是尝试读取，然后调用 fail 函数以了解读取是否成功。以下代码片段将读取文件中存储的所有数字并将其打印到屏幕上：

```
string filename;
cout << "Enter the name of the file:";
cin >> filename;
ifstream FileIn(filename);
if (!FileIn)
{
    cout << "Cannot open the file " << filename
         << endl;
}
cout << "Contents of the file are:\n";
int number;
int count = 0;
while (FileIn >> number)
{
    cout << number << " ";
}
```

测试读取操作是否成功还有另一种方法。这种方法基于这样一个事实：提取运算符 >> 返回一个值，可以对其进行测试以确定操作是否成功。您可以使用此方法进行读取，随后的成功测试可以通过将读取操作作为 while 循环的循环继续条件来完成，如下所示：

```
cout << "Contents of the file are:\n";
int count = 0;
while (FileIn >> number)
{
    cout << number << " ";
}
```

请注意，循环外的初始读取和循环末尾的第二次读取都被消除了，因为它们已被合并到循环测试中。

eof 函数可以可靠地用于测试二进制文件中的数据结束，因为这种文件中没有空格分隔符。二进制文件将在后面的章节中介绍。

## 检查点

- 13.1 在 C++ 程序之外，文件是如何标识的？
- 13.2 当程序使用文件时，必须执行哪三个步骤？
- 13.3 C++ 程序执行文件操作需要哪个头文件？
- 13.4 描述以下每种文件流类型：
  - ofstream
  - ifstream
  - fstream
- 13.5 在向文件写入信息或从文件读取信息之前，必须执行哪种文件操作？
- 13.6 编写一条语句，以输出方式打开文件 names.dat。
- 13.7 假设 datInFile 是一个 fstream 对象，编写一条语句，以输出方式打开文件 customers.dat，其中所有文件输出都将写入文件末尾。
- 13.8 假设 datInFile 是一个 fstream 对象，编写一条语句，以输入和输出方式打开文件 payable.dat。
- 13.9 编写一个 if 语句，测试输出文件流的 fail 成员，以确定文件是否成功打开。
- 13.10 编写一条语句，关闭与文件流对象 outFile 关联的文件对象。

## 13.12 输出格式

概念：输出格式在所有输出流对象上的工作方式相同。
输出格式在文件流对象上的工作方式与 cout 对象相同。特别是，您在第 3 章中学习的 I/O 操纵符。

- setw
- setfill
- setprecision

- fixed
- showpoint
- right

这些操纵符在输出文件流上的工作方式与 cout 相同。程序 13-12 演示了使用 setw 将发送到文件的输出排列成列。

### 程序 13-3

```
// This program stores a table of numbers into a file
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    const int NUMBERS = 9;
    int count;        // Loop counter
    int nums[NUMBERS] = { 2897, 5, 837,
                          34, 7, 1623,
                          390, 3456, 12 };

    // Write the numbers to a file.
    cout << "Writing the numbers to the file.\n";
    ofstream outputFile; // File stream object

    // Open the file in output mode.
    outputFile.open("nums.txt");

    for (int count = 0; count < NUMBERS; count++)
        outputFile << nums[count] << endl;

    // Close the file
    outputFile.close();
    cout << "Done.\n";
    return 0;
}
```

```
Output File: nums.txt
2897   5   837
34   7   1623
390   3456   12
```

图 13-1 显示了字符在文件中出现的方式。

### 图 13-1

| 2 | 8 | 9 | 7 | | | | 5 | | | 8 | 3 | 7 | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | 3 | 4 | | | | 7 | | | 1 | 9 | 2 | 5 | | |
| 9 | 9 | 0 | | 3 | 4 | 5 | 6 | | | | 1 | 2 | | |
| EOF | | | | | | | | | | | | | | |

## 使用 stringstream 对象进行格式化

在第 11 章中，您学习了库类 stringstream。该类的对象能够向内存中存储的字符串写入数据，并可用于格式化某些类型的数据。您将看到在使用 stringstream 类之前，如何在程序中包含相应的头文件：

```
#include <sstream>
```

stringstream 类型的流对象以通常方式定义：

```
stringstream ostr;
```

定义字符串流对象后，我们可以使用插入运算符 << 向其写入数据，就像向 cout 写入数据一样。然后可以使用成员函数 str() 提取字符串流中的 C 字符串。例如，要将写入字符串流对象的字符串打印到屏幕上，可以编写

```
cout << ostr.str();
```

程序 13-4 演示了字符串输出流的用法。它只是将前五个正整数的平方写入字符串对象，然后提取字符串并使用 cout 将其打印到屏幕上：

