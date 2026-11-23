

使用此技术时，请确保不要将 Grid.cpp 文件添加到您的项目中，因为它不应该，也不能单独编译；它只应在头文件中被 #include。

您实际上可以将包含方法实现的文件命名为任何您喜欢的名称。一些程序员喜欢给被包含的源文件使用 .inl 扩展名，例如 grid.inl。

C++11 之前的标准实际上定义了一种方法，允许模板方法定义存在于源文件中，而无需在头文件中被 #include。您可以使用 export 关键字指定模板定义应在所有翻译单元（源文件）中可用。但是，在 C++11 中不再允许这样做。

## 模板参数

在 Grid 示例中，Grid 模板有一个模板参数：存储在网格中的类型。编写类模板时，您在尖括号内指定参数列表，如下所示：

```
template <typename T>
```

此参数列表与函数或方法中的参数列表类似。与函数和方法一样，您可以编写带有任意数量模板参数的类。此外，这些参数不必是类型，并且可以具有默认值。

## 非类型模板参数

非类型参数是“普通”参数，例如 int 和指针：即您从函数和方法中熟悉的那种参数。但是，非类型模板参数只能是整型（char、int、long...）、枚举类型、指针和引用。

在 Grid 模板类中，您可以使用非类型模板参数来指定网格的高度和宽度，而不是在构造函数中指定它们。在模板列表中而不是在构造函数中指定非类型参数的主要优点是，这些值在代码编译之前就已知。请回顾，编译器通过在编译前替换模板参数来为模板化方法生成代码。因此，您可以在实现中使用普通的二维数组，而不是动态分配它。以下是新的类定义：

![](img/54b594caaf7430c479dc1b5dd490a4e6_726_0.png)

```
template <typename T, size_t WIDTH, size_t HEIGHT>
class Grid
{
public:
    void setElementAt(size_t x, size_t y, const T& inElem);
    T& getElementAt(size_t x, size_t y);
    const T& getElementAt(size_t x, size_t y) const;
    size_t getHeight() const { return HEIGHT; }
    size_t getWidth() const { return WIDTH; }
protected:
    T mCells[WIDTH][HEIGHT];
};
```

此类比旧版本简单得多。请注意，模板参数列表需要三个参数：存储在网格中的对象的类型以及网格的宽度和高度。宽度和高度用于创建二维数组来存储对象。类中没有动态分配的内存，因此不再需要用户定义的拷贝构造函数、析构函数或赋值运算符。事实上，您甚至不需要编写默认构造函数；编译器生成的默认构造函数就足够了。以下是类方法定义：

```
template <typename T, size_t WIDTH, size_t HEIGHT>
void Grid<T, WIDTH, HEIGHT>::setElementAt(size_t x, size_t y, const T& inElem)
{
    mCells[x][y] = inElem;
}

template <typename T, size_t WIDTH, size_t HEIGHT>
T& Grid<T, WIDTH, HEIGHT>::getElementAt(size_t x, size_t y)
{
    return mCells[x][y];
}

template <typename T, size_t WIDTH, size_t HEIGHT>
const T& Grid<T, WIDTH, HEIGHT>::getElementAt(size_t x, size_t y) const
{
    return mCells[x][y];
}
```

请注意，凡是以前指定 Grid<T> 的地方，现在都必须指定 Grid<T, WIDTH, HEIGHT> 来表示三个模板参数。

您可以实例化此模板并像这样使用它：

```
Grid<int, 10, 10> myGrid;
Grid<int, 10, 10> anotherGrid;
myGrid.setElementAt(2, 3, 45);
anotherGrid = myGrid;
cout << anotherGrid.getElementAt(2, 3);
```

这段代码看起来很棒。尽管声明 Grid 的语法有点混乱，但实际的 Grid 代码简单得多。不幸的是，限制比您最初想象的要多。首先，您不能使用非整数常量来指定高度或宽度。以下代码无法编译：

```
size_t height = 10;
Grid<int, 10, height> testGrid; // DOES NOT COMPILE
```

但是，如果将 height 设为 const，则可以编译：

```
const size_t height = 10;
Grid<int, 10, height> testGrid; // compiles and works
```

第二个限制可能更为重要。现在宽度和高度是模板参数，它们是每个网格类型的一部分。这意味着 `Grid<int, 10, 10>` 和 `Grid<int, 10, 11>` 是两种不同的类型。您不能将一种类型的对象赋给另一种类型的对象，一种类型的变量也不能传递给期望另一种类型变量的函数或方法。

非类型模板参数成为实例化对象类型规范的一部分。

## 非类型参数的默认值

如果您继续采用将高度和宽度设为模板参数的方法，您可能希望能够为高度和宽度提供默认值，就像您之前在 `Grid<T>` 类的构造函数中所做的那样。C++ 允许您使用类似语法为模板参数提供默认值。以下是类定义：

```
template <typename T, size_t WIDTH = 10, size_t HEIGHT = 10>
class Grid
{
    // Remainder is identical to the previous version
};
```

代码片段来自 GridNonTypeDefaultGrid.h

您不需要在方法定义的模板规范中指定 WIDTH 和 HEIGHT 的默认值。例如，以下是 setElementAt() 的实现：

```
template <typename T, size_t WIDTH, size_t HEIGHT>
void Grid<T, WIDTH, HEIGHT>::setElementAt(size_t x, size_t y, const T& inElem)
{
    mCells[x][y] = inElem;
}
```

代码片段来自 GridNonTypeDefaultGrid.h

现在，您可以仅使用元素类型、宽度和高度来实例化一个 Grid：

```
Grid<int> myGrid;
Grid<int, 10> anotherGrid;
Grid<int, 10, 10> aThirdGrid;
```

代码片段来自 GridNonTypeDefaultGridTest.cpp

模板参数列表中默认参数的规则与函数或方法相同：您可以按从右到左的顺序为参数提供默认值。

### 方法模板

C++ 允许您将类的单个方法模板化。这些方法可以位于类模板内，也可以位于非模板类中。当您编写模板化类方法时，您实际上是在为多种不同类型编写该方法的许多不同版本。方法模板在类模板的赋值运算符和拷贝构造函数中非常有用。

> 虚方法和析构函数不能是方法模板。

考虑只有一个参数（即元素类型）的原始 Grid 模板。您可以实例化多种不同类型的网格，例如 int 和 double：

```
```cpp
Grid<int> myIntGrid;
Grid<double> myDoubleGrid;
```
```

代码片段来自 MethodTemplates/GridTest.cpp

但是，Grid<int> 和 Grid<double> 是两种不同的类型。如果您编写一个接受 Grid<double> 类型对象的函数，则不能传递一个 Grid<int>。尽管您知道 int 网格的元素可以复制到 double 网格的元素中，因为 int 可以强制转换为 double，但您不能将 Grid<int> 类型的对象赋给 Grid<double> 类型的对象，也不能从 Grid<int> 构造 Grid<double>。以下两行都无法编译：

```
```cpp
myDoubleGrid = myIntGrid; // DOES NOT COMPILE
Grid<double> newDoubleGrid(myIntGrid); // DOES NOT COMPILE
```
```

问题在于 Grid 模板的拷贝构造函数和 operator= 原型如下所示：

```
```cpp
Grid(const Grid<T>& src);
Grid<T>& operator=(const Grid<T>& rhs);
```
```

Grid 的拷贝构造函数和 operator= 都接受对 const Grid<T> 的引用。当您实例化 Grid<double> 并尝试调用拷贝构造函数和 operator= 时，编译器会生成具有以下原型的方法：

```
```cpp
Grid(const Grid<double>& src);
Grid<double>& operator=(const Grid<double>& rhs);
```
```

请注意，生成的 Grid<double> 类中没有接受 Grid<int> 的构造函数或 operator=。但是，您可以通过添加模板化版本来纠正这一疏忽。

