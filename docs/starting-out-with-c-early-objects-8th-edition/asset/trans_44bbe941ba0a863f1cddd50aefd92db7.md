

```cpp
#include <iostream>
using namespace std;
int main()
{
    char ch = 'A';
    cout.put(ch);
    cout.put(ch + 1);
}
```

## 回退文件

![](img/34e6087a6b084e502c9233c5b61bc3ee_883_0.png)

很多时候，打开一个文件、处理其中的所有数据、将文件回退到开头，然后再次处理（也许以略有不同的方式）是很有用的。例如，用户可能要求程序在数据库中搜索某种类型的所有记录，找到这些记录后，用户可能希望再次在数据库中搜索另一种类型的所有记录。

文件流类提供了多种可用于在文件中移动的成员函数。其中一种方法是

```cpp
seekg(offset, place);
```

输入流类的成员函数（文件在文件中“查找”到某个位置；‘g’代表“get”，表示该函数作用于输入流，因为我们从输入流中“获取”数据）。要查找的文件中的新位置由两个参数给出：新位置相对于 place 给出的起始点偏移 offset 个字节。offset 参数是长整型，而 place 可以是 ios 类中定义的三个值之一。起始位置可以是文件的开头、文件中的当前位置或文件的末尾。这些位置分别由常量 ios::beg、ios::cur 和 ios::end 表示。

关于在文件中移动的更多信息将在后面的章节中介绍。这里我们关心的是移动到文件的开头。要移动到文件的开头，请使用调用

```cpp
seekg(0L, ios::beg);
```

以相对于文件开头移动 0 个字节。

> 注意：如果您已位于文件末尾，则在调用此函数之前必须清除文件结束标志。因此，要将刚刚读到末尾的文件流 dataIn 移动到开头，需要以下两条语句
> 
> dataIn.clear();
> dataIn.seekg(0L, ios::beg);

程序 13-10 说明了如何回退文件。它创建一个文件，向其中写入一些文本，然后关闭文件。随后，该文件以输入方式打开，读取一次直到末尾，回退，然后再次读取。

## 程序 13-10

```cpp
// Program shows how to rewind a file. It writes a
// text file and opens it for reading, then rewinds
// it to the beginning and reads it again.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    // Variables needed to read or write file one
    // character at a time
    char ch;
    fstream ioFile("rewind.txt", ios::out);

    // Open file
    if (!ioFile)
    {
        cout << "Error in trying to create file";
        return 0;
    }

    // Write to file and close
    ioFile << "All good dogs " << endl
        << "growl, bark, and eat." << endl;
    ioFile.close();

    // Open the file
    ioFile.open("rewind.txt", ios::in);
    if (!ioFile)
    {
        cout << "Error in trying to open file";
        return 0;
    }

    // Read the file and echo to screen
    ioFile.get(ch);
    while (!ioFile.fail())
    {
        cout.put(ch);
        ioFile.get(ch);
    }

    // Rewind the file
    ioFile.clear();
    ioFile.seekg(0, ios::beg);

    // Read file again and echo to screen
    ioFile.get(ch);
    while (!ioFile.fail())
    {
        cout.put(ch);
        ioFile.get(ch);
    }
    return 0;
}
```

## 程序输出

所有好狗
咆哮、吠叫和吃东西。
所有好狗
咆哮、吠叫和吃东西。

## 检查点

- 13.13 对以下程序进行必要的更改，使其将输出写入文件 output.txt 而不是屏幕。

```cpp
#include <iostream>
using namespace std;

int main()
{
   cout << "Today is the first day\n";
   cout << "of the rest of your life.\n";
   return 0;
}
```

- 13.14 描述 eof 成员函数的用途。

- 13.15 假设文件 input.txt 包含以下字符：

| R | u | n | | S | p | o | t | | r | u | n | \n | S | e |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| e | | S | p | o | t | | r | u | n | \n | <EOF> | | |

以下程序在屏幕上会显示什么？

```cpp
#include <iostream>
#include <string>
#include <fstream>
using namespace std;

int main()
{
   fstream inFile("input.txt", ios::in);
   string item;
   inFile >> item;
   while (!inFile.fail())
   {
      cout << item << endl;
      inFile >> item;
   }
   return 0;
}
```

- 13.16 描述使用 >> 运算符读取文件与使用 getline 函数读取文件之间的区别。

- 13.17 描述 getline 函数与 get 成员函数之间的区别。

- 13.18 描述 put 成员函数的用途。

- 13.19 以下程序运行后，文件 out.dat 中将存储什么？

```cpp
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

int main()
{
   const int SIZE = 5;
   ofstream outFile("out.dat");
   double nums[ ] = {100.279, 1.719, 8.602, 7.777, 5.099};
   outFile << setprecision(2);
   for (int count = 0; count < SIZE; count++)
   {
      outFile << setw(8) << nums[count];
   }
   outFile.close();
   return 0;
}
```

- 13.20 以下程序骨架完成后，将允许用户在文件中存储姓名和电话号码。请完成该程序。

```cpp
#include <iostream>
#include <fstream>
#include <cctype> // Needed for toupper
using namespace std;

int main()
{
   // Define a file stream object here and use
   // the file stream to open the file phones.dat
   string name, phone;
   char add;
   cout << "This program allows you to add names and phone\n";
   cout << "numbers to phones.dat.\n";
   do
   {
      cout << "Do you wish to add an entry? ";
      cin >> add;
      if (toupper(add) == 'Y')
      {
         // Write code here that asks the user for a name
         // and phone number, then stores it in the file
      }
   } while (toupper(add) == 'Y');
   // Don't forget to close the file.
   return 0;
}
```

## 13.4 二进制文件

**概念：**诸如 `int` 和 `double` 之类的数值数据类型的值，在写入文本文件之前必须进行格式化以供输出。当数字写入二进制文件时，不会进行此类格式化。

像 1297 这样的短整数既有字符串表示“1297”（如图 13-2 所示），也有二进制数值表示（如图 13-3 所示）。这两种表示都可以视为字节序列。字符串表示取决于用于表示单个字符的编码类型，当使用 ASCII 编码时，其长度为 4 个字节。二进制数值表示中的字节数取决于数字的类型，当数字是 `short int` 时，其长度为 2 个字节。将字符串表示转换为数值称为 *解析*，而从数值到字符串的反向转换称为 *格式化*。

虽然人们习惯于以字符串表示形式处理数字，但计算机硬件更适合以二进制形式处理数字。这就是为什么从键盘或由人编辑过的文件输入数字时，必须对数字进行解析。这也是为什么当以人类可查看的形式输出数字时，必须对数字进行格式化。然而，有时程序会将数据输出到仅由其他程序读取且永远不会由人类查看的文件中。在这些情况下，输出期间数值数据的格式化以及输入期间数字的解析可以省略。当数据以未格式化的形式写入时，据说是以 *二进制* 写入，以这种方式写入的文件称为 *二进制文件*。相比之下，存储格式化数据的文件称为 *文本文件*。

为了方便程序员，流插入运算符 `<<` 在输出期间提供数字的自动格式化。同样，流提取运算符 `>>` 提供数值输入的解析。例如，请考虑以下程序片段：

```cpp
ofstream file("num.dat");
short x = 1297;
file << x;
```

最后一条语句将 x 的内容写入文件。但是，写入数字时，它被存储为字符 '1'、'2'、'9' 和 '7'。图 13-2 说明了这一点。

## 图 13-2

| '1' | '2' | '9' | '7' | <EOF> |
|---|---|---|---|---|

1297 的 ASCII 表示

| 49 | 50 | 57 | 55 | <EOF> |
|---|---|---|---|---|

