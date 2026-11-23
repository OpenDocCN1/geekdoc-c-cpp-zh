

作为用户，您无需担心内存管理，因为 vector 会自动分配足够的内存来容纳其元素。vector 是动态的，这意味着元素可以在运行时添加和删除。第 18 章“标准库容器”将更详细地介绍容器，但 vector 的基本用法很简单，这就是为什么它在本书开头就被介绍，以便可以在示例中使用。以下代码演示了 vector 的基本功能：

```
// Create a vector of integers.
vector<int> myVector { 11, 22 };

// Add some more integers to the vector using push_back().
myVector.push_back(33);
myVector.push_back(44);

// Access elements.
println("First element: {}", myVector[0]);
```

myVector 被声明为 vector<int>。尖括号用于指定模板参数，这与 std::array 相同。vector 是一个泛型容器。它可以包含几乎任何类型的对象，但 vector 中的所有元素必须是相同的类型。此类型在尖括号之间指定。模板在第 12 章和第 26 章“高级模板”中详细讨论。

与 std::array 一样，vector 类模板支持 CTAD，允许您按如下方式定义 myVector：

```
vector myVector { 11, 22 };
```

同样，CTAD 的工作需要一个初始化器。以下代码是非法的：

```
vector myVector;
```

要向 vector 添加元素，可以使用 push_back() 成员函数。单个元素可以使用类似于数组的语法访问，即 operator[]。

## std::pair

std::pair 类模板定义在 <utility> 中。它将两个可能类型不同的值组合在一起。这些值可以通过 first 和 second 公共数据成员访问。以下是一个示例：

```
pair<double, int> myPair { 1.23, 5 };
println("{} {}", myPair.first, myPair.second);
```

pair 也支持 CTAD，因此您可以按如下方式定义 myPair：

```
pair myPair { 1.23, 5 };
```

> NOTE 虽然您可以编写一个返回 std::pair 的函数，但建议编写一个包含这两个值的小型结构体或类，并从函数中返回它。返回 pair 的缺点是客户端代码必须使用 first 和 second 来访问这两个值。通过返回合适的结构体或类，您可以为这两个值赋予更有意义的名称。

## std::optional

std::optional 定义在 <optional> 中，它持有特定类型的值，或者不持有任何值。它已在本章中介绍，因为它是本书中一些示例中有用的类型。

基本上，如果您希望允许值为可选，optional 可以用于函数参数。当函数可能返回某个值或不返回时，它也常被用作函数的返回类型。这样就不需要从函数中返回“特殊”值，例如 nullptr、-1、EOF 等。它还消除了将函数编写为返回布尔值（表示成功或失败）的需求，同时将函数的实际结果存储在作为输出参数传递给函数的参数中（即引用到非 const 的类型参数，将在本章后面讨论）。

optional 类型是一个类模板，因此您必须在尖括号之间指定实际需要的类型，例如 optional<int>。这种语法与您指定 vector 中存储的类型的方式类似，例如 vector<int>。

以下是一个返回 optional 的函数示例：

```cpp
optional<int> getData(bool giveIt)
{
    if (giveIt) {
        return 42;
    }
    return nullptr; // or simply return {};
}
```

您可以按如下方式调用此函数：

```cpp
optional<int> data1 { getData(true) };
optional<int> data2 { getData(false) };
```

要确定 optional 是否有值，请使用 has_value() 成员函数，或者直接在 if 语句中使用 optional：

```cpp
println(*data1.has_value() == {}, data1.has_value());
if (!data2) {
    println("data2 has no value.");
}
```

如果 optional 有值，您可以使用 value() 或解引用运算符 * 来检索它。该运算符将在本章后面关于指针的上下文中详细讨论。

```cpp
println(*data1.value() == {}, *data1.value());
println(*data1.value() == {}, *data1.value());
```

如果在空 optional 上调用 value()，将抛出 std::bad_optional_access 异常。异常将在本章后面介绍。

value_or() 可用于返回 optional 的值，或者在 optional 为空时返回另一个值：

```cpp
println(*data2.value() == {}, *data2.value_or(0));
```

您不能在 optional 中存储引用（将在本章后面讨论），因此 optional<T&> 不可用。相反，您可以在 optional 中存储指针。

## 结构化绑定

结构化绑定允许您声明多个变量，这些变量由数组、结构体或 pair 等数据结构中的元素初始化。

假设您有以下 std::array：

```
array values { 11, 22, 33 };
```

您可以按如下方式声明三个变量 x、y 和 z，并用数组中的三个值对其进行初始化。对于结构化绑定，必须使用 auto 关键字，例如，您不能指定 int 而不是 auto。

```
auto [x, y, z] { values };
```

使用结构化绑定声明的变量数量必须与右侧表达式中的值的数量匹配。

如果所有非静态成员都是公共的，结构化绑定也适用于结构体。以下是一个示例：

```
struct Point { double m_x, m_y, m_z; };
Point point;
point.m_x = 1.0; point.m_y = 2.0; point.m_z = 3.0;
auto [x, y, z] { point };
```

作为最后一个示例，以下代码片段将 pair 的元素分解为单独的变量：

```
pair myPair { "hello", 5 };
auto [theString, theInt] { myPair }; // Decompose using structured bindings.
println("theString: {}", theString);
println("theInt: {}", theInt);
```

也可以使用结构化绑定语法创建一组引用到非 const 或引用到 const，方法是使用 auto& 或 const auto& 而不是 auto。引用到非 const 和引用到 const 都将在本章后面讨论。

## 循环

计算机非常适合重复执行相同的操作。C++ 提供了四种循环机制：while 循环、do/while 循环、for 循环和基于范围的 for 循环。

### while 循环

while 循环允许您重复执行一段代码，只要表达式的求值结果为 true。例如，以下完全愚蠢的代码打印五次“This is silly。”：

```
int i { 0 };
while (i < 5) {
    println("This is silly.");
    ++i;
}
```

关键字 `break` 可在循环中使用，以立即跳出循环并从循环后的代码行恢复程序执行。关键字 `continue` 可用于返回循环顶部并重新求值 `while` 表达式。但是，在循环中使用 `continue` 通常被认为是不良风格，因为它会导致程序执行有些杂乱无章地跳转，因此应谨慎使用。

### do/while 循环

C++ 对 `while` 循环有一种变体，称为 `do/while`。它与 `while` 循环的工作方式类似，只是要执行的代码放在前面，而是否继续的条件检查在末尾进行。这样一来，当您希望一段代码至少执行一次，并可能根据某些条件执行更多次时，可以使用循环。以下示例打印一次语句“This is silly.”，即使条件最终为 false：

```
int i { 100 };
do {
    println("This is silly.");
    ++i;
} while (i < 5);
```

### for 循环

`for` 循环提供了另一种循环语法。任何 `for` 循环都可以转换为 `while` 循环，反之亦然。但是，`for` 循环语法通常更方便，因为它从起始表达式、结束条件和每次迭代结束时要执行的语句来看待循环。在以下代码中，`i` 初始化为 0；只要 `i` 小于 5，循环就继续；并且在每次迭代结束时，`i` 递增 1。此代码与前面的 `while` 循环示例做同样的事情，但更易读，因为起始值、结束条件和每次迭代语句都显示在同一行上。

```
for (int i { 0 }; i < 5; ++i) {
    println("This is silly.");
}
```

### 基于范围的 for 循环

基于范围的 `for` 循环是第四种循环机制。它允许轻松遍历容器中的元素。这种循环适用于 C 风格数组、初始化列表（将在本章后面讨论）以及任何支持 `begin()` 和 `end()` 函数并返回迭代器的类型（参见第 17 章，例如 `std::array`、`vector` 以及第 18 章“标准库容器”中讨论的所有其他标准库容器。）

以下示例首先定义一个包含四个整数的数组。基于范围的 `for` 循环随后遍历该数组中每个元素的副本并打印每个值。要遍历元素本身而不创建副本，请使用引用变量，如本章后面所述。

```
array arr { 1, 2, 3, 4 };
for (int i : arr) { println("{}", i); }
```

