

当编译器尝试使用不支持被调用的类模板成员函数所用所有操作的类型来实例化模板时，代码将无法编译，且错误消息通常非常晦涩。但是，即使你想要使用的类型不支持类模板所有成员函数所需的操作，你也可以利用选择性实例化来使用某些成员函数而不使用其他成员函数。

你可以使用概念（concepts）为模板参数编写编译器可以解释和验证的要求。如果用于实例化模板的模板实参不满足这些要求，编译器可以生成更易读的错误。概念将在本章后面讨论。

## 在文件之间分发模板代码

对于类模板，类模板定义和成员函数定义都必须对使用它们的任何源文件中的编译器可用。有几种机制可以实现这一点。

## 与类模板定义在同一文件中的成员函数定义

你可以将成员函数定义直接放在定义类模板本身的模块接口文件中。当你在另一个使用模板的源文件中导入此模块时，编译器将能够访问所需的所有代码。此机制用于之前的 Grid 实现。

## 在单独文件中的成员函数定义

或者，你可以将类模板成员函数定义放在单独的模块接口分区文件中。然后你还需要将类模板定义放在其自己的模块接口分区中。例如，Grid 类模板的主模块接口文件可能如下所示：

```
export module grid;

export import :definition;
export import :implementation;
```

这将导入并导出两个模块接口分区：definition 和 implementation。类模板定义在 definition 分区中定义：

```
export module grid:definition;

import std;

export template <typename T> class Grid { ... };
```

成员函数的实现位于 implementation 分区中，该分区还需要导入 definition 分区，因为它需要 Grid 类模板定义：

```
export module grid:implementation;

import :definition;

import std;
```

```
export template <typename T>
Grid<T>::Grid(std::size_t width, std::size_t height)
    : m_width { width }, m_height { height }
{ /* ... */ }
// Remainder omitted for brevity.
```

## 模板参数

在 Grid 示例中，Grid 类模板有一个 _模板参数_：存储在网格中的类型。编写类模板时，你在尖括号内指定参数列表，如下所示：

```
template <typename T>
```

此参数列表类似于函数的参数列表。与函数一样，你可以编写带有任意数量模板参数的类模板。此外，这些参数不必是类型，并且可以有默认值。

## 非类型模板参数

非类型模板参数是“正常”参数，例如 ints 和指针——即你从函数中熟悉的那种参数。但是，非类型模板参数只能是整型（char、int、long 等）、枚举、指针、引用、std::nullptr_t、auto、std::auto_t*、浮点类型和类类型。然而，后者带有很多限制，本文不再进一步讨论。请记住，模板在编译时实例化；因此，非类型模板参数的实参在编译时求值。这意味着此类实参必须是字面量或编译时常量。

在 Grid 类模板中，你可以使用非类型模板参数来指定网格的高度和宽度，而不是在构造函数中指定它们。使用非类型模板参数而非构造函数参数的主要优点是，这些值在代码编译前就已知。请回顾，编译器通过在编译前替换模板参数来为模板实例化生成代码。因此，你可以在以下实现中使用普通的二维数组，而不是使用动态调整大小的 vector 的线性化表示。以下是带有突出更改的新类模板定义：

```
export template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
class Grid
{
public:
    Grid() = default;
    virtual ~Grid() = default;

    // Explicitly default a copy constructor and copy assignment operator.
    Grid(const Grid& src) = default;
    Grid& operator=(const Grid& rhs) = default;

    // Explicitly default a move constructor and move assignment operator.
    Grid(Grid&& src) = default;
    Grid& operator=(Grid&& rhs) = default;

    std::optional<T>& at(std::size_t x, std::size_t y);
```

```
const std::optional<T>& at(std::size_t x, std::size_t y) const;

std::size_t getHeight() const { return HEIGHT; }
std::size_t getWidth() const { return WIDTH; }

private:
void verifyCoordinate(std::size_t x, std::size_t y) const;

std::optional<T> m_cells[WIDTH][HEIGHT];
};
```

模板参数列表现在有三个参数：存储在网格中的对象的类型，以及网格的宽度和高度。宽度和高度用于创建二维数组来存储对象。以下是类模板成员函数定义：

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
void Grid<T, WIDTH, HEIGHT>::verifyCoordinate(std::size_t x, std::size_t y) const
{
    if (x >= WIDTH) {
        throw std::out_of_range(std::format("{} ({}) must be less than width ({}).", x, WIDTH));
    }
    if (y >= HEIGHT) {
        throw std::out_of_range(std::format("{} ({}) must be less than height ({}).", y, HEIGHT));
    }
}
```

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
const std::optional<T>& Grid<T, WIDTH, HEIGHT>::at(
std::size_t x, std::size_t y) const
{
    verifyCoordinate(x, y);
    return m_cells[x][y];
}
```

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
std::optional<T>& Grid<T, WIDTH, HEIGHT>::at(std::size_t x, std::size_t y)
{
    return const_cast<std::optional<T>&>(std::as_const(*this).at(x, y));
}
```

请注意，凡是之前指定 Grid<T> 的地方，现在都必须指定 Grid<T, WIDTH, HEIGHT> 来指定三个模板参数。

你可以按如下方式实例化此模板并使用它：

```
Grid<int, 10, 10> myGrid;
Grid<int, 10, 10> anotherGrid;
myGrid.at(2, 3) == 42;
anotherGrid = myGrid;
println("{}", anotherGrid.at(2, 3).value_or(0));
```

这段代码看起来很棒，但不幸的是，限制比你最初预期的要多。首先，你不能使用非整数常量来指定高度或宽度。以下代码无法编译：

```
size_t height = { 10 };
Grid<int, 10, height> testGrid; // DOES NOT COMPILE
```

如果将 height 定义为常量，则可以编译：

```
const size_t height = { 10 };
Grid<int, 10, height> testGrid; // Compiles and works
```

具有正确返回类型的 constexpr 函数也可用。例如，如果你有一个返回 size_t 的 constexpr 函数，可以使用它来初始化 height 模板参数：

```
constexpr size_t getHeight() { return 10; }
Grid<double, 2, getHeight()> myDoubleGrid;
```

第二个限制可能更为重要。现在宽度和高度是模板参数，它们是每个网格类型的一部分。这意味着 Grid<int, 10, 10> 和 Grid<int, 10, 11> 是两种不同的类型。你不能将一种类型的对象赋值给另一种类型的对象，一种类型的变量不能传递给期望另一种类型变量的函数。

> 注意 非类型模板参数成为实例化对象类型规范的一部分。

## 模板参数的默认值

如果你继续采用将高度和宽度设为模板参数的方法，你可能希望为 height 和宽度非类型模板参数提供默认值，就像你之前在 Grid<> 类模板的构造函数中所做的那样。C++ 允许你使用类似语法为模板参数提供默认值。顺便提一下，你也可以为 T 类型参数提供默认值。以下是类定义：

```
export template <typename T = int, std::size_t WIDTH = 10, std::size_t HEIGHT = 10>
class Grid
{
} // Remainder is identical to the previous version
```

你不在成员函数定义的模板头中指定 T、WIDTH 和 HEIGHT 的默认值。例如，以下是 at() 的实现：

```
template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
const std::optional<T>& Grid<T, WIDTH, HEIGHT>::at(
std::size_t x, std::size_t y) const
{
    verifyCoordinate(x, y);
    return m_cells[x][y];
}
```

