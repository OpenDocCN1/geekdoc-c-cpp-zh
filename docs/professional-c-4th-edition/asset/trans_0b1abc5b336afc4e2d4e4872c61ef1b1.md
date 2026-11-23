

例如，假设内存已成功释放，mWidth 和 mHeight 已正确设置，但在分配内存的循环中抛出了异常。当这种情况发生时，其余方法的执行将被跳过，方法退出。现在 Spreadsheet 实例已损坏；其 mWidth 和 mHeight 数据成员指示某个大小，但 mCells 数据成员没有正确的内存量。基本上，这段代码不是异常安全的！

我们需要的是一种全或无的机制；要么一切成功，要么 this 对象保持不变。要实现这样的异常安全赋值运算符，建议使用复制-交换惯用法。为此，将一个非成员 swap() 函数实现为 Spreadsheet 类的友元。与其使用非成员 swap() 函数，你也可以向类添加一个 swap() 方法。但是，建议将 swap() 实现为非成员函数，以便它也可以被各种标准库算法使用。以下是带有赋值运算符和 swap() 函数的 Spreadsheet 类定义：

```
class Spreadsheet
{
public:
    Spreadsheet& operator=(const Spreadsheet& rhs);
    friend void swap(Spreadsheet& first, Spreadsheet& second) noexcept;
    // Code omitted for brevity
};
```

实现异常安全复制-交换惯用法的一个要求是 swap() 函数永远不会抛出任何异常，因此将其标记为 noexcept。swap() 函数的实现使用标准库在 <utility> 头文件中提供的 std::swap() 实用函数交换每个数据成员：

```
void swap(Spreadsheet& first, Spreadsheet& second) noexcept
{
    using std::swap;
    swap(first.mWidth, second.mWidth);
    swap(first.mHeight, second.mHeight);
    swap(first.mCells, second.mCells);
}
```

有了这个异常安全的 swap() 函数后，可以使用它来实现赋值运算符：

```
Spreadsheet& Spreadsheet::operator=(const Spreadsheet& rhs)
{
    // Check for self-assignment
    if (this == &rhs) {
        return *this;
    }
    Spreadsheet temp(rhs); // Do all the work in a temporary instance
    swap(*this, temp); // Commit the work with only non-throwing operations
    return *this;
}
```

该实现使用复制-交换惯用法。为了效率，有时也为了正确性，赋值运算符中的第一行代码通常会检查自我赋值。

接下来，会创建右侧对象的一个副本，称为 temp。然后将 *this 与此副本交换。这是实现赋值运算符的推荐方式，因为它保证了强异常安全性。这意味着，如果发生任何异常，当前 Spreadsheet 对象的状态将保持不变。这分三个阶段实现：

- 第一阶段创建一个临时副本。这不会修改当前 Spreadsheet 对象的状态，因此如果在此阶段抛出异常也不会有问题。
- 第二阶段使用 swap() 函数将创建的临时副本与当前对象交换。swap() 函数永远不应该抛出异常。
- 第三阶段是销毁临时对象，该对象现在包含原始对象（由于交换），以清理任何内存。

> 注意 除了复制，C++ 还支持移动语义，这需要移动构造函数和移动赋值运算符。这些可以在某些情况下用于提高性能，并在“使用移动语义处理移动”部分中详细讨论。

## 禁止赋值和按值传递

有时，当你在类中动态分配内存时，最简单的方法就是禁止任何人复制或赋值你的对象。你可以通过显式删除 operator= 和复制构造函数来做到这一点。这样，如果有人尝试按值传递对象、从函数或方法返回它，或对其进行赋值，编译器会报错。以下是禁止赋值和按值传递的 Spreadsheet 类定义：

```
class Spreadsheet
{
public:
    Spreadsheet(size_t width, size_t height);
    Spreadsheet(const Spreadsheet& src) = delete;
    ~Spreadsheet();
    Spreadsheet& operator=(const Spreadsheet& rhs) = delete;
    // Code omitted for brevity
};
```

你不需要为删除的方法提供实现。链接器永远不会查找它们，因为编译器不允许代码调用它们。当你编写代码来复制或赋值 Spreadsheet 对象时，编译器会报出类似这样的错误消息：

> 'Spreadsheet& Spreadsheet::operator =(const Spreadsheet&)' : 尝试引用已删除的函数

> 注意 如果你的编译器不支持显式删除成员函数，那么你可以通过将复制构造函数和赋值运算符设为私有且不提供任何实现来禁止复制和赋值。

## 使用移动语义处理移动

对象的移动语义需要移动构造函数和移动赋值运算符。当源对象是操作完成后将被销毁的临时对象时，编译器可以使用它们。移动构造函数和移动赋值运算符都会将数据成员从源对象移动到新对象，使源对象处于某种有效但不确定的状态。通常，源对象的数据成员会被重置为空值。这个过程实际上将内存和其他资源的所有权从一个对象移动到另一个对象。它们基本上对成员变量进行浅拷贝，并将分配的内存和其他资源的所有权切换过去，以防止悬空指针或资源，并防止内存泄漏。

在实现移动语义之前，你需要了解右值和右值引用。

## 右值引用

在 C++ 中，左值是可以取地址的东西；例如，命名变量。这个名称来源于左值可以出现在赋值语句左侧这一事实。另一方面，右值是任何不是左值的东西，例如字面量、临时对象或值。通常，右值位于赋值运算符的右侧。例如，考虑以下语句：

```
int a = 4 * 2;
```

在这条语句中，a 是一个左值，它有名称，你可以用 &a 取其地址。另一方面，表达式 4 * 2 的结果是一个右值。它是一个临时值，在语句执行完毕时被销毁。在这个示例中，这个临时值的副本被存储在名为 a 的变量中。

右值引用是对右值的引用。特别是，当右值是临时对象时，会应用这个概念。右值引用的目的是在涉及临时对象时，使特定函数能够被选中。其结果是，通常涉及复制大值的某些操作可以通过复制指向这些值的指针来实现，因为知道临时对象将被销毁。

函数可以通过在参数规范中使用 && 来指定右值引用参数；例如，type&& name。通常，临时对象会被视为 const type&，但当存在使用右值引用的函数重载时，临时对象可以解析为该重载。以下示例演示了这一点。代码首先定义了两个 handleMessage() 函数，一个接受左值引用，一个接受右值引用：

```
// lvalue reference parameter
void handleMessage(std::string& message)
{
    cout << "handleMessage with lvalue reference: " << message << endl;
}

// rvalue reference parameter
void handleMessage(std::string&& message)
{
    cout << "handleMessage with rvalue reference: " << message << endl;
}
```

你可以使用命名变量作为参数调用 handleMessage()：

```
std::string a = "Hello ";
std::string b = "World";
handleMessage(a); // Calls handleMessage(string& value)
```

因为 a 是命名变量，所以会调用接受左值引用的 handleMessage() 函数。handleMessage() 通过其引用参数所做的任何更改都会更改 a 的值。

你也可以使用表达式作为参数调用 handleMessage()：

```
handleMessage(a + b); // Calls handleMessage(string&& value)
```

接受左值引用的 handleMessage() 函数不能被使用，因为表达式 a + b 产生一个临时对象，它不是左值。在这种情况下，会调用右值引用版本。因为参数是临时对象，handleMessage() 通过其引用参数所做的任何更改在调用返回后都会丢失。

字面量也可以作为参数传递给 handleMessage()。这也会触发对右值引用版本的调用，因为字面量不能是左值（尽管字面量可以作为参数传递给 const 引用参数）。

```
handleMessage("Hello World!"); // Calls handleMessage(string&& value)
```

如果删除接受左值引用的 handleMessage() 函数，使用命名变量（例如 handleMessage(b)）调用 handleMessage() 会导致编译错误，因为右值引用参数（string&& message）永远不会绑定到左值（b）。你可以使用 std::move() 强制编译器调用 handleMessage() 的右值引用版本，它将左值转换为右值，如下所示：

```
handleMessage(std::move(b)); // Calls handleMessage(string&& value)
```

如前所述，但值得重复的是，命名变量是左值。因此，在 handleMessage() 函数内部，右值引用 message 参数本身也是左值，因为它有名称！如果你想将这个右值引用参数作为右值转发给另一个函数，则需要使用 std::move() 将值转换为右值。例如，假设你添加了带有右值引用参数的以下函数：

```
void helper(std::string&& message)
{
}
```

按以下方式调用它无法编译：

```
void handleMessage(std::string&& message)
{
    helper(message);
}
```

helper() 函数需要一个右值引用，而 handleMessage() 传递的是 message，它有名称，所以是左值，导致编译错误。正确的做法是使用 std::move()：

```
void handleMessage(std::string&& message)
{
    helper(std::move(message));
}
```

