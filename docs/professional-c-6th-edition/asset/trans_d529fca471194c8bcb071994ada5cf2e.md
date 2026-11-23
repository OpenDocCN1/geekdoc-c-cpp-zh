

## 类模板偏特化

第12章中所示的 Grid 类模板的 const char* 类特化被称为 _全类模板特化_，因为它为每个模板参数特化了 Grid 模板。特化中不再剩余模板参数。特化类的方式不止一种；你还可以编写 _偏类模板特化_，即只特化某些模板参数而不特化其他参数。例如，回顾带有宽度和高度非类型参数的 Grid 模板的基本版本：

```cpp
export template <typename T, std::size_t WIDTH, std::size_t HEIGHT>
class Grid
{
public:
    Grid() = default;
    virtual ~Grid() = default;

    // Explicitly default a copy constructor and assignment operator.
    Grid(const Grid& src) = default;
    Grid& operator=(const Grid& rhs) = default;

    // Explicitly default a move constructor and assignment operator.
    Grid(Grid&& src) = default;
    Grid& operator=(Grid&& rhs) = default;

    std::optional<T>& at(std::size_t x, std::size_t y);
    const std::optional<T>& at(std::size_t x, std::size_t y) const;

    std::size_t getHeight() const { return HEIGHT; }
    std::size_t getWidth() const { return WIDTH; }

private:
    void verifyCoordinate(std::size_t x, std::size_t y) const;

    std::optional<T> m_cells[WIDTH][HEIGHT];
};
```

你可以像这样为 const char* C 风格字符串特化这个类模板：

```cpp
export template <std::size_t WIDTH, std::size_t HEIGHT>
class Grid<const char*, WIDTH, HEIGHT>
{
public:
    Grid() = default;
    virtual ~Grid() = default;

    // Explicitly default a copy constructor and assignment operator.
    Grid(const Grid& src) = default;
    Grid& operator=(const Grid& rhs) = default;

    // Explicitly default a move constructor and assignment operator.
    Grid(Grid&& src) = default;
    Grid& operator=(Grid&& rhs) = default;

    std::optional<std::string>& at(std::size_t x, std::size_t y);
    const std::optional<std::string>& at(std::size_t x, std::size_t y) const;
    std::size_t getHeight() const { return HEIGHT; }
    std::size_t getWidth() const { return WIDTH; }

private:
    void verifyCoordinate(std::size_t x, std::size_t y) const;
    std::optional<std::string> m_cells[WIDTH][HEIGHT];
};
```

在这种情况下，你并未特化所有模板参数。因此，你的模板头看起来像这样：

```cpp
export template <std::size_t WIDTH, std::size_t HEIGHT>
class Grid<const char*, WIDTH, HEIGHT>
```

这个类模板只有两个参数：WIDTH 和 HEIGHT。然而，你正在为三个参数编写 Grid 类：T、WIDTH 和 HEIGHT。因此，你的模板参数列表包含两个参数，而显式的 `Grid<const char*, WIDTH, HEIGHT>` 包含三个实参。实例化模板时，你仍然必须指定三个参数。你不能只用高度和宽度来实例化模板。

```cpp
Grid<int, 2, 2> myIntGrid; // Uses the original Grid
Grid<const char*, 2, 2> myStringGrid; // Uses the partial specialization
Grid<2, 3> test; // DOES NOT COMPILE! No type specified.
```

是的，语法可能令人困惑。此外，在偏特化中，与全特化不同，你必须在每个成员函数定义前加上模板头，如下例所示：

```cpp
template <std::size_t WIDTH, std::size_t HEIGHT>
const std::optional<std::string>& Grid<const char*, WIDTH, HEIGHT>::at(std::size_t x, std::size_t y) const
{
    verifyCoordinate(x, y);
    return m_cells[x][y];
}
```

你需要这个带有两个参数的模板头，以表明该成员函数依赖于这两个参数。请注意，无论何处引用完整类名，都必须使用 `Grid<const char*, WIDTH, HEIGHT>`。

前面的示例并未展示偏特化的真正威力。你可以为一组可能的类型编写特化实现，而无需对单个类型进行特化。例如，你可以为所有指针类型编写 Grid 类模板的特化。该特化的拷贝构造函数和赋值运算符执行指针所指向对象的深拷贝，而非浅拷贝。

以下是类定义，假设你正在对只有一个模板参数的初始版本 Grid 进行特化。在此实现中，Grid 成为所提供数据的所有者，因此在必要时会自动释放内存。需要拷贝/移动构造函数和拷贝/移动赋值运算符。和往常一样，拷贝赋值运算符使用拷贝-交换惯用法，移动赋值运算符使用移动-交换惯用法，如第 9 章，“掌握类和对象”中所述，这需要一个 noexcept swap() 成员函数。

```cpp
export template <typename U>
class Grid<U*>
{
public:
    explicit Grid(std::size_t width = DefaultWidth,
                  std::size_t height = DefaultHeight);
    virtual ~Grid() = default;

    // Copy constructor and copy assignment operator.
    Grid(const Grid& src);
    Grid& operator=(const Grid& rhs);

    // Move constructor and move assignment operator.
    Grid(Grid&& src) noexcept;
    Grid& operator=(Grid&& rhs) noexcept;

    void swap(Grid& other) noexcept;

    std::unique_ptr<U>& at(std::size_t x, std::size_t y);
    const std::unique_ptr<U>& at(std::size_t x, std::size_t y) const;

    std::size_t getHeight() const { return m_height; }
    std::size_t getWidth() const { return m_width; }

    static constexpr std::size_t DefaultWidth { 10 };
    static constexpr std::size_t DefaultHeight { 10 };

private:
    void verifyCoordinate(std::size_t x, std::size_t y) const;

    std::vector<std::unique_ptr<U>> m_cells;
    std::size_t m_width { 0 }, m_height { 0 };
};
```

和往常一样，这两行是问题的关键：

```cpp
export template <typename U>
class Grid<U*>
```

此语法表明，这个类模板是 Grid 类模板针对所有指针类型的特化。需要知道的是，当你有类似 Grid<int*> 的实例化时，U 是 int，而不是 int*。这可能有点反直觉，但事实就是这样。

以下是使用此偏特化的示例：

```cpp
Grid<int> myIntGrid; // Uses the non-specialized grid.
Grid<int*> psGrid { 2, 2 }; // Uses the partial specialization for pointer types.

psGrid.at(0, 0) = make_unique<int>(1);
psGrid.at(0, 1) = make_unique<int>(2);
psGrid.at(1, 0) = make_unique<int>(3);
Grid<int>* psGrid2 { psGrid };
Grid<int>* psGrid3;
psGrid3 = psGrid2;

auto element = { psGrid2.at(1, 0) };
if (element == nullptr) {
    println("{}", *element);
    *element = 6;
}
println("{}", *psGrid.at(1, 0)); // psGrid is not modified.
println("{}", *psGrid2.at(1, 0)); // psGrid2 is modified.
```

输出如下：

```
3
6
```

成员函数的实现相当直接，除了拷贝构造函数，它使用各个元素的拷贝构造函数来对它们进行深拷贝：

```cpp
template <typename U>
Grid(const Grid& src)
: Grid { src.m_width, src.m_height }
{
    // The ctor-initializer of this constructor delegates first to the
    // non-copy constructor to allocate the proper amount of memory.

    // The next step is to copy the data.
    for (std::size_t i { 0 }; i < m_cells.size(); ++i) {
        // Make a deep copy of the element by using its copy constructor.
        if (src.m_cells[i] != nullptr) {
            m_cells[i] = std::make_unique<U>(*src.m_cells[i]);
        }
    }
}
```

## 使用重载模拟函数模板偏特化

C++ 标准不允许对函数模板进行偏模板特化。相反，你可以用另一个函数模板来重载该函数模板。例如，让我们再看看第 12 章中的 Find() 算法。它由一个泛型 Find() 函数模板和一个针对 const char* 的非模板重载组成。以下是提醒：

```cpp
template <typename T>
optional<size_t> Find(const T& value, const T* arr, size_t size)
{
    for (size_t i { 0 }; i < size; ++i) {
        if (arr[i] == value) {
            return i; // found it; return the index.
        }
    }
    return {}; // failed to find it; return empty optional.
}
```

