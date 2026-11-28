

与类规格说明和实现文件一起编译和链接。程序 7-12 只需包含创建和使用 Rectangle 对象的客户端代码。

## 程序 7-12

```cpp
// This program uses the Rectangle class.
// The Rectangle class declaration is in file Rectangle.h.
// The Rectangle member function definitions are in Rectangle.cpp
// These files should all be combined into a project.

#include <iostream>
#include "Rectangle.h" // Contains Rectangle class declaration
using namespace std;

int main()
{
   Rectangle box; // Declare a Rectangle object
   double boxLength, boxWidth;

   // Get box length and width
   cout << "This program will calculate the area of a rectangle.\n";
   cout << "What is the length? ";
   cin >> boxLength;
   cout << "What is the width? ";
   cin >> boxWidth;

   // Call member functions to set box dimensions.
   // If the function call returns false, it means the
   // argument sent to it was invalid and not stored.
   if (box.setLength(boxLength)) // Store the length
      cout << "Invalid box length entered.\n"; // Store the width
   else if (box.setWidth(boxWidth))
      cout << "Invalid box width entered.\n"; // Both values were valid
   else
   {
      // Call member functions to get box information to display
      cout << "\nHere is the rectangle's data:\n";
      cout << "Length : " << box.getLength() << endl;
      cout << "Width : " << box.getWidth() << endl;
      cout << "Area : " << box.getArea() << endl;
   }
   return 0;
}
```

请注意，程序 7-12 的第 6 行包含 Rectangle.h 文件的 #include 指令。这样做是为了将 Rectangle 类的声明包含在文件中。

现在我们已经为该程序创建了三个文件，要创建可执行程序，必须执行以下步骤。

- 首先，应编译实现文件 Rectangle.cpp 以创建目标文件。该文件通常命名为 Rectangle.obj。
- 接下来，必须编译位于文件 pr7-12.cpp 中的主程序文件以创建目标文件。该文件通常命名为 pr7-12.obj。
- 最后，将目标文件 pr7-12.obj 和 Rectangle.obj 链接在一起以创建可执行文件，该文件通常命名为类似 pr7-12.exe 的文件。

表 7-1 总结了程序 7-12 的不同文件在典型 Windows 计算机上的组织和编译方式。

| Rectangle.h | 包含 Rectangle 类的声明。该文件由 Rectangle.cpp 和 pr7-12.cpp 包含。 |
|---|---|
| Rectangle.cpp | 包含 Rectangle 类成员函数的定义。编译该文件以创建目标文件，例如 Rectangle.obj。 |
| pr7-12.cpp | 包含使用该类的应用程序。在此示例中，应用程序仅包含 main 函数。编译该文件以创建目标文件，例如 pr7-12.obj。 |
| 链接 .obj 文件 | 通过编译 Rectangle.cpp 和 pr7-12.cpp 创建的两个目标代码文件被链接以生成可执行文件 pr7-12.exe |

图 7-5 进一步说明了此过程。

![](img/9245f44394d422ccff065269d9e9978e_477_0.png)

这些步骤的具体细节因每个 C++ 开发系统而异。幸运的是，大多数系统会为你自动执行所有这些步骤。例如，在 Microsoft Visual C++ 中，你创建一个项目，然后只需将所有文件添加到项目中。当你编译项目时，这些步骤会自动为你完成，并生成可执行文件。创建可执行文件后，你可以运行程序。当为 boxLength 和 boxWidth 输入有效值时，输出应与程序 7-3 所示的输出相同。

> 注意：附录 G，多源文件程序，提供了有关创建多文件项目的其他信息。

## 使用多个文件的优势

将客户端程序与其使用的类的细节分开被视为良好的编程实践。类是抽象数据类型的一个示例，正如你在本章前面所学到的，编写使用该类的应用程序的程序员只需要知道类的功能、它可以持有什么类型的数据、它提供哪些函数以及如何调用它们。程序员以及任何使用该类的程序都不需要知道类的实现的任何内容。此外，通常许多不同的程序会使用某个特定的类。如果定义类成员函数的实现代码位于其自己的单独文件中，则该代码不必出现在所有这些程序中。它们各自只需 #include 包含定义的文件即可。

将类分为规格说明文件和实现文件也被视为良好的编程实践。如果你想将你的类提供给其他程序员，你不必共享所有源代码。你可以只提供规格说明文件的副本和类实现的编译目标文件。其他程序员只需将必要的 #include 指令插入到他们的程序中，编译它们，并将它们与你的类目标文件链接。这可以防止那些可能不理解你代码所有细节的其他程序员进行会引入错误的更改。

当需要修改类成员函数时，将类分为规格说明文件和实现文件也能让事情变得更容易。只需修改实现文件并重新编译它以创建新的目标文件即可。使用该类的程序不需要重新编译。它们只需与新的目标文件链接即可。

## 在类对象中执行输入/输出

你可能已经注意到，在程序 7-12 中，我们避免在 Rectangle 类内部执行任何 I/O。一般来说，让类成员函数避免使用 cin 和 cout 被视为良好的设计。这样，任何编写使用该类的程序的人都不会被锁定在类执行输入或输出的特定方式上。除非类是专门为执行 I/O 而设计的，否则最好将用户输入和输出等操作留给设计应用程序的人。作为一般规则，类应提供用于检索数据值而不在屏幕上显示它们的成员函数。同样，它们应提供将数据存储到私有成员变量中而不使用 cin 的成员函数。程序 7-12 遵循这两种做法。

![](img/9245f44394d422ccff065269d9e9978e_478_0.png)

> 注意：有些情况下，类执行 I/O 是合适的。例如，一个类可能被设计为在屏幕上显示菜单并获取用户的选择。另一个示例是专门用于处理程序文件 I/O 的类。但是，持有和操作数据的类不应与任何特定的 I/O 例程绑定。这使它们更加通用。

![](img/9245f44394d422ccff065269d9e9978e_478_1.png)

## 检查点

- 7.24 假设程序中存在以下类组件：
  - BasePay 类声明
  - BasePay 成员函数定义
  - Overtime 类声明
  - Overtime 成员函数定义
  你会将上述每个组件存储在哪些文件中？
- 7.25 使用 BasePay 和 Overtime 类的客户端程序应包含哪些头文件？

## 7.12 结构体

**概念：** C++ 允许将一组变量组合成一个称为结构体的单元。

结构体是一种程序员定义的数据类型，可以容纳多种不同的数据值。在过去，在面向对象编程普及之前，程序员通常使用这些结构体将逻辑上相关的数据分组到一个单元中。一旦声明了结构体类型并标识了其数据成员，就可以创建此类型的多个变量，就像可以为同一个类创建多个对象一样。

虽然今天结构体使用得较少，但了解它们是什么以及如何使用它们很重要。你不仅可能在旧程序中遇到它们，而且实际上有些情况下类无法工作而必须使用结构体。你将在本章后面看到一个示例。

声明结构体的方式与声明类的方式类似，有以下区别：

- 使用关键字 struct 而不是关键字 class。
- 尽管结构体可以包含成员函数，但很少这样做。因此，通常结构体声明只声明成员变量。
- 结构体声明通常不包含访问说明符 public 或 private。
- 与默认为私有的类成员不同，结构体成员默认为公有。程序员通常希望它们保持公有，并直接使用默认值。

下面是一个结构体声明示例，该结构体将五个保存员工工资数据的变量捆绑在一起。这个特定结构体的名称是 PayRoll。请注意，它以大写字母开头。惯例是结构体名称（就像类名称一样）以大写字母开头。还要注意，与类声明一样，声明的右花括号后面必须有一个分号。

```
struct PayRoll
{
   int    empNumber;
   string name;
   double hours,
          payRate,
          grossPay;
};
```

就像类声明在创建类的对象之前不会被实例化一样，结构体声明也不会创建结构体的任何实例。我们示例中的结构体声明只是告诉编译器 PayRoll 结构体长什么样。它本质上创建了一个名为 payroll 的新数据类型。

定义 PayRoll 结构体变量的方式与定义任何变量相同，先列出数据类型，然后是变量名。以下定义创建三个 PayRoll 结构体变量。

```
PayRoll deptHead, foreman, associate;
```

