

```cpp
dataFile.put(ch); // Write the period.
// Close the file.
dataFile.close();
return 0;
}
```

### 程序输出，示例输入以粗体显示

键入一个句子，并确保以句号结尾。
我正在成为一名优秀程序员的路上。[Enter]

### 文件 sentence.txt 的结果内容：

我正在成为一名优秀程序员的路上。

### 检查点

myprogramminglab www.myprogramminglab.com

12.7 假设文件 input.txt 包含以下字符：

| R | u | n |   | S | p | o | t |   | t |   | r | u | n | \n | S | e |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| e |   | S | p | o | t |   | t |   | r | u | n | \n | <EOF> |   |   |   |

以下程序将在屏幕上显示什么？

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

int main()
{
    fstream inFile("input.txt", ios::in);
    string item;

    inFile >> item;
    while (inFile)
    {
        cout << item << endl;
        inFile >> item;
    }
    inFile.close();
    return 0;
}
```

12.8 描述使用 >> 运算符读取文件与使用 getline 函数的区别。

12.9 以下程序运行后，文件 out.txt 中将存储什么？

```cpp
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

## 12.6 软件工程聚焦：使用多个文件

概念：程序中可以一次打开多个文件。

视频笔记 使用多个文件

你经常需要一次打开多个文件。在许多实际应用程序中，关于单个项目的数据被分类并写入多个不同的文件。例如，工资系统可能保存以下文件：

- **emp.dat**: 包含每位员工以下数据的文件：姓名、职位、地址、电话号码、员工编号和雇佣日期。
- **pay.dat**: 包含每位员工以下数据的文件：员工编号、时薪、加班费率和当前薪酬周期内的工作小时数。
- **withhold.dat**: 包含每位员工以下数据的文件：员工编号、受赡养人数和额外扣除额。

当系统写工资支票时，可以看出它需要打开上述每个文件并从中读取数据。（请注意，每个文件都包含员工编号。程序正是通过这种方式定位特定员工的数据。）

在 C++ 中，你通过定义多个文件流对象来打开多个文件。例如，如果需要从三个文件读取，可以定义三个文件流对象，如：

```cpp
ifstream file1, file2, file3;
```

有时你需要打开一个文件用于输入，另一个文件用于输出。例如，程序 12-12 要求用户输入一个文件名。该文件被打开并读取。每个字符被转换为大写并写入名为 out.txt 的第二个文件。这种程序可以被视为过滤器。过滤器读取一个文件的输入，以某种方式更改数据，并将其写入第二个文件。第二个文件是第一个文件的修改版本。

### 程序 12-12

```cpp
// This program demonstrates reading from one file and writing
// to a second file.
#include <iostream>
#include <fstream>
#include <string>
#include <cctype> // Needed for the toupper function.
using namespace std;

int main()
{
    string fileName; // To hold the file name
    char ch; // To hold a character
    ifstream inFile; // Input file

    // Open a file for output.
    ofstream outFile("out.txt");

    // Get the input file name.
    cout << "Enter a file name: ";
    cin >> fileName;

    // Open the file for input.
    inFile.open(fileName.c_str());

    // If the input file opened successfully, continue.
    if (inFile)
    {
        // Read a char from file 1.
        inFile.get(ch);

        // While the last read operation was
        // successful, continue.
        while (inFile)
        {
            // Write uppercase char to file 2.
            outFile.put(toupper(ch));

            // Read another char from file 1.
            inFile.get(ch);
        }

        // Close the two files.
        inFile.close();
        outFile.close();
        cout << "File conversion done.\n";
    }
    else
        cout << "Cannot open " << fileName << endl;

    return 0;
}
```

### 程序 12-12（续）

程序输出，示例输入以粗体显示
输入文件名：hownow.txt [Enter]
文件转换完成。

hownow.txt 的内容
怎么 现在 棕色 牛。
怎么 现在？

out.txt 的结果内容
怎么 现在 棕色 牛。
怎么 现在？

## 12.7 二进制文件

概念：二进制文件包含不一定以 ASCII 文本形式存储的数据。

迄今为止你使用过的所有文件都是文本文件。这意味着文件中存储的数据已格式化为 ASCII 文本。即使是一个数字，当使用 << 运算符将其存储在文件中时，也会被转换为文本。例如，考虑以下程序段：

```cpp
ofstream file("num.dat");
short x = 1297;
file << x;
```

最后一条语句将 x 的内容写入文件。然而，当数字被写入时，它被存储为字符 '1'、'2'、'9' 和 '7'。图 12-6 对此进行了说明。

### 图 12-6

![](img/cb50af9c16179642c9b2f83307a76847_701_0.png)

然而，数字 1297 在内存中（在变量 x 中）并不是像上图所示的方式存储的。它被格式化为二进制数，在典型的 PC 上占用两个字节。图 12-7 显示了数字在内存中的表示形式，使用二进制或十六进制。

### 图 12-7

![](img/cb50af9c16179642c9b2f83307a76847_701_1.png)

图 12-7 中显示的数字表示形式就是内存中“原始”数据的存储方式。数据可以以纯二进制格式存储在文件中。第一步是以二进制模式打开文件。这是通过使用 ios::binary 标志来完成的。这里是一个示例：

```cpp
file.open("stuff.dat", ios::out | ios::binary);
```

请注意，ios::out 和 ios::binary 标志在语句中通过 | 运算符连接。这会导致文件以输出和二进制两种模式打开。

注意：默认情况下，文件以文本模式打开。

### write 和 read 成员函数

文件流对象的 write 成员函数用于将二进制数据写入文件。write 成员函数的一般格式是

```cpp
fileObject.write(address, size);
```

让我们来看看这个函数调用格式的各个部分。

- `fileObject` 是文件流对象的名称。
- `address` 是要写入文件的内存部分的起始地址。此参数预期是 char 的地址（或指向 char 的指针）。
- `size` 是要写入的内存字节数。此参数必须是整数值。

例如，以下代码使用名为 file 的文件流对象将一个字符写入二进制文件。

```cpp
char letter = 'N';
file.write(&letter, sizeof(letter));
```

传递给 write 函数的第一个参数是 letter 变量的地址。这告诉 write 函数要写入文件的数据位于何处。第二个参数是 letter 变量的大小，由 sizeof 运算符返回。这告诉 write 函数要写入文件的数据字节数。由于数据类型的大小在不同系统中可能不同，最好使用 sizeof 运算符来确定要写入的字节数。此函数调用执行后，letter 变量的内容将被写入与 file 对象关联的二进制文件中。

以下代码显示另一个示例。此代码将整个 char 数组写入二进制文件。

```cpp
char data[] = { 'A', 'B', 'C', 'D' };
file.write(data, sizeof(data));
```

在此代码中，第一个参数是 data 数组的名称。通过传递数组名称，我们传递指向数组开头的指针。因为 data 是 char 值的数组，所以数组名称是指向 char 的指针。第二个参数将数组名称传递给 sizeof 运算符。当将数组名称传递给 sizeof 运算符时，该运算符返回分配给数组的字节数。此函数调用执行后，data 数组的内容将被写入与 file 对象关联的二进制文件中。

