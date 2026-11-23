

旨在克服一个令人恼怒的特性或语言缺陷。有时，设计技巧是一段代码，你在许多不同的程序中使用它来解决常见的 C++ 问题。

设计技巧是 C++ 惯用法，它们不一定是语言的内置部分，但仍被频繁使用。本章第一部分介绍了 C++ 中常见的语言特性，但你可能已经忘记了语法。这些材料是复习内容，但在语法记不住时，它也是一个有用的参考工具。涵盖的主题包括以下内容：

- 从头开始编写类
- 通过从类派生来扩展类
- 编写 lambda 表达式
- 实现 copy-and-swap 惯用法
- 抛出和捕获异常
- 定义类模板
- 约束类和函数模板参数
- 写入文件
- 从文件读取

本章第二部分侧重于基于 C++ 语言特性的更高级别技术。这些技术为完成日常编程任务提供了更好的方法。主题包括以下内容：

- 资源获取即初始化 (RAII)
- 双重分派技术
- 混入类

本章最后介绍了框架，这是一种极大地简化大型应用程序开发的编码技术。

## “我永远记不住如何...”

第 1 章“C++ 与标准库速成课”解释说，C++ 标准规范超过 2,000 页长。标准定义了大量关键字和非常多的语言特性。不可能全部记住。即使是 C++ 专家有时也需要查阅资料。考虑到这一点，本节介绍了几乎所有 C++ 程序中都会用到的编码技术示例。当你记得概念但忘记了语法时，请参阅以下各节以复习。

### .. 编写类

不记得如何开始？没问题——这里是模块接口文件中定义的 `Simple` 类的定义：

```
export module simple;

// A simple class that illustrates class definition syntax.
export class Simple
{
public:
    Simple();                                        // Constructor
    virtual ~Simple() = default;                     // Defaulted virtual destructor

    // Disallow copy construction and copy assignment.
    Simple(const Simple& src) = delete;
    Simple& operator=(const Simple& rhs) = delete;

    // Explicitly default move constructor and move assignment operator.
    Simple(Simple&& src) = default;
    Simple& operator=(Simple&& rhs) = default;

    virtual void publicMemberFunction();             // Public member function
    int m_publicInteger;                             // Public data member

protected:
    virtual void protectedMemberFunction();          // Protected member function
    int m_protectedInteger { 41 };                   // Protected data member

private:
    virtual void privateMemberFunction();            // Private member function
    int m_privateInteger { 42 };                     // Private data member
    static constexpr int Constant { 2 };             // Private constant
    static inline int ms_staticInt { 3 };            // Private static data member
};
```

> 注意 此类定义展示了一些可能但不推荐的做法。在你自己的类定义中，应避免拥有公共或受保护的数据成员。类应该封装其数据；因此，你应将数据成员设为私有，并提供公共或受保护的 getter 和 setter 成员函数。

如第 10 章“发现继承技术”中所述，如果你的类旨在作为其他类的基类，则必须至少将析构函数设为虚函数。允许将析构函数设为非虚函数，但那样的话，我建议将类标记为 final，以便其他类无法从中派生。如果你只想将析构函数设为虚函数，但不需要在析构函数内部编写任何代码，则可以显式地将其默认化，如 Simple 类示例所示。

此示例还演示了你可以显式删除或默认特殊成员函数。复制构造函数和复制赋值运算符被删除以防止意外复制，而移动构造函数和移动赋值运算符则被显式默认化。

接下来，这是模块实现文件：

```
module simple;

Simple::Simple() : m_publicInteger { 40 }
{
// Implementation of constructor
}
void Simple::publicMemberFunction() { /* Implementation */ }
void Simple::protectedMemberFunction() { /* Implementation */ }
void Simple::privateMemberFunction() { /* Implementation */ }
```

> 注意 类成员函数定义也可以直接出现在模块接口中，如下一节所示。你不需要将类拆分为模块接口文件和模块实现文件。

第 8 章“掌握类与对象的熟练技巧”和第 9 章“精通类与对象”提供了编写自定义类的所有详细信息。

### ...从现有类派生

要从现有类派生，你需要声明一个扩展另一个类的新类。这里是名为 DerivedSimple 的类的定义，它从 Simple 派生，并在 derived_simple 模块中定义：

```
export module derived_simple;

export import simple;

// A class derived from the Simple class.
export class DerivedSimple : public Simple
{
public:
    DerivedSimple() : Simple() { // Constructor
        /* Implementation of constructor */ }
    void publicMemberFunction() override // Overridden member function
    {
        // Implementation of overridden member function
        Simple::publicMemberFunction(); // Access the base class implementation
    }
    virtual void anotherMemberFunction() // New member function
    { /* Implementation of new member function */ }
};
```

有关继承技术的详细信息，请参阅第 10 章。

### ...编写 Lambda 表达式

Lambda 表达式允许你编写小型匿名内联函数。它们与 C++ 标准库算法结合使用时尤其强大。以下代码片段展示了一个示例。它使用 count_if() 算法和 Lambda 表达式来计算 vector 中偶数值的数量。此外，Lambda 表达式通过引用从其封闭作用域中捕获 callCount 变量，以跟踪其被调用的次数。

```
vector values { 1, 2, 3, 4, 5, 6, 7, 8, 9 };
int callCount { 0 };
auto evenCount { ranges::count_if(values,
                                  [callCount](int value) {
                                      ++callCount;
                                      return value % 2 == 0;
                                  })};
println("There are {} even elements in the vector.", evenCount);
println("Lambda was called {} times.", callCount);
```

第 19 章“函数指针、函数对象和 Lambda 表达式”详细讨论了 Lambda 表达式。

### ..使用 copy-and-swap 惯用法

copy-and-swap 惯用法在第 9 章中有详细讨论。它是一种用于在对象上实现可能抛出异常的操作的惯用法，该操作提供强异常安全保证，即全有或全无。你只需创建对象的副本，修改该副本（可能是复杂算法，可能抛出异常），最后，当没有抛出异常时，使用不抛出异常的 swap() 将副本与原始对象交换。赋值运算符是可以使用 copy-and-swap 惯用法的操作示例。你的赋值运算符首先创建源对象的局部副本，然后仅使用不抛出异常的 swap() 实现将此副本与当前对象交换。

以下是用于复制赋值运算符的 copy-and-swap 惯用法的简洁示例。该类定义了复制构造函数、复制赋值运算符和标记为 noexcept 的 swap() 成员函数。

```
export module copy_and_swap;

export class CopyAndSwap final
{
    public:
    CopyAndSwap() = default;
    ~CopyAndSwap(); // Destructor

    CopyAndSwap(const CopyAndSwap& rhs); // Copy constructor
    CopyAndSwap& operator=(const CopyAndSwap& rhs); // Copy assignment operator

    void swap(CopyAndSwap& other) noexcept; // noexcept swap() member function

    private:
    // Private data members...
};
// Standalone noexcept swap() function
export void swap(CopyAndSwap& first, CopyAndSwap& second) noexcept;
```

