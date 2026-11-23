

Grid 模板可以存储的内容不仅限于 int。例如，你可以实例化一个存储 SpreadsheetCells 的 Grid：

```cpp
Grid<SpreadsheetCell> mySpreadsheet;
SpreadsheetCell myCell(1,234);
mySpreadsheet.at(3, 4) = myCell;
```

你也可以存储指针类型：

```cpp
Grid<const char*> myStringGrid;
myStringGrid.at(2, 2) = "hello";
```

指定的类型甚至可以是另一个模板类型：

```cpp
Grid<vector<int>> gridOfVectors;
vector<int> myVector{ 1, 2, 3, 4 };
gridOfVectors.at(5, 6) = myVector;
```

你还可以在堆上动态分配 Grid 模板实例：

```cpp
auto myGridOnHeap = make_unique<Grid<int>>(2, 2); // 2x2 Grid on the heap
myGridOnHeap->at(0, 0) = 10;
int x = myGridOnHeap->at(0, 0).value_or(0);
```

## 尖括号

本书中的一些示例使用带有双尖括号的模板，如下例所示：

```cpp
std::vector<std::vector<T>> mCells;
```

自 C++11 起，这完全可以正常工作。然而，在 C++11 之前，双尖括号 >> 只能表示一件事：>> 运算符。根据涉及的类型，这个 >> 运算符可能是右位移操作，也可能是流提取操作符。在模板代码中，这很令人烦恼，因为你被迫在双尖括号之间加一个空格。之前的声明必须写成如下形式：

```cpp
std::vector<std::vector<T> > mCells;
```

本书使用不带空格的现代风格。

## 编译器如何处理模板

为了理解模板的复杂性，你需要了解编译器如何处理模板代码。当编译器遇到模板方法定义时，它会执行语法检查，但不会实际编译模板。它无法编译模板定义，因为不知道模板会用于哪些类型。编译器不可能在不知道 x 和 y 类型的情况下为 x = y 之类的内容生成代码。

当编译器遇到模板的实例化，例如 Grid<int> myIntGrid 时，它会通过将类模板定义中的每个 T 替换为 int，来编写 int 版本的 Grid 模板代码。当编译器遇到模板的另一个实例化，例如 Grid<SpreadsheetCell> mySpreadsheet 时，它会为 SpreadsheetCells 编写另一个版本的 Grid 类。编译器只是编写如果你没有模板支持并且不得不为每个元素类型编写单独类时你会编写的代码。这里没有魔法；模板只是自动化了一个令人烦恼的过程。如果你在程序中没有为任何类型实例化类模板，那么类方法定义永远不会被编译。

这个实例化过程解释了为什么你需要在定义的各个地方使用 `Grid<T>` 语法。当编译器为特定类型（例如 `int`）实例化模板时，它将 `T` 替换为 `int`，因此 `Grid<int>` 就是该类型。

### 选择性实例化

编译器总是为泛型类的所有虚方法生成代码。然而，对于非虚方法，编译器只为你针对特定类型实际调用的那些非虚方法生成代码。例如，给定前面的 `Grid` 类模板，假设你在 `main()` 中只写了以下代码：

```cpp
Grid<int> myIntGrid;
myIntGrid.at(0, 0) = 10;
```

编译器只为 `Grid` 的 `int` 版本生成无参构造函数、析构函数和非 `const` 的 `at()` 方法。它不会生成其他方法，如拷贝构造函数、赋值运算符或 `getHeight()`。

### 模板对类型的要求

当你编写与类型无关的代码时，必须对这些类型做出某些假设。例如，在 `Grid` 模板中，你假设元素类型（由 `T` 表示）是可析构的。`Grid` 模板实现不做太多假设。然而，其他模板可能假设其模板类型参数支持例如赋值运算符。

如果你尝试用不支持模板在你特定程序中使用的所有操作的类型来实例化模板，代码将无法编译，错误消息几乎总是非常晦涩。然而，即使你想使用的类型不支持所有模板代码所需的操作，你也可以利用选择性实例化来使用某些方法而不使用其他方法。

### 在文件之间分发模板代码

通常，你将类定义放在头文件中，将方法定义放在源文件中。创建或使用类对象的代码 `#include` 头文件，并通过链接器获取方法代码的访问权限。模板不以这种方式工作。因为它们是编译器用于为实例化类型生成实际模板的“模板”，类模板定义和方法定义必须在任何使用它们的源文件中对编译器可用。有几种机制可以获得这种包含。

### 头文件中的模板定义

你可以将方法定义直接放在定义类的同一个头文件中。当你在使用模板的源文件中 `#include` 此文件时，编译器将能够访问它需要的所有代码。此机制用于前面的 `Grid` 实现。

或者，你可以将模板方法定义放在单独的头文件中，并在包含类定义的头文件中 #include 该文件。确保方法定义的 #include 在类定义之后；否则，代码将无法编译。例如：

```cpp
template <typename T>
class Grid
{
}; // Class definition omitted for brevity
```

```cpp
#include "GridDefinitions.h"
```

任何想要使用 Grid 模板的客户端只需包含 Grid.h 头文件。这种划分有助于保持类定义和方法定义之间的区别。

### 源文件中的模板定义

方法实现在头文件中看起来很奇怪。如果这种语法让你烦恼，有一种方法可以将方法定义放在源文件中。然而，你仍然需要使定义可用于使用模板的代码，你可以通过在类模板定义头文件中 #include 方法实现源文件来做到这一点。如果你以前从未见过，这听起来很奇怪，但在 C++ 中是合法的。头文件如下所示：

```cpp
template <typename T>
class Grid
{
}; // Class definition omitted for brevity
```

```cpp
#include "Grid.cpp"
```

使用此技术时，请确保不要将 Grid.cpp 文件添加到你的项目中，因为它不应该，也不能单独编译；它应该只在头文件中被 #include！

你实际上可以将包含方法实现的文件命名为任何你想要的名称。有些程序员喜欢给被包含的源文件使用 .inl 扩展名，例如 Grid.inl。

### 限制类模板实例化

如果你希望类模板仅用于某些已知类型，可以使用以下技术。

假设你希望 Grid 类仅针对 int、double 和 vector<int> 进行实例化。头文件应如下所示：

```cpp
template <typename T>
class Grid
{
}; // Class definition omitted for brevity
```

请注意，此头文件中没有方法定义，末尾也没有 #include！

在这种情况下，你需要将一个真正的 .cpp 文件添加到项目中，其中包含方法定义，如下所示：

```cpp
#include "Grid.h"
#include <utility>

template <typename T>
Grid<T>::Grid(size_t width, size_t height)
: mWidth(width), mHeight(height)
{
    mCells.resize(mWidth);
    for (auto& column : mCells) {
        column.resize(mHeight);
    }
}

// Other method definitions omitted for brevity...
```

为了使此方法工作，你需要为希望允许客户端使用的那些类型显式实例化模板。在 .cpp 文件末尾，你可以按以下方式执行此操作：

```cpp
// Explicit instantiations for the types you want to allow.
template class Grid<int>;
template class Grid<double>;
template class Grid<std::vector<int>>;
```

> 注意 使用显式类模板实例化时，编译器会为类模板的所有方法生成代码，无论这些方法是否会被调用。

## 模板参数

在 Grid 示例中，Grid 模板有一个模板参数：存储在网格中的类型。编写类模板时，你在尖括号内指定参数列表，如下所示：

```cpp
template <typename T>
```

这个参数列表类似于函数或方法中的参数列表。与函数和方法一样，你可以编写带有任意数量模板参数的类。此外，这些参数不必是类型，并且可以有默认值。

