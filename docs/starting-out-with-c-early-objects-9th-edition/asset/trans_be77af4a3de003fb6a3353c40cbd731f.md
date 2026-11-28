
文件流类提供了许多不同的成员函数，可用于在文件中移动。其中一种方法是输入流类的

```
seekg(offset, place);
```

成员函数（文件“查找”到文件中的某个位置；‘g’代表“get”，表示该函数作用于输入流，因为我们从输入流“获取”数据）。要查找到的文件新位置由两个参数给出：新位置是从 place 给定的起始点开始偏移 offset 个字节。offset 参数是长整型，而 place 可以是 ios 类中定义的三个值之一。起始位置可以是文件开头、文件中的当前位置或文件末尾。这些位置分别由常量 ios::beg、ios::cur 和 ios::end 表示。

关于在文件中移动的更多信息将在后面的章节中介绍。这里我们关心的是移动到文件开头。要移动到文件开头，请使用调用

```
seekg(0L, ios::beg);
```

相对于文件开头移动 0 字节。

> NOTE: 如果您已经位于文件末尾，则在调用此函数之前必须清除文件末尾标志。因此，要将刚刚读到末尾的文件流 dataIn 移动到开头，需要以下两条语句。
> dataIn.clear();
> dataIn.seekg(0L, ios::beg);

程序 13-10 说明如何倒带文件。它创建一个文件，向其中写入一些文本，然后关闭文件。随后以输入方式打开文件，读取一次直到末尾，倒带，然后再次读取。

### Program 13-10

```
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

### Program Output

所有好狗
咆哮、吠叫和吃东西。
所有好狗
咆哮、吠叫和吃东西。

## Checkpoint

- 13.13 对以下程序进行必要的修改，使其将输出写入文件 output.txt 而不是写入屏幕。

```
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

| R | u | n |   | S | p | o | t |   | r | u | n | \n | S | e |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| e |   | S | p | o | t |   | r | u | n | \n | <EOF> |   |   |   |

以下程序将在屏幕上显示什么？

```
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

```
#include <iostream>
#include <fstream>
#include <iomanip>
using namespace std;

int main()
{
    const int SIZE = 5;
    ofstream OutFile("out.dat");
    double nums[ ] = {100.279, 1.719, 8.602, 7.777, 5.099};
    OutFile << setprecision(2);
    for (int count = 0; count < SIZE; count++)
    {
        OutFile << setw(8) << nums[count];
    }
    OutFile.close();
    return 0;
}
```

- 13.20 以下程序骨架完成后，将允许用户将姓名和电话号码存储在文件中。完成该程序。

```
#include <iostream>
#include <fstream>
#include <cctype> // Needed for toupper
using namespace std;
int main()
{
    // Define a file stream object here and use
    // the file stream to open the file phones.dat
    string name, phone;
    cout << "This program allows you to add names and phone\n";
    cout << "numbers to phones.dat.\n";
    do
    {
        char add;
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

**概念：** 诸如 `int` 和 `double` 之类的数值数据类型的值在写入文本文件之前必须进行格式化。将数字写入二进制文件时不会进行此类格式化。

像 1297 这样的短整数既有字符串表示形式“1297”（如图 13-2 所示），也有二进制数值表示形式（如图 13-3 所示）。这两种表示形式都可以视为字节序列。字符串表示形式取决于用于表示单个字符的编码类型，在使用 ASCII 编码时长度为 4 字节。二进制数值表示形式中的字节数取决于数字的类型，当数字是 short int 时长度为 2 字节。将字符串表示形式转换为数值称为解析，而从数值到字符串的反向转换称为格式化。

虽然人们习惯于使用字符串表示形式处理数字，但计算机硬件更适合以二进制形式处理数字。这就是为什么从键盘或由人编辑过的文件输入数字时必须进行解析的原因。这也是在将数字以人类可查看的形式输出时必须进行格式化的原因。然而，有时程序正在将数据输出到仅由其他程序读取且永远不会由人类查看的文件。在这些情况下，输出期间数值数据的格式化和输入期间数字的解析可以省略。当数据以未格式化的形式写入时，据说是以二进制形式写入，以这种方式写入的文件称为二进制文件。相比之下，保存格式化数据的文件称为文本文件。

为程序员提供便利，流插入运算符 << 在输出期间提供数字的自动格式化。同样，流提取运算符 >> 提供数值输入的解析。例如，考虑以下程序片段：

```
ofstream file("num.dat");
short x = 1297;
file << x;
```

最后一条语句将 x 的内容写入文件。然而，在写入数字时，它作为字符 '1'、'2'、'9' 和 '7' 存储。如图 13-2 所示。

![](img/b0fd593dc94af7459b788a558d2ae110_912_0.png)

然而，数字 1297 在内存中（在变量 x 中）并不是以图 13-2 所示的方式存储的。它被格式化为二进制数，在典型的 PC 上占用 2 字节。图 13-3 显示了数字在内存中的表示形式，使用二进制或十六进制。

![](img/b0fd593dc94af7459b788a558d2ae110_912_1.png)

图 13-3 中显示的数字的未格式化表示形式就是“原始”数据在内存中存储的方式。信息可以以纯二进制格式存储在文件中。第一步是以二进制模式打开文件。这是通过使用 ios::binary 标志来完成的。这里是一个示例：

```
file.open("stuff.dat", ios::out | ios::binary);
```

> NOTE: 默认情况下，文件以文本模式打开。

ostream 和 ofstream 类的 write 成员函数可用于将二进制数据写入文件或其他输出流。要调用此函数，您需要指定包含要写入的字节数组的缓冲区的地址以及一个指示要写入多少字节的整数：

```
write(addressOfBuffer, numberOfBytes);
```

write 成员函数不区分缓冲区中的整数、浮点数或其他类型；它只是将缓冲区视为字节数组。因为 C++ 不支持指向字节的指针，所以 write 的原型指定缓冲区的地址应为指向 char 的指针：

```
write(char *addressOfBuffer, int numberOfBytes);
```

这意味着在调用 write 时，我们需要告诉编译器将缓冲区的地址解释为指向 char 的指针。我们通过使用一种称为 reinterpret_cast 的特殊类型转换形式来实现这一点。简而言之，reinterpret_cast 用于强制编译器将一种类型的位解释为定义了另一种类型的值。这里是使用 reinterpret_cast 将指向 double 的指针转换为指向 char 的指针的示例。

```
double d = 45.9;
double *pd = &d;
char *pChar;
// convert pointer to double to pointer to char
pChar = reinterpret_cast<char *>(pd);
```

一般来说，要将值转换为某个目标类型，请使用表达式

```
reinterpret_cast<TargetType>(value);
```

这里是使用 write 将 double 和 double 数组写入文件的示例。

```
double d1 = 45.9;
double dArray[3] = { 12.3, 45.8, 19.0 };
ofstream outFile("stuff.dat", ios::binary);
outFile.write(reinterpret_cast<char *>(&d1), sizeof(d1));
outFile.write(reinterpret_cast<char *>(dArray),
              sizeof(dArray));
```

请注意，在写入像 d1 这样的单个变量时，我们将变量本身视为缓冲区并传递其地址（在此情况下地址是 &d1）。然而，在使用数组作为缓冲区时，我们只需传递数组，因为数组本身就是一个地址。
