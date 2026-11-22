

如果在源文件中，静态变量在该文件中所有函数定义之前被声明，那么这些变量只能被该源文件中的所有函数访问。其他文件中的其他函数无法访问它们。

## 示例

```
static int i = 10;
void main()
{
  i is accessible
}
void function1()
{
  i is accessible
}
```

| file1.cpp | file2.cpp |
|-----------|-----------|
| void function2() | void function3() |
| { | { |
| 文件 file1.cpp 中的静态 i 是 | 文件 file1.cpp 中的静态 i 在此处不可访问 |
| 此处不可访问 | } |
| } | |

如果在源文件中，全局变量在该文件中所有函数定义之前被声明，并且该变量在所有其他源文件开头被声明为 extern，那么该全局变量可以被所有源文件中的所有函数访问。

```
int i = 10;
int main(void)
{
i is accessible
}
void function1(void)
{
i is accessible
}
```

| file1.cpp | file2.cpp |
|-----------|-----------|
| extern int i; | void function2(void) |
| { | { |
| 文件 file1.cpp 中的 i 在此处也可访问 | 文件 file1.cpp 中的 i 在此处也可访问 |
| } | } |

现在让我们演示多文件程序的创建和执行，并实际了解在单个文件中定义的函数以及跨其他文件的函数中属于不同存储类的变量的可见性。编译和运行多文件程序的步骤如下：假设多文件程序拆分为两个文件 file1.cpp 和 file2.cpp。

## 在 UNIX 环境中

使用任何编辑器创建 file1.cpp 和 file2.cpp。

使用以下命令一起编译这两个文件并创建单个可执行文件：

```
CC -o multifile.o file1.cpp file2.cpp
```

编译和链接成功后，将创建可执行文件 multifile.o，并且可以运行它。

## 在 DOS/Windows 环境中

使用编译器 IDE 中的项目功能创建由源文件 file1.cpp 和 file2.cpp 组成的项目；编译项目并构建可执行文件，然后即可运行。

## 程序 7.24 用于说明多文件程序

```
"file1.cpp"
#include <stdio.h>
#include <conio.h>
void display();
void localstatic();
static int a = 10;
int b = 20;
int main()
{
int i = 20, l;
register int j = 30;
clrscr();
printf("\n\nWe are within main() \n\n");
printf("auto variable i = %d\n", i);
printf("register variable j = %d\n", j);
printf("external static variable a = %d\n", a);
printf("global variable b = %d\n", b);
display();
printf("\n\nThree calls to localstatic() \n\n");
for(i = 1; i <= 3; i++)
{
printf("call %d\n", i);
localstatic();
}
show();
return 0;
}
void display()
{
int b = 40;
printf("\n\nWe are now within display() \n\n");
printf("local variable = %d\n", b);
printf("external static variable a = %d\n", a);
printf("global variable b = %d\n", b);
}
void localstatic()
{
static int k = 50;
int j = 10;
printf("\n\nWe are now within localstatic() \n\n");
printf("external static variable a = %d\n", a);
printf("auto variable j = %d\n", j);
k++;
printf("static variable inside k = %d\n", k);
}
```

## 输入-输出：

```
We are within main()
auto variable i = 20
register variable j = 30
external static variable a = 10
global variable b = 20

We are now within display()
local variable = 40
external static variable a = 10
global variable b = 40

Three calls to localstatic()
call 1

We are now within localstatic()
external static variable a = 10
auto variable j = 10
static variable inside k = 51

call 2

We are now within localstatic()
external static variable a = 10
auto variable j = 10
static variable inside k = 52

call 3

We are now within localstatic()
external static variable a = 10
auto variable j = 10
static variable inside k = 53

We are now in show() of file2.c
extern variable b = 40
```

## 说明

请注意，在 `file1.cpp` 中定义的外部静态变量 `a` 只能被 `file1.cpp` 中定义的所有函数访问。在 `file1.cpp` 中定义的全局变量 `b` 甚至可以在 `file2.cpp` 中定义的函数内访问，因为它在 `file2.cpp` 中被声明为 `extern`。

## 摘要

- 函数是为完成任务而编写的自包含程序。
- 编写多函数程序有助于将大型程序模块化并使其易于管理。
- 一旦定义了函数，就可以在程序中任何位置调用任意次。因此，函数有助于优化内存空间使用并增强代码重用性。
- 广义上，有两种分类。
  1. 内置函数。
  2. 用户定义函数。内置函数是指已经作为 C++ 库的一部分提供的函数。用户定义函数，顾名思义，是指由用户（程序员）定义以解决问题的函数。
- 此外，根据调用函数和被调用函数之间数据通信的类型，有四类。
  1. 无参数且无返回值的函数
  2. 有参数但无返回值的函数
  3. 有参数且有返回值的函数
  4. 无参数但有返回值的函数。
- 在第 1 类中，调用函数和被调用函数之间没有数据通信。
- 在第 3 类中，调用函数和被调用函数之间存在双向数据通信。
- 在其他两类中，数据通信是单向的。
- 形式参数是指在定义函数时指定的参数。
- 实际参数是指在调用函数时指定的参数。
- 变量的生存期是指变量存在的持续时间，而变量的作用域是指程序中可以访问该变量的区域。
- 自动变量是局部于声明它们的函数的。它们在进入函数时创建，在退出函数时销毁。
- 在函数内声明的静态变量的作用域限于其封闭函数的函数体，并且即使在函数退出后也不会被销毁。默认情况下，静态变量的值为零。
- 全局变量的作用域从声明点开始直到程序结束。
- 在函数外声明的静态变量可以被整个源文件中声明之后的所有函数访问。
- `extern` 变量可以在不同文件中访问。
- 递归是函数调用自身的现象。参与递归的函数称为递归函数。
- 我们可以在声明或定义函数时指定函数参数的值。这些参数称为函数的默认实际参数。
- 可以为多个函数指定一个共同名称，从而导致函数重载。在这种情况下，函数调用的解析取决于函数的签名，即参数的数量、参数的类型以及参数的顺序，它们需要彼此不同。
- 内联函数是指在调用时在行内展开的函数，从而消除了 CPU 处理函数调用序列开销的负担。
- 通过传递实际参数的值来调用函数称为按值调用。
- 通过传递引用来调用函数的机制称为按引用调用。

## 复习问题

- 7.1 为什么需要函数？
- 7.2 什么是函数？
- 7.3 解释定义函数的一般形式。
- 7.4 什么是形式参数？
- 7.5 什么是实际参数？
- 7.6 什么是函数头？
- 7.7 你所说的函数调用是什么意思？
- 7.8 区分内置函数和用户定义函数。举例说明。
- 7.9 定义函数原型。
- 7.10 什么是调用函数？
- 7.11 什么是被调用函数？
- 7.12 根据调用函数和被调用函数之间是否存在数据通信，列出函数的类别。
- 7.13 函数可以返回多少个值？
- 7.14 变量的作用域是什么意思？
- 7.15 变量的生存期是什么意思？
- 7.16 提及不同的存储类。
- 7.17 说明属于以下存储类的变量的特征：
  (a) 自动存储类
  (b) 静态存储类
  (c) 寄存器存储类
  (d) 外部存储类
- 7.18 定义递归和递归函数。
- 7.19 递归中终止条件的意义是什么？

