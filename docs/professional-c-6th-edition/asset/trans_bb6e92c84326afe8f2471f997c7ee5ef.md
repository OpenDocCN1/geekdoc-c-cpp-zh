
以下是实现：

```cpp
CopyAndSwap::~CopyAndSwap() { /* Implementation of destructor. */ }
CopyAndSwap::CopyAndSwap(const CopyAndSwap& src)
{
    // This copy constructor can first delegate to a non-copy constructor
    // if any resource allocations have to be done. See the Spreadsheet
    // implementation in Chapter 9 for an example.
    // Make a copy of all data members...
}
void swap(CopyAndSwap& first, CopyAndSwap& second) noexcept
{
    first.swap(second);
}
void CopyAndSwap::swap(CopyAndSwap& other) noexcept
{
    using std::swap;
    // Swap each data member, for example:
    // swap(m_data, other.m_data);
}
CopyAndSwap& CopyAndSwap::operator=(const CopyAndSwap& rhs)
{
    // Copy-and-swap idiom.
    auto copy { rhs }; // Do all the work in a temporary instance.
    swap(copy); // Commit the work with only non-throwing operations.
    return *this;
}
```

有关更详细的讨论，请参阅第 9 章。

# 抛出和捕获异常

如果你曾在一个不使用异常（实在不应该！）的团队工作过，或者你已经习惯了 Java 风格的异常，那么 C++ 语法可能会让你感到陌生。下面是一个使用内置异常类 `std::runtime_error` 的复习。在大多数大型程序中，你会编写自己的异常类。

```cpp
import std;
using namespace std;
void throwIf(bool should)
{
    if (should) {
        throw runtime_error { "Here's my exception" };
    }
}
int main()
{
    try {
        throwIf(false); // Doesn't throw.
        throwIf(true); // Throws.
    } catch (const runtime_error& e) {
        print(cerr, "Caught exception: {}"s, e.what());
        return 1;
    }
}
```

第 14 章，“处理错误，”更详细地讨论了异常。

# 编写类模板

模板语法可能令人困惑。模板拼图中最容易被遗忘的部分是，使用类模板的代码需要能够看到类模板定义以及成员函数实现。函数模板也是如此。实现这一目标的一种技术是，直接将类成员函数实现放在包含类模板定义的接口文件中。以下示例演示了这一点，并实现了一个包装对象引用并包含 getter 的类模板。以下是模块接口文件：

```cpp
export module simple_wrapper;

export template <typename T>
class SimpleWrapper
{
public:
    explicit SimpleWrapper(T& object) : m_object { object } {}
    T get() const { return m_object; }

private:
    T& m_object;
};
```

代码可以按以下方式测试：

```cpp
import simple_wrapper;
import std;
using namespace std;

int main()
{
    // Try wrapping an integer.
    int i { 7 };
    SimpleWrapper intWrapper { i }; // Using CTAD.
    // Or without class template argument deduction (CTAD).
    SimpleWrapper<int> intWrapper2 { i };
    i = 2;
    println("wrapped value is {}"s, intWrapper.get());
    println("wrapped value is {}"s, intWrapper2.get());

    // Try wrapping a string.
    string str { "test" };
    SimpleWrapper stringWrapper { str };
    str += "ing";
    println("wrapped value is {}"s, stringWrapper.get());
}
```

有关模板的详细信息，请参见第 12 章，“使用模板编写泛型代码，”和第 26 章，“高级模板。”

# 约束模板参数

使用概念，你可以对类和函数模板的模板参数施加约束。例如，以下代码片段将前一节中 SimpleWrapper 类模板的模板类型参数 T 约束为浮点类型或整型类型。为 T 指定不满足这些约束的类型会导致编译错误。

```cpp
import std;

export template <typename T> requires (std::floating_point<T> || std::integral<T>)
class SimpleWrapper
{
public:
    explicit SimpleWrapper(T& object) : m_object { object } { }
    T& get() const { return m_object; }

private:
    T& m_object;
};
```

第 12 章详细解释了概念。

# 写入文件

以下程序将消息输出到文件，然后重新打开文件并追加另一条消息。更多详细信息请参见第 13 章，“揭秘 C++ I/O。”

```cpp
import std;

using namespace std;

int main()
{
    ofstream outputFile { "FileWrite.out" };
    if (outputFile.fail()) {
        print(cerr, "Unable to open file for writing.");
        return 1;
    }

    outputFile << "Hello!" << endl;
    outputFile.close();

    ofstream appendFile { "FileWrite.out", ios_base::app };
    if (appendFile.fail()) {
        print(cerr, "Unable to open file for appending.");
        return 2;
    }
    appendFile << "World!" << endl;
}
```

# 从文件读取

文件输入的详细信息在第 13 章中讨论。以下是一个文件读取基础的快速示例程序。它读取上一节程序写入的文件，并一次输出一个由空格分隔的标记。

```cpp
import std;
using namespace std;
int main()
{
    ifstream inputFile { "FileWrite.out" };
    if (inputFile.fail()) {
        print(cerr, "Unable to open file for reading.");
        return 1;
    }
    string nextToken;
    while (inputFile >> nextToken) {
        println("Token: {}", nextToken);
    }
}
```

以下通过一次对 `getline()` 的调用读取整个文本文件。这不适用于二进制文件，因为它们的内容可能包含 `\0` 字符。

```cpp
string fileContents;
getline(inputFile, fileContents, '\0');
println("{}", fileContents);
```

另一种方法是使用 `istreambuf_iterator`（参见第 17 章，“理解迭代器和 Ranges 库”）：

```cpp
string fileContents {
    istreambuf_iterator<char> { inputFile },
    istreambuf_iterator<char> { }
};
println("{}", fileContents);
```

## 一定有更好的方法

当你阅读这段文字时，全世界成千上万的 C++ 程序员正在解决已经被解决过的问题。圣何塞某个隔间里的人正在从头开始编写使用引用计数的智能指针实现。地中海岛屿上的一位年轻程序员正在设计一个类层次结构，该结构将从使用 mixin 类中获益匪浅。

作为一名专业的 C++ 程序员，你应该花更少的时间重复造轮子，而花更多的时间以新方式应用可重用的概念。本节提供了一些通用方法的示例，你可以直接将其应用于自己的程序，或根据需要进行定制。

## 资源获取即初始化

资源获取即初始化（RAII）是一个简单而强大的概念。它用于获取某些资源的所有权，并在 RAII 实例超出作用域时自动释放这些已获取的资源。初始化和销毁都发生在确定的时间点。基本上，新 RAII 实例的构造函数获取某个资源的所有权，并用该资源初始化实例，这就是为什么它被称为资源获取即初始化。当 RAII 实例被销毁时，析构函数会自动释放已获取的资源。

以下是一个 File RAII 类的示例，它安全地包装 C 样式文件句柄（`std::FILE`），并在 RAII 实例超出作用域时自动关闭文件。RAII 类还提供 `get()`、`release()` 和 `reset()` 成员函数，其行为与某些标准库类（如 `std::unique_ptr`）上的相同成员函数类似。RAII 类通常禁止拷贝构造和拷贝赋值；因此，此实现删除了这些成员。

```cpp
import std;

class File final
{
public:
    explicit File(std::FILE* file) : m_file { file } { }
    ~File() { reset(); }

    // Prevent copy construction and copy assignment.
    File(const File& src) = delete;
    File& operator=(const File& rhs) = delete;

    // Allow move construction.
    File(File&& src) noexcept : m_file { std::exchange(src.m_file, nullptr) }
    { }

    // Allow move assignment.
    File& operator=(File&& rhs) noexcept
    {
        if (this != &rhs)
        {
            reset();
            m_file = std::exchange(rhs.m_file, nullptr);
        }
        return *this;
    }

    // get(), release(), and reset()
    std::FILE* get() const noexcept { return m_file; }

    [[nodiscard]] std::FILE* release() noexcept
    {
        return std::exchange(m_file, nullptr);
    }

    void reset(std::FILE* file = nullptr) noexcept
    {
        if (m_file) { std::fclose(m_file); }
        m_file = file;
    }

private:
    std::FILE* m_file { nullptr };
};
```

它可以按以下方式使用：

```cpp
File myFile { std::fopen("input.txt", "r"); }
```
