

## 程序 # 22

编写一个用户定义的函数 sum()，用于计算两个整数值的和，并将此函数添加到内置库中。

```
int sum(int a, int b)
{
return a + b;
}
```

当我们想要将用户定义的函数添加到内置库时，首先需要将声明了用户定义函数的程序保存为任意名称（例如“add.cpp”），并将其放在 BIN 目录中，然后使用 Alt + F9 进行编译。当程序成功编译后，编译过程会在 BIN 目录中自动生成该程序的 .obj 文件。现在，我们使用以下 DOS 命令将程序的 .obj 文件添加到内置库中：

```
C:\tc\bin\tlib math.lib + C:\tc\bin\add.obj
```

在上述命令中，“math.lib”是内置库的名称，“C:\tc\bin\add.obj”是 add.obj 文件的路径。执行上述命令后，用户定义的函数将成功添加到内置库中。当我们将用户定义的函数添加到内置库后，需要在新文件中为该函数声明原型，并将该文件以 .h 扩展名保存在路径 C:\tc\include\ 中。假设该文件名为“sum.h”，那么我们使用“C:\tc\include\sum.h”将 sum() 函数的原型保存到“include”目录中。现在，“sum.h”头文件将可在“include”目录中使用。

```
int sum(int, int);
```

## 如何在 C++ 程序中包含用户定义的函数？

当我们想要在 C++ 程序中包含用户定义的库函数时，需要使用 #include 预处理器指令包含该特定用户定义库函数的头文件。以下程序演示了用户定义库函数的使用。

## 程序 # 23

| 编写一个程序，使用用户定义的库函数“sum()”来添加两个整数值。 |
| :--- |
| #include<iostream.h> |
| #include<sum.h> |
| #include<conio.h> |
| void main() |
| { |
| int a, b, c; |
| cout<<"Enter two values = "; |
| cin>>a>>b; |
| c = sum(a, b); |
| cout<<"The sum of a and b = "<<c; |
| getch(); |
| } |

如果我们想要从内置库中删除用户定义的函数“sum()”，则需给出以下 DOS 命令：

```
C:\tc\bin\tlib math.lib - C:\tc\bin\add.obj
```

## C++ 编程语言中的指针、数组、结构体和联合体

## 章节内容

- 指针
- 指针变量的声明
- 将地址赋值给指针
- 指针的指针
- 函数指针
- 数组
- 数组的类型
- 一维数组
- 一维数组的初始化
- 多维数组
- 二维数组的初始化
- 3*3 数组的内存表示
- 将数组元素传递给函数
- 按值传递数组元素
- 按引用传递数组元素
- 使用一维数组的逻辑程序
- 使用二维数组的逻辑程序
- 结构体
- 为什么使用结构体？
- 结构体的声明
- 结构体变量的声明
- 结构体数组
- 结构体的内存表示
- 结构体成员数据的初始化
- 将结构体传递给函数
- 按值传递结构体
- 按引用传递结构体
- 编程示例
- 联合体
- 联合体的内存表示
- 编程示例
- 递归

## 指针

指针是保存其他变量和函数内存地址的变量。指针变量与普通（非指针）变量相似，但主要区别在于指针变量无法存储实际数据。它们只能存储其他变量的内存地址，且其声明始终以星号字符（*）开头。指针变量可以存储非指针变量和指针变量的内存地址。当指针变量存储非指针变量的内存地址时，它被称为指针变量；当指针变量存储另一个指针变量的内存地址时，这种指针变量称为指向指针的指针变量。指针变量可以存储任何类型变量的内存地址，例如整型变量、长整型变量、浮点型变量、双精度型变量以及字符型变量的内存地址等。指针变量还可以存储数组类型变量的内存地址、类对象的内存地址以及结构体类型变量的内存地址。当我们想要为任何指定变量声明指针变量时，需要根据该指定变量的数据类型来声明它。例如，如果我们想要为整型变量声明指针变量，则从 int 数据类型声明；同样，如果我们想要为浮点型变量声明指针变量，则从 float 数据类型声明，以此类推。

## 指针变量的声明

指针变量的声明与普通（非指针）变量的声明相同，但主要区别在于非指针变量的名称始终以字母字符或下划线字符开头，而指针变量的名称始终以星号字符（*）开头。因此，非指针变量的第一个字符必须是字母字符或下划线字符，而指针变量的第一个字符必须是星号（*）。以下是指针变量的一般声明：

```
<Variable_type> *<Variable_name>;
```

在上述声明中，**变量类型**表示指针变量的数据类型，星号字符 * 表示该变量是指针变量，**变量名称**表示我们要声明的指针变量的标识符或用户定义名称。以下是指针变量的示例：

```
int *a;       //A pointer to an integer variable
float *b;     //A pointer to a float variable
char *c;      //A pointer to a character variable
double *d;    //A pointer to a double variable
```

## 将地址赋值给指针变量

非指针变量的内存地址通过使用赋值运算符和取地址运算符 & 赋值给指针变量。取地址运算符用作非指针变量名称的前缀。取地址运算符 & 获取目标变量的内存地址，并使用赋值运算符将其赋值给指针变量。以下是将非指针变量的内存地址赋值给指针变量的一般声明：

```
<Pointer_variable> = &<Non-pointer_variable>;
```

在上述声明中，Pointer_variable 表示指针变量，取地址运算符 & 表示目标变量的内存地址，Non-pointer_variable 表示我们要将其内存地址赋值给指针变量的非指针变量。以下示例演示了将非指针变量的内存地址赋值给指针变量：

```
int x;        //Declare a non-pointer integer variable x
int *y;       //Declare an integer pointer variable y
y = &x;       //Store the address of variable x into pointer
              //variable y.
```

如果我们想要获取任何变量的内存地址，则在该变量名称之前使用取地址 & 运算符；如果我们想要使用指针变量获取另一个变量的值，则在该指针变量名称之前使用星号（*）字符。星号 * 表示变量地址处的值。以下程序显示变量的内存地址和值：

## 程序 # 1

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int x = 2;
//Print the actual value of variable x
cout<<"The value of x = "<<x;
//Print the memory address of variable x
cout<<"The address of x = "<<&x;
getch();
return 0;
}
```

以下编程示例详细说明了取地址运算符 & 和星号字符 * 的用法：

## 程序 # 2

```cpp
#include<iostream>
#include<conio.h>
using namespace std;
int main()
{
int x = 2;
int *y;
y = &x; //Store the memory address of variable x in variable y
cout<<"The value of x = "<<x<<"\n";
cout<<"The value of x = "<<*y<<"\n";
cout<<"The address of x = "<<&x<<"\n";
}
```

