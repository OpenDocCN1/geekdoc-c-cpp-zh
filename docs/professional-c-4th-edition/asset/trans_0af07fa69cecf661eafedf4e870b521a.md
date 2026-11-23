

```cpp
template <typename T, size_t N>
void NDGrid<T, N>::resize(size_t newSize)
{
  mElements.resize(newSize);
  // Resizing the vector calls the 0-argument constructor for
  // the NDGrid<T, N-1> elements, which constructs
  // them with the default size. Thus, we must explicitly call
  // resize() on each of the elements to recursively resize all
  // nested Grid elements.
  for (auto& element : mElements) {
    element.resize(newSize);
  }
}
```

```cpp
template <typename T, size_t N>
NDGrid<T, N-1>& NDGrid<T, N>::operator[](size_t x)
{
  return mElements[x];
}
```

```cpp
template <typename T, size_t N>
const NDGrid<T, N-1>& NDGrid<T, N>::operator[](size_t x) const
{
  return mElements[x];
}
```

现在，这里是偏特化（基本情况）的实现。请注意，您必须重写大量代码，因为特化不会继承任何实现。高亮显示了与非特化 NDGrid 的区别。

```cpp
template <typename T>
NDGrid<T, 1>::NDGrid(size_t size)
{
  resize(size);
}
```

```cpp
template <typename T>
void NDGrid<T, 1>::resize(size_t newSize)
{
  mElements.resize(newSize);
}
```

```cpp
template <typename T>
T& NDGrid<T, 1>::operator[](size_t x)
{
  return mElements[x];
}
```

```cpp
template <typename T>
const T& NDGrid<T, 1>::operator[](size_t x) const
{
  return mElements[x];
}
```

现在，您可以这样写代码：

```
NDGrid<int, 3> my3DGrid;
my3DGrid[2][1][2] = 5;
my2DGrid[1][1][1] = 5;
cout << my3DGrid[2][1][2] << endl;
```

## 可变参数模板

普通模板只能接受固定数量的模板参数。可变参数模板可以接受可变数量的模板参数。例如，以下代码定义了一个可以接受任意数量模板参数的模板，使用名为 Types 的参数包：

```
template<typename... Types>
class MyVariadicTemplate { };
```

> 注意 typename 后面的三个点不是错误。这是定义可变参数模板参数包的语法。参数包是可以接受可变数量参数的东西。您可以在三个点前后加空格。

您可以使用任意数量的类型实例化 MyVariadicTemplate，如本示例所示：

```
MyVariadicTemplate<int> instance1;
MyVariadicTemplate<string, double, list<int>> instance2;
```

它甚至可以使用零个模板参数进行实例化：

```
MyVariadicTemplate<> instance3;
```

为避免使用零个模板参数实例化可变参数模板，您可以按以下方式编写模板：

```
template<typename T1, typename... Types>
class MyVariadicTemplate { };
```

使用此定义，尝试使用零个模板参数实例化 MyVariadicTemplate 会导致编译器错误。例如，使用 Microsoft Visual C++ 时，您会得到以下错误：

```
error C2976: 'MyVariadicTemplate': too few template arguments
```

不能直接遍历传递给可变参数模板的不同参数。唯一的方法是借助模板递归。以下部分展示了如何使用可变参数模板的两个示例。

## 类型安全的可变长度参数列表

可变参数模板允许您创建类型安全的可变长度参数列表。以下示例定义了一个名为 processValues() 的可变参数模板，使其能够以类型安全的方式接受不同类型的可变数量参数。processValues() 函数处理可变长度参数列表中的每个值，并为每个单个参数执行名为 handleValue() 的函数。这意味着您必须为要处理的每种类型编写一个 handleValue() 函数——本示例中为 int、double 和 string：

```
void handleValue(int value) { cout << "Integer: " << value << endl; }
void handleValue(double value) { cout << "Double: " << value << endl; }
void handleValue(string value) { cout << "String: " << value << endl; }
void processValues() { /* Nothing to do in this base case. */ }
template<typename T1, typename... Tn>
void processValues(T1 arg1, Tn... args)
{
    handleValue(arg1);
    processValues(args...);
}
```

此示例还演示了三个点 ... 运算符的双重用途。该运算符出现在三个位置，具有两种不同的含义。首先，它用于模板参数列表中 typename 之后以及函数参数列表中类型 Tn 之后。在两种情况下，它都表示一个参数包。参数包可以接受可变数量的参数。

... 运算符的第二种用法是在函数体中紧跟在参数名 args 之后。在这种情况下，它表示参数包展开；该运算符将参数包解包/展开为单独的参数。它基本上获取运算符左侧的内容，并为参数包中的每个模板参数重复一次，用逗号分隔。请看以下行：

```
processValues(args...);
```

此行将 args 参数包解包/展开为单独的参数，用逗号分隔，然后使用展开后的参数列表调用 processValues() 函数。模板始终至少需要一个模板参数 T1。使用 args... 递归调用 processValues() 的操作是，每次调用时模板参数都会少一个。

由于 processValues() 函数的实现是递归的，您需要有一种停止递归的方法。这是通过实现一个不接受任何参数的 processValues() 函数来完成的。

您可以按以下方式测试 processValues() 可变参数模板：

```
processValues(1, 2, 3.56, "test", 1.1f);
```

此示例生成的递归调用如下：

```
processValues(1, 2, 3.56, "test", 1.1f);
    handleValue(1);
    processValues(2, 3.56, "test", 1.1f);
        handleValue(2);
        processValues(3.56, "test", 1.1f);
            handleValue(3.56);
            processValues("test", 1.1f);
                handleValue("test");
                processValues(1.1f);
                    handleValue(1.1f);
                    processValues();
```

重要的是要记住，这种可变长度参数列表的方法是完全类型安全的。`processValues()` 函数会根据实际类型自动调用正确的 `handleValue()` 重载。自动类型转换可以像往常一样在 C++ 中发生。例如，前面示例中的 `1.1f` 是 `float` 类型。`processValues()` 函数调用 `handleValue(double value)`，因为从 `float` 到 `double` 的转换没有任何损失。但是，当您使用未定义 `handleValue()` 的特定类型参数调用 `processValues()` 时，编译器会发出错误。

不过，前面的实现存在一个问题。由于它是递归实现，因此每次递归调用 `processValues()` 时都会复制参数。这取决于参数的类型，可能会变得昂贵。您可能会认为，可以通过传递引用而不是按值传递来避免这种复制。不幸的是，这也意味着您不能再使用字面量调用 `processValues()`，因为不允许对字面量值取引用，除非使用 `const` 引用。

要使用非 `const` 引用并仍然允许字面量值，您可以使用 _转发引用_。以下实现使用转发引用 `T&&`，并使用 `std::forward()` 对所有参数进行 _完美转发_。完美转发意味着，如果将右值传递给 `processValues()`，则将其作为右值引用转发。如果传递左值或左值引用，则将其作为左值引用转发。

```
void processValues() { /* Nothing to do in this base case. */ }

template<typename T1, typename... Tn>
void processValues(T1&& arg1, Tn&&... args)
{
    handleValue(std::forward<T1>(arg1));
    processValues(std::forward<Tn>(args)...);
}
```

有一行需要进一步解释：

```
processValues(std::forward<Tn>(args)...);
```

`...` 运算符用于解包参数包。它对参数包中的每个单独参数使用 `std::forward()`，并用逗号将它们分隔。例如，假设 `args` 是一个包含三个参数 `a1`、`a2` 和 `a3` 的参数包，这三个参数的类型分别为 `A1`、`A2` 和 `A3`。展开后的调用如下所示：

```
processValues(std::forward<A1>(a1),
              std::forward<A2>(a2),
              std::forward<A3>(a3));
```

在使用参数包的函数体内，您可以按以下方式获取参数包中的参数数量：

```
int numOfArgs = sizeof...(args);
```

使用可变参数模板的一个实际示例是编写一个安全且类型安全的类似 `printf()` 的函数模板。这将是一个不错的练习，供您尝试。

