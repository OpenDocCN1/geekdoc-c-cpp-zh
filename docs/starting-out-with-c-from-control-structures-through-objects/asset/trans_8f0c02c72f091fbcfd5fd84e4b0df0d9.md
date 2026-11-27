

B) 假设从 Checkpoint 类派生的 Quiz 类声明为
class Quiz : protected Checkpoint
请指出 Checkpoint 类的每个成员是私有、受保护、公有还是不可访问：
- a
- b
- c
- setA
- setB
- setC

C) 假设从 Checkpoint 类派生的 Quiz 类声明为
class Quiz : public Checkpoint
请指出 Checkpoint 类的每个成员是私有、受保护、公有还是不可访问：
- a
- b
- c
- setA
- setB
- setC

D) 假设从 Checkpoint 类派生的 Quiz 类声明为
class Quiz : Checkpoint
Quiz 类是私有、公有还是受保护基类？

## 15.3 基类和派生类中的构造函数和析构函数

概念：基类的构造函数在派生类的构造函数之前被调用。析构函数按逆序调用，派生类的析构函数首先被调用。

在继承中，基类构造函数在派生类构造函数之前被调用。析构函数按逆序调用。程序 15-4 展示了一组简单的演示类，每个类都有一个默认构造函数和一个析构函数。DerivedClass 类从 BaseClass 类派生。构造函数和析构函数会显示消息，以演示每个函数何时被调用。

### 程序 15-4

```
// This program demonstrates the order in which base and
// derived class constructors and destructors are called.

#include <iostream>
using namespace std;

//********************************************
// BaseClass declaration *
//********************************************

class BaseClass
{
public:
   BaseClass() // Constructor
   { cout << "This is the BaseClass constructor.\n"; }
   ~BaseClass() // Destructor
   { cout << "This is the BaseClass destructor.\n"; }
};

//**************************************************************
// DerivedClass declaration *
//**************************************************************

class DerivedClass : public BaseClass
{
public:
   DerivedClass() // Constructor
   { cout << "This is the DerivedClass constructor.\n"; }
   ~DerivedClass() // Destructor
   { cout << "This is the DerivedClass destructor.\n"; }
};

//**************************************************************
// main function *
//**************************************************************

int main()
{
   cout << "We will now define a DerivedClass object.\n";
   DerivedClass object;
   cout << "The program is now going to end.\n";
   return 0;
}
```

> **程序输出**
> 我们将定义一个 DerivedClass 对象。
> 这是 BaseClass 构造函数。
> 这是 DerivedClass 构造函数。
> 程序即将结束。
> 这是 DerivedClass 析构函数。
> 这是 BaseClass 析构函数。

### 向基类构造函数传递参数

在程序 15-4 中，基类和派生类都有默认构造函数，它们会被自动调用。但是，如果基类的构造函数需要参数怎么办？如果基类中有多个构造函数怎么办？解决这些问题的方法是让派生类构造函数向基类构造函数传递参数。例如，请考虑以下类：

### Rectangle.h 的内容

```
#ifndef RECTANGLE_H
#define RECTANGLE_H

class Rectangle
{
private:
  double width;
  double length;
public:
// Default constructor
Rectangle()
{ width = 0.0;
  length = 0.0; }

// Constructor #2
Rectangle( double w, double len)
{ width = w;
  length = len; }

double getWidth() const
{ return width; }

double getLength() const
{ return length; }

double getArea() const
{ return width * length; }
};
#endif
```

这个类旨在保存关于矩形的数据。它指定了两个构造函数。第 11 至 13 行的默认构造函数仅将 width 和 length 成员变量初始化为 0.0。第 16 至 18 行的第二个构造函数接受两个参数，并将它们分配给 width 和 length 成员变量。现在让我们看看从 Rectangle 类派生的一个类：

### Cube.h 的内容

```
#ifndef CUBE_H
#define CUBE_H
#include "Rectangle.h"

class Cube : public Rectangle
{
protected:
  double height;
  double volume;
public:
// Default constructor
Cube() : Rectangle()
{ height = 0.0; volume = 0.0; }

// Constructor #2
Cube(double w, double len, double h) : Rectangle(w, len)
{
    height = h;
    volume = getArea() * h;
}
double getHeight() const
{
    return height;
}
double getVolume() const
{
    return volume;
}
#endif
```

Cube 类旨在保存关于立方体的数据，立方体不仅有长和宽，还有高和体积。请看第 12 行，它是 Cube 类默认构造函数的第一行：

```
Cube() : Rectangle()
```

请注意构造函数头部中添加的表示法。在派生类构造函数的括号后放置一个冒号，后跟对基类构造函数的函数调用。在此情况下，正在调用基类的默认构造函数。当此 Cube 类构造函数执行时，它将首先调用 Rectangle 类的默认构造函数。如下图所示：

![](img/cb50af9c16179642c9b2f83307a76847_914_0.png)

此类构造函数声明的一般格式为

```
ClassName::ClassName(ParameterList) : BaseClassName(ArgumentList)
```

您也可以向基类构造函数传递参数，如 Cube 类的第二个构造函数所示。请看第 16 行：

```
Cube(double w, double len, double h) : Rectangle(w, len)
```

此 Cube 类构造函数有三个参数：w、len 和 h。请注意，w 和 len 参数作为参数传递给了 Rectangle 类的构造函数。这会导致调用 Rectangle 类的第二个构造函数。

您只需在构造函数的定义中编写此表示法，而不是在原型中。在此示例中，派生类构造函数是内联编写的（在类声明内部），因此包含对基类构造函数调用的表示法出现在那里。如果构造函数在类外部定义，则该表示法将出现在函数头中。例如，Cube 类可以如下所示。

```
class Cube : public Rectangle
{
protected:
    double height;
    double volume;
public:
    // Default constructor
    Cube() : Rectangle()
    { height = 0.0; volume = 0.0; }

    // Constructor #2
    Cube(double, double, double);

    double getHeight() const
    { return height; }

    double getVolume() const
    { return volume; }
};

// Cube class constructor #2
Cube::Cube(double w, double len, double h) : Rectangle(w, len)
{
    height = h;
    volume = getArea() * h;
}
```

基类构造函数始终在派生类构造函数之前执行。当 Rectangle 构造函数完成后，Cube 构造函数随即执行。

任何作用域内的字面量或变量都可用作派生类构造函数的参数。通常，传递给派生类构造函数的一个或多个参数会反过来传递给基类构造函数。可用作基类构造函数参数的值包括

- 派生类构造函数参数
- 字面量
- 派生类构造函数定义所在文件可访问的全局变量
- 涉及上述任意项的表达式

程序 15-5 展示了 Rectangle 和 Cube 类的使用。

### 程序 15-5

```
// This program demonstrates passing arguments to a base
// class constructor.
#include <iostream>
#include "Cube.h"
using namespace std;

int main()
{
   double cubeWidth; // To hold the cube's width
   double cubeLength; // To hold the cube's length
   double cubeHeight; // To hold the cube's height

   // Get the width, length, and height of
   // the cube from the user.
   cout << "Enter the dimensions of a cube:\n";
   cout << "Width: ";
   cin >> cubeWidth;
   cout << "Length: ";
   cin >> cubeLength;
   cout << "Height: ";
   cin >> cubeHeight;

   // Define a Cube object and use the dimensions
   // entered by the user.
   Cube myCube(cubeWidth, cubeLength, cubeHeight);

   // Display the Cube object's properties.
   cout << "Here are the cube's properties:\n";
   cout << "Width: " << myCube.getWidth() << endl;
   cout << "Length: " << myCube.getLength() << endl;
   cout << "Height: " << myCube.getHeight() << endl;
   cout << "Base area: " << myCube.getArea() << endl;
   cout << "Volume: " << myCube.getVolume() << endl;

   return 0;
}
```

**带有以粗体显示的示例输入的程序输出**
输入立方体的尺寸：
宽度：**10 [Enter]**
长度：**15 [Enter]**
高度：**12 [Enter]**
以下是立方体的属性：
宽度：10
长度：15
高度：12
底面积：150
体积：1800

> **注意：** 如果基类没有默认构造函数，则派生类必须有一个构造函数来调用基类的一个构造函数。

