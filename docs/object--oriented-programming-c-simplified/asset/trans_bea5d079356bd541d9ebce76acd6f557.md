

![](img/c847567204fa5bd1eb37c1263c328704_90_0.png)

图 3.23. 程序输出屏幕。

说明：此处我们使用常量而非变量编写代码。在涉及浮点常量时，结果会有所不同。字符常量被视为整数，而浮点常量被视为双精度数，因此会影响输出。如果希望浮点常量被视为浮点常量而非双精度数，需在浮点常量后加后缀 f 或 F。sizeof 被称为运算符，因为我们可以编写 sizeof x（x 为任意类型的变量），而不能编写 sizeof int 或 sizeof float 等。这会导致编译错误。请自行尝试并查看错误。

## 逗号（,）运算符

这是 C 语言中最重要的运算符之一，却常被大多数程序员忽视。但在 C 语言中，理解该运算符的工作原理是必须的。该运算符从左到右求值，在由逗号分隔的表达式中，最右侧的表达式将成为该运算符的操作数。
请参见以下示例：

```cpp
/*PROG 3.24 DEMO OF COMMA OPERATOR VER 1*/
#include<iostream.h>
void main()
{
int a,b,c,x;
a=5;
b=3;
c=4;
x=2;
x=(a,b,c);
cout<<"The value of x :="<<x<<endl;
}
OUTPUT :
The value of x := 4
```

![](img/c847567204fa5bd1eb37c1263c328704_91_0.png)

图 3.24. 程序输出屏幕。

说明：逗号运算符的结合性（参见下一节）为从左到右，最右侧的值将赋给 x，即上述程序中 c 的值。

```cpp
/*PROG 3.25 DEMO OF COMMA OPERATOR VER 2*/
#include<iostream.h>
void main( )
{
int a=2,b=3,c=4,x=2;
x=(c--,c++,++a);
cout<<"The value of x :="<<x<<"The value of c :="<<c<<endl;
cout<<endl;
}
OUTPUT :
The value of x := 3
The value of c := 4
```

![](img/c847567204fa5bd1eb37c1263c328704_91_1.png)

图 3.25. 程序输出屏幕。

说明：如前所述，逗号运算符从左到右求值。因此，c-- 之后 c 的值变为 3，c++ 之后又变回 4。由于 ++a，'a' 的值变为 3，该值被赋给 x，因此输出如上。

## 3.3 声明常量

常量是指值不可更改的量。例如，π（pi）的值为 22/7 或 3.14，它是一个常量。在 C 语言程序中使用常量，主要有三种声明常量的方法。我们将逐一讨论。

### 1. 使用 #define 指令

#define 预处理指令可用于声明常量。其一般语法如下：

```cpp
#define constant_name value
```

#define 与 constant_name 之间必须至少有一个空格。例如：
#define PI 3.14 这声明了一个名为 PI、值为 3.14 的常量（实际上是宏常量）。PI 与 3.14 之间不应有赋值运算符（=）。每个宏常量必须单独占一行声明。宏常量也称为符号常量，因为我们使用字符串符号来定义常量。

```cpp
/*PROG 3.26 DEMO OF CONSTANT #DEFINE*/
#define PI 3.14
#define H "hello"
#define DMC "Demo of macro constant"
#include<iostream.h>
void main( )
{
cout<<H<<endl;
cout<<DMC<<endl;
cout<<"The value of PI"<<PI<<endl;
}
OUTPUT :
hello
Demo of macro constant
The value of PI 3.14
```

![](img/c847567204fa5bd1eb37c1263c328704_92_0.png)

图 3.26. 程序输出屏幕。

说明：程序中使用了三个名为 PI、H 和 DMC 的符号常量。其中第一个（PI）是浮点常量，另外两个是字符串常量。在编译前，它们由一种称为预处理器的特殊程序处理，该程序会将所有宏常量的出现替换为其值。每个宏常量均采用大写编写，这并非强制性的，但为了将宏名与变量区分开来，我们将宏声明为大写，变量声明为小写。

在上述程序中，如果我们编写 PI = PI + 1 或 PI = 343，即尝试更改 PI 的值，将会报错，指出无法更改常量的值。

### 2. 使用 const 关键字定义常量

声明常量的第二种方法是使用 const 关键字。其语法如下：

```cpp
const data_type var_name=value;
```

示例：

```cpp
const int x = 100;
```

- 1. const ? 关键字
- 2. int ? 数据类型
- 3. x ? 变量
- 4. 100 ? 值

即将 x 作为常量并为其赋值 100。之后在程序中无法更改 x 的值。

```cpp
/*PROG 3.27 DEMO OF CONST KEYWORD*/
#include<iostream.h>
void main()
{
const int x=100;
const float PI=3.14;
const char *s = "constant";
const char c='c';
cout<<"Int constant X :- "<<x<<endl;
cout<<"Float constant PI :- "<<PI<<endl;
cout<<"String constant s :- "<<s<<endl;
cout<<"char constant C :- "<<c<<endl;
}
OUTPUT :
Int constant X :- 100
Float constant PI :- 3.14
String constant s :- constant
char constant C :- c
```

![](img/c847567204fa5bd1eb37c1263c328704_93_0.png)

图 3.27. 程序输出屏幕。

说明：对于字符串常量，我们使用了 char 指针变量。其余部分不言自明。

### 3. 使用 enum 声明常量

我们通过一个示例来理解 enum 的用法：

```cpp
enum my_cons
{
    MIN,
    MID,
    MAX;
};
```

上述声明借助 enum 关键字创建了新数据类型 my_cons。{ } 内的声明语句创建了三个 int 类型常量 MIN、MID 和 MAX，它们称为枚举常量。默认情况下，MIN 的值为 0，MID 为 1，MAX 为 2。由于它们是常量，因此在程序内无法更改。它们只能是 int 和 char 类型，不允许其他类型。再看一个示例。

```cpp
enum colors
{
    RED,
    GREEN= 25,
    BLUE;
};
```

在此示例中，RED 的值为 0，GREEN 的值为 25，BLUE 的值为 26。enum 关键字用于创建枚举常量，也称为符号常量。创建枚举常量后，可以创建枚举类型变量，例如：

```cpp
enum colors col1, col2;
```

这些枚举变量 col1 和 col2 可以赋值为先前创建的枚举常量，例如：

```cpp
col1 = RED; col2 = BLUE;
```

虽然变量 col1 和 col2 可以赋予任何整数值，但通常它们会被赋予枚举常量。也就是说，以下也是有效的：col1=34; col2=45;

我们给出一些编程示例。

```cpp
/*PROG 3.28 DEMO OF ENUMERATION CONSTANTS VER 1*/
#include<iostream.h>
void main( )
{
enum colors
{
red, green,blue
};
enum OS
{
dos=1,linux,windows,unix
};
cout << "red=" << red << "\tgreen=" << green << "\tblue = " << blue << endl;
cout << "dos=" << dos << "\tlinux = " << linux << "\twindows = " << windows << "\tunix=" << unix << endl;
}
OUTPUT :
red=0 green=1 blue=2
dos=1 linux=2 windows=3 unix=4
```

![](img/c847567204fa5bd1eb37c1263c328704_95_0.png)

图 3.28. 程序输出屏幕。

说明：该程序不言自明。枚举常量基本上用于 switch-case 结构中。

- 注意：关于枚举常量的以下几点：
  - 在同一枚举类型中，枚举常量的值不必互不相同。
  - 不同枚举类型中的枚举常量名称必须互不相同。
  - 枚举常量的名称必须与其他普通变量不同。
  - 编译器仅将枚举常量视为整数常量。

## 3.4 类型转换

有时在表达式中，我们需要将变量或常量的数据类型进行转换，例如从 float 转换为 int 或从 int 转换为 float 等。C 语言支持两种类型的转换：

- 1. 隐式类型转换。
- 2. 显式类型转换。

### 1. 隐式类型转换

在这种转换类型中，编译器会根据表达式在内部转换类型，而无需用户知晓。例如，如果你编写

```cpp
int num = 34.56;
```

那么 num 将被赋值为 34 而非 34.56。34.56 被视为 double，内部会先从 double 转换为 float，再从 float 转换为 int，最终 34 被赋给变量 num。

再举一个例子，请考虑以下代码片段。

```cpp
int a = 10;
float b = 2.5, c;
c = a + b;
```

在表达式 c = a + b 中，'a' 和 'b' 的类型不同。根据大小，float 大于 int，因此变量 'a' 会在内部转换为 float，然后执行加法运算，所得结果也将是 float 类型。

转换总是从较低数据类型转换为较高数据类型。例如，char 可以转换为 int、long int、float、double 和 long double。同样，int 可以转换为 float、long int 和 long double，以此类推。

### 2. 显式类型转换

在这种转换类型中（也称为类型强制转换），我们显式地将变量或常量的数据类型从一种转换为另一种。例如，

```cpp
int a = 10;
float x = a/3;
```

在上述表达式 x = a/3 中，x 和 3 都是 int 类型，因此输出将是 3.000000 而不是 3.333333，尽管 x 的类型是 float。为了获得所需结果，我们通过以下方式将 a 强制转换为 float：

```cpp
x = (float) a/3;
```

同样，我们也可以编写 a/3.0 以获得相同的结果。

## 3.5 决策：简介

决策语句用于根据特定情况改变程序中语句的执行顺序。如果没有决策语句，程序将按语句顺序串行执行。我们在前面章节给出的程序中已经见过示例。在本章中，我们将编写基于某些决策来控制执行流程的语句。决策可以基于某些逻辑条件的成功或失败来做出。它们允许我们控制程序的流程。可以使用决策语句将这些条件放入程序中。C 语言支持以下决策控制语句：

