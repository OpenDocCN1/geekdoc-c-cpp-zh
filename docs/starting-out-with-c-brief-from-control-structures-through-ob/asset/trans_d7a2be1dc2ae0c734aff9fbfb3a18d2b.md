

单词 #ifndef 代表“if not defined”（如果未定义）。它用于确定特定常量是否未通过 #define 指令定义。在编译 Rectangle.h 文件时，#ifndef 指令检查名为 RECTANGLE_H 的常量是否存在。如果该常量未定义，则在第 3 行立即定义它，并包含文件的其余部分。如果该常量已定义，则表示该文件已被包含。在这种情况下，#ifndef 和 #endif 指令之间的所有内容都将被跳过。如图 13-14 所示。

### 图 13-14

```cpp
#ifndef RECTANGLE_H
#define RECTANGLE_H
class Rectangle
{
   // Member declarations
   // appear here.
};
#endif
```

```cpp
#ifndef RECTANGLE_H
#define RECTANGLE_H
class Rectangle
{
   // Member declarations
   // appear here.
};
#endif
```

接下来，我们需要一个包含类成员函数定义的实现文件。Rectangle 类的实现文件是 Rectangle.cpp。（此文件存储在学生源代码文件夹 Chapter 13\Rectangle Version 1 中。）

### Rectangle.cpp 的内容（版本 1）

```cpp
// Implementation file for the Rectangle class.
#include "Rectangle.h"   // Needed for the Rectangle class
#include <iostream>      // Needed for cout
#include <cstdlib>       // Needed for the exit function
using namespace std;

//**************************************************
// setWidth sets the value of the member variable width. *
//**************************************************

void Rectangle::setWidth(double w)
{
 if (w >= 0)
 width = w;
 else
 {
 cout << "Invalid width\n";
 exit(EXIT_FAILURE);
 }
}
//**********************************************************************
// setLength sets the value of the member variable length. *
//**********************************************************************
void Rectangle::setLength(double len)
{
 if (len >= 0)
 length = len;
 else
 {
 cout << "Invalid length\n";
 exit(EXIT_FAILURE);
 }
}
//**********************************************************************
// getWidth returns the value in the member variable width. *
//**********************************************************************
double Rectangle::getWidth() const
{
 return width;
}
//**********************************************************************
// getLength returns the value in the member variable length. *
//**********************************************************************
double Rectangle::getLength() const
{
 return length;
}
//**********************************************************************
// getArea returns the product of width times length. *
//**********************************************************************
double Rectangle::getArea() const
{
 return width * length;
}
```

查看第 2 行，它包含以下 #include 指令：

```cpp
#include "Rectangle.h"
```

此指令包含 Rectangle.h 文件，该文件包含 Rectangle 类的声明。请注意，头文件的名称用双引号字符（“ ”）括起来，而不是尖括号（< >）。当包含 C++ 系统头文件（例如 iostream）时，将文件名用尖括号括起来。这表明该文件位于编译器的包含文件目录中。包含文件目录是存放所有标准 C++ 头文件的目录或文件夹。当包含你自己编写的头文件（例如类规范文件）时，将文件名用双引号括起来。这表明该文件位于当前项目目录中。

任何使用 Rectangle 类的文件都必须为 Rectangle.h 文件包含一个 #include 指令。我们需要在类规范文件中包含 Rectangle.h，因为该文件中的函数属于 Rectangle 类。在编译器可以处理名称中包含 Rectangle:: 的函数之前，必须先处理 Rectangle 类的声明。

现在我们已将 Rectangle 类存储在其自身的规范文件和实现文件中，可以了解如何在程序中使用它们。程序 13-4 显示了程序 13-1 的修改版本。此版本的程序不包含 Rectangle 类的声明，也不包含该类任何成员函数的定义。相反，它旨在与类规范文件和实现文件一起编译和链接。（此文件存储在学生源代码文件夹 Chapter 13\Rectangle Version 1 中。）

### 程序 13-4

```cpp
// This program uses the Rectangle class, which is declared in
// the Rectangle.h file. The member Rectangle class's member
// functions are defined in the Rectangle.cpp file. This program
// should be compiled with those files in a project.
#include <iostream>
#include "Rectangle.h" // Needed for Rectangle class
using namespace std;

int main()
{
   Rectangle box; // Define an instance of the Rectangle class
   double rectWidth; // Local variable for width
   double rectLength; // Local variable for length

   // Get the rectangle's width and length from the user.
   cout << "This program will calculate the area of a\n";
   cout << "rectangle. What is the width? ";
   cin >> rectWidth;
   cout << "What is the length? ";
   cin >> rectLength;

   // Store the width and length of the rectangle
   // in the box object.
   box.setWidth(rectWidth);
   box.setLength(rectLength);
   // Display the rectangle's data.
   cout << "Here is the rectangle's data:\n";
   cout << "Width: " << box.getWidth() << endl;
   cout << "Length: " << box.getLength() << endl;
   cout << "Area: " << box.getArea() << endl;
   return 0;
}
```

请注意，程序 13-4 在第 6 行有一个针对 Rectangle.h 文件的 #include 指令。这会导致 Rectangle 类的声明被包含在文件中。要从该文件创建可执行程序，必须执行以下步骤：

- 必须编译实现文件 Rectangle.cpp。Rectangle.cpp 不是完整的程序，因此无法仅从它单独创建可执行文件。相反，将 Rectangle.cpp 编译为目标文件，该文件包含 Rectangle 类的已编译代码。此文件通常命名为 Rectangle.obj。
- 必须编译主程序文件 Pr13-4.cpp。此文件也不是完整的程序，因为它不包含 Rectangle 类的任何实现代码。因此，将此文件编译为诸如 Pr13-4.obj 之类的目标文件。
- 将目标文件 Pr13-4.obj 和 Rectangle.obj 链接在一起以创建可执行文件，该文件将命名为类似 Pr13-4.exe 的名称。

此过程在图 13-15 中有所说明。

这些步骤的具体细节因每个 C++ 开发系统而异。幸运的是，大多数系统会为你自动执行所有这些步骤。例如，在 Microsoft Visual C++ 中，你创建一个项目，然后只需将所有文件添加到项目中。当你编译项目时，这些步骤会为你处理，并生成一个可执行文件。

> **注意：** 学生光盘中的附录 L 提供了在 Microsoft Visual C++ 2008 Express Edition 中创建多文件项目的逐步说明。

将类分为规范文件和实现文件提供了很大的灵活性。首先，如果你想将类提供给另一位程序员，则无需与该程序员共享所有源代码。你可以将规范文件和类实现的已编译目标文件提供给他或她。另一位程序员只需在自己的程序中插入必要的 #include 指令，编译它，并将其与你的类的目标文件链接即可。这可以防止可能不了解你代码所有细节的另一位程序员进行会引入错误的更改。

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_760_0.png)

当类的成员函数必须修改时，将类分为规范文件和实现文件也能让事情变得更容易。只需修改实现文件并将其重新编译为新的目标文件即可。使用该类的程序不需要完全重新编译，只需与新的目标文件链接即可。

## 13.6 内联成员函数

概念：当成员函数的函体写在类声明内部时，它被声明为内联。

当成员函数的函体较小时，通常将函数的定义（而不是其原型）放在类声明中更方便。例如，在 Rectangle 类中，成员函数 getWidth、getLength 和 getArea 各只有一条语句。Rectangle 类可以修改为下面的清单所示。（此文件存储在学生源代码文件夹 Chapter 13\Rectangle Version 2 中。）

### Rectangle.h 的内容（版本 2）

```cpp
// Specification file for the Rectangle class
// This version uses some inline member functions.
#ifndef RECTANGLE_H
#define RECTANGLE_H

class Rectangle
{
   private:
      double width;
      double length;
```

