
使用 >> 运算符引起的问题在程序 13-9 的输出中很明显。

## 程序 13-9

```cpp
// This program shows the behavior of the >> operator.
//
// that reads spaces as part of the information.
// The program reads the contents of the file and transfers
// them to standard output.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    // Variables needed to read file.
    const int LENGTH = 80;
    char input[LENGTH];
    char fileName[LENGTH];

    // Open the file.
    fstream dataFile("input.txt", ios::in);

    if (!dataFile)
    {
        cout << "File open error!" << endl;
        return 0;
    }

    // Read the file and echo to screen.
    while (!dataFile.eof())
    {
        dataFile >> input;
        cout << input;
    }

    // Close the file.
    dataFile.close();
    return 0;
}
```

程序屏幕输出
g++ -Wall -o getline getline.cpp ... 2028762

## getline 成员函数

程序 13-8 的问题可以通过使用文件流对象的 getline 成员函数来解决。该函数读取一行信息，包括空白字符，直到遇到函数调用中的：

```
cin.getline(array, size, 'terminator');
```

此语句中的三个参数如下：

这是字符数组的名称，或指向内存某一部分的指针。从文件中读取的信息将存储在此处。要读取的最大字符数比要读取的最大字符数多一个。在此示例中，最多将读取 80 个字符。如果在第一个数字 m1 后面跟着一个逗号和第二个数字 m2，则 m2 是你选择的字符。如果遇到此分隔符，将导致函数停止读取字符。如果省略此参数，字符数。（此参数是可选的。如果省略，"\n" 是默认值。）

该语句是从文件读取一行字符的指令。该函数将读取字符，直到遇到回车或换行符，以先遇到者为准。这一行字符将存储在 str 数组中。

它使用 getline 函数从文件中读取整行信息。

```cpp
// This program uses the file stream object's getline() member
// function to read a line of information from the file.
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
    // Variables needed for file input.
    char choice;          // To hold a Y or N
    ifstream inFile;      // Input file object
    string fileName;      // To hold the filename
    string input;         // To hold file input

    // Open the file.
    inFile.open("Murphy.txt", ios::in);
    if (!inFile)
    {
        cout << "File open error!" << endl;
        return 0;
    }

    // Read the file one line at a time.
    while (getline(inFile, input, 'EOF'))
    {
        cout << input << endl;
    }

    // Close the file.
    inFile.close();
    return 0;
}
```

程序屏幕输出
Jayne Murphy
47 Jones Circle
Abilene, TX 79602

由于 getline 成员函数的第三个参数是默认值 '\n'，在示例 12-10 中，我们需要指定另一个分隔符。例如，考虑一个包含多个姓名和地址的文件。该文件的内部格式如下：

```
Contents of addresses.txt:
Jayne Murphy 47 Jones Circle Abilene, TX 79602
Jill
711 Mockingbird Lane, TX 76710
William Shakespeare
```

可以将此文件视为由三条记录组成。记录是关于单个项目的完整信息集。此外，记录中的字段是相关的。文件中的第一个字段是人的姓名。第二个字段是人的街道地址。第三个字段是人的街道地址或邮政信箱、城市、州和邮政编码。请注意，每个字段以 $ 字符结尾，每条记录也以 $ 字符结尾。示例 13-21 演示了如何使用 getline 函数来检测 $ 字符。

## 程序 13-11

```cpp
/* This file demonstrates the getline function with a
// non-specific delimiter.
#include <cstdio>
#include <cstdlib>
#include <cstring>
using namespace std;

int main()
{
    // Variables needed to read file.
    const int LENGTH = 81;
    char input[LENGTH];

    // Open the file.
    fstream dataFile("addresses.txt", ios::in);

    if (!dataFile)
    {
        cout << "Error opening file.\n";
        return 0;
    }
}
```

```cpp
/* Read lines terminated by '^' sign and output.
dataFile.getline(input, 1000, '^');

while (dataFile.fail())
{
    cout << "Input < EOF";
    dataFile.clear();
    dataFile.getline(input, 10000, '^');
}

cout << "The file:";
dataFile.close();
return 0;
}
```

## 程序输出

Jayne Murphy
101 Main Street
Apt. 101
Winston Salem, NC 28106

Robin Smith
211 Halifax Drive
Canton, NC 28716

Bill Hamett
PO Box 111
Spring Lake, NC 28377

请注意，标记每条记录结束的 \n 字符也是输出的一部分。它们会在屏幕上打印一个额外的空行，以分隔记录。

![](img/c9f24889fd2f47832bbfd58a740f2229_1342_0.png)

注意：在使用可打印字符（例如 $）作为文件中的分隔符时，请务必选择不会实际出现在信息本身中的字符。例如，如果将美元符号用作分隔符，则地址中包含 $ 字符时，它是一个可接受的分隔符。但是，如果文件包含美元金额，则会选择另一个分隔符。

如第 12-1 章所讨论，读取输入行的另一种方法是使用 string 类对象而不是 char 数组，然后调用 getline 库函数来代替本节讨论的 getline 成员函数。然而，本节讨论的成员函数的一个优点是，它允许使用行结束符以外的分隔符。

## get 成员函数

另一个有用的成员函数是 get。它从文件中读取一个字符。以下是其用法示例：

```
infile.get(ch);
```

在此示例中，ch 是一个 char 变量。将从文件中读取一个字符并存储在 ch 中。程序 13-12 显示了该函数的用法。该程序要求用户输入文件名。打开文件后，在循环中使用 get 函数一次读取一个字符，以读取文件的内容。

## 程序 13-12

```cpp
// This program asks the user for a file name. The file is
// opened and its contents are displayed on the screen.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    char filename[80];
    char ch;

    // Variables needed to read file one character at a time.
    int count;            // Loop counter
    ifstream inputFile;   // File stream object

    // Get the file name.
    cout << "Enter a filename: ";
    cin >> filename;

    // Open the file.
    inputFile.open(filename, ios::in);

    // If the file was successfully opened, continue.
    if (inputFile)
    {
        // Read one character at a time, until EOF.
        inputFile.get(ch);
        while (inputFile)
        {
            cout << ch;
            inputFile.get(ch);
        }
        // Close the file.
        inputFile.close();
    }
    return 0;
}
```

程序 13-12 将显示任何文件的内容。get 函数甚至会读取空白字符。它们将出现在文件中。

get 函数还有另一个版本，它不带参数并返回读取的字符，用法如下：char ch = file.get();

此版本的 get 在到达输入流末尾时会返回一个特殊的 EOF 值。以下代码将打开一个文件并
