

17 /********************************************************************
18 //* setWidth sets the value of the member variable width. *
19 //********************************************************************
20
21 void Rectangle::setWidth(double w)
22 {
23 if (w >= 0)
24 width = w;
25 else
26 {
27 cout << "Invalid width\n";
28 exit(EXIT_FAILURE);
29 }
30 }
31
32 /********************************************************************
33 //* setLength sets the value of the member variable length. *
34 //********************************************************************
35
36 void Rectangle::setLength(double len)
37 {
38 if (len >= 0)
39 length = len;
40 else
41 {
42 cout << "Invalid length\n";
43 exit(EXIT_FAILURE);
44 }
45 }

程序 13-6 演示了这个类的新版本。它创建一个 Rectangle 对象，然后显示由 getWidth、getLength 和 getArea 成员函数返回的值。（此文件也存储在学生源代码文件夹 Chapter 13\Rectangle Version 3 中。）

### 程序 13-6

```
1 // This program uses the Rectangle class's constructor.
2 #include <iostream>
3 #include "Rectangle.h" // Needed for Rectangle class
4 using namespace std;
5
6 int main()
7 {
8 Rectangle box; // Define an instance of the Rectangle class
9
10 // Display the rectangle's data.
11 cout << "Here is the rectangle's data:\n";
12 cout << "Width: " << box.getWidth() << endl;
13 cout << "Length: " << box.getLength() << endl;
14 cout << "Area: " << box.getArea() << endl;
15 return 0;
16 }
```

程序输出
以下是矩形的数据：
宽度: 0
长度: 0
面积: 0

## 默认构造函数

本节中我们所看到的所有示例都演示了默认构造函数。默认构造函数是不接受任何参数的构造函数。与常规函数一样，构造函数可以接受参数、具有默认参数、被声明为内联，并且可以被重载。随着章节的深入，我们将看到这些示例。

如果我们编写一个完全没有构造函数的类，当类被编译时，C++ 会自动编写一个什么都不做的默认构造函数。例如，Rectangle 类的第一个版本没有构造函数；因此，当类被编译时，C++ 生成了以下构造函数：

```
Rectangle::Rectangle()
{ }
```

## 默认构造函数和动态分配的对象

前面我们讨论过类对象如何在内存中动态分配。例如，假设程序中定义了以下指针：

```
Rectangle *rectPtr;
```

这条语句将 rectPtr 定义为 Rectangle 指针。它可以保存任何 Rectangle 对象的地址。但由于这条语句并未实际创建 Rectangle 对象，因此构造函数不会执行。假设我们在一条动态分配 Rectangle 对象的语句中使用该指针，如下面的代码所示。

```
rectPtr = new Rectangle;
```

这条语句创建一个 Rectangle 对象。当 Rectangle 对象由 new 运算符创建时，其默认构造函数会自动执行。

## 13.8 向构造函数传递参数

> 概念：构造函数可以有参数，并且在创建对象时可以接受参数。

构造函数可以像其他函数一样接受参数。当类有一个接受参数的构造函数时，你可以在创建对象时向构造函数传递初始化值。例如，以下代码展示了 Rectangle 类的又一个版本。这个版本有一个接受矩形宽度和长度参数的构造函数。（这些文件存储在学生源代码文件夹 Chapter 13\Rectangle Version 4 中。）

### Rectangle.h (版本 4) 的内容

```
1 // Specification file for the Rectangle class
2 // This version has a constructor.
3 #ifndef RECTANGLE_H
4 #define RECTANGLE_H
5
6 class Rectangle
7 {
8 private:
9 double width;
10 double length;
11 public:
12 Rectangle(double, double); // Constructor
13 void setWidth(double);
14 void setLength(double);
15
16 double getWidth() const
17 { return width; }
18
19 double getLength() const
20 { return length; }
21
22 double getArea() const
23 { return width * length; }
24 };
25 #endif
```

### Rectangle.cpp (版本 4) 的内容

```
1 // Implementation file for the Rectangle class.
2 // This version has a constructor that accepts arguments.
3 #include "Rectangle.h" // Needed for the Rectangle class
4 #include <iostream> // Needed for cout
5 #include <cstdlib> // Needed for the exit function
6 using namespace std;
7
8 /***********************************************************
9 // The constructor accepts arguments for width and length. *
10 /***********************************************************
11
12 Rectangle::Rectangle(double w, double len)
13 {
14 width = w;
15 length = len;
16 }
17
18 /***********************************************************
19 // setWidth sets the value of the member variable width. *
20 /***********************************************************
21
22 void Rectangle::setWidth(double w)
23 {
24 if (w >= 0)
25 width = w;
26	else
27	{
28		cout << "Invalid width\n";
29		exit(EXIT_FAILURE);
30	}
31	}
32
33	//**************
34	// setLength sets the value of the member variable length. *
35	//**************
36
37	void Rectangle::setLength(double len)
38	{
39		if (len >= 0)
40			length = len;
41		else
42		{
43			cout << "Invalid length\n";
44			exit(EXIT_FAILURE);
45		}
46	}
```

Rectangle.cpp 中第 12 至 16 行出现的构造函数接受两个参数，这些参数被传递给 w 和 len 参数。这些参数被赋值给 width 和 length 成员变量。由于构造函数在创建 Rectangle 对象时会自动调用，因此参数作为对象定义的一部分被传递给构造函数。以下是一个示例：

```
Rectangle box(10.0, 12.0);
```

这条语句将 box 定义为 Rectangle 类的一个实例。构造函数被调用，将值 10.0 传递给 w 参数，将 12.0 传递给 len 参数。结果，对象的 width 成员变量将被赋值为 10.0，length 成员变量将被赋值为 12.0。如图 13-16 所示。

### 图 13-16

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_769_0.png)

程序 13-7 演示了该类。（此文件也存储在学生源代码文件夹 Chapter 13\Rectangle Version 4 中。）

### 程序 13-7

```
// This program calls the Rectangle class constructor.
#include <iostream>
#include <iomanip>
#include "Rectangle.h"
using namespace std;

int main()
{
   double houseWidth,   // To hold the room width
          houseLength;  // To hold the room length

   // Get the width of the house.
   cout << "In feet, how wide is your house? ";
   cin >> houseWidth;

   // Get the length of the house.
   cout << "In feet, how long is your house? ";
   cin >> houseLength;

   // Create a Rectangle object.
   Rectangle house(houseWidth, houseLength);

   // Display the house's width, length, and area.
   cout << setprecision(2) << fixed;
   cout << "The house is " << house.getWidth()
        << " feet wide.\n";
   cout << "The house is " << house.getLength()
        << " feet long.\n";
   cout << "The house is " << house.getArea()
        << " square feet in area.\n";
   return 0;
}
```

**带有示例输入的程序输出（示例输入以粗体显示）**
以英尺为单位，你的房子有多宽？30 [Enter]
以英尺为单位，你的房子有多长？60 [Enter]
房子宽 30.00 英尺。
房子长 60.00 英尺。
房子面积为 1800.00 平方英尺。

第 21 行的语句创建一个 Rectangle 对象，将 houseWidth 和 houseLength 中的值作为参数传递。

以下代码展示了另一个示例：Sale 类。这个类可能用于发生销售交易的零售环境中。Sale 类的一个对象表示一项商品的销售。（此文件存储在学生源代码文件夹 chapter 13\Sale Version 1 中。）

