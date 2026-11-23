

## C++11 显式默认和删除的赋值运算符

你可以按如下方式显式默认或删除编译器生成的赋值运算符：

```
SpreadsheetCell& operator=(const SpreadsheetCell& rhs) = default;
```

或

```
SpreadsheetCell& operator=(const SpreadsheetCell& rhs) = delete;
```

## 区分复制与赋值

有时很难判断对象是使用拷贝构造函数初始化，还是使用赋值运算符进行赋值。本质上，看起来像声明的内容将使用拷贝构造函数，而看起来像赋值语句的内容将由赋值运算符处理。请考虑以下代码：

```
SpreadsheetCell myCell(5);
SpreadsheetCell anotherCell(myCell);
```

anotherCell 使用拷贝构造函数构造。

```
SpreadsheetCell aThirdCell = myCell;
```

aThirdCell 也使用拷贝构造函数构造，因为这是一个声明。这一行不会调用 operator=！这种语法只是写 SpreadsheetCell aThirdCell(myCell); 的另一种方式。但是：

```
anotherCell = myCell; // Calls operator= for anotherCell.
```

这里 anotherCell 已经被构造，因此编译器会调用 operator=。

## 作为返回值的对象

当你从函数或方法中返回对象时，有时很难确切地看出发生了什么复制和赋值。回顾一下，getString() 的代码如下：

```
string SpreadsheetCell::getString() const
{
    return mString;
}
```

现在请考虑以下代码：

```
SpreadsheetCell myCell2(5);
string s1;
s1 = myCell2.getString();
```

当 getString() 返回 mString 时，编译器实际上会通过调用字符串拷贝构造函数创建一个无名的临时字符串对象。当你将此结果赋值给 s1 时，会以临时字符串作为参数为 s1 调用赋值运算符。然后，临时字符串对象被销毁。因此，这一行代码调用了拷贝构造函数和赋值运算符（针对两个不同的对象）。

如果你还不够困惑，请考虑这段代码：

```
SpreadsheetCell myCell13(5);
string s2 = myCell13.getString();
```

在这种情况下，getString() 在返回 mString 时仍然会创建一个无名的临时字符串对象。但现在 s2 调用的是它的拷贝构造函数，而不是赋值运算符。

借助 C++11 的移动语义，编译器可以使用移动构造函数而不是拷贝构造函数，从 getString() 返回 mString。这要高效得多。移动语义在第 9 章中讨论。

如果你忘记了这些事情发生的顺序，或者调用了哪个构造函数或运算符，你可以通过在代码中临时添加有用的输出，或者使用调试器逐步执行，轻松地弄清楚。

## 拷贝构造函数与对象成员

你还应该注意构造函数中赋值与拷贝构造函数调用之间的区别。如果一个对象包含其他对象，编译器生成的拷贝构造函数会递归地调用每个包含对象的拷贝构造函数。当你编写自己的拷贝构造函数时，可以通过使用构造函数初始化列表（如前所示）提供相同的语义。如果你从构造函数初始化列表中省略了一个数据成员，编译器会在执行构造函数体中的代码之前对其执行默认初始化（对于对象，则是调用 0 参数构造函数）。因此，当构造函数体执行时，所有对象数据成员都已经被初始化。

例如，你可以这样编写拷贝构造函数：

```
SpreadsheetCell::SpreadsheetCell(const SpreadsheetCell& src)
: mSpreadsheetCell(src)
{
    mValue = src.mValue;
}
```

但是，当你在拷贝构造函数体中为数据成员赋值时，你使用的是它们的赋值运算符，而不是拷贝构造函数，因为如前所述，它们已经被初始化了。

在这个示例中，mString 使用拷贝构造函数初始化，而 mValue 使用赋值运算符赋值。

## 总结

本章介绍了 C++ 面向对象编程设施的基本方面：类和对象。它首先回顾了编写类和使用对象的基本语法，包括访问控制。然后，它介绍了对象生命周期：对象何时被构造、析构和赋值，以及这些操作会调用哪些方法。本章详细介绍了构造函数语法，包括构造函数初始化列表和初始化列表构造函数，并介绍了拷贝赋值运算符的概念。它还明确指出编译器会为你编写哪些构造函数，以及在什么情况下编写，并解释了默认构造函数不接受任何参数。

对你们中的一些人来说，本章大多是复习。对其他人来说，希望它能让你打开 C++ 面向对象编程世界的大门。无论如何，既然你现在已经精通对象和类，请阅读第 7 章，了解更多关于它们的技巧和微妙之处。

## 掌握类与对象

## 本章内容

- 如何在对象中使用动态内存分配
- 你可以拥有的不同种类的数据成员（static、const、引用）
- 你可以实现的不同种类的方法（static、const、inline）
- 方法重载的细节
- 如何使用默认参数
- 如何使用嵌套类
- 如何将类设为其他类的友元
- 什么是运算符重载
- 如何编写独立的接口类和实现类。

第 6 章开始讨论类和对象。现在是时候掌握它们的微妙之处，以便你能充分发挥它们的潜力。通过阅读本章，你将学习如何操作和利用 C++ 语言中一些最复杂的方面，以编写安全、高效且有用的类。

本章中的许多概念在高级 C++ 编程中都会出现，尤其是在标准模板库中。

## 对象中的动态内存分配

有时你在程序实际运行之前不知道需要多少内存。正如你所知，解决方案是在程序执行期间动态分配所需的空间。类也不例外。有时你在编写类时不知道对象需要多少内存。在这种情况下，对象应该动态分配内存。

对象中动态分配的内存带来了几个挑战，包括释放内存、处理对象复制和处理对象赋值。

## Spreadsheet 类

第 6 章介绍了 SpreadsheetCell 类。本章将继续编写 Spreadsheet 类。与 SpreadsheetCell 类一样，Spreadsheet 类将在本章中不断演进。因此，这些尝试并不总是说明编写类的每个方面的最佳方法。首先，Spreadsheet 只是一个 SpreadsheetCell 的二维数组，带有在 Spreadsheet 中特定位置设置和获取单元格的方法。虽然大多数电子表格应用程序在一个方向使用字母，在另一个方向使用数字来引用单元格，但这个 Spreadsheet 在两个方向都使用数字。下面是一个简单 Spreadsheet 类的类定义的第一次尝试：

```cpp
#include "SpreadsheetCell.h"

class Spreadsheet
{
public:
    Spreadsheet(int inWidth, int inHeight);
    void setCellAt(int x, int y, const SpreadsheetCell& cell);
    SpreadsheetCell& getCellAt(int x, int y);

protected:
    bool inRange(int val, int upper);
    int mWidth, mHeight;
    SpreadsheetCell** mCells;
};
```

Code snippet from Spreadsheet.h

> Spreadsheet 类对 mCells 数组使用普通指针。在本章中一直这样做是为了展示后果并解释你应该如何在类中处理动态内存。在生产代码中，你应该使用标准 C++ 容器之一，例如 std::vector（在第 11 章中简要介绍，在第 12 章中详细讨论）。

请注意，Spreadsheet 类不包含标准的 SpreadsheetCell 二维数组。相反，它包含一个 SpreadsheetCell**。原因是每个 Spreadsheet 对象可能具有不同的尺寸，因此类的构造函数必须根据客户端指定的高度和宽度动态分配二维数组。为了动态分配二维数组，你需要编写以下代码：

```cpp
#include "Spreadsheet.h"

Spreadsheet::Spreadsheet(int inWidth, int inHeight) :
    mWidth(inWidth), mHeight(inHeight)
{
    mCells = new SpreadsheetCell* [mWidth];
```

