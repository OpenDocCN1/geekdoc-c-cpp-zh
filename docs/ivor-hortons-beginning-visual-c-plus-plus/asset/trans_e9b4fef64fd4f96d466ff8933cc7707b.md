

我们可以通过一个可运行的示例，进一步展开 Length 类中重载运算符的内容。

## 试一试 带有重载运算符的值类

本示例为 Length 类实现了加法、乘法和除法的运算符重载：

![](img/285328c3dc38864544b261ce1963585c_578_0.png)

```cpp
// Ex8_15.cpp : main project file.
// Overloading operators in the value class, Length
#include "stdafx.h"
using namespace System;

value class Length
{
private:
    int feet;
    int inches;

public:
    static initonly int inchesPerFoot = 12;

    // Constructor
    Length(int ft, int in) : feet(ft), inches(in) {}

    // A length as a string
    virtual String^ ToString() override
    {
        return feet.ToString() + (1 == feet ? L" foot " : L" feet ") +
               inches.ToString() + (1 == inches ? L" inch" : L" inches");
    }

    // Addition operator
    Length operator+(Length len)
    {
        int inchTotal = inches + len.inchesPerFoot * (feet + len.feet);
        return Length(inchTotal / inchesPerFoot, inchTotal % inchesPerFoot);
    }

    // Division operator
    static Length operator/(Length len, double x)
    {
        int ins = safe_cast<int>((len.feet * inchesPerFoot + len.inches) / x);
        return Length(ins / inchesPerFoot, ins % inchesPerFoot);
    }

    static Length operator*(double x, Length len); // Pre-multiply by double value
    static Length operator*(Length len, double x); // Post-multiply by double value
};

Length Length::operator*(double x, Length len)
{
    int ins = safe_cast<int>(x * len.inches + x * len.feet * inchesPerFoot);
    return Length(ins / inchesPerFoot, ins % inchesPerFoot);
}
```

```cpp
Length Length::operator*(Length len, double x)
{
    return operator*(x, len);
}
```

```cpp
int main(array<System::String ^> ^args)
{
    Length len1 = Length(6, 9);
    Length len2 = Length(7, 8);
    double factor = 2.5;

    Console::WriteLine(L"{0} plus {1} is {2}", len1, len2, len1 + len2);
    Console::WriteLine(L"{0} times {1} is {2}", factor, len2, factor * len2);
    Console::WriteLine(L"{1} times {0} is {2}", factor, len2, len2 * factor);
    Console::WriteLine(L"The sum of {0} and {1} divided by {2} is {3}",
        len1, len2, factor, (len1 + len2) / factor);

    return 0;
}
```

示例的输出如下：

```
6 feet 9 inches plus 7 feet 8 inches is 14 feet 5 inches
2.5 times 7 feet 8 inches is 19 feet 2 inches
7 feet 8 inches times 2.5 is 19 feet 2 inches
The sum of 6 feet 9 inches and 7 feet 8 inches divided by 2.5 is 5 feet 9 inches
```

### 工作原理

Length 类中的新运算符重载函数用于除法，它允许用 double 类型的值除以 Length 值。用 Length 对象除以 double 值没有明显的含义，因此无需实现此版本。operator /() 函数作为类的另一个静态成员实现，其定义出现在类定义体内，以便与 operator *() 函数的形式进行对比。通常，你会将所有这些函数都定义在类定义内部。

当然，你也可以像这样将 operator /() 函数定义为非静态类成员：

```cpp
Length operator /(double x)
{
    int ins = safe_cast<int>((feet * inchesPerFoot + inches) / x);
    return Length(ins / inchesPerFoot, ins % inchesPerFoot);
}
```

它现在有一个参数，即 / 运算符的右操作数。左操作数是由 this 指针引用的当前对象（在此情况下是隐式引用）。

这四个输出语句中使用了这些运算符。只有最后一个对你来说是新的，它结合了 Length 对象的重载 + 运算符和重载 / 运算符的使用。第四个输出语句中 Console::WriteLine() 函数的最后一个参数是 (len1 + len2) / factor，它等价于表达式：

```cpp
Length::operator/(len1.operator+(len2), factor).ToString()
```

传递给静态 operator/() 函数的第一个参数是由 operator+() 函数返回的 Length 对象，第二个参数是 factor 变量，即除数。对 operator/() 返回的 Length 对象调用 ToString() 函数，以生成传递给 Console::WriteLine() 函数的参数字符串。

你可能希望能够将一个 Length 对象除以另一个 Length 对象，并得到 int 类型的结果。例如，这可以让你计算从一根长 12 英尺 6 英寸的木材中能切出多少段 17 英寸的长度。你可以非常轻松地这样实现：

```cpp
static int operator/(Length len1, Length len2)
{
    return
        (len1.feet * inchesPerFoot + len1.inches) / (len2.feet * inchesPerFoot + len2.inches);
}
```

这只是返回将第一个长度（以英寸为单位）除以第二个长度（以英寸为单位）的结果。

为了完善这一组功能，你可以添加一个函数来重载 % 运算符，以告知剩余量。可以这样实现：

```cpp
static Length operator%(Length len1, Length len2)
{
    int ins = (len1.feet * inchesPerFoot + len1.inches) %
              (len2.feet * inchesPerFoot + len2.inches);
    return Length(ins / inchesPerFoot, ins % inchesPerFoot);
}
```

你计算 len1 除以 len2 后以英寸为单位的余数，并将其作为新的 Length 对象返回。

有了所有这些运算符，你确实可以在算术表达式中使用 Length 对象。你可以编写诸如下面这样的语句：

```cpp
Length len1 = Length(2, 6);        // 2 feet 6 inches
Length len2 = Length(3, 5);        // 3 feet 5 inches
Length len3 = Length(14, 6);       // 14 feet 6 inches
Length total = 12 * (len1 + len2 + len3) + (len3 / Length(1, 7)) * len2;
```

total 的值将是 275 英尺 9 英寸。最后一条语句使用了每个值类自带的赋值运算符，以及 Length 类中的 operator*()、operator+() 和 operator/() 函数。这种运算符重载不仅功能强大，而且非常简单，不是吗？

## 重载递增和递减运算符

在 C++/CLI 中，重载递增和递减运算符比在原生 C++ 中更简单。只要将运算符函数实现为静态类成员，同一个函数就可以同时充当前置和后置运算符函数。以下是为 Length 类实现递增运算符的方法：

```cpp
value class Length
{
public:
    // Code as before...

    // Overloaded increment operator function - increment by 1 inch
    static Length operator++(Length len)
    {
        ++len.inches;
        len.feet += len.inches / len.inchesPerFoot;
        len.inches %= len.inchesPerFoot;
        return len;
    }
}
```

operator++() 函数的此实现会将长度递增 1 英寸。以下代码将调用该函数：

```cpp
Length len = Length(1, 11);        // 1 foot 11 inches
Console::WriteLine(len++);
Console::WriteLine(++len);
```

执行此片段将产生以下输出：

```
1 foot 11 inches
2 feet 1 inch
```

因此，使用 Length 类中的单个运算符函数，前置和后置递增操作都能按预期工作。这是因为编译器能够确定是否在操作数递增之前或之后在周围表达式中使用操作数的值，并相应地编译代码。

## 在引用类中重载运算符

在引用类中重载运算符与在值类中重载运算符基本相同，主要区别在于参数和返回值通常是句柄。让我们看看 Length 作为引用类实现时的样子，这样你就可以比较两个版本了。

## 试一试 在引用类中重载运算符

本示例将 Length 定义为引用类，并与值类版本具有相同的一组重载运算符：

```cpp
// Ex8_16.cpp : main project file.

// Defining and using overloaded operator
#include "stdafx.h"
using namespace System;

ref class Length
{
private:
    int feet;
    int inches;

public:
    static initonly int inchesPerFoot = 12;

    // Constructor
    Length(int ft, int ins) : feet(ft), inches(ins) {}

    // A Length as a string
    virtual String^ ToString() override
    {
        return feet.ToString() + (1 == feet ? L" foot " : L" feet ") +
               inches.ToString() + (1 == inches ? L" inch" : L" inches");
    }

    // Overloaded addition operator
    Length^ operator+(Length^ len)
    {
        int inchTotal = inches + len->inches + inchesPerFoot * (feet + len->feet);
        return gcnew Length(inchTotal / inchesPerFoot, inchTotal % inchesPerFoot);
    }

    // Overloaded divide operator - right operand type double
    static Length^ operator/(Length^ len, double x)
    {
        int ins = safe_cast<int>((len->feet * inchesPerFoot + len->inches) / x);
        return gcnew Length(ins / inchesPerFoot, ins % inchesPerFoot);
    }

    // Overloaded divide operator - both operands type Length
    static int operator/(Length^ len1, Length^ len2)
    {
        return (len1->feet * inchesPerFoot + len1->inches) /
               (len2->feet * inchesPerFoot + len2->inches);
    }

    // Overloaded remainder operator
    static Length^ operator%(Length^ len1, Length^ len2)
{
```

