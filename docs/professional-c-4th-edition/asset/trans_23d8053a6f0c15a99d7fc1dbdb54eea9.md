
提供对象分配所在的文件名和行号，以便在发生内存泄漏时，可以识别出执行分配操作的那一行代码。

作为示例，以下是为 MemoryDemo 类添加的带额外整数参数的 `operator new` 和 `operator delete` 的原型：

```cpp
void* operator new(size_t size, int extra);
void operator delete(void* ptr, int extra) noexcept;
```

实现如下：

```cpp
void* MemoryDemo::operator new(size_t size, int extra)
{
    cout << "operator new with extra int: " << extra << endl;
    return ::operator new(size);
}
void MemoryDemo::operator delete(void* ptr, int extra) noexcept
{
    cout << "operator delete with extra int: " << extra << endl;
    return ::operator delete(ptr);
}
```

当你编写带额外参数的重载 `operator new` 时，编译器会自动允许相应的 new 表达式。传递给 `new` 的额外参数采用函数调用语法传递（与 nothrow 版本类似）。因此，你现在可以编写如下代码：

```cpp
MemoryDemo* memp = new(5) MemoryDemo();
memp;
```

输出如下：

```
operator new with extra int: 5
operator delete
```

当你定义带额外参数的 operator new 时，还应定义带相同额外参数的相应 operator delete。你不能自己调用带额外参数的这个 operator delete，它仅在你使用带额外参数的 operator new 且对象的构造函数抛出异常时才会被调用。

## 以内存大小作为参数重载 operator delete

`operator delete` 的另一种形式除了指针外，还会提供应释放的内存大小。只需为 `operator delete` 声明带额外 size 参数的原型即可。

> 警告 如果你的类声明了两个几乎相同的 `operator delete` 版本，唯一区别是其中一个带 size 参数而另一个不带，那么不带 size 参数的版本将始终被调用。如果你希望使用带 size 参数的版本，请只编写那个版本。

你可以独立地为 operator delete 的任何版本替换为带 size 参数的版本。以下是 MemoryDemo 类定义，其中第一个 operator delete 已修改为接受要删除的内存大小：

```cpp
class MemoryDemo
{
public:
    // Omitted for brevity
    void* operator new(size_t size);
    void operator delete(void* ptr, size_t size) noexcept;
    // Omitted for brevity
};
```

这个 operator delete 的实现会调用不带 size 参数的全局 operator delete，因为没有带 size 参数的全局 operator delete：

```cpp
void MemoryDemo::operator delete(void* ptr, size_t size) noexcept
{
    cout << "operator delete with size " << size << endl;
    ::operator delete(ptr);
}
```

只有在为你的类编写复杂的内存分配和释放方案时，此功能才有用。

## 总结

本章总结了运算符重载的理由，并为重载各类运算符提供了示例和解释。希望本章让你体会到它所赋予的强大功能。在整本书中，运算符重载被用来提供抽象和易于使用的类接口。

现在是时候开始深入学习 C++ 标准库了。下一章将从 C++ 标准库提供的功能概览开始，随后是深入探讨库中特定功能的章节。

## 16

## C++ 标准库概览

## 本章内容

- 标准库中贯穿的编码原则
- 标准库提供的功能类型

## 本章 WROX.COM 下载

请注意，本章的所有代码示例均可在本书网站 www.wrox.com/go/proc++4e 的“下载代码”选项卡中，作为本章代码下载的一部分获得。

作为 C++ 程序员，你将使用的最重要的库是 C++ 标准库。顾名思义，该库是 C++ 标准的一部分，因此任何符合标准的编译器都应包含它。标准库并非单一结构：它包含几个不同的组件，其中一些你可能已经在使用。你甚至可能曾以为它们是核心语言的一部分。所有标准库类和函数都在 `std` 命名空间或其子命名空间中声明。

C++ 标准库的核心是其泛型容器和算法。有些人仍然将库的这个子集称为标准模板库，简称 STL，因为它最初基于一个名为标准模板库的第三方库，该库大量使用了模板。然而，STL 并非 C++ 标准本身定义的术语，因此本书不使用它。标准库的强大之处在于，它以一种方式提供泛型容器和泛型算法，使得大多数算法可以在大多数容器上工作，无论容器存储什么类型的数据。性能是标准库非常重要的一个方面。目标是使标准库容器和算法的速度与手写代码一样快，甚至更快。

C++17 标准库还包含 C11 标准中的大部分 C 头文件，但使用了新名称。1 例如，你可以通过包含 <cstdio> 来访问 C 头文件 <stdio.h> 中的功能，这也会将所有内容放入 std 命名空间。C++17 已弃用使用 C 头文件 <complex.h>、<cxxcomplex>、<tgmath.h> 和 <ctgmath>。这些头文件不包含任何 C 功能，只是从其他 C++ 头文件（<complex> 和 <cmath>）中包含等效功能。C 头文件 <iso646.h>、<stdalign.h>、<stdbool.h> 及其 <cxx> 等价物在 C++ 中毫无用处，因为它们定义的宏在 C++ 中是关键字。

> 注意 不鼓励使用 C 头文件提供的任何功能，而应优先使用真正的 C++ 功能。

希望声称精通 C++ 语言的程序员应熟悉标准库。你可以将标准库容器和算法融入自己的程序，而不是编写和调试自己的版本，从而节省大量时间和精力。现在正是掌握这个标准库的时候。

本章是关于标准库的第一章，对可用功能进行了总体概述。接下来的几章将更详细地介绍标准库的几个方面，包括容器、迭代器、泛型算法、预定义函数对象类、正则表达式、文件系统支持、随机数生成等更多内容。我还讨论了定制和扩展库。

尽管本章及后续章节内容深入，但标准库庞大，本书无法详尽覆盖。你应该阅读这些章节来了解标准库，但请记住，它们并未提及各类提供的每个方法和数据成员，也未展示每个算法的原型。附录 C 提供了标准库中所有头文件的摘要。如需完整的功能参考，请查阅标准库参考资料，例如“C++ 标准库快速参考”一书，或在线资源 http://www.cppreference.com/ 或 http://www.cplusplus.com/reference/。

## 编码原则

标准库大量使用了名为模板和运算符重载的 C++ 特性。

## 模板的使用

模板用于支持泛型编程。它们使得可以编写能够处理各种对象的代码，即使这些对象在编写代码时对程序员来说是未知的。编写模板代码的程序员有义务指定定义这些对象的类的要求；例如，它们必须具有比较运算符、拷贝构造函数或其他被认为合适的成员，并确保编写的代码仅使用这些所需的功能。创建对象的程序员有义务提供模板编写者所要求的那些运算符和方法。

*C11 头文件 <stdatomic.h>、<stdnoreturn.h>、<threads.h> 及其 <cxx> 等价物未包含在 C++ 标准中。
