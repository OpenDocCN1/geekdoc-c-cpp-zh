
这样做效果不会很好。最好能够编写如下内容，这样你就不会犯那个错误了：

```
Grid<int, vector> myIntGrid;
```

Grid 类应该能够推断出它需要一个可选整数的向量。不过，编译器不允许你将该参数传递给普通类型参数，因为 vector 本身不是类型，而是一个模板。

如果你想将模板作为模板参数，必须使用一种称为 *模板模板参数* 的特殊参数。指定模板模板参数有点像在普通函数中指定函数指针参数。函数指针类型包括函数的返回类型和参数类型。同样，当你指定模板模板参数时，模板模板参数的完整规范包括该模板的参数。

例如，`vector` 和 `deque` 等容器的模板参数列表类似于以下内容。`E` 参数是元素类型。`Allocator` 参数在第 17 章中介绍。

```
template <typename E, typename Allocator = std::allocator<E>>
class vector
{
    // Vector definition
};
```

要将这样的容器作为模板模板参数传递，你只需复制并粘贴类模板的声明（在本示例中为 `template <typename E, typename Allocator = std::allocator<E>> class vector`），将类名（vector）替换为参数名（Container），并将其用作另一个模板声明（本示例中为 Grid）的模板模板参数，而不是简单的类型名。鉴于前面的模板规范，以下是将容器模板作为其第二个模板参数的 Grid 类的类模板定义：

```
template <typename T,
            template <typename E, typename Allocator = std::allocator<E>> class Container
            = std::vector>
class Grid
{
    public:
        // Omitted code that is the same as before
        std::optional<T&> at(size_t x, size_t y);
        const std::optional<T&> at(size_t x, size_t y) const;
        // Omitted code that is the same as before
    private:
        void verifyCoordinate(size_t x, size_t y) const;

        std::vector<Container<std::optional<T>>> mCells;
        size_t mWidth = 0, mHeight = 0;
};
```

这里发生了什么？第一个模板参数与之前相同：元素类型 T。第二个模板参数现在本身就是一个用于 vector 或 deque 等容器的模板。如前所述，这种“模板类型”必须接受两个参数：元素类型 E 和分配器类型。

请注意嵌套模板参数列表后单词 `class` 的重复。此参数在 `Grid` 模板中的名称为 `Container`（与之前相同）。默认值现在是 `vector`，而不是 `vector<T>`，因为 `Container` 参数现在是一个模板，而不是实际类型。

模板模板参数的语法规则，更通用地说，是这样的：

```
template <..., template <TemplateTypeParams> class ParameterName, ...>
```

> 注意：从 C++17 开始，你也可以使用 `typename` 关键字代替 `class`，如下示例所示：
> 
> template <..., template <TemplateTypeParams> typename ParameterName, ...>

在代码中不再单独使用 `Container`，而必须将 `Container<std::optional<T>>` 指定为容器类型。例如，`mCells` 的声明现在如下所示：

```
std::vector<Container<std::optional<T>>> mCells;
```

方法定义不需要更改，只是必须更改模板行，例如：

```
template <typename T,
          template <typename E, typename Allocator = std::allocator<E>> class Container>
void Grid<T, Container>::verifyCoordinate(size_t x, size_t y) const
{
    if (x >= mWidth || y >= mHeight) {
        throw std::out_of_range("");
    }
}
```

可以按以下方式使用此 Grid 模板：

```
Grid<int, vector> myGrid;
myGrid.at(1, 2) = 3;
cout << myGrid.at(1, 2).value_or(0) << endl;
Grid<int, vector> myGrid(myGrid);
```

此 C++ 语法有点绕，因为它试图实现最大灵活性。尽量不要在此处陷入语法细节，牢记主要概念：你可以将模板作为参数传递给其他模板。

## 关于非类型模板参数的更多内容

你可能希望允许用户指定用于初始化网格中每个单元格的默认元素。实现此目标的一个完全合理的方法如下。它将 `T()` 用作第二个模板参数的默认值。

```
template <typename T, const T DEFAULT = T()>
class Grid
{
    // Identical as before.
};
```

此定义是合法的。你可以使用第一个参数中的类型 T 作为第二个参数的类型，非类型参数可以像函数参数一样是 const 的。你可以使用 T 的这个初始值来初始化网格中的每个单元格：

```cpp
template <typename T, const T DEFAULT>
Grid<T, DEFAULT>::Grid(size_t width, size_t height)
    : mWidth(width), mHeight(height)
{
    mCells.resize(mWidth);
    for (auto& column : mCells) {
        column.resize(mHeight);
        for (auto& element : column) {
            element = DEFAULT;
        }
    }
}
```

其他方法定义保持不变，只是必须在模板行中添加第二个模板参数，并且所有 Grid<T> 的实例都变为 Grid<T, DEFAULT>。做出这些更改后，你可以为所有元素指定初始值来实例化网格：

```cpp
Grid<int> myIntGrid; // Initial value is 0
Grid<int, 10> myIntGrid2; // Initial value is 10
```

初始值可以是你想要的任何整数。但是，假设你尝试创建一个 SpreadsheetCell 网格：

```cpp
SpreadsheetCell defaultCell;
Grid<SpreadsheetCell, defaultCell> mySpreadsheet; // WILL NOT COMPILE
```

该行会导致编译器错误，因为你不能将对象作为参数传递给非类型参数。

> 警告 非类型参数不能是对象，甚至不能是 double 或 float。它们仅限于整型、枚举、指针和引用。

此示例说明了类模板的一个特性：它们在一种类型上可以正确工作，但在另一种类型上可能无法编译。

允许用户为网格指定初始元素值的一种更全面的方法是将 T 的引用用作非类型模板参数。以下是新的类定义：

```cpp
template <typename T, const T& DEFAULT>
class Grid
{
    // Everything else is the same as the previous example.
};
```

现在你可以为任何类型实例化此类模板。C++17 标准规定，作为第二个模板参数传递的引用必须是模板参数类型的转换后常量表达式。不允许引用子对象、临时对象、字符串字面量、typedef 表达式的结果或预定义的 __func__ 变量。以下示例使用初始值声明 int 和 SpreadsheetCell 网格：

```cpp
int main()
{
    int defaultInt = 11;
    Grid<int, defaultInt> myIntGrid;
    SpreadsheetCell defaultCell(1.2);
    Grid<SpreadsheetCell, defaultCell> mySpreadsheet;
    return 0;
}
```

然而，这些是 C++17 的规则，不幸的是，大多数编译器尚未实现这些规则。在 C++17 之前，传递给引用非类型模板参数的参数不能是临时对象，也不能是没有链接（外部或内部）的命名值。因此，以下是使用 C++17 之前规则的相同示例。初始值使用内部链接定义：

```cpp
namespace {
    int defaultInt = 11;
    SpreadsheetCell defaultCell(1.2);
}

int main()
{
    Grid<int, defaultInt> myIntGrid;
    Grid<SpreadsheetCell, defaultCell> mySpreadsheet;
    return 0;
}
```

## 类模板偏特化

第 12 章中显示的 Grid 类模板的 const char* 类特化称为全类模板特化，因为它对每个模板参数都对 Grid 模板进行了特化。特化中不再剩余模板参数。这不是特化类的唯一方式；你还可以编写偏类特化，即对某些模板参数进行特化而不对其他参数进行特化。例如，回顾带有宽度和高度非类型参数的 Grid 模板的基本版本：

```
template <typename T, size_t WIDTH, size_t HEIGHT>
class Grid
{
public:
    Grid() = default;
    virtual ~Grid() = default;

    // Explicitly default a copy constructor and assignment operator.
    Grid(const Grid& src) = default;
    Grid& operator=(const Grid& rhs) = default;

    std::optional<T>& at(size_t x, size_t y);
    const std::optional<T>& at(size_t x, size_t y) const;

    size_t getHeight() const { return HEIGHT; }
    size_t getWidth() const { return WIDTH; }
```
