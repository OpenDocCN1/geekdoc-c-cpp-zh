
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

### 程序输出（示例输入以粗体显示）
Enter two numbers: **12 2**[Enter]
The quotient is 6
End of the program.

### 程序输出（示例输入以粗体显示）
Enter two numbers: **12 0**[Enter]
ERROR: Cannot divide by zero.
End of the program.

从第二个输出屏幕可以看出，异常导致程序跳出 divide 函数并进入 catch 块。catch 块执行完毕后，程序从 try/catch 构造之后的第一条语句继续执行。

## 如果未捕获异常会怎样？

抛出的异常可能未被捕获的情况有两种。第一种可能是程序中没有具有正确数据类型异常参数的 catch 块。第二种可能是异常是在 try 块之外抛出的。无论哪种情况，异常都会导致整个程序中止执行。

## 使用类的面向对象异常处理

现在你已经了解 C++ 中异常机制的工作原理，我们将探讨面向对象的异常处理方法。让我们先来看看 IntRange 类：

## IntRange.h 的内容

```
#ifndef INTRANGE_H
#define INTRANGE_H

#include <iostream>
using namespace std;

class IntRange
{
private:
   int input;     // For user input
   int lower;     // Lower limit of range
   int upper;     // Upper limit of range
public:
   // Exception class
   class OutOfRange
   { };           // Empty class declaration
   // Member functions
   IntRange(int low, int high)  // Constructor
   {
      lower = low;
      upper = high;
   }
   int getInput()
   {
      cin >> input;
      if (input < lower || input > upper)
         throw OutOfRange();
      return input;
   }
};
#endif
```

IntRange 是一个简单的类，其成员函数 getInput 允许用户输入一个整数值。该值将与成员变量 lower 和 upper（由类构造函数初始化）进行比较。如果输入的值小于 lower 或大于 upper，则会抛出一个指示该值超出范围的异常。否则，该值将从函数返回。

与抛出字符串或某种原始类型的值不同，此函数抛出一个异常类。请注意 public 部分中出现的空类声明：

```
class OutOfRange
{ };           // Empty class declaration
```

请注意该类没有成员。这个类唯一重要的部分是它的名称，异常处理代码将使用该名称。请查看 getInput 函数中的 if 语句：

```
if (input < lower || input > upper)
   throw OutOfRange();
```

throw 语句的参数 OutOfRange() 会创建 OutOfRange 类的一个实例并将其作为异常抛出。剩下要做的就是让 catch 块处理该异常。以下是一个示例：

```
catch (IntRange::OutOfRange)
{
    cout << "That value is out of range.\n";
}
```

catch 块括号内只需出现异常类的名称。由于异常类是空的，因此无需声明实际参数。catch 块只需要知道异常的类型。

由于 OutOfRange 类是在 IntRange 类中声明的，其名称必须使用作用域解析运算符进行完全限定。程序 16-2 展示了该类在驱动程序中的工作情况。

## 程序 16-2

```
1 // This program demonstrates the use of object-oriented
2 // exception handling.
3 #include <iostream>
4 #include "IntRange.h"
5 using namespace std;
6
7 int main()
8 {
9     IntRange range(5, 10);
10     int userValue;
11
12     cout << "Enter a value in the range 5 - 10: ";
13     try
14     {
15         userValue = range.getInput();
16         cout << "You entered " << userValue << endl;
17     }
18     catch (IntRange::OutOfRange)
19     {
20         cout << "That value is out of range.\n";
21     }
22     cout << "End of the program.\n";
23     return 0;
24 }
```

### 程序输出（示例输入以粗体显示）

Enter a value in the range 5 - 10: 12[Enter]
That value is out of range.
End of the program.

## 多个异常

迄今为止我们学习的程序只测试一种错误类型并只抛出一种异常类型。在许多情况下，程序需要测试多种不同的错误类型并指示发生了哪一种。C++ 允许你抛出和捕获多个异常。唯一的要求是每种不同的异常必须是不同的类型。然后，你为 try 块中可能抛出的每种异常类型编写一个单独的 catch 块。

例如，假设我们希望扩展 IntRange 类，使其在用户输入的值过低时抛出一种异常类型，在值过高时抛出另一种类型。首先，我们声明两个不同的异常类，例如：

```
// Exception classes
class TooLow
{
};
class TooHigh
{
};
```

当用户输入较低值时，将抛出 TooLow 类的一个实例；当输入较高值时，将抛出 TooHigh 类的一个实例。

接下来，我们修改 getInput 成员函数以执行两个错误测试并抛出相应的异常：

```
if (input < lower)
    throw TooLow();
else if (input > upper)
    throw TooHigh();
```

修改后的完整类（名为 IntRange2）如下所示：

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
13
14 public:
15 // Exception classes
16 class TooLow
17 {
18 };
19 class TooHigh
20 {
21 };
22 // Member functions
23 IntRange2(int low, int high) // Constructor
24 {
25 lower = low;
26 upper = high;
27 }
28 int getInput()
29 {
30    cin >> input;
31    if (input < lower)
32       throw TooLow();
33    else if (input > upper)
34       throw TooHigh();
35
36    return input;
37 }
38 #endif
```

程序 16-3 是一个简单的驱动程序，用于演示此类。

## 程序 16-3

```
1  // This program demonstrates the IntRange2 class.
2  #include <iostream>
3  #include "IntRange2.h"
4  using namespace std;
5
6  int main()
7  {
8     IntRange2 range(5, 10);
9     int userValue;
10

11    cout << "Enter a value in the range 5 - 10: ";
12    try
13    {
14       userValue = range.getInput();
15       cout << "You entered " << userValue << endl;
16    }
17    catch (IntRange2::TooLow)
18    {
19       cout << "That value is too low.\n";
20    }
21    catch (IntRange2::TooHigh)
22    {
23       cout << "That value is too high.\n";
24    }
25

26    cout << "End of the program.\n";
27    return 0;
28 }
```

### 程序输出（示例输入以粗体显示）
Enter a value in the range 5 - 10: 3[Enter]
That value is too low.
End of the program.

## 从异常类中提取信息

有时我们可能希望异常将信息传回给异常处理程序。例如，假设我们希望 IntRange 类不仅在输入无效值时发出信号，还要将该值传回。可以通过为异常类提供用于存储信息的成员来实现这一点。

IntRange3 是我们对 IntRange 类的下一次修改，它再次使用一个异常类：OutOfRange。然而，此版本的 OutOfRange 具有一个成员变量和一个用于初始化它的构造函数：

```
// Exception class
class OutOfRange
{
   public:
      int value;
      OutOfRange(int i)
      { value = i; }
};
```

当我们抛出此异常时，希望将用户输入的值传递给 OutOfRange 的构造函数。可以通过以下语句实现：

```
throw OutOfRange(input);
```

此 throw 语句创建 OutOfRange 类的一个实例，并将 input 变量的副本传递给构造函数。构造函数随后将此数字存储在 OutOfRange 的成员变量 value 中。类实例将此成员变量传递给拦截异常的 catch 块。

回到 catch 块中，提取该值：

```
catch (IntRange3::OutOfRange ex)
{
   cout << "That value " << ex.value
        << " is out of range.\n";
}
```

请注意，catch 块声明了一个名为 ex 的参数对象。这是必要的，因为异常具有一个我们想要检查的成员变量。完整的 IntRange3 类如下所示，程序 16-4 是演示它的驱动程序。

## IntRange3.h 的内容

```
1 #ifndef INTRANGE3_H
2 #define INTRANGE3_H
3
4 #include <iostream>
5 using namespace std;
6
7 class IntRange3
8 {
9    private:
10     int input;   // For user input
11     int lower;   // Lower limit of range
12     int upper;   // Upper limit of range
13

14   public:
15     // Exception class
16     class OutOfRange
17     {
18        public:
```
