

## C++11 新的 C++11 智能指针

C++11 引入了两个新的智能指针类：`shared_ptr` 和 `unique_ptr`。两者的区别在于 `shared_ptr` 是引用计数智能指针，而 `unique_ptr` 不是引用计数。这意味着你可以有多个 `shared_ptr` 实例指向同一块动态分配的内存，并且只有当最后一个 `shared_ptr` 离开作用域时，内存才会被释放。因此，与 `unique_ptr` 相比，`shared_ptr` 更安全/更易于使用。本节剩余部分大部分内容都集中在 `shared_ptr` 模板上。

经验法则是，始终将动态分配的对象存储在基于栈的 `shared_ptr` 实例中。例如，考虑以下函数，它通过在堆上分配一个 `Simple` 对象而未释放它而明显地泄漏内存：

```cpp
void leaky()
{
    Simple* mySimplePtr = new Simple(); // BUG! Memory is never released!
    mySimplePtr->go();
}
```

使用 `shared_ptr` 模板，对象仍然不会被显式删除；但是当 `shared_ptr` 实例离开作用域（在函数结束时）时，它会在析构函数中自动释放 `Simple` 对象：

```cpp
void notleaky()
{
    shared_ptr<Simple> mySimpleSmartPtr(new Simple());
    mySimpleSmartPtr->go();
}
```

你需要包含定义这些智能指针模板的 `<memory>` 头文件。智能指针最大的特点之一是，它们能提供巨大的好处，而无需用户学习大量新语法。如你在前面的代码中所见，智能指针仍然可以像标准指针一样解引用（使用 `*` 或 `->`）。

有时你可能认为你的代码正在正确释放动态分配的内存。不幸的是，在所有情况下它很可能都**不正确**。请看以下函数：

```cpp
void couldBeLeaky()
{
    Simple* mySimplePtr = new Simple();
    mySimplePtr->go();
    delete mySimplePtr;
}
```

上述函数动态分配一个 `Simple` 对象，使用该对象，然后正确调用 `delete`。然而，在这个示例中你仍然可能发生内存泄漏！如果 `go()` 方法抛出异常，`delete` 的调用将永远不会执行，从而导致内存泄漏。因此，在这种情况下也建议使用智能指针。

永远不要将内存分配的结果赋给原始指针。无论你使用 new、malloc() 还是任何其他内存分配方法，都应始终立即将得到的内存指针交给智能指针，即 shared_ptr 或 unique_ptr。

如果你使用旧式 C 风格数组，则不能使用 shared_ptr 来管理其内存。与其使用旧式 C 风格数组，你应该切换到像 std::array、std::vector 等现代内存安全容器，或者将 C 风格数组交给允许的 unique_ptr。

永远不要使用 shared_ptr 来管理指向 C 风格数组的指针。使用 unique_ptr 来管理 C 风格数组，或者使用 STL 容器代替 C 风格数组。

可以通过两种方式创建 shared_ptr。第一种方式，你需要提到两次要分配的类型：一次作为 shared_ptr 的模板参数，一次作为 new 运算符的参数：

```cpp
shared_ptr<Simple> mySimpleSmartPtr(new Simple());
```

第二种语法如下：

```cpp
auto mySimpleSmartPtr = make_shared<Simple>();
```

这种语法使用 auto 关键字和 make_shared()，因此你只需指定一次分配的类型（Simple）。如果 Simple 构造函数需要参数，则将它们放在 make_shared() 调用的括号中。事实上，使用 make_shared() 不仅需要更少的输入，而且编译器还能生成比使用更长语法更高效的代码。例如，使用 Microsoft Visual C++ 时，如果你按照下一行所示的语法定义 shared_ptr，VC++ 需要先为对象分配内存，然后再为所谓的引用计数控制块分配内存，该控制块存储引用计数。引用计数控制块的细节特定于 VC++，本讨论中不重要。

```cpp
shared_ptr<Simple> mySimpleSmartPtr(new Simple());
```

然而，通过如下使用 make_shared()，VC++ 优化了这种内存分配，并通过单次内存分配调用为对象和引用计数控制块分配足够的内存：

```cpp
auto mySimpleSmartPtr = make_shared<Simple>();
```

默认情况下，shared_ptr 将使用标准 new 和 delete 运算符来分配和释放内存。你可以按以下方式更改此行为：

![](img/54b594caaf7430c479dc1b5dd490a4e6_814_0.png)

```cpp
int* malloc_int(int value)
{
    int* p = (int*)malloc(sizeof(int));
    *p = value;
    return p;
}

int main()
{
    shared_ptr<int> myIntSmartPtr(malloc_int(42), free);
    return 0;
}
```

代码片段来自 shared_ptr/shared_ptr_malloc_int.cpp

这将使用 malloc_int() 为整数分配内存，shared_ptr 将使用标准 free() 函数释放内存。如前所述，在 C++ 中你永远不应该使用 malloc()，而应使用 new。但是，shared_ptr 的此功能可用，因为它对于管理除内存以外的其他资源非常有用。例如，当 shared_ptr 离开作用域时，它可以用于自动关闭文件或网络套接字或任何东西。以下示例使用 shared_ptr 存储文件指针。当 shared_ptr 离开作用域时，文件指针会通过调用 CloseFile() 函数自动关闭。请记住，C++ 有适当的面向对象类来处理文件（参见第 15 章）。这些类在离开作用域时会自动关闭其文件。这个使用旧式 C fopen() 和 fclose() 函数的示例只是为了演示 shared_ptr 除了纯内存之外还可以用于什么：

![](img/54b594caaf7430c479dc1b5dd490a4e6_814_1.png)

```cpp
void CloseFile(FILE* filePtr)
{
    if (filePtr == nullptr)
    return;
    fclose(filePtr);
    cout << "File closed." << endl;
}

int main()
{
    shared_ptr<FILE> filePtr(fopen("data.txt", "w"), CloseFile);
    if (filePtr == nullptr)
    {
    cerr << "Error opening file." << endl;
    }
    else
    cout << "File opened." << endl;
    // Use filePtr
    return 0;
}
```

代码片段来自 shared_ptr/shared_ptr_file.cpp

shared_ptr 和 unique_ptr 都支持第 9 章讨论的 C++11 移动语义，以使它们非常高效。因此，从函数返回 shared_ptr 或 unique_ptr 也是高效的。例如，你可以编写以下函数 func()，并如 main() 函数中所示使用它：

```cpp
// ... definition of Simple not shown for brevity
shared_ptr<Simple> func()
{
    auto ptr = make_shared<Simple>();
    return ptr;
}

int main()
{
    shared_ptr<Simple> mySmartPtr = func();
    return 0;
}
```

代码片段来自 shared_ptr/shared_ptr_return_from_function.cpp

这将是高效的，因为 C++11 会自动在 func() 函数的 return 语句上调用 std::move()，这将触发 shared_ptr 的移动语义。如果你使用 unique_ptr 代替 shared_ptr，也会发生同样的情况。unique_ptr 不支持普通的复制赋值运算符和复制构造函数，但它支持移动赋值运算符和移动构造函数，这就是为什么你可以从函数返回 unique_ptr。请看以下 unique_ptr 赋值：

```cpp
unique_ptr<int> p1(new int(42));
unique_ptr<int> p2 = p1; // Error: does not compile
unique_ptr<int> p3 = move(p1); // OK
```

定义 p2 的行无法编译，因为它试图使用 unique_ptr 不可用的复制构造函数。p3 的定义是好的，因为使用了 std::move()（定义在 <utility> 头文件中，第 9 章）来触发 unique_ptr 的移动构造函数。定义 p3 后，p1 将被重置为 nullptr，你只能通过 p3 访问整数 42；所有权已从 p1 移动到 p3。

C++11 中还有一个与 shared_ptr 模板相关的类，即 weak_ptr。weak_ptr 可以包含对由 shared_ptr 管理的内存的引用。weak_ptr 不拥有内存，因此 shared_ptr 不会被阻止释放内存。weak_ptr 在离开作用域时不会销毁所指向的内存；但是，它可以用于确定内存是否已由关联的 shared_ptr 释放。weak_ptr 的构造函数需要将 shared_ptr 或另一个 weak_ptr 作为参数。要访问 weak_ptr 中存储的指针，需要将其转换为 shared_ptr。有两种方法：在 weak_ptr 实例上使用 lock() 方法，它将返回一个 shared_ptr，或者创建一个新的 shared_ptr 实例并将 weak_ptr 作为参数传递给 shared_ptr 构造函数。weak_ptr 是 C++11 智能指针的一个相当高级的功能。它很少使用，本书中不再进一步讨论，但了解其存在是件好事。

## 编写你自己的智能指针类

强烈建议使用标准 shared_ptr 或 unique_ptr 类。但是，有时你需要这些标准实现未提供的某些功能，或者你的编译器可能尚不支持 shared_ptr，在这种情况下你可以实现自己的引用计数智能指针。本节解释了如何实现你自己的引用计数

