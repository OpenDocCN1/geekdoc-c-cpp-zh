

然而，数字 1297 并不是按照图 13-2 所示的方式存储在内存（变量 x 中）的。它被格式化为二进制数，在典型的 PC 上占用 2 字节。图 13-3 显示了该数字在内存中的表示方式，使用二进制或十六进制。

### 图 13-3

![](img/34e6087a6b084e502c9233c5b61bc3ee_888_0.png)

图 13-3 中所示数字的非格式化表示就是“原始”数据在内存中存储的方式。信息可以以纯二进制格式存储在文件中。第一步是以二进制模式打开文件。这是通过使用 ios::binary 标志来完成的。示例如下：

```
file.open("stuff.dat", ios::out | ios::binary);
```

请注意，ios::out 和 ios::binary 标志在语句中通过 | 运算符连接。这会导致文件以输出和二进制两种模式打开。

> 注意：默认情况下，文件以文本模式打开。

ostream 和 ofstream 类的 write 成员函数可用于将二进制数据写入文件或其他输出流。要调用此函数，您需要指定包含要写入的字节数组的缓冲区地址，以及一个指示要写入多少字节的整数：

```
write(addressOfBuffer, numberOfBytes);
```

write 成员函数不区分缓冲区中的整数、浮点数或其他类型；它只是将缓冲区视为字节数组。因为 C++ 不支持指向字节的指针，write 的原型指定缓冲区地址应为指向 char 的指针：

```
write(char *addressOfBuffer, int numberOfBytes);
```

这意味着当我们调用 write 时，需要告诉编译器将缓冲区地址解释为指向 char 的指针。我们通过使用一种称为 reinterpret_cast 的特殊类型转换形式来实现这一点。简而言之，reinterpret_cast 用于强制编译器将一种类型的位解释为定义了另一种类型的值。以下是使用 reinterpret_cast 将指向 double 的指针转换为指向 char 的指针的示例：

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

以下是使用 write 将 double 和 double 数组写入文件的示例。

```
double d1 = 45.9;
double dArray[3] = { 12.3, 45.8, 19.0 };
ofstream outFile("stuff.dat", ios::binary);
outFile.write(reinterpret_cast<char *>(&d1), sizeof(d1));
outFile.write(reinterpret_cast<char *>(dArray),
              sizeof(dArray));
```

请注意，在写入 d1 这样的单个变量时，我们将变量本身视为缓冲区并传递其地址（在此情况下地址是 &d1）。但是，在使用数组作为缓冲区时，我们只需传递数组，因为数组本身就是一个地址。

如果我们要写入的数据恰好是字符数据，则无需使用转换。以下是一些写入字符数据的示例。

```
char ch = 'X';
char charArray[5] = "Hello";
outFile.write(&ch, sizeof(ch));
outFile.write(charArray, sizeof(charArray));
```

istream 和 ifstream 类中有一个 read 成员函数，可用于读取由 write 写入的二进制数据。它以要存储读取字节的缓冲区地址和要读取的字节数作为参数：

```
read(addressOfBuffer, numberOfBytes)
```

缓冲区地址必须使用 reinterpret_cast 解释为指向 char 的指针。您可以通过在输入流上调用 fail() 成员函数来查明是否成功读取了指定数量的字节。

程序 13-11 演示了 write 和 read 的使用。该程序初始化一个整数数组，然后使用以下语句将数组条目数存储在数组中：

```
int buffer[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
int size = sizeof(buffer)/sizeof(buffer[0]);
```

请回顾，sizeof 运算符可用于变量以确定变量占用的字节数。这里 sizeof(buffer) 返回初始化语句分配给数组的字节数，sizeof(buffer[0]) 返回单个数组条目占用的字节数。通过将前者除以后者，我们得到数组条目数，然后将其存储在 size 中。

### 程序 13-11

```
//This program uses the write and read functions.
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
   // File object used to access file
   fstream file("nums.dat", ios::out | ios::binary);
   if (!file)
   {
      cout << "Error opening file.";
      return 0;
   }

   // Integer data to write to binary file
   int buffer[] = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
   int size = sizeof(buffer)/sizeof(buffer[0]);

   // Write the data and close the file
   cout << "Now writing the data to the file.\n";
   file.write(reinterpret_cast<char *>(buffer),
              sizeof(buffer));
   file.close();

   // Open the file and use a binary read to read
   // contents of the file into an array
   file.open("nums.dat", ios::in);
   if (!file)
   {
      cout << "Error opening file.";
      return 0;
   }

   cout << "Now reading the data back into memory.\n";
   file.read(reinterpret_cast<char *>(buffer),
             sizeof(buffer));

   // Write out the array entries
   for (int count = 0; count < size ; count++)
      cout << buffer[count] << " ";

   // Close the file
   file.close();
   return 0;
}
```

### 程序屏幕输出

正在将数据写入文件。
正在将数据读回内存。
1 2 3 4 5 6 7 8 9 10

## 13.5 使用结构体创建记录

### 概念：结构体可用于将固定长度记录存储到文件中。

本章前面介绍了字段和记录的概念。字段是关于单个项目的单独信息。记录由字段组成，是关于单个项目的完整信息集。例如，一组字段可能是某人的姓名、年龄、地址和电话号码。所有关于同一个人的这些字段合在一起构成一条记录。

在 C++ 中，结构体提供了一种将信息组织成字段和记录的便捷方式。例如，以下结构体声明可用于创建包含人员信息的记录。

```
const int NAME_SIZE = 51, ADDR_SIZE = 51, PHONE_SIZE = 14;
struct Info
{
    char name[NAME_SIZE];
    int age;
    char address1[ADDR_SIZE];
    char address2[ADDR_SIZE];
    char phone[PHONE_SIZE];
};
```

除了为信息提供组织结构外，结构体还将信息打包成一个单元。例如，假设结构体变量 person 声明如下：

```
Info person;
```

一旦 person 的成员（或字段）被填充了信息，整个变量就可以使用 write 函数写入文件：

```
file.write(reinterpret_cast<char*>(&person), sizeof(person));
```

第一个参数是 person 变量的地址。reinterpret_cast<char*> 转换运算符是必要的，因为 write 期望第一个参数是指向 char 的指针。当你向 write 函数传递 char 以外的任何内容的地址时，必须使用转换运算符使其看起来像指向 char 的指针。第二个参数是 sizeof 运算符。它告诉 write 要向文件写入多少字节。程序 13-12 演示了这种技术。

> 注意：由于结构体可以包含混合数据类型，因此在打开文件以存储它们时，应始终使用 ios::binary 模式。

程序 13-12 允许您通过填充 person 变量的成员，然后将变量写入文件来构建文件。要将 C 字符串读入数组，程序首先使用 getline 函数读取一个 string 对象，然后使用 strcpy 将 C 字符串移动到字符数组中。程序 13-13 打开文件并将每条记录读入 person 变量，然后在屏幕上显示信息。

