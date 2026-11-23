

void operator delete[] (void* ptr, const nothrow_t&) noexcept;
void operator delete(void* p, void*) noexcept;
void operator delete[] (void* p, void*) noexcept;

## 重载 operator new 和 operator delete

如果你愿意，实际上可以替换全局 operator new 和 operator delete 例程。程序中的每个 new 表达式和 delete 表达式都会调用这些函数，除非单个类中有更具体的例程。然而，引用 Bjarne Stroustrup 的话，“...替换全局 operator new 和 operator delete 并非胆小者所为。”（The C++ Programming Language, Third Edition, Addison-Wesley, 1997）。我们也不推荐这样做！

> 如果你不听我们的建议，决定替换全局 operator new，请记住，不能在 operator 中放入任何会调用 new 的代码：这会导致无限循环。例如，你不能用 cout 向控制台写入消息。

更有用的技术是为特定类重载 operator new 和 operator delete。这些重载的操作符仅在分配和释放该特定类的对象时才会被调用。下面是一个重载 operator new 和 operator delete 的四种非 placement 形式的类示例：

```
#include <new>
class MemoryDemo
{
public:
    MemoryDemo() {}
    virtual ~MemoryDemo() {}
    void* operator new(std::size_t size);
    void operator delete(void* ptr) noexcept;
    void* operator new[](std::size_t size);
    void operator delete[](void* ptr) noexcept;
    void* operator new(std::size_t size, const std::nothrow_t&) noexcept;
    void operator delete(void* ptr, const std::nothrow_t&) noexcept;
    void* operator new[](std::size_t size, const std::nothrow_t&) noexcept;
    void operator delete[](void* ptr, const std::nothrow_t&) noexcept;
};
```

代码片段来自 Memory\MemoryDemo.b

下面是这些操作符的简单实现，它们将参数传递给操作符的全局版本。请注意，nothrow 实际上是 nothrow_t 类型的变量：

```cpp
void* MemoryDemo::operator new(size_t size)
{
    cout << "operator new" << endl;
    return ::operator new(size);
}
```

```cpp
void MemoryDemo::operator delete(void* ptr) noexcept
{
    cout << "operator delete" << endl;
    ::operator delete(ptr);
}
void* MemoryDemo::operator new[](size_t size)
{
    cout << "operator new[]" << endl;
    return ::operator new[](size);
}
void MemoryDemo::operator delete[](void* ptr) noexcept
{
    cout << "operator delete[]" << endl;
    ::operator delete[](ptr);
}
void* MemoryDemo::operator new(size_t size, const nothrow_t&) noexcept
{
    cout << "operator new nothrow" << endl;
    return ::operator new(size, nothrow);
}
void MemoryDemo::operator delete(void* ptr, const nothrow_t&) noexcept
{
    cout << "operator delete nothrow" << endl;
    ::operator delete[](ptr, nothrow);
}
void* MemoryDemo::operator new[](size_t size, const nothrow_t&) noexcept
{
    cout << "operator new[] nothrow" << endl;
    return ::operator new[](size, nothrow);
}
void MemoryDemo::operator delete[](void* ptr, const nothrow_t&) noexcept
{
    cout << "operator delete[] nothrow" << endl;
    ::operator delete[](ptr, nothrow);
}
```

代码片段来自 Memory\MemoryDemo.cpp

下面是一些以多种方式分配和释放该类对象的代码：

![](img/54b594caaf7430c479dc1b5dd490a4e6_709_0.png)

```cpp
MemoryDemo* mem = new MemoryDemo();
delete mem;
mem = new MemoryDemo[10];
delete [] mem;
mem = new (nothrow) MemoryDemo();
delete mem;
mem = new (nothrow) MemoryDemo[10];
delete [] mem;
```

代码片段来自 Memory\MemoryDemoTest.cpp

下面是运行程序的输出：

```
operator new
operator delete
operator new[]
operator delete[]
operator new nothrow
operator delete nothrow
operator new[] nothrow
operator delete[] nothrow
```

`operator new` 和 `operator delete` 的这些实现显然很平凡，也不太有用。它们仅旨在让你了解语法，以防你将来想实现非平凡版本。

> 无论何时重载 `operator new`，都要重载相应形式的 `operator delete`。否则，内存将按你指定的方式分配，但按内置语义释放，这可能不兼容。

重载 `operator new` 的所有各种形式可能看起来有些过度。但是，这样做通常是个好主意，以防止内存分配不一致。如果你不想提供实现，可以将函数声明为 `protected` 或 `private`，以防止任何人使用它。

> 重载 `operator new` 的所有形式，或者为不想使用的形式提供没有实现的私有声明。

## 带额外参数的 operator new 和 operator delete 重载

除了重载 `operator new` 的标准形式外，你还可以编写带有额外参数的自定义版本。例如，下面是 MemoryDemo 类，展示了带有额外整数参数的额外 `operator new` 和 `operator delete`：

![](img/54b594caaf7430c479dc1b5dd490a4e6_710_0.png)

```cpp
#include <new>
class MemoryDemo
{
    public:
        // Omitted for brevity
        void* operator new(std::size_t size, int extra);
        void operator delete(void* ptr, int extra) noexcept;
};
```

实现如下：

```cpp
void* MemoryDemo::operator new(size_t size, int extra)
{
    cout << "operator new with extra int arg" << endl;
    return ::operator new(size);
}
void MemoryDemo::operator delete(void* ptr, int extra) noexcept
{
    cout << "operator delete with extra int arg" << endl;
    return ::operator delete(ptr);
}
```

代码片段来自 Memory\MemoryDemo.cpp

当你编写带有额外参数的重载 operator new 时，编译器会自动允许相应的 new 表达式。因此，你现在可以编写如下代码：

```cpp
MemoryDemo* memp = new(5) MemoryDemo();
delete memp;
```

代码片段来自 Memory\MemoryDemoTest.cpp

传递给 new 的额外参数是使用函数调用语法传递的（如 nothrow new）。这些额外参数可用于向内存分配例程传递各种标志或计数器。例如，某些运行时库在调试模式下使用此功能来提供分配对象的文件名和行号，以便在发生内存泄漏时，可以识别出执行分配的有问题的行。

当你定义带有额外参数的 operator new 时，还应定义带有相同额外参数的相应 operator delete。你不能自己调用带有额外参数的这个 operator delete，但只有在你使用带有额外参数的 operator new 且对象的构造函数抛出异常时，它才会被调用。

operator delete 的另一种形式会为你提供应释放的内存大小以及指针。只需为 operator delete 声明带有额外 size 参数的原型即可。

如果你的类声明了两个相同的 operator delete 版本，只是其中一个带有 size 参数而另一个没有，那么不带 size 参数的版本将始终被调用。如果你想使用带有 size 的版本，只编写那个版本。

你可以独立地为任何版本的 operator delete 替换为带有 size 参数的版本。下面是 MemoryDemo 类定义，其中第一个 operator delete 已修改为获取要删除的内存大小：

![](img/54b594caaf7430c479dc1b5dd490a4e6_712_0.png)

```cpp
#include <new>
class MemoryDemo
{
public:
    MemoryDemo() {}
    virtual ~MemoryDemo() {}
    void* operator new(std::size_t size);
    void operator delete(void* ptr, std::size_t size) noexcept;
};
    // Omitted for brevity
```

代码片段来自 Memory\MemoryDemo.b

此 operator delete 的实现调用全局参数，因为没有带有 size 参数的全局 operator delete：

![](img/54b594caaf7430c479dc1b5dd490a4e6_712_1.png)

```cpp
void MemoryDemo::operator delete(void* ptr, size_t size) noexcept
{
    cout << "operator delete with size" << endl;
    ::operator delete(ptr);
}
```

代码片段来自 Memory\MemoryDemo.cpp

此功能仅在你为类编写复杂的内存分配和释放方案时才有用。

## C++11 显式删除/默认化 operator new 和 operator delete

第 6 章展示了如何显式删除或默认化构造函数或赋值操作符。显式删除或默认化不仅限于构造函数和赋值操作符。例如，下面的类删除了 operator new 和 new[]，这意味着该类不能使用 new 或 new[] 动态创建：

![](img/54b594caaf7430c479dc1b5dd490a4e6_712_2.png)

```cpp
#include <new>
class MyClass
{
public:
    void* operator new(std::size_t size) = delete;
    void* operator new[](std::size_t size) = delete;
};
```

代码片段来自 Memory\ExplicitDelete\ExplicitDelete.cpp

