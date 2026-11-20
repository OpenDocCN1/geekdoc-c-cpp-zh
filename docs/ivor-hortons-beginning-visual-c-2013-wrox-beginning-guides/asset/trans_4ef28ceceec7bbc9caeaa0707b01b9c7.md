

这会为一组样本计算*标准偏差*（由希腊字母西格玛 σ 表示）。即使你不熟悉这个也没关系，但如果你不熟悉并想了解一下，标准偏差是衡量一组数值与平均值偏离程度的指标。σ 值较低意味着数值通常接近平均值。σ 值较高表明数值分布较为分散。返回值的类型由第二个模板参数 R 指定，默认为 double 类型。你可以这样使用模板：

```
int heights[] { 67, 72, 69, 74, 75, 66, 67, 78 }; // In inches
std::cout << sigma(heights, _countof(heights)) << std::endl; // Outputs 4.12311
```

未提供模板参数，因此返回值为默认类型 double。你也可以这样使用模板：

```
std::cout << sigma<int, int>(heights, _countof(heights)) // Outputs 4
<< std::endl;
```

两个参数都已提供。第一个参数无论如何都会被推断为 int，但当你想为第二个参数指定实参时，不能省略它。

使用它的另一个示例：

```
int heights[] {52, 72, 53, 74, 75, 46, 67, 79}; // In inches
std::cout << sigma<int, float>(heights, _countof(heights)) << std::endl;
```

这会输出 11.7447，因为这些数值分布更分散。函数以 float 类型返回结果。

你可能希望默认情况下返回类型与数组元素类型相同，但仍保留选择返回类型的可能性。像这样定义模板即可实现：

```
template <class T, class R=T>
R sigma(T values[], size_t count)
{
    // Code as before...
    return static_cast<R>(std::sqrt(deviation/count));
}
```

现在 R 的默认值为 T，因此如果不指定，默认返回类型将是元素类型。

在模板定义中，带有默认值的模板参数必须位于没有默认值的参数之后。当你为某个参数提供实参时，列表中所有前面的参数都必须指定实参。

当然，模板并不是 sigma() 函数的最佳选择。每个唯一的模板参数组合都会导致编译器生成另一个函数重载，占用内存，因此程序可能会比需要的大得多。

**注意** sigma() 模板中使用的 sqrt() 和 pow() 函数分别用于计算平方根和幂。它们与许多其他函数一起在 <cmath> 头文件中声明。

## 类模板默认参数

类模板的任何或所有参数都可以有默认参数。定义默认参数值的规则相同——所有指定了默认值的参数必须一起位于参数列表的末尾。如果你在创建模板实例时为任何参数提供了值，则必须为列表中所有前面的参数指定值。以下是你可以为之前看到的 CSamples 模板指定默认值的方式：

```cpp
template <class T=double, size_t Size=100> class CSamples
{
public:
// Constructors
CSamples(const T values[], int count);
CSamples(const T& value);
CSamples(T&& value);
CSamples() = default;

bool add(const T& value); // Insert a value
bool add(T&& value); // Insert a value with move semantics
T max() const; // Calculate maximum

private:
T m_Values[Size]; // Array to store samples
int m_Next {}; // Index of free location in m_Values
};
```

以下是使用此模板的示例：

```cpp
double values[] { 2.5, 3.6, 4.7, -15.0, 6.8, 7.2, -8.1 };
CSamples<> data( values, _countof(values) );
```

这里未为任何模板参数指定值，因此应用 double 和 100 的默认值。请注意，尖括号是必需的，即使没有参数值。如果你想指定 size 参数的值，还必须为第一个参数指定值——如下所示：

```cpp
CSamples<double, _countof(values)> data( values, _countof(values) );
```

如果在此处省略第一个参数值，语句将无法编译。让我们看看实际效果。

## 尝试一下：类模板中的默认参数值

此示例演示了带有默认参数值的 CSamples<> 模板。它使用 Ex8_10 中的 CBox 类：

```cpp
// Ex8_12.cpp
// Default values for class template parameters
// Include <iostream>
#include <iomanip> // For operator overload templates
#include <algorithm> // For max(), swap() used in CBox
using std::cout;
using std::endl;
using namespace std::rel_ops;

// Insert code for CBox class and its member from Ex8_10 here...

// CSamples class template definition
template <typename T=double, size_t Size=100> class CSamples
{
public:
// Constructors
CSamples(const T values[], int count);
CSamples(const T& value);
CSamples(T&& value);
CSamples() = default;
bool add(const T& value); // Insert a value
bool add(T&& value); // Insert a value with move semantics
T max() const; // Calculate maximum

private:
T m_Values[Size]; // Array to store samples
int m_Next {}; // Index of free location in m_Values
};
```

```cpp
// Constructor template definition to accept an array of samples
template <typename T, size_t Size>
CSamples<T, Size>::CSamples(const T values[], int count)
{
m_Next = count < Size ? count : Size; // Don't exceed the array
for (int i {}; i < m_Next; ++i) // Store count of samples
m_Values[i] = values[i];
}
```

```cpp
// Constructor to accept a single sample
template <typename T, size_t Size>
CSamples<T, Size>::CSamples(const T& value)
{
m_Values[0] = value; // Store the sample
m_Next = 1; // Next is free
}
```

```cpp
// Constructor to accept a temporary sample
template <typename T, size_t Size>
CSamples<T, Size>::CSamples(T&& value)
{
cout << "Move constructor." << endl;
m_Values[0] = std::move(value); // Store the sample
m_Next = 1; // Next is free
}
```

```cpp
// Function to add a sample
template <typename T, size_t Size>
bool CSamples<T, Size>::add(const T& value)
{
cout << "Add." << endl;
bool OK {m_Next < Size}; // Indicates there is a free place
if (OK)
m_Values[m_Next++] = value; // OK true, so store the value
return OK;
}
```

```cpp
template<typename T, size_t Size>
bool CSamples<T, Size>::add(T&& value)
{
    cout << "Add move." << endl;
    bool OK {m_Next < Size};
    if (OK)
        m_Values[m_Next++] = std::move(value); // OK true, so store the value
    return OK;
}
```

```cpp
// Function to obtain maximum sample
template<typename T, size_t Size>
const T CSamples<T, Size>::max() const
{
    T theMax { m_Values[0] }; // Set first sample as maximum
    for (int i { 1 }; i < m_Next; i++) // Check all the samples
    if (theMax < m_Values[i])
        theMax = m_Values[i]; // Store any larger sample
    return theMax;
}
```

```cpp
int main()
{
    CBox boxes[] {
        CBox { 8.0, 5.0, 2.0 },
        CBox { 5.0, 4.0, 6.0 },
        CBox { 4.0, 3.0, 3.0 },
    };
    // Create the CSamples object to hold CBox objects
    CSamples<CBox> myBoxes { boxes, _countof(boxes) };
    CBox maxBox { myBoxes.max() }; // Get the biggest box
    cout << "The biggest box has a volume of " << maxBox.volume() << endl;
    double values[] { 2.5, 3.6, 4.7, -15.0, 6.8, 7.2, -8.1 };
    CSamples<double> data{ values, _countof(values) };
    cout << "Maximum double value = " << data.max() << endl;
    // Uncomment next line for an error
    // CSamples <, _countof(values) > baddata{ values, _countof(values) };
    int counts[] { 21, 32, 444, 15, 6, 7, 8 };
    CSamples<int, _countof(counts)> dataset{ counts, _countof(counts) };
    cout << "Maximum int value = " << dataset.max() << endl;
    return 0;
}
```

这将产生以下输出：

The biggest box has a volume of 120
Maximum double value = 7.2
Maximum int value = 444

## 工作原理

我在模板定义之外定义了模板的函数成员，以展示如何处理带有指定默认值的多个参数。请注意，模板定义之外出现的每个成员函数定义都包含了两个类模板参数，但不包含默认值。

main() 函数首先为 CBox 对象数组实例化模板，其中第一个模板参数已指定值。第二个参数 Size 将使用默认值 100。

接下来，CSamples<> 模板用于 double 值数组。未指定任何模板参数，因此应用默认值。与函数模板不同，当未指定参数值时，必须提供尖括号。如果你想为 Size 参数指定值，还必须为 T 指定值。取消下一行的注释以查看如果不这样做会出现的编译器错误消息。

CSamples<> 的最后一个用法是用于 int 值数组。两个模板参数都已指定值。你可以省略 Size 值以使用默认值 100，如下所示：

```
CSamples<int> dataset{ counts, _countof(counts) }; // Default 2nd parameter value
```

默认模板参数值在第 10 章你将学习的容器类模板中经常使用。

## 类模板别名

你可以为类模板定义别名，为其部分或全部参数指定值。这可以使代码更易读。为此使用 using 关键字。示例如下：

```
using BoxSamples = CSamples<CBox>;
```

在 ex8_12 的 main() 中定义此别名后，你可以这样定义 myBoxes：

```
BoxSamples myBoxes { boxes, _countof(boxes) };
```

现在，每当你想指定 CSamples<CBox> 类型时，都可以使用 BoxSamples。如果你以这种方式多次使用模板，这尤其有用，因为代码会看起来不那么杂乱。当所有模板参数都有默认值时，你可以使用别名来在定义该类型的变量时省略空尖括号：

```
using Samples = CSamples<>; // Default parameter values
```

```
Samples data { values, _countof(values) };
```

因此，data 是一个变量，其类型由 CSamples 模板的一个实例指定，double 作为第一个参数值，100 作为 Size 参数的值，因此它是 CSamples<double,100> 类型。

使用类型别名在处理第 10 章标准模板库中的容器类模板时，可以大大简化你的代码。

