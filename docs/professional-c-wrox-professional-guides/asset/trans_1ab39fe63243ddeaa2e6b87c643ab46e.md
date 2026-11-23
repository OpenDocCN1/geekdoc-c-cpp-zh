

![](img/54b594caaf7430c479dc1b5dd490a4e6_704_0.png)

```
template <typename T>
class Pointer
{
public:
// Omitted for brevity
operator void*() const { return mPtr; }
// Omitted for brevity
};
```

代码片段来自 Conversions\Pointer\Pointer.h

现在以下代码可以编译并符合你的预期：

![](img/54b594caaf7430c479dc1b5dd490a4e6_704_1.png)

```
void process(Pointer<SpreadsheetCell>& p)
{
if (p == nullptr) { cout << "not nullptr" << endl; }
if (p == NULL) { cout << "not NULL" << endl; }
if (p) cout << "not nullptr" << endl;
if (p) { cout << "nullptr" << endl; }
}

int main()
{
Pointer<SpreadsheetCell> smartCell(nullptr);
process(smartCell);
cout << endl;
Pointer<SpreadsheetCell> anotherSmartCell(new SpreadsheetCell(5.0));
process(anotherSmartCell);
}
```

代码片段来自 Conversions\Pointer\PointerTest.cpp

输出如下：

```
nullptr
not nullptr
not NULL
not nullptr
```

另一种选择是重载 operator bool() 而不是 operator void*()。毕竟，你正在布尔表达式中使用该对象，为什么不直接将其转换为 bool 呢？你可以这样编写 Pointer 类：

![](img/54b594caaf7430c479dc1b5dd490a4e6_704_2.png)

```
template <typename T>
class Pointer
{
public:
// Omitted for brevity
operator bool() const { return mPtr != nullptr; }
// Omitted for brevity
};
```

代码片段来自 Conversions\Pointer\PointerBool.h

如下所示的与 NULL 比较仍然有效，但可能会生成编译器警告，因为编译器会将 NULL 转换为非指针类型 int，即 0：

```
if (p != NULL) { cout << "not NULL" << endl; }
```

以下比较测试也仍然像以前一样有效：

```
if (p) { cout << "not nullptr" << endl; }
if (p) { cout << "nullptr" << endl; }
```

然而，使用 operator bool() 时，以下与 C++11 nullptr 的比较会导致编译器错误：

```
if (p != nullptr) { cout << "not nullptr" << endl; } // Error
```

这是正确的行为，因为 nullptr 有其自身的类型，称为 nullptr_t，不会自动转换为 0。编译器找不到接受 Pointer 对象和 nullptr_t 对象的 operator!=。你可以将这样的 operator!= 实现为 Pointer 类的友元：

![](img/54b594caaf7430c479dc1b5dd490a4e6_705_0.png)

```
template <typename T>
bool operator==(const Pointer<T>& lhs, const std::nullptr_t& rhs)
{
    return lhs.mPtr == rhs;
}
```

代码片段来自 Conversions/Pointer/PointerBool.h

然而，在实现了这个 operator!= 之后，以下比较将不再工作，因为编译器不知道该使用哪个 operator!=：是你刚刚定义的 operator!=，还是内置的 C++ operator!=(bool,int)：

```
if (p == NULL) { cout << "not NULL" << endl; }
```

从这个例子中，你可能会得出结论：operator bool() 技术似乎只适用于不表示指针且转换为指针类型确实没有意义的对象。不幸的是，为 bool 添加转换操作符会带来一些其他未预料到的后果。C++ 应用“提升”规则，在有机会时静默地将 bool 转换为 int。因此，使用 operator bool() 时，以下代码可以编译并运行：

```
Pointer<SpreadsheetCell> smartCell(new SpreadsheetCell);
int i = smartCell; // Converts smartCell Pointer to int.
```

这通常不是你期望或希望的行为。因此，许多程序员更倾向于使用 operator void*() 而不是 operator bool()。事实上，第 15 章展示了以下流的用法：

```
ifstream istr;
// Open istr
int temp;
while (istr >> temp) { /* Process temp */ }
```

为了允许流对象在布尔表达式中使用，但禁止其不希望的提升为 int，basic_ios 类定义了 operator void*() 而不是 operator bool()。如你所见，重载操作符包含设计考量。你关于重载哪些操作符的决定，直接影响客户端使用你的类的方式。

## 重载内存分配和释放操作符

C++ 允许你重新定义程序中内存分配和释放的工作方式。你可以在全局级别和类级别提供这种定制。当你担心内存碎片化时，这种功能最有用，内存碎片化可能发生在你分配和释放大量小对象时。例如，每次需要内存时不必使用默认的 C++ 内存分配，你可以编写一个内存池分配器来重复使用固定大小的内存块。本节解释了内存分配和释放例程的细微差别，并向你展示如何对其进行定制。有了这些工具，如果需要，你应该能够编写自己的分配器。

> 除非你对内存分配策略有深入了解，否则尝试重载内存分配例程通常不值得麻烦。不要仅仅因为听起来是个好主意就重载它们。只有在你有真正的需求和必要知识时才这样做。

## new 和 delete 的真正工作原理

C++ 最棘手的方面之一是 new 和 delete 的细节。考虑以下代码行：

```
SpreadsheetCell* cell = new SpreadsheetCell();
```

“new SpreadsheetCell()” 部分称为 new-表达式。它做两件事。首先，它通过调用 operator new 为 SpreadsheetCell 对象分配空间。其次，它为对象调用构造函数。只有在构造函数完成后，它才将指针返回给你。

delete 的工作方式类似。考虑以下代码行：

```
delete cell;
```

这一行称为 delete-表达式。它首先为 cell 调用析构函数，然后调用 operator delete 来释放内存。

你可以重载 `operator new` 和 `operator delete` 来控制内存分配和释放，但你不能重载 _new-表达式_ 或 _delete-表达式_。因此，你可以自定义实际的内存分配和释放，但不能自定义对构造函数和析构函数的调用。

## new-表达式和 operator new

有六种不同形式的 _new-表达式_，每种都有对应的 `operator new`。本书前面的章节已经展示了四种 new-表达式：`new`、`new[]`、`nothrow new` 和 `nothrow new[]`。以下列表显示了来自 `<new>` 头文件的相应四种 `operator new` 形式：

```
void* operator new(size_t size);            // For new
void* operator new[](size_t size);          // For new[]
void* operator new(size_t size, const nothrow_t&) noexcept; // For nothrow new
void* operator new[](size_t size, const nothrow_t&) noexcept; // For nothrow new[]
```

有两种特殊的 new-表达式不执行分配，而是在现有存储上调用构造函数。这些称为 _placement new 操作符_（包括单数和数组形式）。它们允许你在预先存在的内存中构造对象，如下所示：

```
void* ptr = allocateMemorySomehow();
SpreadsheetCell* cell = new (ptr) SpreadsheetCell();
```

这个功能有点晦涩，但重要的是要意识到它的存在。如果你想实现内存池，以便在中间不释放内存的情况下重复使用内存，它会很有用。相应的 `operator new` 形式如下：

```
void* operator new(size_t size, void* p) noexcept;
void* operator new[](size_t size, void* p) noexcept;
```

## delete-表达式和 operator delete

你可以调用的 _delete-表达式_ 只有两种形式：`delete` 和 `delete[]`；没有 `nothrow` 或 placement 形式。但是，`operator delete` 有全部六种形式。为什么会有这种不对称？四种 `nothrow` 和 placement 形式仅在构造函数中抛出异常时使用。在这种情况下，会调用与在构造函数调用之前用于分配内存的 `operator new` 匹配的 `operator delete`。但是，如果你正常删除指针，`delete` 将调用 `operator delete` 或 `operator delete[]`（永远不会是 `nothrow` 或 placement 形式）。实际上，这并不重要：C++ 标准规定，从 `delete` 抛出异常会导致未定义行为，这意味着 `delete` 无论如何都不应该抛出异常，因此 `operator delete` 的 `nothrow` 版本是多余的；而 placement `delete` 应该是一个空操作，因为内存不是在 placement `operator new` 中分配的，所以没有东西可释放。以下是 `operator delete` 形式的原型：

```
void operator delete(void* ptr) noexcept;
void operator delete[](void* ptr) noexcept;
void operator delete(void* ptr, const nothrow_t&) noexcept;
```

