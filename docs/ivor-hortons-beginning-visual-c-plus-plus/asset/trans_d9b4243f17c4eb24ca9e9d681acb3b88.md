

## 试一试 可变数量的函数参数

Here's the code for this CLR project.

```
// Ex5_16.cpp: main project file.
// Passing a variable number of arguments to a function
#include "stdafx.h"

using namespace System;

double sum(... array<double>^ args)
{
    double sum(0.0);
    for each(double arg in args)
        sum += arg;
    return sum;
}

int main(array<System::String ^> ^args)
{
    Console::WriteLine(sum(2.0, 4.0, 6.0, 8.0, 10.0, 12.0));
    Console::WriteLine(sum(1.1, 2.2, 3.3, 4.4, 5.5, 6.6, 7.7, 8.8, 9.9));
    return 0;
}
```

code snippet Ex5_16.cpp

This example produces the following output:

```
42
49.5
```

## 工作原理

The sum() function here has been implemented to accept arguments of type double. The ellipsis preceding the array parameter tells the compiler to expect an arbitrary number of arguments, and the argument values should be stored in an array of elements of type double. Of course, without the ellipsis, the function would expect just one argument when it was called that was a tracking handle for an array.

Compared with the native version in Ex5_11, the definition of the sum() function is remarkably simple. All the problems associated with the type and the number of arguments have disappeared in the C++/CLI version. The sum is accumulated in a simple for each loop that iterates over all the elements in the array.

## 传递给 main() 的参数

You can see from the previous example that there is only one parameter to the main() function in a C++/CLI program, and it is an array of elements of type String^. Accessing and processing command-line arguments in a C++/CLI program boils down to just accessing the elements in the array parameter. You can try it out.

## 试一试 访问命令行参数

Here's a C++/CLI version of Ex5_10.

```
// Ex5_17.cpp : main project file.
// Receiving multiple command line arguments.
#include "stdafx.h"
using namespace System;
int main(array<System::String ^> ^args)
{
    Console::WriteLine(L"There were {0} command line arguments.", args->Length);
    Console::WriteLine(L"Command line arguments received are:");
    int i(1);
    for each(String^ str in args)
        Console::WriteLine(L"Argument {0}: {1}", i++, str);
    return 0;
}
```

You can enter the command-line arguments in the command window or through the project properties window, as described earlier in the chapter. I entered the following on the command line:

```
Ex5_17 trying multiple "argument values" 4.5 0.0
```

I got the following output:

```
There were 5 command line arguments.
Command line arguments received are:
Argument 1: trying
Argument 2: multiple
Argument 3: argument values
Argument 4: 4.5
Argument 5: 0.0
```

## 工作原理

From the output, you can see that one difference between this and the native C++ version is that you don't get the program name passed to main() as an argument — not really a great disadvantage, really a positive feature in most circumstances. Accessing command-line arguments is now a trivial exercise involving just iterating through the elements in the args array.

## 总结

In this chapter, you learned about the basics of program structure. You should have a good grasp of how functions are defined, how data can be passed to a function, and how results are returned to a calling program. Functions are fundamental to programming in C++, so everything you do from here on will involve using multiple functions in a program.

The use of references as arguments is a very important concept, so make sure you are confident about using them. You'll see a lot more about references as arguments to functions when you look into object-oriented programming.

## 练习

You can download the source code for the examples in the book and the solutions to the following exercises from www.wrox.com.

- 1. The factorial of 4 (written as 4!) is 4*3*2*1 = 24, and 3! is 3*2*1 = 6, so it follows that 4! = 4*3!, or more generally: fact(n) = n*fact(n - 1) The limiting case is when n is 1, in which case, 1! = 1. Write a recursive function that calculates factorials, and test it.

- 2. Write a function that swaps two integers, using pointers as arguments. Write a program that uses this function and test that it works correctly.

- 3. The trigonometry functions (sin(), cos(), and tan()) in the standard cmath library take arguments in radians. Write three equivalent functions, called sind(), cosd(), and tand(), which take arguments in degrees. All arguments and return values should be type double.

- 4. Write a native C++ program that reads a number (an integer) and a name (less than 15 characters) from the keyboard. Design the program so that the data entry is done in one function, and the output in another. Keep the data in the main program. The program should end when zero is entered for the number. Think about how you are going to pass the data between functions — by value, by pointer, or by reference?

- 5. (Advanced) Write a function that, when passed a string consisting of words separated by single spaces, returns the first word; calling it again with an argument of NULL returns the second word, and so on, until the string has been processed completely, when NULL is returned. This is a simplified version of the way the native C++ run-time library routine strtok() works. So, when passed the string 'one two three', the function returns you 'one', then 'two', and finally 'three'. Passing it a new string results in the current string being discarded before the function starts on the new string.

## 本章你学到的内容

| 主题 | 概念 |
| :--- | :--- |
| 函数 | 函数应是具有明确目的的紧凑代码单元。典型的程序将由大量小函数组成，而不是少量大函数。 |
| 函数原型 | 为程序中定义的每个函数提供函数原型，并将其放置在调用该函数之前。 |
| 引用参数 | 使用引用将值传递给函数可以避免按值传递参数时隐式的复制。函数中未被修改的参数应指定为 const。 |
| 返回引用或指针 | 从本机 C++ 函数返回引用或指针时，确保被返回对象具有正确的作用域。绝不要返回指向本机 C++ 函数局部对象的指针或引用。 |
| 在 C++/CLI 中返回句柄 | 在 C++/CLI 程序中，返回指向动态分配内存的句柄没有问题，因为垃圾回收器会在不再需要时负责删除它。 |
| 将 C++/CLI 数组传递给函数 | 将 C++/CLI 数组传递给函数时，不需要另一个参数来指定数组长度，因为元素数量在函数体中作为数组的 Length 属性可用。 |

![](img/285328c3dc38864544b261ce1963585c_336_0.png)

## 关于程序结构的更多内容

### 本章你将学到的内容：

- What a pointer to a function is
- How to define and use pointers to functions
- How to define and use arrays of pointers to functions
- What an exception is and how to write exception handlers that deal with them
- How to write multiple functions with a single name to handle different kinds of data automatically
- What function templates are and how to define and use them
- How to write a substantial native C++ program example using several functions
- What generic functions are in C++/CLI
- How to write a substantial C++/CLI program example using several functions

In the previous chapter, you learned about the basics of defining functions and the various ways in which data can be passed to a function. You also saw how results are returned to a calling program. In this chapter, you will explore the further aspects of how functions can be put to good use.

### 函数指针

A pointer stores an address value that, up to now, has been the address of another variable with the same basic type as the pointer. This has provided considerable flexibility in allowing you to use different variables at different times through a single pointer. A pointer can also

