

void couldBeLeaky()
{
    Simple* mySimplePtr { new Simple{} };
    mySimplePtr->go();
    delete mySimplePtr;
}

此函数动态分配一个 `Simple` 对象，使用该对象，然后正确调用 `delete`。然而，在这个示例中仍然可能发生内存泄漏！如果 `go()` 成员函数抛出异常，则永远不会执行 `delete` 的调用，从而导致内存泄漏。

相反，你应该使用 `unique_ptr`，通过 `std::make_unique()` 辅助函数创建。`unique_ptr` 是一种通用智能指针，可以指向任何类型的内存。这就是为什么它是一个类模板，而 `make_unique()` 是一个函数模板。两者都需要在尖括号 `< >` 之间指定模板参数，以指定你希望 `unique_ptr` 指向的内存类型。模板在第 12 章中有详细讨论，但理解如何使用智能指针并不需要那些细节。

以下函数使用 `unique_ptr` 代替原始指针。（`Simple` 对象没有被显式删除；但是当 `unique_ptr` 实例超出作用域时（在函数结束时，或因为抛出异常），它会在析构函数中自动释放 `Simple` 对象。）

```
void notLeaky()
{
    auto myUniqueSmartPtr { make_unique<Simple>() };
    myUniqueSmartPtr->go();
}
```

此代码使用 `make_unique()`，配合 `auto` 关键字，因此你只需指定一次指针的类型，本例中为 `Simple`。这是创建 `unique_ptr` 的推荐方式。如果 `Simple` 构造函数需要参数，则将它们作为参数传递给 `make_unique()`。

`make_unique()` 使用值初始化。例如，原始类型会初始化为零，对象会被默认构造。如果你不需要这种值初始化，例如因为你无论如何都会覆盖初始值，那么可以使用 `make_unique_for_overwrite()` 函数跳过值初始化并提高性能，该函数使用默认初始化。对于原始类型，这意味着它们根本不会被初始化，包含内存中该位置原本的内容，而对象仍然会被默认构造。

你也可以通过直接调用其构造函数来创建 `unique_ptr`，如下所示。请注意，现在必须提及两次 `Simple`：

```
unique_ptr<Simple> myUniqueSmartPtr { new Simple{} };
```

如前所述，类模板参数推导（CTAD）通常可以用于让编译器根据传递给类模板构造函数的参数来推导类模板的模板类型参数。例如，它允许你编写 `vector v{1,2}` 而不是 `vector<int> v{1,2}`。CTAD 不适用于 `unique_ptr`，因此你不能省略模板类型参数。

在 C++17 之前，你必须使用 make_unique() 不仅因为它只需指定一次类型，还因为安全原因！考虑对名为 foo() 的函数的以下调用：

```
foo(unique_ptr<Simple> { new Simple{} }, unique_ptr<Bar> { new Bar { data } });
```

如果 Simple 或 Bar 的构造函数，或 data() 函数抛出异常，则取决于编译器优化，可能会泄漏 Simple 或 Bar 对象。使用 make_unique()，则不会有任何泄漏：

```
foo(make_unique<Simple>(), make_unique<Bar>(data))
```

自 C++17 以来，对 foo() 的两次调用都是安全的，但我仍然建议使用 make_unique()，因为它会产生更易读的代码。

> 注意 始终使用 `make_unique()` 创建 `unique_ptr`。

## 使用 unique_ptr

标准智能指针的最大特性之一是，它们在不要求用户学习大量新语法的情况下提供了巨大的好处。智能指针仍然可以像标准指针一样解引用（使用 * 或 ->）。例如，在前面的示例中，-> 运算符用于调用 go() 成员函数：

```
mySimpleSmartPtr->go();
```

与标准指针一样，你也可以这样写：

```
(*mySimpleSmartPtr).go();
```

get() 成员函数可用于直接访问底层指针。这在将指针传递给需要原始指针的函数时很有用。例如，假设你有以下函数：

```
void processData(Simple* simple) { /* Use the simple pointer... */ }
```

然后你可以这样调用它：

```
processData(mySimpleSmartPtr.get());
```

你可以使用 reset() 释放 unique_ptr 的底层指针，并可选择将其更改为另一个指针。示例如下：

```
mySimpleSmartPtr.reset(); // Free resource and set to nullptr
mySimpleSmartPtr.reset(new Simple{}); // Free resource and set to a new
// Simple instance
```

你可以使用 release() 将底层指针与 unique_ptr 断开连接，它返回底层指针到资源，然后将智能指针设置为 nullptr。实际上，智能指针失去了对资源的所有权，因此当你使用完资源后，你有责任释放资源！示例如下：

```
Simple* simple { mySimpleSmartPtr.release() }; // Release ownership
// Use the simple pointer...
delete simple;
simple = nullptr;
```

因为 unique_ptr 表示独占所有权，所以它不能被复制！但是，剧透警告，可以使用移动语义将一个 unique_ptr 移动到另一个，如第 9 章“掌握类和对象”中详细讨论。作为预览，std::move() 实用函数可用于显式移动 unique_ptr 的所有权，如以下代码片段所示。暂时不必担心语法；第 9 章会说清楚。

```
class Foo {
public:
Foo(unique_ptr<int> data) : m_data { move(data) } { }
private:
unique_ptr<int> m_data;
};
```

```
auto myIntSmartPtr { make_unique<int>(42) };
Foo f { move(myIntSmartPtr) };
```

## unique_ptr 和 C 风格数组

unique_ptr 可以存储动态分配的旧式 C 风格数组。以下示例创建一个 unique_ptr，它持有一个动态分配的包含十个整数的 C 风格数组：

```
auto myVariableSizedArray { make_unique<int[]>(10) };
```

myVariableSizedArray 的类型是 unique_ptr<int[]>，并支持使用数组表示法访问其元素。示例如下：

```
myVariableSizedArray[1] = 123;
```

与非数组情况一样，make_unique() 对数组的所有元素使用值初始化，类似于 std::vector。对于原始类型，这意味着初始化为零。可以使用 make_unique_for_overwrite() 函数代替，创建具有默认初始化值的数组，这意味着对于原始类型是未初始化的。请记住，应尽可能避免未初始化的数据，因此请谨慎使用。

尽管可以使用 unique_ptr 存储动态分配的 C 风格数组，但建议改用标准库容器，例如 std::array 或 vector。

## 自定义删除器

默认情况下，unique_ptr 使用标准 new 和 delete 运算符分配和释放内存。你可以更改此行为以使用自己的分配和释放函数。在使用第三方 C 库时，这非常有用。例如，假设你有一个 C 库，要求你使用 my_alloc() 进行分配和 my_free() 进行释放：

```
int* my_alloc(int value) { return new int { value }; }
void my_free(int* p) { delete p; }
```

为了在适当的时间对分配的资源正确调用 my_free()，你可以使用带有自定义删除器的 unique_ptr：

```
unique_ptr<int, decltype(my_free)> myIntSmartPtr { my_alloc(42), my_free };
```

此代码使用 `my_alloc()` 为整数分配内存，`unique_ptr` 通过调用 `my_free()` 函数释放内存。`unique_ptr` 的此功能也可用于管理不仅仅是内存的其他资源。例如，当 `unique_ptr` 超出作用域时，它可以用于自动关闭文件或网络套接字或任何内容。

不幸的是，`unique_ptr` 的自定义删除器语法有点笨拙。你需要将自定义删除器的类型指定为模板类型参数，它应该是接受单个指针作为参数并返回 void 的函数指针类型。在此示例中，使用了 `decltype(&my_free)`，它返回指向函数 `my_free()` 的指针的类型。将自定义删除器与 `shared_ptr` 一起使用更容易。下一节关于 `shared_ptr` 的内容演示了如何使用 `shared_ptr` 在超出作用域时自动关闭文件。

## shared_ptr

有时，多个对象或代码片段需要同一指针的副本。`unique_ptr` 不能被复制，因此不能用于此类情况。相反，`std::shared_ptr` 是一种支持共享所有权的智能指针，可以被复制。但是，如果有多个 `shared_ptr` 实例引用同一资源，它们如何知道何时实际释放资源？这是通过引用计数解决的，这是即将到来的章节“引用计数的必要性”的主题。但首先，让我们看看如何构造和使用 `shared_ptr`。

## 创建和使用 shared_ptr

你使用 `shared_ptr` 的方式与 `unique_ptr` 类似。要创建一个，你使用 `make_shared()`，它比直接创建 `shared_ptr` 更高效。示例如下：

```
auto mySimpleSmartPtr { make_shared<Simple>() };
```

> **WARNING** 始终使用 `make_shared()` 创建 `shared_ptr`。

与 `unique_ptr` 一样，类模板参数推导不适用于 `shared_ptr`，因此你必须指定模板类型。

`make_shared()` 使用值初始化，类似于 `make_unique()`。如果不希望这样，可以使用 `make_shared_for_overwrite()` 进行默认初始化，类似于 `make_unique_for_overwrite()`。

`shared_ptr` 可以用于存储指向动态分配的 C 风格数组的指针，就像你可以对 `unique_ptr` 所做的那样。你可以为此使用 `make_shared()`，就像可以使用 `make_unique()` 一样。但是，尽管现在可以在 `shared_ptr` 中存储 C 风格数组，我仍然建议使用标准库容器而不是 C 风格数组。

`shared_ptr` 还支持 `get()` 和 `reset()` 成员函数，就像 `unique_ptr` 一样。唯一的区别是，调用 `reset()` 时，只有在最后一个 `shared_ptr` 被销毁或重置时，底层资源才会被释放。请注意，`shared_ptr` 不支持 `release()`。你可以使用 `use_count()` 成员函数来检索共享同一资源的 `shared_ptr` 实例数量。

