

## get 成员函数

另一个有用的成员函数是 get。它从文件中读取一个字符。以下是其用法示例：

```
inFile.get(ch);
```

在此示例中，ch 是一个 char 变量。将从文件中读取一个字符并存储在 ch 中。程序 12-10 展示了在完整程序中使用该函数。程序会提示用户输入文件名。文件打开后，get 函数在循环中用于一次读取一个字符，读取文件的内容。

### 程序 12-10

```
1 // This program asks the user for a file name. The file is
2 // opened and its contents are displayed on the screen.
3 // #include <iostream>
4 #include <fstream>
5 using namespace std;
6
7 int main()
8 {
9 const int SIZE = 51; // Array size for file name
10 char fileName[SIZE]; // To hold the file name
11 char ch; // To hold a character
12 fstream file; // File stream object
13
14 // Get the file name.
15 cout << "Enter a file name: ";
16 cin >> fileName;
17
18 // Open the file.
19 file.open(fileName, ios::in);
20 if (!file)
21 {
22 cout << fileName << " could not be opened.\n";
23 return 0;
24 }
25
26 // Get each character from the file and display them.
27 file.get(ch);
28 while (!file.eof())
29 {
30 cout << ch;
31 file.get(ch);
32 }
33
34 // Close the file.
35 file.close();
36
37 return 0;
}
```

程序 12-10 将显示任何文件的内容。get 函数甚至会读取空白字符，因此所有字符都将按其在文件中出现的方式显示。

## put 成员函数

put 成员函数将一个字符写入文件。以下是其用法示例：

```
outFile.put(ch);
```

在此语句中，假设变量 ch 是一个 char 变量。其内容将被写入与文件流对象 outFile 关联的文件。程序 12-11 演示了 put 函数。

### 程序 12-11

```
// This program demonstrates the put member function.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   char ch; // To hold a character

   // Open the file for output.
   fstream dataFile("sentence.txt", ios::out);

   cout << "Type a sentence and be sure to end it with a ";
   cout << "period.\n";

   // Get a sentence from the user one character at a time
   // and write each character to the file.
   cin.get(ch);
   while (ch != '.')
   {
      dataFile.put(ch);
      cin.get(ch);
   }
   dataFile.put(ch); // Write the period.

   // Close the file.
   dataFile.close();

   return 0;
}
```

### 程序输出（示例输入以粗体显示）

Type a sentence and be sure to end it with a period.
I am on my way to becoming a great programmer. [Enter]

### 文件 sentence.txt 的结果内容：

I am on my way to becoming a great programmer.

## 检查点

- 12.7 假设文件 input.txt 包含以下字符：

| R | u | n |   | S | p | o | t |   | r | u | n |   | \n | S | e |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| e |   | S | p | o | t |   | r | u | n |   | \n | <EOF> |   |   |   |

以下程序将在屏幕上显示什么？

```
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    const int SIZE = 81;
    fstream inFile("input.txt", ios::in);
    char item[SIZE];

    inFile >> item;
    while (!inFile.eof())
    {
        cout << item << endl;
        inFile >> item;
    }
    inFile.close();
    return 0;
}
```

- 12.8 描述使用 >> 运算符读取文件与使用 getline 成员函数读取文件之间的区别。

- 12.9 以下程序运行后，文件 out.txt 中将存储什么？

```
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

int main()
{
    const int SIZE = 5;
    ofstream outFile("out.txt");
    double nums[SIZE] = {100.279, 1.719, 8.602, 7.777, 5.099};

    outFile << fixed << setprecision(2);
    for (int count = 0; count < 5; count++)
    {
        outFile << setw(8) << nums[count];
    }
    outFile.close();
    return 0;
}
```

## 12.6 关注软件工程：使用多个文件

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_698_0.png)

通常你需要一次打开多个文件。在许多实际应用程序中，关于单个项目的数据被分类并写入多个不同的文件。例如，工资系统可能会保存以下文件：

- **emp.dat**：包含每位员工以下数据的文件：姓名、职位、地址、电话号码、员工编号和雇佣日期。
- **pay.dat**：包含每位员工以下数据的文件：员工编号、时薪、加班费率以及当前薪资周期内的工作小时数。
- **withhold.dat**：包含每位员工以下数据的文件：员工编号、受赡养人数和额外扣除额。

当系统发放工资支票时，可以看出它需要打开上述每个文件并从中读取数据。（请注意，每个文件都包含员工编号。程序正是通过这种方式定位特定员工的数据。）

在 C++ 中，你通过定义多个文件流对象来打开多个文件。例如，如果需要从三个文件读取，可以定义三个文件流对象，如下所示：

```
ifstream file1, file2, file3;
```

有时你需要使用一个文件进行输入，另一个文件进行输出。例如，程序 12-12 提示用户输入文件名。文件被打开并读取。每个字符都被转换为大写，并写入名为 out.txt 的第二个文件。这种程序可以被视为过滤器。过滤器读取一个文件的输入，以某种方式更改数据，并将其写入第二个文件。第二个文件是第一个文件的修改版本。

### 程序 12-12

```
1 // This program demonstrates reading from one file and writing
2 // to a second file.
3
4 #include <iostream>
5 #include <fstream>
6 #include <cctype> // Needed for the toupper function.
7 using namespace std;
8
9 int main()
10 {
11    const int SIZE = 51; // Array size for file name
12    char fileName[SIZE]; // To hold the file name
13    char ch; // To hold a character
14    ifstream inFile; // Input file
```

### 程序 12-12（续）

```
// Open a file for output.
ofstream outFile("out.txt");

// Get the input file name.
cout << "Enter a file name: ";
cin >> fileName;

// Open the file for input.
inFile.open(fileName);
if (!inFile)
{
    cout << "Cannot open " << fileName << endl;
    return 0;
}

// Process the files.
inFile.get(ch);     // Get a char from file 1
while (!inFile.eof())   // Test for end of file
{
    outFile.put(toupper(ch)); // Write uppercase char to file 2
    inFile.get(ch);   // Get another char from file 1
}

// Close the files.
inFile.close();
outFile.close();

cout << "File conversion done.\n";
return 0;
}
```

### 程序输出（示例输入以粗体显示）

Enter a file name: **hownow.txt** [Enter]
File conversion done.

### hownow.txt 的内容

how now brown cow.
How Now?

### out.txt 的结果内容

HOW NOW BROWN COW.
HOW NOW
HOW?

## 12.7 二进制文件

概念：二进制文件包含不一定以 ASCII 文本形式存储的数据。

到目前为止，你所使用的所有文件都是文本文件。这意味着存储在文件中的数据已格式化为 ASCII 文本。即使是一个数字，当使用 << 运算符将其存储在文件中时，也会被转换为文本。例如，考虑以下程序片段：

```
ofstream file("num.dat");
short x = 1297;
file << x;
```

最后一条语句将 x 的内容写入文件。然而，当数字被写入时，它被存储为字符 '1'、'2'、'9' 和 '7'。如图 12-6 所示。

### 图 12-6

| '1' | '2' | '9' | '7' | <EOF> |
|---|---|---|---|---|
| 49 | 50 | 57 | 55 | <EOF> |

然而，数字 1297 在内存（变量 x）中并不是像上图所示的方式存储的。它被格式化为二进制数，在典型的 PC 上占用两个字节。图 12-7 显示了数字在内存中的表示方式，使用二进制或十六进制。

### 图 12-7

**作为 short 整数的 1297，二进制形式**
| 00000101 | 00010001 |
|---|---|

**作为 short 整数的 1297，十六进制形式**
| 05 | 11 |
|---|---|

图 12-7 中显示的数字表示方式是“原始”数据在内存中存储的方式。数据可以以纯二进制格式存储在文件中。第一步是以二进制模式打开文件。这是通过使用 ios::binary 标志来完成的。以下是示例：

```
file.open("stuff.dat", ios::out | ios::binary);
```

请注意，ios::out 和 ios::binary 标志在语句中通过 | 运算符连接。这会导致文件以输出和二进制模式同时打开。

> 注意：默认情况下，文件以文本模式打开。

### write 和 read 成员函数

文件流对象的 write 成员函数用于将二进制数据写入文件。write 成员函数的一般格式为

```
fileobject.write(address, size);
```

