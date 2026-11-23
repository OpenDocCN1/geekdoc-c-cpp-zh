

## 摘要

本章介绍了 C++ 面向对象编程设施的基本方面：类和对象。首先回顾了编写类和使用对象的基本语法，包括访问控制。然后，介绍了对象生命周期：对象何时被构造、析构和赋值，以及这些操作调用哪些方法。本章详细介绍了构造函数语法，包括 ctor-初始化器和初始化列表构造函数，并介绍了复制赋值运算符的概念。它还明确指出编译器会为你编写哪些构造函数，在什么情况下编写，并解释默认构造函数不需要参数。

你可能发现本章大部分是复习。或者，它可能让你对 C++ 中的面向对象编程世界有了新的认识。无论如何，既然你已经精通对象和类，请阅读第 9 章，了解更多关于它们的技巧和微妙之处。

## 掌握类和对象

### 本章内容

- 如何在对象中使用动态内存分配
- 什么是复制和交换惯用法
- 什么是右值和右值引用
- 移动语义如何提高性能
- 零规则意味着什么
- 你可以拥有的不同种类的数据成员（`static`、`const`、引用）
- 你可以实现的不同种类的方法（`static`、`const`、`inline`）
- 方法重载的细节
- 如何使用默认参数
- 如何使用嵌套类
- 如何将类设为其他类的友元
- 什么是运算符重载
- 如何编写分离的接口类和实现类

### WROX.COM 本章代码下载

请注意，本章的所有代码示例均可在本书网站 www.wrox.com/go/proc++4e 的“下载代码”选项卡中，作为本章代码下载的一部分获得。

第 8 章开始讨论类和对象。现在是时候掌握它们的微妙之处，以便你能充分发挥其潜力。通过阅读本章，你将学习如何操作和利用 C++ 语言中一些最强大的方面，以编写安全、高效且有用的类。

本章中的许多概念出现在高级 C++ 编程中，尤其是在 C++ 标准库中。

## 友元

C++ 允许类声明其他类、其他类的成员函数或非成员函数为友元，并可以访问受保护和私有数据成员及方法。例如，假设你有两个名为 Foo 和 Bar 的类。你可以指定 Bar 类是 Foo 的友元，如下所示：

```cpp
class Foo
{
    friend class Bar;
    // ...
};
```

现在 Bar 的所有方法都可以访问 Foo 的私有和受保护数据成员及方法。

如果你只想让 Bar 的某个特定方法成为友元，也可以做到。假设 Bar 类有一个方法 processFoo(const Foo& foo)。使用以下语法将此方法设为 Foo 的友元：

```cpp
class Foo
{
    friend void Bar::processFoo(const Foo& foo);
    // ...
};
```

独立函数也可以是类的友元。例如，你可能想编写一个函数，将 Foo 对象的所有数据转储到控制台。你可能希望此函数位于 Foo 类之外，以模拟外部审计，但该函数应能访问对象的内部数据成员，以便正确检查它。以下是带有友元函数 dumpFoo() 的 Foo 类定义：

```cpp
class Foo
{
    friend void dumpFoo(const Foo& foo);
    // ...
};
```

类中的友元声明充当函数的原型。无需在其他地方编写原型（尽管这样做也没有害处）。

以下是函数定义：

```cpp
void dumpFoo(const Foo& foo)
{
// Dump all data of foo to the console, including
// private and protected data members.
}
```

编写此函数就像编写任何其他函数一样，只是你可以直接访问 `Foo` 的 `private` 和 `protected` 数据成员。你不需要在函数定义中重复 `friend` 关键字。

请注意，类需要知道哪些其他类、方法或函数想要成为它的友元；类、方法或函数不能声明自己是其他类的友元并访问该类的非公开名称。

`friend` 类和方法容易被滥用；它们允许你通过将类的内部暴露给其他类或函数来违反封装原则。因此，你应仅在有限情况下使用它们。本章中展示了一些用例。

## 对象中的动态内存分配

有时你在程序实际运行之前不知道需要多少内存。如你在第 7 章中读到的，解决方案是在程序执行期间动态分配所需的空间。类也不例外。有时你在编写类时不知道对象需要多少内存。在这种情况下，对象应动态分配内存。对象中的动态分配内存带来了几个挑战，包括释放内存、处理对象复制和处理对象赋值。

## 电子表格类

第 8 章介绍了 `SpreadsheetCell` 类。本章接着编写 `Spreadsheet` 类。与 `SpreadsheetCell` 类一样，`Spreadsheet` 类在本章中不断发展。因此，各种尝试并不总是说明编写类的每个方面的最佳方法。首先，`Spreadsheet` 只是 `SpreadsheetCell` 的二维数组，带有在电子表格特定位置设置和检索单元格的方法。虽然大多数电子表格应用程序在一个方向使用字母、在另一个方向使用数字来引用单元格，但此 `Spreadsheet` 在两个方向都使用数字。以下是简单 `Spreadsheet` 类的类定义的第一次尝试：

```cpp
#include <cstddef>
#include "SpreadsheetCell.h"

class Spreadsheet
{
    public:
        Spreadsheet(size_t width, size_t height);
        void setCellAt(size_t x, size_t y, const SpreadsheetCell& cell);
        SpreadsheetCell getCellAt(size_t x, size_t y);

    private:
        bool inRange(size_t value, size_t upper) const;
        size_t mWidth = 0;
        size_t mHeight = 0;
        SpreadsheetCell** mCells = nullptr;
};
```

> 注意 Spreadsheet 类对 mCells 数组使用普通指针。在本章中始终这样做是为了展示后果，并解释你应该如何在类中处理动态内存。在生产代码中，你应该使用标准 C++ 容器之一，例如 std::vector，它极大地简化了 Spreadsheet 的实现，但那样你就无法学习如何使用原始指针正确处理动态内存。在现代 C++ 中，你永远不应该使用原始指针，但你可能会遇到现有代码，在这种情况下，你需要知道如何使用它们。

请注意，Spreadsheet 类不包含标准的 SpreadsheetCell 二维数组。相反，它包含一个 SpreadsheetCell**。这是因为每个 Spreadsheet 对象可能有不同的尺寸，因此类的构造函数必须根据客户端指定的高度和宽度动态分配二维数组。为了动态分配二维数组，你需要编写以下代码。请注意，在 C++ 中，与 Java 不同，不可能简单地编写 new SpreadsheetCell[mWidth][mHeight]。

```cpp
Spreadsheet::Spreadsheet(size_t width, size_t height)
    : mWidth(width), mHeight(height)
{
    mCells = new SpreadsheetCell*[mWidth];
    for (size_t i = 0; i < mWidth; ++i) {
        mCells[i] = new SpreadsheetCell[mHeight];
    }
}
```

宽度为 4、高度为 3 的名为 s1 的 Spreadsheet 在栈上的结果内存如图 9-1 所示。

![](img/824a9160aaa61f71870f6e44ff1591b0_271_0.png)

设置和检索方法的实现很简单：

```cpp
void Spreadsheet::setCellAt(size_t x, size_t y, const SpreadsheetCell& cell)
{
    if (!inRange(x, mWidth) || !inRange(y, mHeight)) {
```

