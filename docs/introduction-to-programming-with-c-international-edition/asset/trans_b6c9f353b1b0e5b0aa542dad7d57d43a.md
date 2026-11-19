

## 清单 16.13 NewTriangle.h

```cpp
#ifndef TRIANGLE_H
#define TRIANGLE_H
#include "AbstractGeometricObject.h"
#include "TriangleException.h"
#include "NonPositiveSideException.h"
#include <cmath>
#include
class Triangle: public GeometricObject
{
public:
    Triangle()
    {
        side1 = side2 = side3 = 1;
    }
    Triangle(double side1, double side2, double side3)
    {
        check(side1);
        check(side2);
        check(side3);
        if (!isValid(side1, side2, side3))
            throw TriangleException(side1, side2, side3);
        this->side1 = side1;
        this->side2 = side2;
        this->side3 = side3;
    }
    double getSide1() const
    {
        return side1;
    }
    double getSide2() const
    {
        return side2;
    }
    double getSide3() const
    {
        return side3;
    }
    void setSide1(double side1)
    {
        check(side1);
        if (!isValid(side1, side2, side3))
            throw TriangleException(side1, side2, side3);
        this->side1 = side1;
    }
    void setSide2(double side2)
    {
        check(side2);
        if (!isValid(side1, side2, side3))
            throw TriangleException(side1, side2, side3);
        this->side2 = side2;
    }
    void setSide3(double side3)
    {
        check(side3);
        if (!isValid(side1, side2, side3))
            throw TriangleException(side1, side2, side3);
        this->side3 = side3;
    }
    double getPerimeter() const
    {
        return side1 + side2 + side3;
    }
    double getArea() const
    {
        double s = getPerimeter() / 2;
        return sqrt(s * (s - side1) * (s - side2) * (s - side3));
    }
private:
    double side1, side2, side3;

    bool isValid(double side1, double side2, double side3) const
    {
        return (side1 < side2 + side3) && (side2 < side1 + side3) &&
            (side3 < side1 + side2);
    }

    void check(double side) const
    {
        if (side <= 0)
            throw NonPositiveSideException(side);
    }
}
#endif
```

新的 `Triangle` 类与清单 16.10 中的类相同，只不过它还会检查非正边。创建 `Triangle` 对象时，通过调用 `check` 函数（第 18–20 行）检查其所有边。`check` 函数检查边是否为非负数（第 94 行）；它会抛出 `NonPositiveSideException`（第 95 行）。

清单 16.14 提供了一个测试程序，提示用户输入三条边（第 9–11 行）并创建一个 `Triangle` 对象（第 12 行）。

## 清单 16.14 MultipleCatchDemo.cpp

```cpp
#include <iostream>
#include "NewTriangle.h"
using namespace std;

int main()
{
  try
  {
      cout << "Enter three sides: ";
      double side1, side2, side3;
      cin >> side1 >> side2 >> side3;
      Triangle triangle(side1, side2, side3);
      cout << "Perimeter is " << triangle.getPerimeter() << endl;
      cout << "Area is " << triangle.getArea() << endl;
  }
  catch (NonPositiveSideException& ex)
  {
      cout << ex.what();
      cout << " the side is " << ex.getSide() << endl;
  }
  catch (TriangleException& ex)
  {
      cout << ex.what();
      cout << " three sides are " << ex.getSide1() << " "
      << ex.getSide2() << " " << ex.getSide3() << endl;
  }
  return 0;
}
```

![](img/a3e51f581794c1a71fc8822a36605679_639_0.png)

如示例输出所示，如果输入的三条边为 2、2.5 和 2.5，则是合法三角形。程序显示三角形的周长和面积（第 13–14 行）。如果输入 –1、1 和 1，构造函数（第 12 行）会抛出 `NonPositiveSideException`。该异常由第 16 行的 catch 块捕获，并在第 18–19 行进行处理。如果输入 1、2 和 1，构造函数（第 12 行）会抛出 `TriangleException`。该异常由第 21 行的 catch 块捕获，并在第 23–25 行进行处理。

**注意**
各种异常类可以派生自一个共同的基类。如果 catch 块捕获基类的异常对象，则可以捕获该基类所有派生类的异常对象。

**注意**
catch 块中指定异常的顺序很重要。针对基类类型的 catch 块应出现在针对派生类类型的 catch 块之后。否则，派生类的异常始终会被针对基类的 catch 块捕获。例如，下面 (a) 中的顺序是错误的，因为 `TriangleException` 是 `logic_error` 的派生类。正确的顺序应如 (b) 所示。在 (a) 中，try 块中发生的 `TriangleException` 会被针对 `logic_error` 的 catch 块捕获。

```
try
{
    ...
}
catch (logic_error& ex)
{
    ...
}
catch (TriangleException& ex)
{
    ...
}
```

(a) 顺序错误

```
try
{
    ...
}
catch (logic_error& ex)
{
    ...
}
catch (TriangleException& ex)
{
    ...
}
```

(b) 正确顺序

捕获所有异常

你可以将省略号 (...) 用作 `catch` 的参数，它将捕获任何异常，无论抛出的异常类型是什么。如果将其指定为最后一个，这可以用作默认处理程序，捕获其他处理程序未捕获的所有异常，如下例所示：

```
try
{
    Execute some code here
}
catch (Exception1& ex1)
{
    cout << "Handle Exception1" << endl;
}
catch (Exception2& ex2)
{
    cout << "Handle Exception2" << endl;
}
catch (...)
{
    cout << "Handle all other exceptions" << endl;
}
```

16.8 能否在一个 `throw` 语句中抛出多个异常？能否在一个 `try-catch` 块中有多个 `catch` 块？

16.9 假设 `statement2` 在以下 `try-catch` 块中导致异常：

```
try
{
    statement1;
    statement2;
    statement3;
}
catch (Exception1& ex1)
{
}
catch (Exception2& ex2)
{
}

statement4;
```

回答以下问题：

- 将执行 `statement3` 吗？
- 如果未捕获异常，将执行 `statement4` 吗？
- 如果在 catch 块中捕获了异常，将执行 `statement4` 吗？

## 16.7 异常传播

异常会通过调用函数的链条传播，直到被捕获或到达 main 函数。

![](img/a3e51f581794c1a71fc8822a36605679_641_0.png)

你现在知道如何声明异常以及如何抛出异常。抛出异常时，可以在 try-catch 块中捕获并处理它，如下所示：

```
try
{
    statements; // Statements that may throw exceptions
}
catch (Exception1& ex1)
{
    handler for exception1;
}
catch (Exception2& ex2)
{
    handler for exception2;
}
...
catch (ExceptionN& exN)
{
    handler for exceptionN;
}
```

如果在执行 try 块期间没有发生异常，则跳过 catch 块。

如果 try 块内的某条语句抛出异常，C++ 会跳过 try 块中剩余的语句，并开始查找处理异常的代码。这种代码称为异常处理程序，它通过从当前函数开始沿函数调用链向后传播异常来查找。每个 catch 块都会按顺序（从第一个到最后一个）进行检查，以查看异常对象的类型是否是 catch 块中异常类的实例。如果是，则将异常对象赋给声明的变量，并执行 catch 块中的代码。如果未找到处理程序，C++ 会退出当前函数，将异常传递给调用该函数的函数，并继续相同的查找过程。如果在被调用的函数链中未找到处理程序，程序会在控制台打印错误消息并终止。查找处理程序的过程称为捕获异常。

假设 main 函数调用 function1，function1 调用 function2，function2 调用 function3，而 function3 抛出异常，如图 16.3 所示。考虑以下场景：

- 如果异常类型是 `Exception3`，则由 function2 中用于处理异常 `ex3` 的 catch 块捕获。将跳过 `statement5`，并执行 `statement6`。
- 如果异常类型是 `Exception2`，则 `function2` 中止，控制权返回到 `function1`，并由 `function1` 中用于处理异常 `ex2` 的 catch 块捕获。将跳过 `statement3`，并执行 `statement4`。

