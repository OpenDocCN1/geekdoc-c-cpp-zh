

有时你可能认为你的代码正在正确释放动态分配的内存。不幸的是，它在所有情况下很可能都不正确。请看下面的函数：

```cpp
void couldBeLeaky()
{
    Simple* mySimplePtr = new Simple();
    mySimplePtr->go();
    delete mySimplePtr;
}
```

这个函数动态分配一个 Simple 对象，使用该对象，然后正确调用 delete。然而，在这个例子中你仍然可能发生内存泄漏！如果 go() 方法抛出异常，delete 的调用永远不会执行，从而导致内存泄漏。

在这两种情况下，你都应该使用 unique_ptr。该对象不会被显式删除，但当 unique_ptr 实例超出作用域时（在函数结束时，或因为抛出异常），它会在析构函数中自动释放 Simple 对象：

```cpp
void notLeaky()
{
    auto mySimpleSmartPtr = make_unique<Simple>();
    mySimpleSmartPtr->go();
}
```

这段代码使用 C++14 的 make_unique()，配合 auto 关键字，因此你只需指定一次指针的类型（本例中为 Simple）。如果 Simple 构造函数需要参数，则将它们放在 make_unique() 调用的括号之间。

如果你的编译器尚不支持 make_unique()，可以按如下方式创建 unique_ptr。请注意，Simple 需要提及两次：

```cpp
unique_ptr<Simple> mySimpleSmartPtr(new Simple());
```

在 C++17 之前，你必须使用 make_unique()，不仅是因为你只需指定一次类型，还因为安全性原因！请考虑以下对 foo() 的调用：foo(unique_ptr<Simple>(new Simple()), unique_ptr<Bar>(new Bar(data())));

如果 Simple 或 Bar 的构造函数，或 data() 函数抛出异常，取决于你的编译器优化，Simple 或 Bar 对象很可能会泄漏。使用 make_unique()，则不会有任何泄漏：

```cpp
foo(make_unique<Simple>(), make_unique<Bar>(data()))
```

在 C++17 中，对 foo() 的两次调用都是安全的，但我仍然推荐使用 make_unique()，因为它能产生更易读的代码。

> **注意** 始终使用 make_unique() 来创建 unique_ptr。

## 使用 unique_ptr

标准智能指针最大的特点之一是，它们能带来巨大好处，而无需用户学习大量新语法。智能指针仍然可以像普通指针一样解引用（使用 * 或 ->）。例如，在前面的示例中，-> 运算符用于调用 go() 方法：

```
mySimpleSmartPtr->go();
```

与普通指针一样，你也可以这样写：

```
(*mySimpleSmartPtr).go();
```

get() 方法可用于直接访问底层指针。这在将指针传递给需要原始指针的函数时很有用。例如，假设你有以下函数：

```
void processData(Simple* simple) { /* Use the simple pointer... */ }
```

然后你可以这样调用它：

```
auto mySimpleSmartPtr = make_unique<Simple>();
processData(mySimpleSmartPtr.get());
```

你可以使用 reset() 释放 unique_ptr 的底层指针，并可选地将其更改为另一个指针。例如：

```
mySimpleSmartPtr.reset(); // Free resource and set to nullptr
mySimpleSmartPtr.reset(new Simple()); // Free resource and set to a new
// Simple instance
```

你可以使用 release() 将底层指针与 unique_ptr 分离。release() 方法返回指向资源的底层指针，然后将智能指针设置为 nullptr。实际上，智能指针失去了资源的所有权，因此你在使用完资源后有责任释放它。例如：

```
Simple* simple = mySimpleSmartPtr.release(); // Release ownership
// Use the simple pointer...
delete simple;
simple = nullptr;
```

因为 unique_ptr 表示独占所有权，所以它不能被复制！使用 std::move() 实用程序（在第 9 章中讨论），可以使用移动语义将一个 unique_ptr 移动到另一个。这用于显式移动所有权，如本示例所示：

```
class Foo
{
public:
    Foo(unique_ptr<int> data) : mData(move(data)) { }
private:
    unique_ptr<int> mData;
};

auto myIntSmartPtr = make_unique<int>(42);
Foo f(move(myIntSmartPtr));
```

## unique_ptr 与 C 风格数组

unique_ptr 适合存储动态分配的旧 C 风格数组。以下示例创建一个 unique_ptr，用于保存包含十个整数的动态分配的 C 风格数组：

```
auto myVariableSizedArray = make_unique<int[]>(10);
```

尽管可以使用 unique_ptr 来存储动态分配的 C 风格数组，但建议改用标准库容器，例如 std::array 或 std::vector。

## 自定义删除器

默认情况下，unique_ptr 使用标准 new 和 delete 运算符来分配和释放内存。你可以按如下方式更改此行为：

```
int* malloc_int(int value)
{
    int* p = (int*)malloc(sizeof(int));
    *p = value;
    return p;
}

int main()
{
    unique_ptr<int, decltype(free)*> myIntSmartPtr(malloc_int(42), free);
    return 0;
}
```

这段代码使用 malloc_int() 为整数分配内存。unique_ptr 通过调用标准 free() 函数来释放内存。如前所述，在 C++ 中你永远不应该使用 malloc()，而应该使用 new。但是，unique_ptr 的此功能可用，因为它对于管理不仅仅是内存的其他资源很有用。例如，当 unique_ptr 超出作用域时，它可以用于自动关闭文件或网络套接字或任何东西。

不幸的是，unique_ptr 的自定义删除器语法有点笨拙。你需要将自定义删除器的类型指定为模板类型参数。在本示例中，使用了 decltype(free)，它返回 free() 的类型。模板类型参数应为指向函数的指针的类型，因此会追加一个 *，如 decltype(free)*。与 shared_ptr 一起使用自定义删除器要容易得多。下一节关于 shared_ptr 的内容演示了如何使用 shared_ptr 在超出作用域时自动关闭文件。

## shared_ptr

你以与 unique_ptr 类似的方式使用 shared_ptr。要创建一个，请使用 make_shared()，这比直接创建 shared_ptr 更高效。以下是一个示例：

```
auto mySimpleSmartPtr = make_shared<Simple>();
```

> **警告** 始终使用 make_shared() 来创建 shared_ptr。

从 C++17 开始，`shared_ptr` 也可以用于存储指向动态分配的旧 C 风格数组的指针，就像你可以使用 `unique_ptr` 所做的那样。在 C++17 之前这是不可能的。但是，尽管在 C++17 中现在可以这样做，但仍建议使用标准库容器而不是 C 风格数组。

`shared_ptr` 也支持 `get()` 和 `reset()` 方法，就像 `unique_ptr` 一样。唯一的区别是，在调用 `reset()` 时，由于引用计数，只有在最后一个 `shared_ptr` 被销毁或重置时，底层资源才会被释放。请注意，`shared_ptr` 不支持 `release()`。你可以使用 `use_count()` 来获取共享同一资源的 `shared_ptr` 实例数量。

与 `unique_ptr` 一样，`shared_ptr` 默认使用标准 `new` 和 `delete` 运算符来分配和释放内存，或者在使用 C++17 存储 C 风格数组时使用 `new[]` 和 `delete[]`。你可以按如下方式更改此行为：

```cpp
// Implementation of malloc() as before.
shared_ptr<int> mySmartPtr(malloc_int(42), free);
```

如你所见，你不需要将自定义删除器的类型指定为模板类型参数，因此这比与 `unique_ptr` 一起使用自定义删除器要容易得多。

以下示例使用 `shared_ptr` 来存储文件指针。当 `shared_ptr` 被重置时（在此例中，当它超出作用域时），文件指针会通过调用 `CloseFile()` 自动关闭。请注意，C++ 有用于处理文件的合适面向对象类（参见第 13 章）。这些类已经自动关闭它们的文件。本示例使用旧的 C 函数 `fopen()` 和 `fclose()`，只是为了演示 `shared_ptr` 除了纯内存之外还可以用于什么：

```cpp
void CloseFile(FILE* filePtr)
{
    if (filePtr == nullptr)
    {
        return;
    }
    fclose(filePtr);
    cout << "File closed." << endl;
}
int main()
{
    FILE* f = fopen("data.txt", "w");
    shared_ptr<FILE> filePtr(f, CloseFile);
    if (filePtr == nullptr)
    {
        cerr << "Error opening file." << endl;
    }
    else
    {
        cout << "File opened." << endl;
        // Use filePtr
    }
    return 0;
}
```

## 转换 shared_ptr

可用于转换 `shared_ptr` 的函数有 `const_pointer_cast()`、`dynamic_pointer_cast()` 和 `static_pointer_cast()`。C++11 添加了 `reinterpret_pointer_cast()` 到

