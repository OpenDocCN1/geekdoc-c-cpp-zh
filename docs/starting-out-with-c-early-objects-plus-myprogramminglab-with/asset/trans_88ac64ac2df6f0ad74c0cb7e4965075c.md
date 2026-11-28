

第一条语句定义了一个名为 outputFile 的 ofstream 对象。第二条语句接着调用该对象的 open 成员函数，将字符串 "Employees.txt" 作为参数传递给它。这会打开一个名为 Employees.txt 的文件，并将其与 outputFile 关联。如果指定的文件之前不存在，则会创建它。如果指定的文件已经存在，则会将其擦除，并创建一个同名的新文件。这段代码执行后，你就可以使用 outputFile 向 Employees.txt 文件写入数据了。

有时，在打开文件时，除了文件名外还需要指定其完整路径。例如，在 Windows 系统中，下面的语句打开文件 C:\data\inventory.txt 并将其与 inputFile 关联：

```
inputFile.open("C:\\data\\inventory.txt");
```

> 注意：注意文件路径中使用了两个反斜杠。如前文所述，在字符串字面量中表示一个反斜杠需要两个反斜杠。

可以在一条语句中同时定义文件流对象并打开文件。下面的示例定义了一个名为 inputFile 的 ifstream 对象，打开 Customers.txt 文件，并将 inputFile 与其关联：

```
ifstream inputFile("Customers.txt");
```

下面是另一个示例，定义了一个名为 outputFile 的 ofstream 对象，打开 Employees.txt 文件，并将 outputFile 与其关联：

```
ofstream outputFile("Employees.txt");
```

## 关闭文件

打开文件的相反操作是关闭文件。虽然程序关闭时会自动关闭其文件，但编写显式关闭文件的语句是良好的编程习惯。以下是程序在使用完文件后应关闭文件的两个原因：

- 大多数操作系统在将数据写入文件之前，会先将其暂时存储在文件缓冲区中。文件缓冲区是内存中一小块“暂存区”，面向文件的数据首先被写入其中。数据直到缓冲区满后才会实际写入文件。这样做是为了提高系统性能，因为执行文件 I/O 远慢于在内存中处理数据。关闭文件会将缓冲区中任何未保存的数据写出到其文件。这样可以确保，如果你需要在同一程序中稍后读回数据，程序打算写入文件的所有数据实际上都已写入。

- 有些操作系统限制同一时间可打开的文件数量。当程序关闭不再使用的文件时，不会消耗比必要更多的操作系统资源。

调用文件流对象的 close 成员函数会关闭与其关联的文件。下面是一个示例：

```
inputFile.close();
```

## 向文件写入数据

你已经知道如何将流插入运算符（<<）与 cout 对象配合使用，将数据写入屏幕。它也可以与 ofstream 对象配合使用，将数据写入文件。假设 outputFile 是一个 ofstream 对象，下面的语句演示了如何使用 << 运算符将字符串字面量写入文件：

```
outputFile << "I love C++ programming\n";
```

该语句将字符串字面量“I love C++ programming\n”写入与 outputFile 关联的文件。如你所见，该语句看起来像 cout 语句，只是 ofstream 对象的名称替换了 cout。下面是一条同时将字符串字面量和变量内容写入文件的语句：

```
outputFile << "Price: " << price << endl;
```

该语句将流数据写入 outputFile，方式与 cout 将其写入屏幕完全相同：它写入字符串“Price: ”，接着是 price 变量的值，最后是一个换行字符。

程序 5-16 演示了如何打开文件、向文件写入数据以及关闭文件。这段代码执行后，我们可以使用文本编辑器打开 demofile.txt 文件，查看其内容，如果需要，还可以打印它。

```
// This program writes data to a file.
#include <iostream>
#include <fstream> // Needed to use files
using namespace std;

int main()
{
   ofstream outputFile;

   // Open the output file.
   outputFile.open("demofile.txt");

   cout << "Now writing data to the file.\n";

   // Write four names to the file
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

```
**Program Screen Output**
Now writing data to the file.
Done.
```

图 5-11 显示了文件内容在记事本中的显示方式。

### 图 5-11

![](img/9245f44394d422ccff065269d9e9978e_317_0.png)

请注意，在程序 5-16 的第 14 到 17 行中，写入文件的每个字符串都以换行转义序列（\n）结尾。换行符指定一行文本的结束。因为每个字符串末尾都写入了换行符，所以在文本编辑器中查看时，这些字符串会出现在不同的行上，如图 5-11 所示。

如果我们不使用 \n 转义序列或在每个名称后使用 endl 就写下相同的四个名称，它们都会出现在文件的同一行上，中间没有空格，如图 5-12 所示。

### 图 5-12

![](img/9245f44394d422ccff065269d9e9978e_317_1.png)

程序 5-17 也将数据写入文件，但它在程序运行时从键盘输入获取数据。该程序提示用户输入三个朋友的名字，然后将这些名字写入名为 Friends.txt 的文件。

### 程序 5-17

```
// This program writes user input to a file.
#include <iostream>
#include <fstream> // Needed to use files
#include <string>
using namespace std;

int main()
{
    ofstream outputFile;
    string name1, name2, name3;

    // Open the output file
    outputFile.open("Friends.txt");

    // Get the names of three friends
    cout << "Enter the names of three friends.\n";
    cout << "Friend #1: ";
    cin >> name1;
    cout << "Friend #2: ";
    cin >> name2;
    cout << "Friend #3: ";
    cin >> name3;

    // Write the names to the file
    outputFile << name1 << endl;
    outputFile << name2 << endl;
    outputFile << name3 << endl;

    // Close the file
    outputFile.close();

    cout << "The names were saved to a file.\n";
    return 0;
}
```

程序屏幕输出，示例输入以粗体显示
Enter the names of three friends.
Friend #1: Joe[Enter]
Friend #2: Chris[Enter]
Friend #3: Geri[Enter]
The names were saved to a file.

图 5-13 显示了在记事本中打开的 Friends.txt 文件示例。

### 图 5-13

![](img/9245f44394d422ccff065269d9e9978e_318_0.png)

## 从文件读取数据

除了使用文本编辑器查看文本文件外，还可以将文本文件中的数据作为程序的输入。这样做很容易，因为 >> 运算符既可以从文件读取数据，也可以从 cin 对象读取数据。假设 inputFile 是一个 fstream 或 ifstream 对象，下面的语句将从文件读取一个字符串，并将其存储在字符串变量 name 中：

```
inputFile >> name;
```

程序 5-18 使用了这条语句。它打开由程序 5-17 创建的包含三个名字的 Friends.txt 文件。它读取这些名字并在屏幕上显示它们。然后关闭文件。

### 程序 5-18

```
// This program reads data from a file.
#include <iostream>
#include <fstream> // Needed to use files
#include <string>
using namespace std;

int main()
{
   ifstream inputFile;
   string name;

   // Open the input file
   inputFile.open("Friends.txt");

   cout << "Reading data from the file.\n";

   inputFile >> name; // Read name 1 from the file and display it
   cout << name << endl;

   inputFile >> name; // Read name 2 from the file and display it
   cout << name << endl;

   inputFile >> name; // Read name 3 from the file and display it
   cout << name << endl;

   inputFile.close(); // Close the file
   return 0;
}
```

### 程序输出

Reading data from the file.
Joe
Chris
Geri

