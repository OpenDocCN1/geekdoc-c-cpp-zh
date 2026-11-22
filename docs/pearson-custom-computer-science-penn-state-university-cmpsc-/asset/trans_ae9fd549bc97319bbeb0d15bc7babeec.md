
## 图 25

![](img/ea048bc65e8ee21d98a0fbb890f80641_285_0.png)

## 程序 22

```
// This program reads data from a file.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ifstream inputFile;
   int number;

   // Open the file.
   inputFile.open("ListOfNumbers.txt");

   // Read the numbers from the file and
   // display them.
   while (inputFile >> number)
      cout << number << endl;

   // Close the file.
   inputFile.close();
   return 0;
}
```

## 程序输出

100
200
300
400
500
600
700

仔细看看第 16 行：

```
while (inputFile >> number)
```

请注意，从文件中提取数据的语句被用作 while 循环中的布尔表达式。它的工作原理如下：

- 表达式 `inputFile >> number` 执行。
- 如果从文件中成功读取一个项目，则该项目存储在 `number` 变量中，表达式返回 `true` 以指示成功。在这种情况下，第 18 行的语句执行，循环重复。
- 如果文件中没有更多项目可读，表达式 `inputFile >> number` 返回 `false`，指示未读取值。在这种情况下，循环终止。

因为 >> 运算符返回的值控制循环，所以它将读取文件中的项目，直到到达文件末尾。

## 测试文件打开错误

在某些情况下，open 成员函数将无法工作。例如，如果文件 info.txt 不存在，以下代码将失败：

```
ifstream inputFile;
inputFile.open("info.txt");
```

有一种方法可以确定 open 成员函数是否成功打开了文件。调用 open 成员函数后，您可以将文件流对象视为布尔表达式进行测试。程序 23 显示了一个示例。

## 程序 23

```
// This program tests for file open errors.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ifstream inputFile;
   int number;

   // Open the file.
   inputFile.open("BadListOfNumbers.txt");

   // If the file successfully opened, process it.
   if (inputFile)
   {
      // Read the numbers from the file and
      // display them.
      while (inputFile >> number)
      {
         cout << number << endl;
      }
   }
(program continues)
```

## 程序 23（续）

```
24 // Close the file.
25 inputFile.close();
26 }
27 else
28 {
29 // Display an error message.
30 cout << "Error opening the file.\n";
31 }
32 return 0;
33 }
```

## 程序输出（假设 BadListOfNumbers.txt 不存在）

打开文件时出错。

让我们仔细看看代码的某些部分。第 12 行调用 inputFile 对象的 open 成员函数来打开文件 ListOfNumbers.txt。然后，第 15 行的 if 语句将 inputFile 对象的值视为布尔表达式进行测试。以这种方式测试时，如果文件成功打开，inputFile 对象将返回 true 值。否则，它将返回 false 值。示例输出显示，如果程序无法打开文件，它将显示一条错误消息。

检测打开文件失败的另一种方法是使用 fail 成员函数，如以下代码所示：

```
ifstream inputFile;
inputFile.open("customers.txt");
if (inputFile.fail())
{
    cout << "Error opening file.\n";
}
else
{
    // Process the file.
}
```

当尝试的文件操作不成功时，fail 成员函数返回 true。使用文件 I/O 时，您应始终测试文件流对象以确保文件已成功打开。如果无法打开文件，应通知用户，并由程序采取适当措施。

## 允许用户指定文件名

在前面的每个示例中，要打开的文件名都作为字符串字面量硬编码到程序中。在许多情况下，您希望用户指定程序要打开的文件名。在 C++ 11 中，您可以将字符串对象作为参数传递给文件流对象的 open 成员函数。程序 24 显示了一个示例。这是程序 23 的修改版本。此版本提示用户输入文件名。在第 15 行，用户输入的名称存储在名为 filename 的字符串对象中。在第 18 行，filename 对象作为参数传递给 open 函数。

## 程序 24

```
// This program lets the user enter a filename.
#include <iostream>
#include <string>
#include <fstream>
using namespace std;

int main()
{
   ifstream inputFile;
   string filename;
   int number;

   // Get the filename from the user.
   cout << "Enter the filename: ";
   cin >> filename;

   // Open the file.
   inputFile.open(filename);

   // If the file successfully opened, process it.
   if (inputFile)
   {
      // Read the numbers from the file and
      // display them.
      while (inputFile >> number)
         cout << number << endl;

      // Close the file.
      inputFile.close();
   }
   else
   {
      // Display an error message.
      cout << "Error opening the file.\n";
   }

   return 0;
}
```

## 以粗体显示示例输入的程序输出

输入文件名：ListOfNumbers.txt [Enter]
100
200
300
400
500
600
700

## 在较旧版本的 C++ 中使用 c_str 成员函数

在较旧版本的 C++ 语言中（C++ 11 之前），文件流对象的 open 成员函数不会接受字符串对象作为参数。open 成员函数要求您将文件名作为以 null 结尾的字符串（也称为 C 字符串）传递。字符串字面量在内存中存储为以 null 结尾的 C 字符串，但字符串对象不是。

幸运的是，字符串对象有一个名为 c_str 的成员函数，它以以 null 结尾的 C 字符串格式返回对象的内容。以下是调用该函数的一般格式：

```
stringObject.c_str()
```

在一般格式中，stringObject 是字符串对象的名称。c_str 函数以以 null 结尾的 C 字符串形式返回存储在 stringObject 中的字符串。

例如，程序 24 中的第 18 行可以重写为以下方式，以使程序与较旧版本的 C++ 兼容：

```
inputFile.open(filename.c_str());
```

在此版本的语句中，filename.c_str() 返回的值作为参数传递给 open 函数。

## 检查点

- 16 什么是输出文件？什么是输入文件？
- 17 当程序使用文件时，必须执行哪三个步骤？
- 18 文本文件和二进制文件有什么区别？
- 19 顺序访问和随机访问有什么区别？
- 20 如果要将数据写入文件，应创建哪种类型的文件流对象？
- 21 如果要从文件读取数据，应创建哪种类型的文件流对象？
- 22 编写一个短程序，使用 for 循环将数字 1 到 10 写入文件。
- 23 编写一个短程序，打开您为检查点 22 编写的程序创建的文件，从文件中读取所有数字并显示它们。

## 可选主题：中断和继续循环

概念：break 语句导致循环提前终止。continue 语句导致循环停止当前迭代并开始下一次迭代。

> 警告！请谨慎使用 break 和 continue 语句。因为它们绕过控制循环迭代的正常条件，这些语句会使代码难以理解和调试。出于这个原因，您应尽可能避免使用 break 和 continue。但是，因为它们是 C++ 语言的一部分，我们在本节中简要讨论它们。

有时在循环完成所有迭代之前停止循环是必要的。break 语句也可以放在循环内部。当遇到它时，循环停止，程序跳转到循环后紧随其后的语句。

以下程序段中的 while 循环看似要执行 10 次，但 break 语句导致它在第五次迭代后停止。

```
int count = 0;
while (count++ < 10)
{
    cout << count << endl;
    if (count == 5)
        break;
}
```

程序 25 使用 break 语句中断 for 循环。程序要求用户输入一个数字，然后显示该数字的 0 到 10 次幂的值。用户可以随时通过输入 Q 来停止循环。

## 程序 25

```
// This program raises the user's number to the powers
// of 0 through 10.
#include <iostream>
#include <cmath>
using namespace std;

int main()
{
    double value;
    char choice;

    cout << "Enter a number: ";
    cin >> value;
    cout << "This program will raise " << value;
    cout << " to the powers of 0 through 10.\n";
    for (int count = 0; count <= 10; count++)
    {
        cout << value << " raised to the power ";
        cout << count << " is " << pow(value, count);
        cout << "\nEnter Q to quit or any other key ";
        cout << "to continue. ";
        cin >> choice;
        if (choice == 'Q' || choice == 'q')
            break;
    }
    return 0;
}
```

(程序输出继续)
