

在类之外，你需要使用作用域解析运算符，以类名来限定 `static` 成员函数名。访问控制照常适用。例如，如果你有一个带有公共 `static` 成员函数 `bar()` 的类 `Foo`，那么你可以在代码中的任何位置按如下方式调用 `bar()`：

```
Foo::bar();
```

> 注意 将 `doubleToString()` 和 `stringToDouble()` 定义为私有静态成员函数的示例只是为了演示如何定义和使用静态成员函数。就此特定情况而言，这两个成员函数都不访问特定 SpreadsheetCell 实例的任何数据。因此，你也可以在 spreadsheet_cell 模块实现文件中，将这些辅助函数定义在 SpreadsheetCell 类之外的未命名命名空间内（参见第 11 章，“模块、头文件和杂项主题”）。有关此类实现，请参阅可下载的源代码。

## const 成员函数

const 对象是指其值不可更改的对象。如果你拥有 const 对象、const 的引用或指向 const 对象的指针，编译器不会允许你在该对象上调用任何成员函数，除非这些成员函数保证不会更改任何数据成员。保证成员函数不会更改数据成员的方法是使用 const 关键字标记成员函数本身。在开发 SpreadsheetCell 类的第 8 章中，这已经贯彻始终。作为提醒，以下是 SpreadsheetCell 类的一部分，其中不更改任何数据成员的成员函数已标记为 const：

```cpp
export class SpreadsheetCell
{
    public:
        double getValue() const;
        std::string getString() const;
        // Omitted for brevity
};
```

const 规范是成员函数原型的一部分，也必须随其定义一起出现：

```cpp
double SpreadsheetCell::getValue() const
{
    return m_value;
}

string SpreadsheetCell::getString() const
{
    return doubleToString(m_value);
}
```

将成员函数标记为 const 相当于与客户端代码签订合同，保证不会在该成员函数内更改对象的内部值。如果你尝试将实际修改数据成员的成员函数声明为 const，编译器会报错。const 成员函数的工作原理是在成员函数内部让你拥有对每个数据成员的 const 引用。因此，如果你尝试更改数据成员，编译器会标记错误。

你不能将静态成员函数声明为 const，因为这是多余的。静态成员函数不作用于类的特定实例，因此它们不可能更改内部值。

你可以在非 const 对象上调用 const 和非 const 成员函数。但是，你只能在 const 对象上调用 const 成员函数。以下是一些示例：

```cpp
SpreadsheetCell myCell(5);
printf("%s", myCell.getValue()); // OK
myCell.setString("10"); // OK

const SpreadsheetCell myCellConstRef(myCell);
printf("%s", myCellConstRef.getValue()); // OK
myCellConstRef.setString("10"); // Compilation Error!
```

你应该养成习惯，将所有不修改对象的成员函数声明为 const，以便在程序中可以使用对 const 对象的引用。

请注意，const 对象仍然可以被销毁，其析构函数可以被调用。尽管如此，析构函数不允许声明为 const。

## mutable 数据成员

有时你会编写一个“逻辑上”const 但实际上会更改对象数据成员的成员函数。这种修改对用户可见的数据没有任何影响，但在技术上是一种更改，因此编译器不会允许你将该成员函数声明为 const。例如，假设你想对电子表格应用程序进行性能分析，以获取数据读取频率的信息。一种粗糙的方法是在 SpreadsheetCell 类中添加一个计数器，用于计算每次调用 getValue() 或 getString() 的次数。不幸的是，这在编译器看来会使这些成员函数变为非 const，这不是你想要的。解决方案是将新的计数器变量设为 mutable，这告诉编译器在 const 成员函数中更改它是可以的。以下是新的 SpreadsheetCell 类定义：

```cpp
export class SpreadsheetCell
{
    // Omitted for brevity
    private:
        double m_value { 0 };
        mutable unsigned m_numAccesses { 0 };
};
```

以下是 getValue() 和 getString() 的定义：

```cpp
double SpreadsheetCell::getValue() const
{
    ++m_numAccesses;
    return m_value;
}
```

```cpp
string SpreadsheetCell::getString() const
{
    ++m_numAccesses;
    return doubleToString(m_value);
}
```

## 成员函数重载

你已经注意到，可以在类中编写多个同名的构造函数。这些构造函数仅在参数的数量和/或类型上有所不同。你可以对 C++ 中的任何成员函数或函数做同样的事情。具体来说，只要参数的数量和/或类型不同，你就可以通过为多个函数使用同一个名称来重载函数或成员函数名。例如，在 SpreadsheetCell 类中，你可以将 setString() 和 setValue() 都重命名为 set()。类定义现在如下所示：

```cpp
export class SpreadsheetCell
{
    public:
        void set(double value);
        void set(std::string_view value);
        // Omitted for brevity
};
```

set() 成员函数的实现保持不变。当你编写代码调用 set() 时，编译器会根据你传递的参数来确定调用哪个实例：如果你传递一个 string_view，编译器会调用 string_view 实例；如果你传递一个 double，编译器会调用 double 实例。这称为重载决议。

你可能会想对 getValue() 和 getString() 做同样的事情：将它们都重命名为 get()。然而，这行不通。C++ 不允许仅根据返回类型重载成员函数名，因为在许多情况下，编译器无法确定要调用哪个成员函数实例。例如，如果成员函数的返回值没有被任何地方捕获，编译器就无法判断你试图调用哪个成员函数实例。

## 基于 const 的重载

你可以基于 const 重载成员函数。也就是说，你可以编写两个名称和参数相同的成员函数，其中一个声明为 const，另一个不声明。如果你有 const 对象，编译器会调用 const 成员函数；如果你有非 const 对象，编译器会调用非 const 重载。编写这两个重载的成员函数可能会引入代码重复，因为通常，const 和非 const 重载的实现是相同的。如你所知，应尽可能避免代码重复，即使只是几行代码。这样做遵循第 6 章中讨论的 DRY（不要重复自己）原则，并使代码未来的维护更加容易。例如，想象几个月后或几年后你需要对重复代码进行小改动。这样做时，你需要记住对所有代码被重复的地方做出相同的更改。

下一节提供了两种在编写此类重载成员函数时避免代码重复的解决方案。

## Scott Meyers 的 const_cast 模式

为防止代码重复，你可以使用 Scott Meyers 的 const_cast() 模式。例如，Spreadsheet 类有一个名为 getCellAt() 的成员函数，它返回指向 SpreadsheetCell 的非 const 引用。你可以按如下方式添加一个返回指向 SpreadsheetCell 的 const 引用的 const 重载：

```cpp
export class Spreadsheet
{
    public:
        SpreadsheetCell& getCellAt(std::size_t x, std::size_t y);
        const SpreadsheetCell& getCellAt(std::size_t x, std::size_t y) const;
        // Code omitted for brevity.
};
```

Scott Meyers 的 const_cast() 模式按通常方式实现 const 重载，并通过适当的转换将调用转发给 const 重载来实现非 const 重载，如下所示：

```cpp
const SpreadsheetCell& Spreadsheet::getCellAt(size_t x, size_t y) const
{
    verifyCoordinate(x, y);
    return m_cells[x][y];
}

SpreadsheetCell& Spreadsheet::getCellAt(size_t x, size_t y)
{
    return const_cast<SpreadsheetCell&>(as_const(*this).getCellAt(x, y));
}
```

该模式首先使用 std::as_const()（定义在 <utility> 中）将 *this（一个 Spreadsheet&）转换为 const Spreadsheet&。接下来，你调用 getCellAt() 的 const 重载，它返回一个 const SpreadsheetCell&。然后你使用 const_cast() 将其转换为非 const SpreadsheetCell&。

有了这两个 getCellAt() 重载，你现在可以在 const 和非 const Spreadsheet 对象上调用 getCellAt() 了：

```cpp
Spreadsheet sheet1 { 5, 6 };
SpreadsheetCell& cell1 { sheet1.getCellAt(1, 1) };

const Spreadsheet sheet2 { 5, 6 };
const SpreadsheetCell& cell2 { sheet2.getCellAt(1, 1) };
```

## 私有辅助成员函数

在实现 const 和非 const 重载时，避免代码重复的另一种选择是拥有一个具有非 const 返回类型的私有辅助成员函数。然后，const 和非 const 重载的成员函数都会调用此辅助函数。例如，对于上一节中的 getCellAt() 重载，可以按如下方式添加 getCellAtHelper()：

```cpp
export class Spreadsheet
{
    public:
        SpreadsheetCell& getCellAt(std::size_t x, std::size_t y);
        const SpreadsheetCell& getCellAt(std::size_t x, std::size_t y) const;
```

