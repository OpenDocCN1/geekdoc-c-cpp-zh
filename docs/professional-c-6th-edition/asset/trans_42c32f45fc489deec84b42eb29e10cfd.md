

现在，你可以这样编写代码：

```cpp
NDGrid<int, 3> my3DGrid { 4 };
my3DGrid[2][2][2] = 5;
my3DGrid[1][1][1] = 5;
println("{}", my3DGrid[2][2][2]);
```

为避免主模板与其特化之间的代码重复，你可以将重复代码提取到一个基类中，然后让主模板和特化都从该基类派生；但在本例中，该技术带来的开销将超过节省的代码。

## 可变参数模板

普通模板只能接受固定数量的模板参数。可变参数模板可以接受可变数量的模板参数。例如，以下代码定义了一个可以接受任意数量模板参数的模板，使用名为 Types 的参数包：

```cpp
template <typename... Types>
class MyVariadicTemplate { };
```

> 注意 typename 后面的三个点并非错误。这是定义可变参数模板参数包的语法。参数包是可以接受可变数量参数的东西。

你可以使用任意数量的模板实参来实例化 MyVariadicTemplate，如本例所示：

```cpp
MyVariadicTemplate<int> instance1;
MyVariadicTemplate<string, double, vector<int>> instance2;
```

它甚至可以使用零个模板实参进行实例化：

```cpp
MyVariadicTemplate<> instance3;
```

要禁止使用零个模板实参实例化可变参数模板，可以按如下方式编写模板：

```cpp
template <typename T1, typename... Types>
class MyVariadicTemplate { };
```

使用此定义，尝试使用零个模板实参实例化 MyVariadicTemplate 会导致编译错误。

无法直接遍历传递给可变参数模板的参数。做到这一点的唯一方法是借助模板递归或折叠表达式。以下各节展示了两者的示例。

## 类型安全的可变长度参数列表

可变参数模板允许你创建类型安全的可变长度参数列表。以下示例定义了一个名为 processValues() 的可变参数模板，使其能够以类型安全的方式接受不同类型的可变数量参数。processValues() 函数处理可变长度参数列表中的每个值，并为每个单个参数执行名为 handleValue() 的函数。这意味着你需要为要处理的每种类型编写一个 handleValue() 的重载——本例中为 int、double 和 string：

```cpp
void handleValue(int value) { println("Integer: {}", value); }
void handleValue(double value) { println("Double: {}", value); }
void handleValue(const string& value) { println("String: {}", value); }

void processValues() // Base case to stop recursion
{ /* Nothing to do in this base case. */ }

template <typename T1, typename... Tn>
void processValues(const T1& arg1, const Tn&... args)
{
    handleValue(arg1);
    processValues(args...);
}
```

本示例演示了三个点 (...) 运算符的双重用途。该运算符出现在三个位置，具有两种不同的含义。首先，它用于模板参数列表中类型 T1 之后以及函数参数列表中类型 Tn 之后。在两种情况下，它都表示一个参数包。参数包可以接受可变数量的参数。

... 运算符的第二种用途是出现在函数体中参数名 arg 之后。在这种情况下，它表示参数包展开；该运算符将参数包解包/展开为单独的参数。它基本上获取运算符左侧的内容，并为参数包中的每个模板参数重复一次，用逗号分隔。请看以下语句：

```cpp
processValues(args...);
```

该语句将 args 参数包展开为用逗号分隔的单独参数，然后使用展开后的参数列表调用 processValues() 函数。模板始终至少需要一个参数 T1。使用 args... 递归调用 processValues() 的做法是，每次调用时参数都会减少一个。

由于 processValues() 函数的实现是递归的，你需要有一种停止递归的方法。这通过实现一个不接受任何参数的 processValues() 函数来完成。

你可以按如下方式测试 processValues() 可变参数模板：

```cpp
processValues(1, 2, 3.56, "test", 1.1f);
```

本示例生成的递归调用如下：

```cpp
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

重要的是要记住，这种可变长度参数列表的实现是完全类型安全的。processValues() 函数会根据实际类型自动调用正确的 handleValue() 重载。当你使用未定义 handleValue() 重载的某个类型的参数调用 processValues() 时，编译器会发出错误。

你也可以在 processValues() 的实现中使用第 12 章介绍的转发引用。以下实现使用转发引用 T&&，并使用 std::forward() 对所有参数进行完美转发。完美转发意味着，如果向 processValues() 传递右值，则将其作为右值引用转发；如果传递左值，则将其作为左值引用转发。

```cpp
void processValues() // Base case to stop recursion
{ /* Nothing to do in this base case. */ }

template <typename T1, typename... Tn>
void processValues(T1&& arg1, Tn&&... args)
{
    handleValue(forward<T1>(arg1));
    processValues(forward<Tn>(args)...);
}
```

有一条语句需要进一步解释：

```cpp
processValues(forward<Tn>(args)...);
```

... 运算符用于解包参数包。它对参数包中的每个单独参数使用 std::forward()，并用逗号将它们分隔开。例如，假设 args 是一个包含三个参数 a1、a2 和 a3 的参数包，这三个参数的类型分别为 A1、A2 和 A3。展开后的调用如下所示：

```cpp
processValues(forward<A1>(a1),
           forward<A2>(a2),
           forward<A3>(a3));
```

在使用参数包的函数体内，可以使用 sizeof...(pack) 获取参数包中的参数数量。请注意，这不是使用 ... 进行参数包展开，而是使用类似关键字的特殊语法 sizeof...

```cpp
int numberOfArguments { sizeof...(args) };
```

使用可变参数模板的一个实际示例是编写一个安全且类型安全的 printf() 样式函数模板。这将是一个不错的练习，供你尝试。

## constexpr if

constexpr if 语句是在编译期而非运行期执行的 if 语句。如果 constexpr if 语句的某个分支从未被执行，则该分支永远不会被编译。这种编译期决策在处理可变参数模板时非常有用。例如，之前的 processValues() 实现需要一个基础用例来停止递归（void processValues() {}）。使用 constexpr if，可以避免这种基础用例。请注意，该功能的官方名称是 constexpr if，但在实际代码中你编写的是 if constexpr。

```cpp
template <typename T1, typename... Tn>
void processValues(T1&& t1, Tn&&... args)
{
    handleValue(forward<T1>(t1));
    if constexpr (sizeof...(args) > 0) {
        processValues(forward<Tn>(args)...);
    }
}
```

在此实现中，递归在可变参数包 args 变为空时立即停止。与之前的实现相比，唯一的区别是你不再可以不带任何参数调用 processValues()。这样做会导致编译错误。

## 可变数量的混入类

参数包几乎可以在任何地方使用。例如，以下代码使用参数包为 MyClass 定义可变数量的混入类。第 5 章“使用类进行设计”讨论了混入类的概念。

```cpp
class Mixin1
{
public:
    explicit Mixin1(int i) : m_value { i } {}
    virtual void mixin1Func() { println("Mixin1: {}", m_value); }
private:
    int m_value;
};

class Mixin2
{
public:
    explicit Mixin2(int i) : m_value { i } {}
    virtual void mixin2Func() { println("Mixin2: {}", m_value); }
private:
    int m_value;
};

template <typename... Mixins>
class MyClass : public Mixins...
{
public:
    explicit MyClass(const Mixins&... mixins) : Mixins { mixins }... {}
    virtual ~MyClass() = default;
};
```

