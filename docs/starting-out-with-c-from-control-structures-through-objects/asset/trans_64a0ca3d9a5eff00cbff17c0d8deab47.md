

## 13.4 为什么需要私有成员？

概念：在面向对象编程中，对象应通过将重要数据设为私有，并提供公共接口来访问这些数据，从而保护其重要数据。

你可能会质疑将 Rectangle 类中的成员变量设为私有的理由。你也可能会质疑，为什么要为设置变量和获取其内容这样简单的任务定义成员函数。毕竟，如果成员变量被声明为公有，就不需要成员函数了。

如前所述，类通常包含仅供内部使用的变量和函数。它们不打算被类外部的语句访问。这样可以保护关键数据，防止其被意外修改，或以可能对对象状态产生不利影响的方式使用。当成员变量被声明为私有时，应用程序向该变量存储值的唯一方式是通过公共成员函数。同样，应用程序检索私有成员变量内容的唯一方式也是通过公共成员函数。本质上，公共成员成为对象的接口。它们是任何使用该对象的应用程序可以访问的唯一成员。

在 Rectangle 类中，width 和 length 成员变量保存关键数据。因此它们被声明为私有，并通过公共成员函数构建了一个接口。如果程序创建一个 Rectangle 对象，程序必须使用 setWidth 和 setLength 成员函数来访问对象的成员。要访问对象的 length 成员，程序必须使用 setLength 和 getLength 成员函数。此理念在图 13-13 中得到说明。

### 图 13-13

![](img/cb50af9c16179642c9b2f83307a76847_755_0.png)

公共成员函数可以编写为过滤掉无效数据。例如，请看以下 setWidth 成员函数的版本。

```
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
```

请注意，此版本的函数不仅仅是将参数值赋给 width 变量。它首先测试参数，确保其为 0 或更大。如果向函数传递了负数，则会显示错误消息，然后调用标准库函数 exit 来中止程序。setLength 函数可以以类似的方式编写：

```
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
```

这里要说明的观点是，修改器函数可以做的远不止将值存储在属性中。它们还可以验证这些值，以确保只有可接受的数据被存储在对象的属性中。但是，请记住，像我们在这些示例中那样调用 exit 函数，并不是处理无效数据的最佳方式。实际上，你不会仅仅因为向修改器函数传递了无效数据就设计一个类来中止整个程序。在第 15 章中，我们将讨论异常，它为类处理错误提供了一种更好的方法。然而，在讨论异常之前，我们将通过仅使用基本的数据验证技术来保持代码简单。

## 13.5 软件工程聚焦：将类规格与实现分离

概念：通常，类声明存储在各自的头文件中。成员函数定义存储在各自的 .cpp 文件中。

在我们迄今为止查看的程序中，类声明、成员函数定义和应用程序都存储在一个文件中。设计 C++ 程序更常规的方法是将类声明和成员函数定义存储在单独的文件中。通常，程序组件按以下方式存储：

- 类声明存储在各自的头文件中。包含类声明的头文件称为类规格文件。类规格文件的名称通常与类名相同，带有 .h 扩展名。例如，Rectangle 类将在文件 Rectangle.h 中声明。
- 类的成员函数定义存储在一个名为类实现文件的单独 .cpp 文件中。该文件通常与类名相同，带有 .cpp 扩展名。例如，Rectangle 类的成员函数将在文件 Rectangle.cpp 中定义。
- 任何使用该类的程序都应 #include 该类的头文件。包含成员函数定义的类的 .cpp 文件应与主程序一起编译和链接。此过程可以通过项目或 make 实用程序自动化。Visual Studio 等集成开发环境也提供创建多文件项目的方法。

让我们看看如何使用这种设计方法重写程序 13-1。首先，Rectangle 类声明将存储在以下 Rectangle.h 文件中。（此文件存储在学生源代码文件夹 Chapter 13\\Rectangle Version 1 中。）

### Rectangle.h 的内容（版本 1）

```
1 // Specification file for the Rectangle class.
2
3 #ifndef RECTANGLE_H
4 #define RECTANGLE_H
5
6 // Rectangle class declaration.
7
8 class Rectangle
9 {
10    private:
11       double width;
12       double length;
13    public:
14       void setWidth(double);
15       void setLength(double);
16       double getWidth() const;
17       double getLength() const;
18       double getArea() const;
19 };
20
21 #endif
```

这是 Rectangle 类的规格文件。它仅包含 Rectangle 类的声明。它不包含任何成员函数定义。当我们编写其他使用 Rectangle 类的程序时，可以使用 #include 指令包含此文件。这样，我们就不必在每个使用 Rectangle 类的程序中编写类声明。

此文件还引入了两个新的预处理器指令：#ifndef 和 #endif。第 2 行中出现的 #ifndef 指令称为包含保护。它防止头文件意外被包含多次。当主程序文件对头文件有 #include 指令时，该头文件可能对第二个头文件有 #include 指令。如果主程序文件也对第二个头文件有 #include 指令，则预处理器会包含第二个头文件两次。除非在第二个头文件中编写了包含保护，否则会发生错误，因为编译器会处理第二个头文件中的声明两次。让我们看看包含保护是如何工作的。

单词 #ifndef 代表“如果未定义”。它用于确定特定常量是否未通过 #define 指令定义。在编译 Rectangle.h 文件时，#ifndef 指令检查名为 RECTANGLE_H 的常量是否存在。如果该常量未定义，则会在第 3 行立即定义它，并包含文件的其余部分。如果该常量已定义，则表示该文件已被包含。在这种情况下，#ifndef 和 #endif 指令之间的所有内容都将被跳过。这在图 13-14 中得到说明。

### 图 13-14

![](img/cb50af9c16179642c9b2f83307a76847_758_0.png)

接下来，我们需要一个包含类成员函数定义的实现文件。Rectangle 类的实现文件是 Rectangle.cpp。（此文件存储在学生源代码文件夹 Chapter 13\Rectangle Version 1 中。）

### Rectangle.cpp 的内容（版本 1）

```
1 // Implementation file for the Rectangle class.
2 #include "Rectangle.h" // Needed for the Rectangle class
3 #include <iostream> // Needed for cout
4 #include <cstdlib> // Needed for the exit function
5 using namespace std;
6
7 //***************************************************************
8 // setWidth sets the value of the member variable width. *
9 //***************************************************************
10

