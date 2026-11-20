

函数调用的参数（变量）被压入栈中。函数调用中最右侧的参数首先被压入栈的第一个索引位置，函数调用中第二个最右侧的参数被压入栈的第二个索引位置，函数调用中第三个最右侧的参数被压入栈的第三个索引位置，以此类推，最左侧的参数（从右侧算起的最后一个参数）被压入栈顶位置。当函数调用的所有参数都压入栈中后，这些压入的参数会被传递给函数定义的声明符。栈顶位置的参数（变量）首先被弹出并推送到函数声明符中最左侧的参数，栈中第二个最顶层的变量被弹出并推送到函数声明符中第二个最左侧的参数，栈中第三个最顶层的变量被弹出并推送到函数声明符中第三个最左侧的参数，以此类推，栈中最先压入的变量（参数）被弹出并推送到函数声明符中最右侧的参数（从左侧算起的最后一个参数）。下图详细演示了这一点：

```
void calculation (Arg1, Arg2, Arg3); --------> Function Call

Arg1   Index 2
Arg2   Index 1
Arg3   Index 0
------------------> Stack

void calculation (Arg1, Arg2, Arg3) --------> Function Declarator
```

## 调用约定

从函数调用向函数定义传递参数的顺序称为调用约定。参数通过以下两种方式传递给函数：

- 从右到左
- 从左到右

在 C 和 C++ 编程语言中，参数是从右侧向左侧传递给函数的，而在其他编程语言（如 Basic、FORTRAN 和 Pascal 等）中，参数是从左侧向右侧传递给函数的。下面的程序详细演示了这一点：

## 程序 # 10

```
#include<iostream>
#include<conio.h>
using namespace std;
void solution(int, int);
int main()
{
int x = 2;
solution(x, x++);
getch();
return 0;
}
void solution(int a, int b)
{
cout<<"The value of a = "<<a<<"\n";
cout<<"The value of b = "<<b;
}
The output of this program would be:
The value of a = 3
The value of b = 2
```

在上面的程序中，我们声明了一个名为 solution() 的用户定义函数，它有两个整型参数。声明了一个单个变量 x，并将其赋值给这两个参数。在第一个参数中，我们赋予变量 x 的实际值；而在第二个参数中，给变量 x 添加了后缀自增运算符（++）。由于后缀自增运算符先赋值后自增，所以在函数调用中，第二个参数（x++）首先将变量 x 的值（即 2）赋给形参 b，然后将 x 的值加 1。此时 x 的值为 3。接着，第一个参数 x 将 x 的值（即 3）赋给形参 a。

## 将 C++ 调用约定更改为 Pascal 调用约定

C++ 编程语言始终将函数的实际参数从右侧向左侧传递给形参，因为这是 C++ 编程语言的默认调用约定。C++ 编程语言提供了一种更改参数传递默认调用约定的功能。C++ 编程语言参数传递的默认调用约定是从右侧向左侧。如果我们想要更改 C++ 编程语言参数传递的默认调用约定，则使用 Pascal 调用约定。例如，如果我们想要将实际参数列表从左侧向右侧传递，则将 C++ 的调用约定更改为 Pascal 调用约定。要更改调用约定，我们使用 Pascal 类型约定声明函数，因为在 Pascal 中，参数是从左侧向右侧传递的。要使用 Pascal 类型约定声明函数，C++ 编程语言提供了关键字 `Pascal`，它用于函数名称之前。Pascal 关键字用于声明 C 风格的函数和变量。要声明 Pascal 风格的函数和变量，关键字 Pascal 用于函数和变量名称之前。以下是在 C++ 编程语言中声明 Pascal 风格函数和 Pascal 风格变量的一般语法：

```
Data_type_name Pascal <Data Definition>
Return_Type Pascal <Function Definition>
```

例如：

```
int pascal x;
void pascal sum(void);
```

## 程序 # 11

使用程序 # 10 并将 C++ 的调用约定更改为 Pascal 风格。

```
#include<iostream.h>
#include<conio.h>
void pascal solution(int, int);
void main()
{
int x = 2;
solution(x, x++);
getch();
}
void pascal solution(int a, int b)
{
cout<<"The value of a = "<<a<<"\n";
cout<<"The value of b = "<<b;
}
```

在上面的程序中，函数 solution() 有两个参数 x 和 x++。由于该函数使用 Pascal 风格声明，因此参数将从左侧向右侧传递。参数 x 和参数 x++ 都只有一个值 2。最左侧的参数 x 将值 2 传递给形参 a，第二个参数 x++ 将值 2 传递给形参 b，因为第二个参数是后缀自增运算符，后缀自增运算符始终在赋值后自增该变量。因此，上面程序的输出将是：

> a 的值 = 2
> b 的值 = 2

## 参数列表未指定的函数

接受任何类型和任意数量参数或参数列表的函数称为参数列表未指定的函数。参数列表未指定的函数没有固定或指定的类型和指定数量的参数。参数列表未指定的函数可以接受任何类型和任意数量的参数或参数列表。C++ 编程语言允许我们声明一个参数列表未指定的函数，该函数接受任何类型和任意数量的参数。参数列表未指定的函数通过使用省略号来声明。省略号 (...) 包含三个连续的句点，中间没有空格。省略号标识一个接受任何类型和任意数量参数或参数列表的函数。当我们使用省略号声明函数时，可以向该函数传递任意数量的未指定类型的参数或参数列表。我们可以在函数原型的形参列表中使用省略号。例如，

```
void func1(int n, char ch, ...);
```

上面的函数声明表明 func1 是一个至少有两个参数或形参的函数。第一个参数或形参是整型变量，第二个参数或形参是字符型变量，我们还可以提供任意数量的未指定类型的额外参数。下面的程序详细演示了这一点：

## 程序 # 12

```
#include<iostream>
#include<conio.h>
using namespace std;
void message(...); //A function with unspecified parameters list
int main()
{
message(); //Call the function with no parameters
message('C'); //Call the function with one character parameter
message(1); //Call the function with one integer parameter
message(2.3); //Call the function with one float parameter
getch();
return 0;
}
void message(...)
{
cout<<"Welcome"<<"\n";
}
```

在上面的程序中，我们从 main() 函数四次调用了函数 message(...)，因此它将在屏幕上四次打印“Welcome”。

## 访问函数的未指定参数列表

C++ 编程语言提供了一些宏，用于访问未指定的参数或参数列表。这些宏定义在头文件“stdarg.h”中。以下是这些宏的详细信息：

- va_start()
- va_arg()
- va_end()

### va_start()

该宏用于初始化传递给函数的参数列表，并指向参数列表中的第一个参数。以下是 va_start() 宏的声明：
void va_start(va_list, Lastfix);

该宏有两个参数 va_list 和 Lastfix。第一个参数 va_list 是一个数组，用于保存传递给函数的未指定参数列表；第二个参数 Lastfix 是传递给被调用函数的最后一个固定参数的名称。如果最后一个参数不是固定的，则给该参数传 0。该宏通常在 va_arg 宏之前调用。它不返回任何值，仅用于初始化 va_list。

