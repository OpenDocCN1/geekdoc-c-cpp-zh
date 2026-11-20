

## C++ 安装

### 创建并执行 C++ 控制台应用程序项目

您已将代码插入 C++ 控制台应用项目。现在可以直接从 Visual Studio 创建并执行它。然后，从命令行启动它作为独立应用程序。

### 前提条件

- 在 PC 上安装并运行带有“使用 C++ 的桌面开发”工作负载的 Visual Studio。如果尚未安装，请按照“在 Visual Studio 中安装 C++ 支持”中的过程操作。

### Visual Studio 的安装：

- 步骤 1：确保您的机器能够运行 Visual Studio。
- 步骤 2：Visual Studio 提供下载。单击此链接：https://visualstudio.microsoft.com/downloads/?utm_medium=microsoft&utm_source=docs.microsoft.com&utm_campaign=button+cta&utm_content=download+vs2019+rc
- 步骤 3：安装 Visual Studio 安装程序。
- 输入“Hello World.”项目的源代码。如果尚未创建，请按照“创建 C++ 控制台应用项目”中的说明操作。

本章介绍 C++ 是什么及其演变过程。有哪些特性，以及有哪些不同类型的编译器。了解 C++ 的用途和特性，以及如何在计算机上安装 C++。

## C++ 入门

### 本章内容

- 基本语法
- C++ 中的文件处理方式
- 文件处理

在上一章中，我们介绍了 C++ 是什么、它的历史、它的功能，以及不同类型的编译器是什么，并学习了 C++ 的用途和特性以及如何在计算机上安装 C++。

当我们考虑 C++ 程序时，它通常被描述为一组通过相互调用彼此方法来通信的对象。让我们暂时探讨一下类、对象、方法和实例变量的含义。

- 对象：对象具有状态和行为；例如，一只狗有状态——颜色、名称、品种，以及行为——摇尾、吠叫、进食。对象是类的一个实例。
- 类：类可以被描述为一个布局/计划，用于描述其类型的对象所支持的行为/状态。
- 方法：方法本质上是一种行为。一个类可以包含许多方法。它是在编写逻辑、控制数据并执行所有操作的场景中使用的。
- 实例变量：每个对象都有自己特殊的实例变量集。对象的状态是由分配给这些实例变量的值创建的。

### 示例：

```
#include <iostream>
using namespace std;
// main() is where program execution
begins.
int main() {
    cout << "Hello"; // prints Hello
    return 0;
}
```

### 编译和执行 C++ 程序

让我们看看如何保存文件、编译并运行程序。请按照以下步骤操作。
打开编辑器并添加上述代码。
例如，将文件保存为 .cpp。

在命令窗口中，导航到保存文件的目录。

输入 'g++ example.cpp' 并按回车键编译代码。如果代码无误，提示符将移至下一行并生成名为 a.out 的可执行文件。

现在输入 'a.out' 来运行程序。
您将在窗口中看到打印的 'Hello'。

### 语法：

```
$ g++ example.cpp
$ ./a.out
Hello
```

请确保路径中有 g++，并且在与 example.cpp 相同的目录下运行它。

### 分号和代码块

在 C++ 中，分号是语句终止符。也就是说，每个单独的语句都应以分号结束。它表示一个逻辑实体的结束。

### 例如

```
a = b;
b = b + 1;
add (a, b);
```

代码块是一组用大括号括起来的逻辑相关语句的集合。

```
{
    cout << "Hello"; // prints Hello
    return 0;
}
```

### 标识符

C++ 标识符用于标识变量、函数、类、模块或任何其他用户定义的实体。C++ 中的标识符以 A 到 Z、a 到 z 的字母或下划线 (_) 开头，后跟零个或多个字母、下划线或数字（0 到 9）以及 @、$ 和 % 等标点字符。C++ 是一种区分大小写的编程语言。

### 关键字

下表显示了 C++ 中的保留字。这些保留字不能用作常量、变量或其他类型标识符的名称。

| asm | else | new | this |
| --- | --- | --- | --- |
| auto | enum | operator | throw |
| bool | explicit | private | true |
| break | export | protected | try |
| case | extern | public | typedef |
| catch | false | register | typeid |
| char | float | reinterpret_cast | typename |
| class | for | return | union |
| const | friend | short | unsigned |
| const_cast | goto | signed | using |
| continue | if | sizeof | virtual |
| default | inline | static | void |
| delete | int | static_cast | volatile |
| do | long | struct | wchar_t |
| double | mutable | switch | while |
| dynamic_cast | namespace | template | |

### 注释

解释性语句可以作为程序注释包含在 C++ 代码中。任何阅读源代码的人都将从这些注释中受益。所有编程语言都以某种方式提供注释。

C++ 支持单行注释和多行注释。C++ 编译器会忽略每个注释内的所有字符。

C++ 中的注释以 /* 开头，以 */ 结尾。

### 示例：

- /* 这是一个注释 */

注释也可以以 // 开头

- cout << "Hello World"; // 打印 Hello World

### 数据类型

在任何语言中开发程序时，都必须使用许多变量来存储不同的信息。变量只是可存储值的保留内存区域。这意味着，当您创建变量时，会为其预留一些内存。

您可能需要为不同的数据类型保存数据，例如字符、宽字符、整数、浮点数、双精度浮点数、布尔值等。操作系统分配内存的方式决定了根据变量的数据类型，可以在保留内存中保存什么。

### 原生内置类型

C++ 为程序员提供了广泛的内置和用户定义数据类型。下表列出了七种基本的 C++ 数据类型。

| 类型 | 关键字 |
| :--- | :--- |
| 布尔值 | bool |
| 字符 | char |
| 整数 | int |
| 浮点数 | float |
| 双精度浮点数 | double |
| 无值 | void |
| 宽字符 | wchar_t |

可以使用一个或多个这些类型修饰符来修改任何基本类型。

- signed
- unsigned
- short
- long

下表显示了变量类型、在内存中存储值所需的内存量，以及此类变量中保存的最高值和最低值。

| 类型 | 典型位宽 | 典型范围 |
| :--- | :--- | :--- |
| char | 1 字节 | -127 到 127 或 0 到 255 |
| unsigned char | 1 字节 | 0 到 255 |
| signed char | 1 字节 | -127 到 127 |
| int | 4 字节 | -2,147,483,648 到 2,147,483,647 |
| unsigned int | 4 字节 | 0 到 4,294,967,295 |
| signed int | 4 字节 | -2,147,483,648 到 2,147,483,647 |
| short int | 2 字节 | -32,768 到 32,767 |
| unsigned short int | 2 字节 | 0 到 65,535 |
| signed short int | 2 字节 | -32,768 到 32,767 |
| long int | 8 字节 | –2,147,483,648 到 2,147,483,647 |
| signed long int | 8 字节 | 与 long int 相同 |
| unsigned long int | 8 字节 | 0 到 4,294,967,295 |
| long long int | 8 字节 | –(2^63) 到 (2^63)-1 |
| unsigned long long int | 8 字节 | 0 到 18,446,744,073,709,551,615 |
| float | 4 字节 | |
| double | 8 字节 | |
| long double | 12 字节 | |
| wchar_t | 2 或 4 字节 | 一个宽字符 |

### 示例：

```
#include <iostream>
using namespace std;

int main() {
    cout << "The Size of char: " <<
    sizeof(char) << endl;
    cout << "The Size of int: " <<
    sizeof(int) << endl;
    cout << "The Size of short int: " <<
    sizeof(short int) << endl;
    return 0;
}
```

### 输出：

char 的大小：1
int 的大小：4
short int 的大小：2

### 变量类型

变量是一种项目可以访问的命名存储。在 C++ 中，每个变量都有一个决定... 的类型。

