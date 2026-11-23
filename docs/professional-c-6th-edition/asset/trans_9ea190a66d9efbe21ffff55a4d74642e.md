
如果移除了接受左值引用的 `handleMessage()` 函数，使用命名变量（如 `handleMessage(b)`）调用 `handleMessage()` 将导致编译错误，因为右值引用参数（`string&&`）永远不会绑定到左值（`b`）。你可以通过使用 `std::move()` 强制编译器调用 `handleMessage()` 的右值引用重载。`move()` 唯一做的事情是将左值转换为右值引用；也就是说，它不会执行任何实际的移动操作。但是，通过返回右值引用，它允许编译器找到接受右值引用的 `handleMessage()` 重载，从而执行移动操作。下面是使用 `move()` 的示例：

```
handleMessage(std::move(b)); // Calls handleMessage(string&& value)
```

如前所述，但值得重复的是，命名变量是左值。因此，在 `handleMessage(string&& message)` 函数内部，message 右值引用参数本身是一个左值，因为它有名字！如果你想将这个右值引用参数作为右值转发给另一个函数，那么你需要使用 `std::move()` 将左值转换为右值引用。例如，假设你添加了带有右值引用参数的以下函数：

```
void helper(string&& message) { }
```

如下调用它无法编译：

```
void handleMessage(string&& message) { helper(message); }
```

`helper()` 函数需要一个右值引用，而 `handleMessage()` 传递的是 `message`，它有名字，所以是左值，导致编译错误。下面是使用 `std::move()` 的正确方式：

```
void handleMessage(string&& message) { helper(std::move(message)); }
```

> WARNING 命名的右值引用（例如右值引用参数）本身是一个左值，因为它有名字！

右值引用不仅限于函数参数。你可以声明一个右值引用类型的变量并对其赋值，尽管这种用法不常见。请考虑以下在 C++ 中非法的代码：

```
int& i { 2 }; // Invalid: reference to a constant
int a { 2 }, b { 3 };
int& j { a + b }; // Invalid: reference to a temporary
```

使用右值引用，以下代码完全合法：

```
int&& i { 2 };
int a { 2 }, b { 3 };
int&& j { a + b };
```

然而，这种独立的右值引用很少以这种方式使用。

> NOTE 如果将临时对象赋值给右值引用，则该临时对象的生存期将延长，直到右值引用所在的作用域结束。

## 右值拷贝

如果你有一个对象 x，编写 `auto y = x` 会创建 x 的副本并为其命名为 y；因此，它是一个左值。

C++23 引入了 `auto(x)` 或 `auto{x}` 语法，用于创建对象 x 的副本作为右值，而不是左值。

举个例子，假设你只有上一节中的右值引用 `handleMessage(string&&)` 函数，而没有左值引用重载。你知道在这种情况下以下代码无法工作：

```
string value { "Hello " };
handleMessage(value); // Error
```

你可以使用 `std::move()`，如下所示：

```
handleMessage(std::move(value));
```

但是，此操作后，你不应再使用 value 对象，因为它可能已被移动。

使用 C++23 右值拷贝语法，你可以编写：

```
handleMessage(auto { value });
```

这会创建对象 value 的一个临时副本作为右值，并将该右值传递给 `handleMessage()`。如果 `handleMessage()` 从副本中移动，则原始对象 value 会被保留且不受影响。

## 实现移动语义

移动语义是使用右值引用实现的。要为类添加移动语义，你需要实现移动构造函数和移动赋值运算符。移动构造函数和移动赋值运算符应标记为 `noexcept` 说明符，以告知编译器它们不会抛出任何异常。这对于与标准库兼容尤为重要，因为例如标准库容器的完全合规实现只有在实现了移动语义且保证不抛出异常的情况下，才会移动存储的对象。这样做是为了能够提供强异常安全性。

下面是带有移动构造函数和移动赋值运算符的 Spreadsheet 类定义。还引入了两个辅助成员函数：`cleanup()`，它由析构函数和移动赋值运算符使用；以及 `moveFrom()`，它将数据成员从源对象移动到目标对象，然后重置源对象。

```
export class Spreadsheet
{
public:
    Spreadsheet(Spreadsheet&& src) noexcept; // Move constructor
    Spreadsheet& operator=(Spreadsheet&& rhs) noexcept; // Move assignment
    // Remaining code omitted for brevity

private:
    void cleanup() noexcept;
    void moveFrom(Spreadsheet& src) noexcept;
    // Remaining code omitted for brevity
};
```

实现如下：

```
void Spreadsheet::cleanup() noexcept
{
    for (size_t i { 0 }; i < m_width; ++i) {
        delete[] m_cells[i];
    }
    delete[] m_cells;
    m_cells = nullptr;
    m_width = m_height = 0;
}
```

```
void Spreadsheet::moveFrom(Spreadsheet& src) noexcept
{
    // Shallow copy of data
    m_width = src.m_width;
    m_height = src.m_height;
    m_cells = src.m_cells;

    // Reset the source object, because ownership has been moved!
    src.m_width = 0;
    src.m_height = 0;
    src.m_cells = nullptr;
}
```

```
// Move constructor
Spreadsheet::Spreadsheet(Spreadsheet&& src) noexcept
{
    moveFrom(src);
}
```

```
// Move assignment operator
Spreadsheet& Spreadsheet::operator=(Spreadsheet&& rhs) noexcept
{
    // Check for self-assignment
    if (this == &rhs) {
        return *this;
    }

    // Free the old memory and move ownership
    cleanup();
    moveFrom(rhs);
    return *this;
}
```

移动构造函数和移动赋值运算符都将 `m_cells` 的内存所有权从源对象移动到新对象。它们将源对象的 `m_cells` 指针重置为空指针，并将源对象的 `m_width` 和 `m_height` 设置为零，以防止源对象的析构函数释放任何内存，因为新对象现在是其所有者。

显然，只有在你知道源对象不再需要时，移动语义才有用。

请注意，此实现在移动赋值运算符中包含了自赋值测试。取决于你的类以及你如何将一个类实例移动到另一个实例，此自赋值测试可能并非总是必要。但是，你应始终包含它，正如 C++ Core Guidelines 推荐的那样，² 以确保以下代码永远不会在运行时导致崩溃：

```
sheet1 = std::move(sheet1);
```

移动构造函数和移动赋值运算符可以像复制构造函数和复制赋值运算符一样，被显式删除或默认化，如第 8 章所述。

编译器仅在类没有用户声明的复制构造函数、复制赋值运算符、移动赋值运算符或析构函数时，才会为类自动生成默认移动构造函数。仅在类没有用户声明的复制构造函数、移动构造函数、复制赋值运算符或析构函数时，才会为类生成默认移动赋值运算符。

> WARNING 当你声明一个或多个特殊成员函数（析构函数、复制构造函数、移动构造函数、复制赋值运算符和移动赋值运算符）时，建议声明所有这些函数。这被称为“五法则”。你要么为它们提供显式实现，要么显式默认化（=default）或删除（=delete）它们。

## 使用 std::exchange

你可以使用定义在 `<utility>` 中的 `std::exchange()`，用新值替换一个值并返回旧值，如下例所示：

```
int a { 11 };
int b { 22 };
printf("Before exchange(): a = {}, b = {}", a, b);
int returnedValue { exchange(a, b) };
printf("After exchange(): a = {}, b = {}", a, b);
printf("exchange() returned: {}", returnedValue);
```

输出如下：

```
Before exchange() : a = 11, b = 22
After exchange() : a = 22, b = 22
exchange() returned: 11
```

`exchange()` 函数在实现移动赋值运算符时很有用。移动赋值运算符需要将数据从源对象移动到目标对象，之后源对象中的数据通常会被置空。在上一节中，这是通过以下方式完成的：

```
void Spreadsheet::moveFrom(Spreadsheet& src) noexcept
{
    // Shallow copy of data
    m_width = src.m_width;
```
