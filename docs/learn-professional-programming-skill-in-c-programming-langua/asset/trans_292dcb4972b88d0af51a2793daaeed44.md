

| \v | 它用于垂直制表符。 |
| \0 | 它用于空零。 |
| \\ | 它用于打印反斜杠。 |
| \? | 它用于打印问号。 |
| \' | 它用于打印单引号。 |
| \" | 它用于打印双引号。 |

## Program # 2

编写一个 C++ 程序，在屏幕的不同行上显示两条消息。

### Program

```
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
cout<<"Welcome"<<"\n";
cout<<"I Like C++ Programming";
getch();
return 0;
}
```

上述程序在屏幕的第一行打印“Welcome”，在第二行打印“I Like C++ Programming”。

## 预处理器指令

预处理器要么是编译器调用的独立程序，要么是编译器本身的一部分，它在源程序传递给编译器之前对其进行处理。预处理器命令称为指令，有两种形式，即预处理器形式和编译器指令形式。预处理器指令指导预处理器如何处理源代码，而编译器指令指导编译器如何修改内部编译器选项。预处理器指令在程序编译之前执行。指令用于使编写源代码更容易，并使源代码更易于理解。预处理器指令始终以井号（#）开头，预处理器指令后不写分号，因为它们不是可执行语句。C/C++ 编译器提供以下预处理器指令。

| #include | #define | #undef | #if |
| :--- | :--- | :--- | :--- |
| #ifdef | #ifndef | #else | #endif |
| #elif | #pragma | #error | #line |

## #include 预处理器指令

#include 指令用于在 C++ 程序中包含文件。该指令用于包含头文件或将一个 C++ 程序包含到另一个 C++ 程序中。以下是 #include 预处理器指令的一般语法：

```
#include<header_file_name>
or
#include "disk_file_name"
```

上述两种语法都用于在 C++ 程序中包含头文件。如果我们想在 C++ 程序中包含磁盘文件，则使用 include 预处理器指令的第二种语法。例如，要包含“iostream.h”头文件，可以编写以下代码：

```
#include<iostream> or #include "iostream.h"
```

如果我们想将一个 C++ 程序包含到另一个 C++ 程序中，也可以使用 #include 预处理器指令。以下程序详细演示了这一点：

## Program # 3

使用 Turbo C++ 编译器编写一个程序，将一个 C++ 程序包含到另一个 C++ 程序中。

### 第一个程序

```
cout<<"Welcome\n";
cout<<"I Like C++ Programming";
```

将上述两行程序保存到 Turbo C++ 的 BIN 目录中。如果 Turbo C++ 安装在 C 盘，则默认情况下 BIN 目录位于以下路径：

```
C:\TC\BIN
```

假设我们的程序名为 test.cpp，则程序的完整路径将是：

```
C:\TC\BIN\test.cpp
```

在上述路径中，test.cpp 是该程序的名称。

### 第二个程序

```
#include<iostream.h>
#include<conio.h>
void main()
{
#include "test.cpp"
getch();
}
```

运行此程序时，它将合并“test.cpp”程序并在屏幕上显示以下输出：

Welcome
I Like C++ Programming

## #define 预处理器指令

#define 预处理器指令用于定义值或宏，预处理器在编译前使用这些值或宏来操作程序源代码。当一个复杂的表达式、语句等在程序中反复出现时，我们会为该复杂表达式或语句定义一个单词，以节省浪费的内存空间和时间，并减小程序大小，因为在程序中反复重复单个语句会浪费内存空间和编译器时间，同时也会增加程序大小。例如，如果 C++ 程序中包含表达式 (x + y * z / 2) 一百次，则由于该表达式的出现，程序将变得非常大，并且在编写和处理整个程序时会产生歧义。因此，使用 #define 预处理器指令，我们为该复杂表达式定义一个简短术语，然后在程序中使用该简短术语代替实际的复杂表达式，以减小程序大小并降低程序复杂度。以下是 #define 预处理器指令的一般语法：

```
#define <Macro_Name> <Replacement_String>
For example:
#define V (x + y * z / 2)
```

在上述声明中，我们定义了 V 并将整个表达式 (x + y * z / 2) 赋值给它。现在，如果我们想使用表达式 (x + y * z / 2)，可以在程序中使用 V 代替表达式 (x + y * z / 2)。以下程序详细说明了 #define 预处理器指令：

## Program # 4

| 没有 #define 预处理器指令的 C++ 程序。 | 使用 #define 预处理器指令的 C++ 程序。 |
|---|---|
| #include<iostream><br>#include<conio.h><br>using namespace std;<br>int main()<br>{<br>int x, y, z, result;<br>x = 2;<br>y = 3;<br>z = 5;<br>result = x + ((y * z) / 2);<br>cout<<result<<"\n";<br>result = x + ((y * z) / 2) + 10;<br>cout<<result<<"\n";<br>result = x + ((y * z) / 2) - 10;<br>cout<<result<<"\n";<br>result = x + ((y * z) / 2) / 2;<br>cout<<result;<br>getch();<br>return 0;<br>} | #include<iostream><br>#include<conio.h><br>#define R x + ((y * z) / 2)<br>using namespace std;<br>int main()<br>{<br>int x, y, z, result;<br>x = 2;<br>y = 3;<br>z = 5;<br>result = R;<br>cout<<result<<"\n";<br>result = R + 10;<br>cout<<result<<"\n";<br>result = R - 10;<br>cout<<result<<"\n";<br>result = R / 2;<br>cout<<result;<br>getch();<br>return 0;<br>} |
| 由于重复 x + ((y * z) / 2)，该程序非常复杂。 | 由于减少了表达式 x + ((y * z) / 2)，该程序简单易懂。 |

## 宏

宏是 #define 预处理器指令的另一个功能，它像函数一样从用户处获取参数或参数，处理输入参数，然后返回结果。当我们向宏传递参数时，参数会被处理，答案会返回到调用点。宏可以通过传递参数或参数从程序的任何函数中调用。每个宏必须向其调用位置返回一个单一值。以下是一些宏定义的编程示例：

## Program # 5

编写一个程序，通过宏返回绝对值，例如，如果我们向宏传递一个负值，则宏函数将其返回为正值。

### Program

```
#include<iostream>
#include<conio.h>
#define ABSOLUTE(x) ((x > 0) ? x : (x * (-1)))
using namespace std;
int main( )
{
int x;
cout<<"Enter value =";
cin>>x;
cout<<ABSOLUTE(x);
getch();
return 0;
}
```

上述程序有一个名为 ABSOLUTE 的宏，它接受一个参数。当我们向 ABSOLUTE 宏传递一个值时，它会检查该值，如果是正值，则将值返回到调用点；如果是负值，则将该值乘以 –1 并将正值返回到调用点。

## Program # 6

编写一个程序，使用宏函数查找两个数字之间的最大值。

### Program

```
#include<iostream>
#include<conio.h>
#define LARGE(x, y) ((x > y) ? x : y)
using namespace std;
int main()
{
int x, y;
cout<<"Enter two values =";
cin>>x>>y;
cout<<"The largest value ="<<LARGE(x, y);
getch();
return 0;
}
```

在上述程序中，宏 LARGE 接受两个整数参数，并将最大值返回到调用点。

## #undef 指令

该指令用于取消预处理器之前定义的值或宏的定义。例如，在前一个程序中，我们使用 #define 指令定义了 R x + ((y * z) / 2)。现在，通过使用 #undef 指令，可以按如下方式删除之前的声明：

```
#undef R
```

## 条件指令

条件指令用于执行不同的条件。这些指令通过应用条件来在程序中包含一条语句或一组语句。如果条件为真，则条件指令包含所有语句；否则，如果条件为假，则条件指令不在程序中包含任何语句。以下是一些条件预处理器指令：

| #ifdef | #else | #endif | #ifndef | #if |
| :--- | :--- | :--- | :--- | :--- |

