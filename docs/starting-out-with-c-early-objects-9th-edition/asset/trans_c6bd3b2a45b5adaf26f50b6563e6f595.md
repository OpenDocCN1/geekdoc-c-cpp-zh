

## 程序 16-1

```
// This program illustrates exception handling.
#include <iostream>
#include <string>
using namespace std;

// Function prototype
double divide(double, double);

int main()
{
   int num1, num2;
   double quotient;

   cout << "Enter two numbers: ";
   cin >> num1 >> num2;
   try
```

## 程序 16-1（续）

```
17 {
18     quotient = divide(num1, num2);
19     cout << "The quotient is " << quotient << endl;
20 }
21 catch (string exceptionString)
22 {
23     cout << exceptionString;
24 }
25 cout << "End of the program.\n";
26 return 0;
27 }
28
29 double divide(double numerator, double denominator)
30 {
31     if (denominator == 0)
32         throw string("ERROR: Cannot divide by zero.\n");
33     else
34         return numerator / denominator;
35 }
```

## 程序输出（示例输入以粗体显示）

Enter two numbers: **12 2**[Enter]
The quotient is 6
End of the program.

## 程序输出（示例输入以粗体显示）

Enter two numbers: **12 0**[Enter]
ERROR: Cannot divide by zero.
End of the program.

从第二个输出屏幕可以看出，异常导致程序跳出 divide 函数并进入 catch 块。catch 块执行完毕后，程序从 try/catch 结构之后的第一条语句继续执行。

## 如果未捕获异常会怎样？

抛出的异常可能未被捕获的情况有两种。第一种是程序中不包含具有正确数据类型异常参数的 catch 块。第二种是异常是在 try 块之外抛出的。无论哪种情况，异常都会导致整个程序中止执行。

## 使用类的面向对象异常处理

现在你已经了解 C++ 中异常机制的工作原理，我们将探讨面向对象的异常处理方法。让我们先来看看 IntRange 类：

## IntRange.h 的内容

```
1 #ifndef INTRANGE_H
2 #define INTRANGE_H
3
4 #include <iostream>
5 using namespace std;
6
7 class IntRange
8 {
9 private:
10 int input; // For user input
11 int lower; // Lower limit of range
12 int upper; // Upper limit of range
13 public:
14 // Exception class
15 class OutOfRange
16 { }; // Empty class declaration
17 // Member functions
18 IntRange(int low, int high) // Constructor
19 {
20 lower = low;
21 upper = high;
22 }
23 int getInput()
24 {
25 cin >> input;
26 if (input < lower || input > upper)
27 throw OutOfRange();
28 return input;
29 }
30 };
31 #endif
```

IntRange 是一个简单的类，其成员函数 getInput 允许用户输入一个整数值。该值将与成员变量 lower 和 upper（由类构造函数初始化）进行比较。如果输入的值小于 lower 或大于 upper，则会抛出一个指示该值超出范围的异常。否则，该值将从函数中返回。

与抛出字符串或某种原始类型的值不同，此函数抛出一个异常类。请注意出现在 public 部分中的空类声明：

```
class OutOfRange
{ }; // Empty class declaration
```

请注意该类没有成员。这个类唯一重要的部分是它的名称，该名称将由异常处理代码使用。请查看 getInput 函数中的 if 语句：

```
if (input < lower || input > upper)
throw OutOfRange();
```

throw 语句的参数 OutOfRange() 会创建 OutOfRange 类的一个实例并将其作为异常抛出。剩下的就是让 catch 块来处理该异常。以下是一个示例：

```
catch (IntRange::OutOfRange)
{
    cout << "That value is out of range.\n";
}
```

catch 块括号内只需出现异常类的名称。由于异常类为空，无需声明实际参数。catch 块只需要知道异常的类型。

由于 OutOfRange 类是在 IntRange 类中声明的，其名称必须使用作用域解析运算符进行完全限定。程序 16-2 展示了该类在驱动程序中的工作情况。

## 程序 16-2

```
// This program demonstrates the use of object-oriented
// exception handling.
#include <iostream>
#include "IntRange.h"
using namespace std;

int main()
{
    IntRange range(5, 10);
    int userValue;

    cout << "Enter a value in the range 5 - 10: ";
    try
    {
        userValue = range.getInput();
        cout << "You entered " << userValue << endl;
    }
    catch (IntRange::OutOfRange)
    {
        cout << "That value is out of range.\n";
    }
    cout << "End of the program.\n";
    return 0;
}
```

## 程序输出（示例输入以粗体显示）

Enter a value in the range 5 - 10: 12[Enter]
That value is out of range.
End of the program.

## 多个异常

迄今为止我们学习的程序只测试一种错误类型并只抛出一种异常类型。在许多情况下，程序需要测试多种不同的错误类型，并指示发生了哪一种。C++ 允许抛出和捕获多个异常。唯一的要求是每种不同的异常必须是不同的类型。然后，你为 try 块中可能抛出的每种异常类型编写一个单独的 catch 块。

例如，假设我们希望扩展 IntRange 类，使其在用户输入的值过低时抛出一种异常类型，在输入的值过高时抛出另一种异常类型。首先，我们声明两个不同的异常类，例如

```
// Exception classes
class TooLow
{ };
class TooHigh
{ };
```

当用户输入较低值时，将抛出 TooLow 类的一个实例；当输入较高值时，将抛出 TooHigh 类的一个实例。

接下来，我们修改 getInput 成员函数以执行两个错误测试并抛出相应的异常：

```
if (input < lower)
throw TooLow();
else if (input > upper)
throw TooHigh();
```

此处显示了整个修改后的类，名为 IntRange2：

## IntRange2.h 的内容

```
1 #ifndef INTRANGE2_H
2 #define INTRANGE2_H
3
4 #include <iostream>
5 using namespace std;
6
7 class IntRange2
8 {
9 private:
10 int input; // For user input
11 int lower; // Lower limit of range
12 int upper; // Upper limit of range
13 public:
14 // Exception classes
15 class TooLow
16 { };
17 class TooHigh
18 { };
19 // Member functions
20 IntRange2(int low, int high) // Constructor
21 {
22 lower = low;
23 upper = high;
24 }
25 int getInput()
```

