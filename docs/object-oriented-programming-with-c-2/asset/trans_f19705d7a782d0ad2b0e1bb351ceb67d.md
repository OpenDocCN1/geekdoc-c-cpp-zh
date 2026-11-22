

- 16.13 为什么需要虚析构函数？
- 16.14 什么是虚函数？为什么需要它？
- 16.15 什么是纯虚函数？
- 16.16 什么是包含关系？
- 16.17 什么时候需要继承？
- 16.18 列出基类中不能被继承的成员。

## 判断题

- 16.1 继承有助于现有代码的重用。
- 16.2 即使基类的私有成员也可以在派生类中被继承。
- 16.3 在公有派生中，派生类的对象可以访问基类的公有成员。
- 16.4 函数重写和函数重载之间没有区别。
- 16.5 在保护派生中，基类的保护成员和公有成员变成派生类的私有成员。
- 16.6 基类的私有成员可以通过私有派生在派生类中被继承。
- 16.7 基类型指针不能指向派生类型的对象。
- 16.8 抽象类可以被实例化。
- 16.9 构造函数和析构函数可以被继承。
- 16.10 纯虚函数可以在其函数体中包含语句。

## 编程练习

16.1 设计一个名为 matrix 的类，以二维数组作为其成员数据。包含两个矩阵相加和相乘的成员函数。从类 matrix 派生一个新类 new_matrix，并包含用于检查矩阵加法和乘法兼容性的函数。
（如果 m1 和 m2 是两个矩阵，当 m1 的行数等于 m2 的行数时，它们被认为是加法兼容的。同样地，对于列也是如此。当 m1 的列数等于 m2 的行数时，它们被认为是乘法兼容的。）

16.2 实现以下类层次结构：

![](img/bc211b2924a9211e08d4110028fe6150_522_0.png)

## 第 17 章

### I/O 流

### 17.1 简介

到目前为止，我们使用 cin 和 cout 执行 I/O 操作。除了它们用于通过键盘接受输入并在屏幕上显示输出之外，关于这些内容讨论得不多。事实上，这是有意为之，因为详细讨论这些内容以及 C++ 提供的 I/O 设施的强大功能需要类、运算符重载和继承等概念。在对这些概念有了足够了解之后，我们现在来了解 C++ 中 I/O 设施的方方面面。

C++ 的 I/O 系统围绕着所谓的 **流** 这一概念构建。该系统经过定制，可使用流作为通用接口，与键盘、屏幕、磁盘和磁带驱动器等不同的 I/O 设备协同工作，且没有差异。流基本上是一串字节序列。从中提取输入数据的流称为 **输入流**，向其中插入输出数据的流称为 **输出流**。输入-输出流如图 17.1 所示。I/O 操作及相关数据被封装在图 17.2 所示的类层次结构中。输入流由 `istream` 类实现，输出流由 `ostream` 类实现。

![](img/bc211b2924a9211e08d4110028fe6150_523_0.png)

图 17.1 输入-输出流。

### 17.2 支持 I/O 的内置类

多个类有助于简化 I/O 操作。类层次结构如图 17.2 所示。

![](img/bc211b2924a9211e08d4110028fe6150_524_0.png)

图 17.2 I/O 操作的类层次结构。

在类层次结构中，类 ios 为 I/O 操作提供基本的支持设施，并且是 istream 和 ostream 类的基类。它还包含一个指向 streambuf 类型的指针。类 streambuf 提供缓冲和与 I/O 设备交互的设施。类 iostream 通过多重继承从 istream 和 ostream 类派生而来。请注意，类 ios 已被设为虚基类，以确保在类 iostream 中只访问其成员的一份副本。类 istream_withassign、ostream_withassign 和 iostream_withassign 分别从 istream、ostream 和 iostream 派生而来。

### 17.3 非格式化 I/O 操作

除了 ios 类提供的基本 I/O 设施之外，istream 类提供 get()、getline() 和 read() 成员函数以及重载的提取运算符 >> 以启用输入操作，而 ostream 类提供 put()、write() 成员函数以及重载的插入运算符 << 以启用输出操作。类 iostream 从 istream 和 ostream 都派生而来，提供其基类中可用的所有设施。由于所有这些类都定义在头文件 iostream.h 中，因此所有需要控制台 I/O 的 C++ 程序都应通过预处理器指令 #include <iostream.h> 包含该头文件。

get() 和 put() 成员函数：get() 是 istream 类的成员函数。它用于从输入设备接受一个字符。字符包括甚至不可打印字符，如空格、制表符和换行符。get() 有两个版本。函数原型如下：

- 1. istream& get(char&)
- 2. int get(void)

### 示例

```
char ch;
```

```
ch = cin.get();
```

变量 ch 收集函数 get() 接受的字符。

```
cin.get(ch);
```

参数 ch 收集字符。

put() 是 ostream 类的成员函数。它用于在输出设备上显示一个字符。

```
cout.put(ch);
```

显示变量 ch 中存储的字符。

### 程序 17.1 说明 get() 和 put() 成员函数

```
#include <iostream.h>
int main(void)
{
char ch;
cout << "Enter a line of text \n";
cin.get(ch);
while (ch != '\n')
{
cout.put(ch);
cin.get(ch);
}
return 0;
}
```

### 输入-输出：

Enter a line of text
C++ Programming is funny
C++ Programming is funny

getline() 和 write() 成员函数：成员函数 getline() 使我们能够接受直到换行符的字符串。即使空格也可以是输入字符串的一部分。

### 示例

```
char str[30];
```

```
cin.getline(str, 30);
```

接受一行文本到字符串变量 str 中。

write() 是 ostream 类的另一个成员函数，它显示字符串中指定数量的字符。

### 示例

```
char str[5] = "abcd";
cout.write(str, 4);
```

显示字符串 "abcd"。

如果字符数（第二个参数）大于字符串中的实际字符数，则该函数将继续在字符串之外显示。

### 程序 17.2 说明 getline() 和 write() 成员函数

```
#include <iostream.h>
#include <string.h>

const int size = 50;

int main(void)
{
    char line_of_text[size];

    cout << "Enter a line of text \n";
    cin.getline(line_of_text, size);
    cout << line_of_text << " \n";

    cout << "Enter another line of text \n";
    cin.getline(line_of_text, size);
    cout << line_of_text << " \n";

    cout.write(line_of_text, strlen(line_of_text));

    return 0;
}
```

### 输入-输出：

```
Enter a line of text
Bangalore is the capital city of Karnataka
Bangalore is the capital city of Karnataka
Enter another line of text
Mumbai is the capital city of Maharastra
Mumbai is the capital city of Maharastra
```

### 17.4 输出格式化

输出格式化无非是以更易读、更易理解的方式显示输出。这是一种为更好的外观而“打扮”输出的方式。输出格式化可以通过两种方式实现。一、使用 ios 类函数和标志。二、使用操纵符。

### 17.4.1 ios 类函数和标志

ios 类包含许多成员函数和标志，用于以所需方式显示输出。成员函数应使用 ostream 类的对象来调用。我们使用对象 cout 来调用这些函数。我们将详细讨论它们，并在示例程序中加以应用。

成员函数 width() 用于指定显示值的宽度。其用法语法如下：

```
cout.width(w);
```

where w 是宽度，即显示值所需的空格数。

```
int a = 234;
cout.width(6);
cout << a;
```

显示 a 的值，在指定宽度内，如所示。请注意，该值占据指定宽度的右侧部分。这里，我们说该值是右对齐的。

![](img/bc211b2924a9211e08d4110028fe6150_527_0.png)

width() 只能用于指定紧随函数调用后显示的单个数据项的宽度。请参考以下示例：

```
int a = 234, b = 769;
cout.width(6);
cout << a;
cout << b;
```

![](img/bc211b2924a9211e08d4110028fe6150_527_1.png)

这里，为显示 a 的值分配了六列。但是，b 的值按常规显示。变量 b 没有分配宽度。

为 a 和 b 分别指定宽度，为两个值分配所需宽度，值显示如下：

```
cout.width(6);
cout << a;
cout.width(6);
cout << b;
```

