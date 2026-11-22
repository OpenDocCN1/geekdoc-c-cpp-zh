

以下代码展示了打开文件以进行输出（写入）的示例。

```cpp
ofstream outputFile;
outputFile.open("Employees.txt");
```

第一条语句定义了一个名为 outputFile 的 ofstream 对象。第二条语句调用该对象的 open 成员函数，将字符串 "Employees.txt" 作为参数传递。在这条语句中，open 成员函数创建 Employees.txt 文件，并将其与 outputFile 对象关联。这段代码执行后，你将能够使用 outputFile 对象向 Employees.txt 文件写入数据。重要的是要记住，当你调用 ofstream 对象的 open 成员函数时，指定的文件将被创建。如果指定的文件已存在，它将被擦除，并创建一个同名的新文件。

通常，在打开文件时，你需要同时指定其路径和名称。例如，在 Windows 系统中，以下语句打开文件 `C:\data\inventory.txt`:

```cpp
inputFile.open("C:\\data\\inventory.txt");
```

在这条语句中，文件 C:\data\inventory.txt 被打开并与 inputFile 关联。

> 注意：请注意文件路径中使用了两个反斜杠。在字符串字面量中，需要两个反斜杠来表示一个反斜杠。

可以在一条语句中定义文件流对象并打开文件。以下是一个示例：

```cpp
ifstream inputFile("Customers.txt");
```

这条语句定义了一个名为 inputFile 的 ifstream 对象并打开 Customer.txt 文件。以下是一个示例，定义了一个名为 outputFile 的 ofstream 对象并打开 Employees.txt 文件：

```cpp
ofstream outputFile("Employees.txt");
```

## 关闭文件

打开文件的相反操作是关闭文件。尽管程序关闭时会自动关闭其文件，但编写关闭文件的语句是良好的编程实践。以下是程序在使用完文件后应关闭文件的两个原因：

- 大多数操作系统在将数据写入文件之前，会先将其暂时存储在文件缓冲区中。文件缓冲区是一小块内存“暂存存储”，面向文件的数据首先写入其中。当缓冲区填满时，其中存储的所有数据会被写入文件。这种技术提高了系统的性能。关闭文件会导致缓冲区中可能仍保存的任何未保存数据被保存到其文件中。这意味着，如果你需要在同一程序中稍后读取数据，数据将位于文件中。

- 有些操作系统限制同一时间可打开的文件数量。当程序关闭不再使用的文件时，它不会消耗比必要更多的操作系统资源。

调用文件流对象的 close 成员函数可以关闭文件。以下是一个示例：

```cpp
inputFile.close();
```

## 向文件写入数据

你已经知道如何将流插入运算符（<<）与 cout 对象一起使用，以将数据写入屏幕。它也可以与 ofstream 对象一起使用，以将数据写入文件。假设 outputFile 是一个 ofstream 对象，以下语句演示了使用 << 运算符将字符串字面量写入文件：

```cpp
outputFile << "I love C++ programming\n";
```

这条语句将字符串字面量 "I love C++ programming\n" 写入与 outputFile 关联的文件。如你所见，该语句类似于 cout 语句，只是 ofstream 对象的名称替换了 cout。以下是一条同时写入字符串字面量和变量内容到文件的语句：

```cpp
outputFile << "Price: " << price << endl;
```

上述语句将数据流写入 outputFile，方式与 cout 将其写入屏幕完全相同：它写入字符串 "Price: "，接着是 price 变量的值，接着是一个换行字符。

### 程序 15

```cpp
// This program writes data to a file.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ofstream outputFile;
   outputFile.open("demofile.txt");
   cout << "Now writing data to the file.\n";
   // Write four names to the file.
   outputFile << "Bach\n";
   outputFile << "Beethoven\n";
   outputFile << "Mozart\n";
   outputFile << "Schubert\n";
   // Close the file
   outputFile.close();
   cout << "Done.\n";
   return 0;
}
```

### 程序屏幕输出

```
Now writing data to the file.
Done.
```

![](img/ea048bc65e8ee21d98a0fbb890f80641_276_0.png)

请注意，在程序 15 的第 14 行到第 17 行中，写入文件的每个字符串都以换行转义序列 (\n) 结尾。换行符指定一行文本的结束。由于每个字符串的末尾都写入了换行符，因此在文本编辑器中查看时，这些字符串会出现在单独的行上，如图 15 所示。

程序 16 展示了如果不带 \n 转义序列写入相同的四个名称会发生什么。图 16 显示了程序 16 创建的文件的内容。如你所见，所有名称都出现在文件的同一行上。

```cpp
// This program writes data to a single line in a file.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   ofstream outputFile;
   outputFile.open("demofile.txt");
   cout << "Now writing data to the file.\n";
   // Write four names to the file.
   outputFile << "Bach";
   outputFile << "Beethoven";
   outputFile << "Mozart";
   outputFile << "Schubert";
   // Close the file
   outputFile.close();
   cout << "Done.\n";
   return 0;
}
```

```
Program Screen Output
Now writing data to the file.
Done.
```

![](img/ea048bc65e8ee21d98a0fbb890f80641_277_0.png)

程序 17 展示了另一个示例。该程序从键盘读取三个数字作为输入，然后将这些数字保存到名为 Numbers.txt 的文件中。

### 程序 17

```cpp
1 // This program writes user input to a file.
2 #include <iostream>
3 #include <fstream>
4 using namespace std;
5
6 int main()
7 {
8     ofstream outputFile;
9     int number1, number2, number3;
10
11     // Open an output file.
12     outputFile.open("Numbers.txt");
13
14     // Get three numbers from the user.
15     cout << "Enter a number: ";
16     cin >> number1;
17     cout << "Enter another number: ";
18     cin >> number2;
19     cout << "One more time. Enter a number: ";
20     cin >> number3;
21
22     // Write the numbers to the file.
23     outputFile << number1 << endl;
24     outputFile << number2 << endl;
25     outputFile << number3 << endl;
26     cout << "The numbers were saved to a file.\n";
27
28     // Close the file
29     outputFile.close();
30     cout << "Done.\n";
31     return 0;
32 }
```

### 程序屏幕输出（示例输入以粗体显示）

```
Enter a number: 100 [Enter]
Enter another number: 200 [Enter]
One more time. Enter a number: 300 [Enter]
The numbers were saved to a file.
Done.
```

在程序 17 中，第 23 行到第 25 行将 number1、number2 和 number3 变量的内容写入文件。请注意，endl 操纵符在每个项目之后立即发送到 outputFile 对象。发送 endl 操纵符会导致换行符被写入文件。图 17 显示了在记事本中显示的文件内容，使用示例输入值 100、200 和 300。如你所见，由于 endl 操纵符，每个项目都出现在文件的单独行上。

### 图 17

![](img/ea048bc65e8ee21d98a0fbb890f80641_278_0.png)

程序 18 展示了一个示例，该示例从键盘读取字符串作为输入，然后将这些字符串写入文件。程序要求用户输入三个朋友的名，然后将这些名称写入名为 Friends.txt 的文件。图 18 显示了在记事本中打开的 Friends.txt 文件示例。

### 程序 18

```cpp
// This program writes user input to a file.
//
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
   ofstream outputFile;
   string name1, name2, name3;

   // Open an output file.
   outputFile.open("Friends.txt");
```

