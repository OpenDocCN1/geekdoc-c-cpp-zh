

以下是成员函数的实现：

```cpp
template <typename T> Array<T>::Array()
{
    m_elements = new T[AllocSize] {}; // Elements are zero-initialized!
    m_size = AllocSize;
}
```

```cpp
template <typename T> Array<T>::~Array()
{
    delete[] m_elements;
    m_elements = nullptr;
    m_size = 0;
}
```

```cpp
template <typename T> Array<T>::Array(Array& src) noexcept
    : m_elements { std::exchange(src.m_elements, nullptr) }
    , m_size { std::exchange(src.m_size, 0) }
{
}
```

```cpp
template <typename T> Array<T>& Array<T>::operator=(Array<T>& rhs) noexcept
{
    if (this == &rhs) { return *this; }

    delete[] m_elements;
    m_elements = std::exchange(rhs.m_elements, nullptr);
    m_size = std::exchange(rhs.m_size, 0);

    return *this;
}
```

```cpp
template <typename T> void Array<T>::resize(std::size_t newSize)
{
    // Create new bigger array with zero-initialized elements.
    auto newArray { std::make_unique<T[]>{newSize} };

    // The new size is always bigger than the old size (m_size).
    for (std::size_t i { 0 }; i < m_size; ++i) {
        // Copy the elements from the old array to the new one.
        newArray[i] = m_elements[i];
    }

    // Delete the old array, and set the new array.
    delete[] m_elements;
    m_size = newSize;
    m_elements = newArray.release();
}
```

```cpp
template <typename T> const T& Array<T>::getElementAt(std::size_t x) const
{
    if (x >= m_size) { throw std::out_of_range { "" }; }

    return m_elements[x];
}
```

```cpp
template <typename T> void Array<T>::setElementAt(std::size_t x, const T& val)
{
    if (x >= m_size) {
        // Allocate AllocSize past the element the client wants.
        resize(x + AllocSize);
    }
    m_elements[x] = val;
}
```

```cpp
template <typename T> std::size_t Array<T>::getSize() const noexcept
{
    return m_size;
}
```

请注意 `resize()` 成员函数的异常安全实现。首先，它使用 `make_unique()` 创建一个适当大小的新数组，并将其存储在 `unique_ptr` 中。然后，将所有元素从旧数组复制到新数组。如果在复制值时出现任何问题，`unique_ptr` 会自动清理新分配的内存。最后，当新数组的分配和所有元素的复制都成功，即未抛出任何异常时，才会删除旧的 `m_elements` 数组并将新数组赋值给它。最后一行必须使用 `release()` 从 `unique_ptr` 中释放新数组的所有权；否则，当 `unique_ptr` 的析构函数被调用时，数组将被销毁。

要保证强异常安全性（参见第 14 章，“处理错误”），`resize()` 会将元素从旧数组复制到新分配的数组。第 26 章，“高级模板”讨论了一个 `move_assign_if_noexcept()` 辅助函数的实现。该辅助函数可用于 `resize()` 的实现，以便将元素从旧数组移动到新数组，但前提是元素类型的移动赋值运算符标记为 `noexcept`。如果不是这种情况，则会复制元素。经过这一更改，无论元素是移动还是复制，强异常安全性始终得到保证。

以下是使用此类的一个小示例：

```cpp
Array<int> myArray;
for (size_t i { 0 }; i < 20; i += 2) {
    myArray.setElementAt(i, 100);
}
for (size_t i { 0 }; i < 20; ++i) {
    print("{} ", myArray.getElementAt(i));
}
```

输出如下：

100 0 100 0 100 0 100 0 100 0 100 0 100 0 100 0

如你所见，你永远不需要告诉数组需要多少空间。它会分配存储你给它的元素所需的空间。

> **注意** 这不是一个内存高效的实现。如果你创建一个数组并只给索引为 4000 的元素赋值，那么它会为 4004 个元素分配内存，除了索引为 4000 的元素外，所有元素都零初始化。

但是，始终不得不使用 `setElementAt()` 和 `getElementAt()` 成员函数很不方便。

这时就用到了重载的下标运算符。你可以按如下方式向类中添加 `operator[]`：

```cpp
export template <typename T>
class Array
{
public:
    T& operator[] (std::size_t x); // Remainder omitted for brevity.
};
```

以下是实现：

```cpp
template <typename T> T& Array<T>::operator[] (std::size_t x)
{
    if (x >= m_size) {
        // Allocate AllocSize past the element the client wants.
        resize(x + AllocSize);
    }
    return m_elements[x];
}
```

经过这一更改，你可以像这样使用常规的数组下标表示法：

```cpp
Array<int> myArray;
for (size_t i = 0; i < 20; i += 2) {
    myArray[i] = 100;
}
for (size_t i = 0; i < 20; ++i) {
    printf("%i ", myArray[i]);
}
```

`operator[]` 既可用于设置元素，也可用于获取元素，因为它返回位置 x 处元素的引用。可以使用此引用为该元素赋值。当 `operator[]` 用于赋值语句的左侧时，赋值实际上会更改 `m_elements` 数组中位置 x 处的值。

## 使用 operator[] 提供只读访问

虽然 `operator[]` 返回可作为左值的元素有时很方便，但你并不总是希望这种行为。最好也能通过返回常量引用来为数组元素提供只读访问。为了实现这一点，你需要两个 `operator[]` 重载：一个返回非常量引用，另一个返回常量引用：

```cpp
T& operator[] (std::size_t x);
const T& operator[] (std::size_t x) const;
```

请记住，不能仅根据返回类型重载成员函数或运算符，因此第二个重载返回常量引用并标记为 `const`。

以下是 const `operator[]` 的实现。如果索引超出范围，它会抛出异常，而不是尝试分配新空间。当你只是想读取元素值时，分配新空间没有意义。

```cpp
template <typename T> const T& Array<T>::operator[] (std::size_t x) const
{
    if (x > m_size) { throw std::out_of_range { "" }; }
    return m_elements[x];
}
```

以下代码演示了这两种形式的 `operator[]`：

```cpp
void printArray(const Array<int>& arr)
{
    for (size_t i { 0 }; i < arr.getSize(); ++i) {
        print("{} ", arr[i]); // Calls the const operator[] because arr is
                              // a const object.
    }
    println("");
}

int main()
{
    Array<int> myArray;
    for (size_t i { 0 }; i < 20; i += 2) {
        myArray[i] = 100; // Calls the non-const operator[] because
                          // myArray is a non-const object.
    }
    printArray(myArray);
}
```

请注意，在 printArray() 中调用 const `operator[]` 仅是因为参数 arr 是 const 的。如果 arr 不是 const，则会调用非 const `operator[]`，尽管结果未被修改。

const `operator[]` 用于 const 对象，因此它不能增加数组的大小。当前实现在给定索引越界时会抛出异常。另一种方法是返回一个零初始化的元素，而不是抛出异常。可以按如下方式实现：

```cpp
template <typename T> const T& Array<T>::operator[] (std::size_t x) const
{
    if (x > m_size) {
        static T nullValue { T{} };
        return nullValue;
    }
    return m_elements[x];
}
```

nullValue 静态变量使用零初始化语法 T{} 进行初始化。是选择抛出版本还是返回空值的版本，取决于你和你的具体用例。

**注意** 零初始化使用默认构造函数构造对象，并将原始整数类型（如 char、int 等）初始化为零，将原始浮点类型初始化为 0.0，将指针类型初始化为 nullptr。

## 多维下标运算符

从 C++23 开始，下标运算符可以支持多维索引。语法很简单。与其编写接受单个索引参数的下标运算符，不如编写一个带有所需维度数量索引参数的下标运算符。

为了演示，让我们重新审视第 12 章，“使用模板编写泛型代码”中的 Grid 类模板。其接口包含 at( x, y ) 成员函数的 const 和非 const 重载。这些 at() 成员函数可以替换为二维 const 和非 const 下标运算符，如下所示：

```cpp
template <typename T>
class Grid
{
public:
    std::optional<T&> operator[]( std::size_t x, std::size_t y );
    const std::optional<T&> operator[]( std::size_t x, std::size_t y ) const;
    // Remainder omitted for brevity.
};
```

语法仅为这些二维下标运算符指定两个参数 x 和 y。其实现与原始 at() 成员函数的实现几乎相同：

```cpp
template <typename T>
const std::optional<T&> Grid<T>::operator[]( std::size_t x, std::size_t y ) const
{
    verifyCoordinate( x, y );
    return m_cells[ x + y * m_width ];
}

template <typename T>
std::optional<T&> Grid<T>::operator[]( std::size_t x, std::size_t y )
{
    return const_cast<std::optional<T&>>( std::as_const( *this )[ x, y ] );
}
```

以下是这些新运算符的示例：

```cpp
Grid<int> myIntGrid { 4, 4 };
int counter { 0 };
for ( size_t y { 0 }; y < myIntGrid.getHeight(); ++y ) {
    for ( size_t x { 0 }; x < myIntGrid.getWidth(); ++x ) {
        myIntGrid[ x, y ] = ++counter;
    }
}

for ( size_t y { 0 }; y < myIntGrid.getHeight(); ++y ) {
    for ( size_t x { 0 }; x < myIntGrid.getWidth(); ++x ) {
        print( "{:3} ", myIntGrid[ x, y ].value_or( 0 ) );
    }
}
```

