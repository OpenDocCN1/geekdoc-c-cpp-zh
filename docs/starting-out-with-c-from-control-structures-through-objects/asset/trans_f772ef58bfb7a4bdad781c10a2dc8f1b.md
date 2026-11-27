
## 程序 16-2（续）

```cpp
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
catch (Rectangle::NegativeSize)
{
   cout << "Error: A negative value was entered.\n";
}
cout << "End of the program.\n";
return 0;
}
```

### 带有粗体示例输入的程序输出
请输入矩形的宽度： **10 [回车]**
请输入矩形的长度： **20 [回车]**
矩形的面积是 200
程序结束。

### 带有不同粗体示例输入的程序输出
请输入矩形的宽度： **5 [回车]**
请输入矩形的长度： **-5 [回车]**
错误：输入了负值。
程序结束。

第 28 行的 catch 语句在 try 块中的任何语句抛出 NegativeSize 异常时将其捕获。catch 语句括号内是 NegativeSize 类的名称。由于 NegativeSize 类在 Rectangle 类内部声明，我们必须使用作用域解析运算符来完全限定类名。

请注意，我们在 catch 语句中没有定义 NegativeSize 类的参数。在这种情况下，catch 语句只需指定它处理的异常类型即可。

## 多个异常

迄今为止我们学习过的程序只测试一种错误类型并只抛出一种异常类型。在许多情况下，程序需要测试几种不同的错误类型，并指示发生了哪一种。C++ 允许你抛出和捕获多个异常。唯一的要求是每种不同的异常必须是不同的类型。然后，你为 try 块中可能抛出的每种异常类型编写单独的 catch 块。

例如，假设我们希望扩展 Rectangle 类，以便在指定宽度为负值时抛出一种异常类型，在指定长度为负值时抛出另一种异常类型。首先，我们声明两个不同的异常类，例如：

```cpp
// Exception class for a negative width
class NegativeWidth
{
};

// Exception class for a negative length
class NegativeLength
{
};
```

当为宽度指定负值时，将抛出 NegativeWidth 的实例；当为长度指定负值时，将抛出 NegativeLength 的实例。修改后的 Rectangle 类代码如下所示。（这些文件存储在学生源代码文件夹 Chapter 16\Rectangle Version 2 中。）

### Rectangle.h（版本 2）的内容

```cpp
1  // Specification file for the Rectangle class
2  #ifndef RECTANGLE_H
3  #define RECTANGLE_H
4  
5  class Rectangle
6  {
7   private:
8    double width;   // The rectangle's width
9    double length;  // The rectangle's length
10  public:
11   // Exception class for a negative width
12   class NegativeWidth
13   {
14    };
15   // Exception class for a negative length
16   class NegativeLength
17   {
18   };
19   // Default constructor
20   Rectangle()
21   { width = 0.0; length = 0.0; }
22  
23   // Mutator functions, defined in Rectangle.cpp
24   void setWidth(double);
25   void setLength(double);
26  
27   // Accessor functions
28   double getWidth() const
29   { return width; }
30  
31   double getLength() const
32   { return length; }
33 
double getArea() const
   { return width * length; }
};
#endif
```

### Rectangle.cpp（版本 2）的内容

```cpp
// Implementation file for the Rectangle class.
#include "Rectangle.h"

//********************************************************************
// setWidth sets the value of the member variable width.            *
//********************************************************************
void Rectangle::setWidth(double w)
{
   if (w >= 0)
      width = w;
   else
      throw NegativeWidth();
}

//********************************************************************
// setLength sets the value of the member variable length.          *
//********************************************************************
void Rectangle::setLength(double len)
{
   if (len >= 0)
      length = len;
   else
      throw NegativeLength();
}
```

请注意，在 setWidth 函数的定义中（在 Rectangle.cpp 中），第 13 行抛出了 NegativeWidth 类的一个实例。在 setLength 函数的定义中，第 25 行抛出了 NegativeLength 类的一个实例。程序 16-3 演示了此类。（此文件存储在学生源代码文件夹 Chapter 16\Rectangle Version 2 中。）

## 程序 16-3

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
catch (Rectangle::NegativeWidth)
{
    cout << "Error: A negative value was given "
         << "for the rectangle's width.\n";
}
catch (Rectangle::NegativeLength)
{
    cout << "Error: A negative value was given "
         << "for the rectangle's length.\n";
}

cout << "End of the program.\n";
return 0;
}
```

### 带有粗体示例输入的程序输出
请输入矩形的宽度： 10[Enter]
请输入矩形的长度： 20[Enter]
矩形的面积是 200
程序结束。

### 带有不同粗体示例输入的程序输出
请输入矩形的宽度： -5[Enter]
请输入矩形的长度： 5[Enter]
错误：为矩形的宽度给出了负值。
程序结束。

### 带有不同粗体示例输入的程序输出
请输入矩形的宽度： 5[Enter]
请输入矩形的长度： -5[Enter]
错误：为矩形的长度给出了负值。
程序结束。

第 21 至 27 行的 try 块包含可以抛出两种不同类型异常的代码。第 23 行的语句可能抛出 NegativeWidth 异常，第 24 行的语句可能抛出 NegativeLength 异常。为处理每种类型的异常，有两个 catch 语句。第 28 行的语句捕获 NegativeWidth 异常，第 33 行的语句捕获 NegativeLength 异常。

当 try 块中的代码抛出异常时，C++ 会搜索 try/catch 结构，查找可以处理该异常的 catch 语句。如果结构中包含与异常兼容的 catch 语句，程序控制权将传递给 catch 块。

## 使用异常处理程序从错误中恢复

程序 16-3 演示了 try/catch 结构可以有多个 catch 语句以处理不同类型的异常。但是，该程序没有使用异常处理程序来从任何错误中恢复。当用户为宽度或长度输入负值时，该程序仍然会停止。程序 16-4 展示了有效异常处理的更好示例。它试图从异常中恢复并从用户处获取有效数据。（此文件存储在学生源代码文件夹 Chapter 16\Rectangle Version 2 中。）

```cpp
Program 16-4

// This program handles the Rectangle class exceptions.
#include <iostream>
#include "Rectangle.h"
using namespace std;

int main()
{
   double width;       // Rectangle's width
   double length;      // Rectangle's length
   bool tryAgain = true; // Flag to redo input
   // Create a Rectangle object.
   Rectangle myRectangle;
   // Get the Rectangle's width.
   cout << "Enter the rectangle's width: ";
   cin >> width;
   // Store the width in the myRectangle object.
   myRectangle.setWidth(width);
   while (tryAgain)
   {
      try
      {
         myRectangle.setWidth(width);
         // If no exception was thrown, then the
         // next statement will execute.
         tryAgain = false;
      }
   }
}
```

