

该对象的析构函数将永远不会被调用！因此，在允许异常离开构造函数之前，你必须小心在构造函数中清理任何资源并释放任何已分配的内存。

本节以 Matrix 类模板为例，描述了如何在构造函数中正确处理异常。请注意，此示例使用名为 m_matrix 的原始指针来演示问题。在生产质量代码中，你应避免使用原始指针，例如，通过使用标准库容器！Matrix 类模板的定义如下：

```cpp
export template <typename T>
class Matrix final
{
public:
    explicit Matrix(std::size_t width, std::size_t height);
    // Matrix();
    // Copy/move ctors and copy/move assignment operators deleted (omitted).

private:
    void cleanup();

    std::size_t m_width { 0 };
    std::size_t m_height { 0 };
    T** m_matrix { nullptr };
};
```

Matrix 类的实现如下。第一次调用 new 没有用 try/catch 块保护。即使第一次 new 抛出异常也没关系，因为构造函数此时尚未分配任何其他需要释放的内容。但是，如果后续的任何 new 调用抛出异常，构造函数必须清理已分配的所有内存。构造函数不知道 T 的构造函数本身可能抛出什么异常，因此它通过 ... 捕获所有异常，然后将捕获的异常嵌套在 bad_alloc 异常中。使用第一次 new 调用分配的数组使用 {} 语法进行零初始化；也就是说，每个元素都将是 nullptr。这使得 cleanup() 成员函数更简单，因为允许对 nullptr 调用 delete。

```cpp
template <typename T>
Matrix<T>::Matrix(std::size_t width, std::size_t height)
{
    m_matrix = new T*[width];      // Array is zero-initialized!

    // Don't initialize the m_width and m_height members in the ctor-
    // initializer. These should only be initialized when the above
    // m_matrix allocation succeeds!
    m_width = width;
    m_height = height;

    try {
        for (std::size_t i { 0 }; i < width; ++i) {
            m_matrix[i] = new T[height];
        }
    } catch (...) {
        std::println(std::cerr, "Exception caught in constructor, cleaning up...");
        cleanup();

        // Nest any caught exception inside a bad_alloc exception.
        std::throw_with_nested(std::bad_alloc {});
    }
}
```

```cpp
template <typename T>
Matrix<T>::~Matrix()
{
    cleanup();
}
```

```cpp
template <typename T>
void Matrix<T>::cleanup()
{
    for (std::size_t i { 0 }; i < m_width; ++i) {
        delete[] m_matrix[i];
    }
    delete[] m_matrix;
    m_matrix = nullptr;
    m_width = m_height = 0;
}
```

> WARNING 请记住，如果异常离开构造函数，该对象的析构函数将永远不会被调用！

可以按如下方式测试 Matrix 类模板。为简洁起见，main() 中捕获 bad_alloc 异常的代码已省略。

```cpp
class Element
{
    // Kept to a bare minimum, but in practice, this Element class
    // could throw exceptions in its constructor.
    private:
    int m_value;
};

int main()
{
    Matrix<Element> m { 10, 10 };
}
```

当你将继承加入其中时，你可能会好奇会发生什么。基类构造函数在派生类构造函数之前运行。如果派生类构造函数抛出异常，C++ 将执行完全构造的基类的析构函数。

> NOTE C++ 保证将为所有完全构造的“子对象”运行析构函数。因此，任何不带异常完成的构造函数都会导致运行相应的析构函数。

## 构造函数的函数 try 块

本章迄今讨论的异常机制非常适合处理函数内的异常。但是，你应该如何处理从构造函数的 ctor-initializer 内部抛出的异常呢？本节解释了一种称为函数 try 块的功能，它能够捕获这些异常。函数 try 块既适用于普通函数，也适用于构造函数。本节重点介绍其与构造函数的配合使用。大多数 C++ 程序员，甚至经验丰富的 C++ 程序员，都不知道存在此功能，尽管它是在很久以前引入的。

以下伪代码展示了构造函数函数 try 块的基本语法：

```cpp
MyClass::MyClass()
try : <ctor-initializer>
{
    /* ... constructor body ... */
}
catch (const exception& e)
{
    /* ... */
}
```

如你所见，try 关键字应位于 ctor-initializer 开始之前。catch 语句应位于构造函数右花括号之后，实际上将它们置于构造函数体之外。在将函数 try 块与构造函数一起使用时，有许多限制和指南需要牢记：

- catch 语句可以捕获由 ctor-initializer 或构造函数体直接或间接抛出的任何异常。
- catch 语句必须重新抛出当前异常或抛出新异常。如果 catch 语句不这样做，运行时会自动重新抛出当前异常。
- catch 语句可以访问传递给构造函数的参数。
- 当 catch 语句在函数 try 块中捕获异常时，在执行 catch 语句之前，对象的所有完全构造的基类和成员都会被销毁。
- 在 catch 语句内部，不应访问是对象的数据成员，因为这些成员在执行 catch 语句之前已被销毁（参见上一条）。但是，如果你的对象包含非类数据成员——例如，原始指针——如果它们在异常抛出之前已被初始化，则可以访问它们。如果你有此类原始（也称为裸）资源，则必须在 catch 语句中释放它们来处理它们，如即将展示的示例所示。
- 构造函数的函数 try 块中的 catch 语句不能使用 return 关键字。

基于上述限制列表，构造函数的函数 try 块仅在有限数量的情况下有用：

- 将 ctor-initializer 抛出的异常转换为另一个异常
- 将消息记录到日志文件
- 释放在异常抛出之前于 ctor-initializer 中分配的原始资源

以下示例演示了如何使用函数 try 块。代码定义了一个名为 SubObject 的类。它只有一个构造函数，该构造函数抛出类型为 runtime_error 的异常：

```cpp
class SubObject
{
public:
    explicit SubObject(int i) {
        throw runtime_error { "Exception by SubObject ctor" };
    }
};
```

接下来，MyClass 类具有一个 int* 类型的数据成员和另一个 SubObject 类型的数据成员：

```cpp
class MyClass
{
public:
    MyClass();
private:
    int* m_data { nullptr };
    SubObject m_subObject;
};
```

SubObject 类没有默认构造函数。这意味着你需要在 MyClass 的 ctor-initializer 中初始化 m_subObject。MyClass 的构造函数使用函数 try 块来捕获其 ctor-initializer 中抛出的异常，如下所示：

```cpp
MyClass::MyClass()
try : m_data { new int[42] { 1, 2, 3 } }, m_subObject { 42 }
{
    /* ... constructor body ... */
}
catch (const exception& e)
{
    // Cleanup memory.
    delete[] m_data;
    m_data = nullptr;
    println(cerr, "function-try-block caught: '{}'", e.what());
}
```

请记住，构造函数的函数 try 块中的 catch 语句必须要么重新抛出当前异常，要么抛出新异常。前面的 catch 语句没有抛出任何内容，因此 C++ 运行时会自动重新抛出当前异常。以下是使用 MyClass 的一个简单函数：

```cpp
int main()
{
    try {
        MyClass m;
    } catch (const exception& e) {
        println(cerr, "main() caught: '{}'", e.what());
    }
}
```

输出如下：

```
function-try-block caught: 'Exception by SubObject ctor'
main() caught: 'Exception by SubObject ctor'
```

