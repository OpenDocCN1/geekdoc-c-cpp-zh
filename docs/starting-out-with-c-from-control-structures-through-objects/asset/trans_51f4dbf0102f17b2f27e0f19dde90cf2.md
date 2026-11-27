
catch (Rectangle::NegativeWidth)
{
    cout << "Please enter a nonnegative value: ";
    cin >> width;
}
}
// Get the rectangle's length.
cout << "Enter the rectangle's length: ";
cin >> length;
// Store the length in the myRectangle object.
tryAgain = true;
while (tryAgain)
{
    try
    {
        myRectangle.setLength(length);
        // If no exception was thrown, then the
        // next statement will execute.
        tryAgain = false;
    }
    catch (Rectangle::NegativeLength)
    {
        cout << "Please enter a nonnegative value: ";
        cin >> length;
    }
}
// Display the area of the rectangle.
cout << "The rectangle's area is "
     << myRectangle.getArea() << endl;
return 0;
}

带示例输入的程序输出（示例输入以粗体显示）
```
Enter the rectangle's width: -1 [Enter]
Please enter a nonnegative value: 10 [Enter]
Enter the rectangle's length: -5 [Enter]
Please enter a nonnegative value: 50 [Enter]
The rectangle's area is 500
```

让我们看看该程序如何从 NegativeWidth 异常中恢复。在第 10 行，定义了一个 bool 标志变量 tryAgain，并将其初始化为 true。该变量将指示是否需要再次从用户处获取值。第 16 行和第 17 行提示用户输入矩形的长度。然后程序进入第 20 行到第 34 行的 while 循环。只要 tryAgain 为 true，循环就会重复。在循环内部，第 24 行调用了 Rectangle 类的 setWidth 成员函数。该语句位于 try 块中。如果抛出 NegativeWidth 异常，程序将跳转到第 29 行的 catch 语句。在随后的 catch 块中，用户被要求输入一个非负数。

然后程序跳出 try/catch 结构。因为 tryAgain 仍为 true，循环将重复。

如果将一个非负数传递给第 24 行的 setWidth 成员函数，则不会抛出异常。在这种情况下，第 27 行的语句将执行，将 tryAgain 设置为 false。然后程序跳出 try/catch 结构。因为 tryAgain 现在为 false，循环将不再重复。

相同的策略用于在第 37 行到第 56 行获取并验证矩形的长度。

## 从异常类中提取数据

有时，我们可能希望异常对象将数据传回给异常处理程序。例如，假设我们希望 Rectangle 类不仅在给出负值时发出信号，还要将该值传回。这可以通过为异常类提供可存储数据的成员来实现。

在 Rectangle 类的下一个修改版本中，NegativeWidth 和 NegativeLength 类已被扩展，每个类都有一个成员变量和一个构造函数。NegativeWidth 类的代码如下：

```cpp
class NegativeWidth
{
   private:
      double value;
   public:
      NegativeWidth( double val )
      { value = val; }

      double getValue() const
      { return value; }
};
```

当我们抛出此异常时，我们希望将无效值作为参数传递给类的构造函数。这是在 setWidth 成员函数中通过以下语句完成的：

```cpp
throw NegativeWidth(w);
```

此 throw 语句创建 NegativeWidth 类的一个实例，并将 w 变量的副本传递给构造函数。构造函数随后将此数字存储在 NegativeWidth 的成员变量 value 中。类实例将此成员变量传递到拦截异常的 catch 块中。

在 catch 块中，可以使用如下代码提取该值：

```cpp
catch (Rectangle::NegativeWidth e)
{
   cout << "Error: " << e.getValue()
        << " is an invalid value for the"
        << " rectangle's width.\n";
}
```

请注意，catch 块定义了一个名为 e 的参数对象。这是必要的，因为我们想调用类的 getValue 函数来检索导致异常的值。

NegativeLength 类的代码如下：

```cpp
class NegativeLength
{
private:
    double value;
public:
    NegativeLength(double val)
    { value = val; }
    double getValue() const
    { return value; }
};
```

这个类也有一个名为 value 的成员变量，以及一个用于初始化该变量的构造函数。当我们抛出此异常时，我们遵循与刚才为 NegativeWidth 异常描述的相同一般步骤。修订后的 Rectangle 类的完整代码如下所示。程序 16-5 演示了这些类。（这些文件存储在学生源代码文件夹 Chapter 16\Rectangle Version 3 中。）

### Rectangle.h (Version 3) 的内容

```cpp
// Specification file for the Rectangle class
#ifndef RECTANGLE_H
#define RECTANGLE_H

class Rectangle
{
private:
    double width; // The rectangle's width
    double length; // The rectangle's length

public:
    // Exception class for a negative width
    class NegativeWidth
    {
    private:
        double value;
    public:
        NegativeWidth(double val)
        { value = val; }

        double getValue() const
        { return value; }
    };

    // Exception class for a negative length
    class NegativeLength
    {
    private:
        double value;
    public:
        NegativeLength(double val)
        { value = val; }

        double getValue() const
        { return value; }
    };

    // Default constructor
    Rectangle()
    { width = 0.0; length = 0.0; }

    // Mutator functions, defined in Rectangle.cpp
    void setWidth(double);
    void setLength(double);

    // Accessor functions
    double getWidth() const
    { return width; }

    double getLength() const
    { return length; }

    double getArea() const
    { return width * length; };
#endif
```

### Rectangle.cpp (Version 3) 的内容

```cpp
// Implementation file for the Rectangle class.
#include "Rectangle.h"

******************************************************************
// setWidth sets the value of the member variable width. *
******************************************************************

void Rectangle::setWidth(double w)
{
    if (w >= 0)
        width = w;
    else
        throw NegativeWidth(w);
}

******************************************************************
// setLength sets the value of the member variable length. *
******************************************************************

void Rectangle::setLength(double len)
{
    if (len >= 0)
        length = len;
    else
        throw NegativeLength(len);
}
```

### 程序 16-5

```cpp
// This program demonstrates Rectangle class exceptions.
#include <iostream>
#include "Rectangle.h"
using namespace std;

int main()
{
    double width;
    double length;

    // Create a Rectangle object.
    Rectangle myRectangle;

    // Get the width and length.
    cout << "Enter the rectangle's width: ";
    cin >> width;
    cout << "Enter the rectangle's length: ";
    cin >> length;

    // Store these values in the Rectangle object.
    try
    {
        myRectangle.setWidth(width);
        myRectangle.setLength(length);
        cout << "The area of the rectangle is "
             << myRectangle.getArea() << endl;
    }
    catch (Rectangle::NegativeWidth e)
    {
        cout << "Error: " << e.getValue()
             << " is an invalid value for the"
             << " rectangle's width.\n";
    }
    catch (Rectangle::NegativeLength e)
    {
        cout << "Error: " << e.getValue()
             << " is an invalid value for the"
             << " rectangle's length.\n";
    }
    cout << "End of the program\n";
    return 0;
}
```

### 带示例输入的程序输出（示例输入以粗体显示）

```
Enter the rectangle's width: -1 [Enter]
Enter the rectangle's length: 10 [Enter]
Error: -1 is an invalid value for the rectangle's width.
End of the program.
(program output continues)
```

### 程序 16-5（续）

### 带不同示例输入的程序输出（示例输入以粗体显示）

```
Enter the rectangle's width: 5 [Enter]
Enter the rectangle's length: -1 [Enter]
Error: -1 is an invalid value for the rectangle's length.
End of the program.
```

## 展开堆栈

一旦抛出异常，程序就不能跳回抛出点。执行 throw 语句的函数将立即终止。如果该函数是由另一个函数调用的，并且异常未被捕获，那么调用函数也将终止。这个过程称为展开堆栈，它会继续整个嵌套函数调用链，从抛出点一直到 try 块。

如果异常是由类对象的成员函数抛出的，则会调用类的析构函数。如果 try 块中的语句或从 try 块分支创建的任何其他对象，它们的析构函数也将被调用。

## 重新抛出异常

try 块可以嵌套。例如，查看此代码段：

```
try
{
   doSomething();
}
catch (exception1)
{
   // code to handle exception 1
}
catch (exception2)
{
   // code to handle exception 2
}
```

在此 try 块中，调用了函数 doSomething。有两个 catch 块，一个处理 exception1，另一个处理 exception2。如果 doSomething 函数也有一个 try 块，那么它嵌套在所示的 try 块内部。

使用嵌套 try 块时，有时需要内部异常处理程序将异常传递给外部异常处理程序。有时，当抛出特定异常时，内部和外部 catch 块都必须执行操作。这些情况要求内部 catch 块重新抛出异常，以便外部 catch 有机会捕获它。

catch 块可以使用 throw 语句重新抛出异常。例如，假设上面 try 块中调用的 doSomething 函数调用了 doSomethingElse 函数，该函数可能会抛出 exception1 或 exception3。假设 doSomething 不想处理 exception1。相反，它想将其重新抛给外部块。以下代码段说明了如何执行此操作：
