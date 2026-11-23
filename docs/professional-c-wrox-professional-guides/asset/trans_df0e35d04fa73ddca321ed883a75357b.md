

+value;
}

代码片段来自 References\RvalueReferences.cpp

你可以使用命名变量作为参数调用 `incr()` 函数，如下所示。因为 `a` 是命名变量，所以会调用接受左值引用的 `incr()` 函数。调用 `incr()` 后，`a` 的值将为 11。

```
int a = 10, b = 20;
incr(a); // Will call incr(int& value)

Code snippet from References\RvalueReferences.cpp
```

你也可以使用表达式作为参数调用 `incr()` 函数，如下所示。接受左值引用的 `incr()` 函数不能使用，因为表达式 `a + b` 会产生一个临时对象，而临时对象不是左值。在这种情况下，会调用右值引用版本。由于参数是临时对象，调用 `incr()` 后，递增后的值实际上会丢失。

```
incr(a + b); // Will call incr(int&& value)

Code snippet from References\RvalueReferences.cpp
```

字面量也可以作为 `incr()` 调用的参数。这也会触发右值引用版本的调用，因为字面量不能是左值。

```
incr(3); // Will call incr(int&& value)

Code snippet from References\RvalueReferences.cpp
```

如果移除接受左值引用的定义 `incr(int& value)`，使用命名变量（如 `incr(b)`）调用 `incr()` 会导致编译器错误，因为 C++ 标准规定，右值引用参数（`int&& value`）永远不会绑定到左值（`b`）。你可以使用 `std::move()` 强制编译器调用 `incr()` 的右值引用版本，`std::move()` 将左值转换为右值，如下所示。调用 `incr()` 后，`b` 的值将为 21。

```
incr(std::move(b)); // Will call incr(int&& value)

Code snippet from References\RvalueReferences.cpp
```

## 移动语义

C++11 通过实现 *移动构造函数* 和 *移动赋值运算符* 为对象添加了 *移动语义* 的概念。当第二个对象是临时对象（在复制或赋值后将被销毁）时，编译器会使用它们。移动构造函数和移动赋值运算符都会将源对象的成员变量复制到新对象，然后将源对象的变量重置为空值。通过这样做，它们实际上是在将内存所有权从一个对象移动到另一个对象。它们基本上对成员变量执行 *浅拷贝*，并 *切换* 已分配内存的所有权，以防止悬空指针或内存泄漏。

移动语义通过使用右值引用实现。要为类添加移动语义，需要实现移动构造函数和移动赋值运算符。以下是第 7 章中的 Spreadsheet 类定义，现在包含移动构造函数和移动赋值运算符。

```
class Spreadsheet
{
    public:
    Spreadsheet(Spreadsheet&& src); // Move constructor
    Spreadsheet operator=(Spreadsheet&& rhs); // Move assignment
    }; // Remaining code omitted for brevity
```

代码片段来自 SpreadsheetMoveSemantics\Spreadsheet.h

实现如下。

```
// Move constructor
Spreadsheet::Spreadsheet(Spreadsheet&& src)
{
    // Shallow copy of data
    mWidth = src.mWidth;
    mHeight = src.mHeight;
    mCells = src.mCells;

    // Reset the source object
    src.mWidth = 0;
    src.mHeight = 0;
    src.mCells = nullptr;
}

// Move assignment operator
Spreadsheet& Spreadsheet::operator=(Spreadsheet&& rhs)
{
    // check for self-assignment
    if (this == &rhs)
    {
        return *this;
    }

    // free the old memory
    for (int i = 0; i < mWidth; i++)
    {
        delete [] mCells[i];
    }

    delete [] mCells;
    mCells = nullptr;

    // Shallow copy of data
    mWidth = rhs.mWidth;
    mHeight = rhs.mHeight;
    mCells = rhs.mCells;

    // Reset the source object
    rhs.mWidth = 0;
    rhs.mHeight = 0;
    rhs.mCells = nullptr;
    return *this;
}
```

代码片段来自 SpreadsheetMoveSemantics/Spreadsheet.cpp

移动构造函数和移动赋值运算符都在将 `mCells` 的内存所有权从源对象移动到新对象。它们将源对象的 `mCells` 指针重置为空指针，以防止源对象的析构函数释放该内存，因为现在新对象是该内存的所有者。

可以使用以下代码测试前述的移动构造函数和移动赋值运算符：

```
Spreadsheet CreateObject()
{
    return Spreadsheet(3, 2);
}

int main()
{
    vector<Spreadsheet> vec;
    for (int i = 0; i < 2; ++i) {
        cout << "Iteration " << i << endl;
        vec.push_back(Spreadsheet(100, 100));
        cout << endl;
    }

    Spreadsheet s(2,3);
    s = CreateObject();
    Spreadsheet s2(5,6);
    s2 = s;

    return 0;
}
```

代码片段来自 SpreadsheetMoveSemantics/SpreadsheetTest.cpp

第 1 章介绍了 `vector`。`vector` 会动态增长大小以容纳新对象。这是通过分配更大的内存块，然后将对象从旧的 `vector` 复制或移动到新的更大的 `vector` 来实现的。如果编译器找到移动构造函数，对象将被移动而不是复制。通过移动它们，不需要进行任何深拷贝，因此效率更高。

当你向 `Spreadsheet` 类的所有构造函数和赋值运算符添加输出语句时，前述测试程序的输出将如下所示：

```
Iteration 0
Normal constructor (1)
Move constructor (2)

Iteration 1
Normal constructor (3)
Move constructor (4)
Move constructor (5)

Normal constructor (6)
Normal constructor (7)
Move assignment operator (8)
Normal constructor (9)
Assignment operator (10)
```

在循环的第一次迭代中，vector 仍然为空。取循环中的以下代码行：

```
vec.push_back(Spreadsheet(100, 100));
```

使用这一行，将创建一个新的 Spreadsheet 对象，这将调用普通构造函数 (1)。vector 会调整自身大小以给要推入的新对象腾出空间。然后，创建的 Spreadsheet 对象会被移动到 vector 中，调用移动构造函数 (2)。

在循环的第二次迭代中，使用普通构造函数 (3) 创建第二个 Spreadsheet 对象。此时，vector 可以容纳一个元素，因此会再次调整大小以给第二个对象腾出空间。通过调整 vector 的大小，之前添加的元素需要从旧 vector 移动到新的更大的 vector，因此这将为每个之前添加的元素触发移动构造函数的调用 (4)。然后，新的 Spreadsheet 对象将使用其移动构造函数移动到 vector 中 (5)。

CreateObject 函数使用其普通构造函数 (7) 创建一个临时 Spreadsheet 对象，然后从函数返回并移动赋值给变量 s (8)。因为临时对象在赋值后将不再存在，编译器会调用移动赋值运算符而不是普通复制赋值运算符。另一方面，赋值 s2 = s 会调用复制赋值运算符 (10)，因为右侧对象不是临时对象，而是一个命名对象。

如果 Spreadsheet 类不包含移动构造函数和移动赋值运算符，上述输出将如下所示：

```
Iteration 0
Normal constructor
Copy constructor
Iteration 1
Normal constructor
Copy constructor
Copy constructor
Normal constructor
Normal constructor
Assignment operator
Normal constructor
Assignment operator
```

如你所见，复制构造函数被调用而不是移动构造函数，复制赋值运算符被调用而不是移动赋值运算符。在前面的示例中，Spreadsheet 对象有 10,000 (100 x 100) 个元素。Spreadsheet 移动构造函数和移动赋值运算符的实现不需要任何内存分配，而复制构造函数和复制赋值运算符需要 101 次分配。因此，在某些情况下，使用移动语义可以大大提高性能。

移动构造函数和移动赋值运算符也可以像普通构造函数和普通复制赋值运算符一样被显式删除或默认，如第 6 章所述。

作为移动语义提高性能的另一个示例，考虑一个交换两个对象的 swap() 函数。在 C++11 之前，swap() 函数可以按如下方式实现。此示例使用模板，模板将在第 19 章中详细讨论。

```
template<typename T>
void swapCopy(T& a, T& b)
{
    T temp(a);
    a = b;
    b = temp;
}
```

此实现首先将 a 复制到 temp，然后将 b 复制到 a，再将 temp 复制到 b。如果类型 T 的复制开销很大，此 swap 实现将影响性能。使用移动语义，swap() 函数可以避免所有复制：

```
template<typename T>
void swapMove(T& a, T& b)
{
    T temp(std::move(a));
    a = std::move(b);
    b = std::move(temp);
}
```

显然，移动语义仅在你知道源对象将被销毁时才有用。

## 关键字混淆

C++ 中有两个关键字似乎比其他任何关键字都更容易引起混淆：const 和 static。这两个关键字都有多种不同的含义，它们的每种用法都有重要的细微差别，需要理解。

## const 关键字

关键字 const 是 “constant” 的缩写，指定某事物保持不变。编译器会通过将任何更改尝试标记为错误来强制执行此要求。此外，当启用优化时，编译器可以利用此知识生成更好的代码。

