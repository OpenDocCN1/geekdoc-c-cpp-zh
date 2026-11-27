

| 文件访问标志 | 含义 |
| :--- | :--- |
| ios::app | 追加模式。如果文件已存在，其内容将被保留，所有输出都写入文件末尾。默认情况下，此标志会在文件不存在时创建文件。 |
| ios::ate | 如果文件已存在，程序会直接跳转到文件末尾。输出可以写入文件中的任何位置。 |
| ios::binary | 二进制模式。当以二进制模式打开文件时，数据以纯二进制格式写入或读取。（默认模式为文本。） |
| ios::in | 输入模式。将从文件读取数据。如果文件不存在，不会创建文件，open函数将失败。 |
| ios::out | 输出模式。将向文件写入数据。默认情况下，如果文件已存在，其内容将被删除。 |
| ios::trunc | 如果文件已存在，其内容将被删除（截断）。这是ios::out使用的默认模式。 |

如果多个标志通过`|`运算符连接，则可以一起使用。例如，假设`dataFile`是以下语句中的一个`fstream`对象：

```cpp
dataFile.open("info.txt", ios::in | ios::out);
```

此语句以输入和输出模式打开文件`info.txt`。这意味着可以向文件写入数据并从中读取数据。

> **注意：** 单独使用时，`ios::out`标志会在文件已存在时导致其内容被删除。但是，当与`ios::in`标志一起使用时，文件的现有内容将被保留。如果文件不存在，则会创建该文件。

以下语句以只能将数据写入文件末尾的方式打开文件：

```cpp
dataFile.open("info.txt", ios::out | ios::app);
```

通过使用不同的访问标志组合，可以以多种可能的模式打开文件。

程序 12-1 使用一个`fstream`对象以输出模式打开文件，然后向文件写入数据。

## 程序 12-1

```cpp
// This program uses an fstream object to write data to a file.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   fstream dataFile;

   cout << "Opening file...\n";
   dataFile.open("demofile.txt", ios::out); // Open for output
   cout << "Now writing data to the file.\n"; // Write line 1
   dataFile << "Jones\n"; // Write line 2
   dataFile << "Smith\n"; // Write line 3
   dataFile << "Willis\n"; // Write line 4
   dataFile << "Davis\n";
   dataFile.close(); // Close the file
   cout << "Done.\n";
   return 0;
}
```

## 程序输出

打开文件...
正在向文件写入数据。
完成。

## 向文件 demofile.txt 输出

Jones
Smith
Willis
Davis

程序 12-1 的文件输出显示方式如下，即如果在屏幕上显示文件内容时的样子。`\n`字符导致每个名称显示在单独一行。但是，实际文件内容以字符流的形式出现，如图 12-1 所示。

## 图 12-1

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_679_0.png)

如图所示，`\n`字符与所有其他字符一起写入文件。字符按程序写入的顺序依次添加到文件中。最后一个字符是文件结束标记。它是标记文件末尾的字符，并在关闭文件时自动写入。（用于标记文件末尾的实际字符取决于所使用的操作系统。它始终是一个非打印字符。例如，某些系统使用 Ctrl-Z。）

程序 12-2 是对程序 12-1 的修改，进一步说明了文件的顺序特性。打开文件，向其中写入两个名称，然后关闭文件。随后，程序以追加模式（使用`ios::app`访问标志）重新打开文件。当以追加模式打开文件时，其内容将被保留，所有后续输出都将追加到文件末尾。在关闭文件并终止程序之前，会向文件中添加两个名称。

## 程序 12-2

```cpp
// This program writes data to a file, closes the file,
// then reopens the file and appends more data.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ofstream dataFile;

   cout << "Opening file...\n";
   // Open the file in output mode.
   dataFile.open("demofile.txt", ios::out);
   cout << "Now writing data to the file.\n";
   dataFile << "Jones\n"; // Write line 1
   dataFile << "Smith\n"; // Write line 2
   cout << "Now closing the file.\n";
   dataFile.close(); // Close the file

   cout << "Opening the file again...\n";
   // Open the file in append mode.
   dataFile.open("demofile.txt", ios::out | ios::app);
   cout << "Writing more data to the file.\n";
   dataFile << "Willis\n"; // Write line 3
   dataFile << "Davis\n"; // Write line 4
   cout << "Now closing the file.\n";
   dataFile.close(); // Close the file

   cout << "Done.\n";
   return 0;
}
```

> 向文件 demofile.txt 输出
> Jones
> Smith
> Willis
> Davis

第一次打开文件时，名称的写入方式如图 12-2 所示。

## 图 12-2

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_680_0.png)

关闭文件并自动写入文件结束字符。重新打开文件时，新输出将追加到文件末尾，如图 12-3 所示。

## 图 12-3

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_680_1.png)

注意：如果第二次打开文件时仅使用`ios::out`标志而不使用`ios::app`，则文件内容将被删除。如果是这种情况，名称 Jones 和 Smith 将被擦除，文件将只包含名称 Willis 和 Davis。

## 使用 ifstream 和 ofstream 对象的文件打开模式

`ifstream` 和 `ofstream` 数据类型各自具有打开文件的默认模式。此模式确定可以对文件执行的操作，以及如果要打开的文件已存在时会发生什么。表 12-3 描述了每种数据类型的默认打开模式。

| 文件类型 | 默认打开模式 |
| :--- | :--- |
| ofstream | 文件仅以输出模式打开。可以向文件写入数据，但不能从中读取数据。如果文件不存在，则会创建该文件。如果文件已存在，其内容将被删除（文件被截断）。 |
| ifstream | 文件仅以输入模式打开。可以从文件读取数据，但不能向其中写入数据。文件内容将从开头读取。如果文件不存在，open 函数将失败。 |

无法更改 `ifstream` 文件只能读取、`ofstream` 文件只能写入这一事实。但是，可以通过将文件访问标志作为 `open` 函数的可选第二个参数来更改对这些文件执行操作的方式。以下代码显示了使用 `ofstream` 对象的示例。

```cpp
ofstream outputFile;
outputFile.open("values.txt", ios::out | ios::app);
```

`ios::app` 标志指定写入 `values.txt` 文件的数据应追加到其现有内容中。

## 在打开文件之前检查文件是否存在

有时，您希望在以输出模式打开文件之前确定文件是否已存在。可以先尝试以输入模式打开文件来实现此目的。如果文件不存在，打开操作将失败。在这种情况下，可以通过以输出模式打开文件来创建它。以下代码给出了一个示例。

```cpp
fstream dataFile;
dataFile.open("values.txt", ios::in);
if (dataFile.fail())
{
   // The file does not exist, so create it.
   dataFile.open("values.txt", ios::out);
   //
   // Continue to process the file...
}
else // The file already exists.
{
    dataFile.close();
    cout << "The file values.txt already exists.\n";
}
```

## 使用文件流对象定义语句打开文件

使用 `open` 成员函数的替代方法是使用文件流对象定义语句打开文件。以下是一个示例：

```cpp
fstream dataFile("names.txt", ios::in | ios::out);
```

此语句定义一个名为 `dataFile` 的 `fstream` 对象，并使用它打开文件 `names.txt`。文件以输入和输出模式打开。当程序在定义对象时知道文件名和访问模式时，此技术消除了调用 `open` 函数的需要。您也可以将此技术与 `ifstream` 和 `ofstream` 对象一起使用，如以下示例所示。

```cpp
ifstream inputFile("info.txt");
ofstream outputFile("addresses.txt");
ofstream dataFile("customers.txt", ios::out | ios::app);
```

您也可以在使用此技术打开文件后测试错误。以下代码给出了一个示例。

```cpp
ifstream inputFile("SalesData.txt");
if (!inputFile)
    cout << "Error opening SalesData.txt.\n";
```

## 关于文件名的更多信息

每个操作系统都有自己的文件命名规则。大多数系统允许长文件名，例如：

- SalesInfoFrom1997
- CorpSalesReport
- VehicleRegistrations

某些系统只允许较短的文件名。例如，较旧的 MS-DOS 操作系统允许文件名不超过八个字符，并带有可选的三个字符扩展名。

扩展名通常与文件名一起使用。名称和扩展名由一个句点（称为“点”）分隔。虽然文件名标识文件的用途，但扩展名通常标识文件中包含的数据类型。例如，`.txt` 扩展名标识可以用记事本等文本编辑器打开的文本文件。`.cpp` 扩展名标识 C++ 程序。文件名 `payroll.cpp` 将标识用 C++ 编写的工资单程序。表 12-4 列出了其他示例文件名及其包含的数据类型。

