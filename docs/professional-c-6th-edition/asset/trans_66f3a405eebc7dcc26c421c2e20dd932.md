

要查询一个 optional 是否包含实际值，你使用 `has_value()` 成员函数，而 `value()` 用于检索这个值。

这个函数模板适用于任何 `Grid`，只要存储在网格中的元素类型有加法运算符即可。这个实现唯一的问题是它访问了 `Grid` 类的私有成员 `m_width` 和 `m_height`。显而易见的解决方案是使用公共 `getWidth()` 和 `getHeight()` 成员函数，但让我们看看如何将函数模板设为类模板的友元。在这个示例中，你可以将运算符设为 `Grid` 类模板的友元。然而，`Grid` 和 `operator+` 都是模板。你真正想要的是，对于特定类型 `T` 的 `operator+` 的每个实例化，都是同一类型的 `Grid` 模板实例化的友元。语法如下：

```
template <typename T>
class Grid
{
    public:
        friend Grid operator+<T>(const Grid& lhs, const Grid& rhs);
        // Omitted for brevity
};
```

这个友元声明很棘手：你的意思是，对于类型 `T` 的类模板实例，`operator+` 的 `T` 实例化是一个友元。换句话说，类实例化和函数实例化之间存在一对一的友元映射。特别要注意 `operator+` 上的显式模板规范 `<T>`。这种语法告诉编译器 `operator+` 本身就是一个模板。

可以按如下方式测试这个友元 `operator+`。以下代码首先定义了两个辅助函数模板：`fillGrid()`，用于用递增数字填充任何 `Grid`；以及 `printGrid()`，用于将任何 `Grid` 打印到控制台。

```
template <typename T> void fillGrid(Grid<T>& grid)
{
    T index { 0 };
    for (size_t y { 0 }; y < grid.getHeight(); ++y) {
        for (size_t x { 0 }; x < grid.getWidth(); ++x) {
            grid.at(x, y) = ++index;
        }
    }
}
```

```
template <typename T> void printGrid(const Grid<T>& grid)
{
    for (size_t y { 0 }; y < grid.getHeight(); ++y) {
        for (size_t x { 0 }; x < grid.getWidth(); ++x) {
            const auto element { grid.at(x, y) };
            if (element.has_value()) {
                print("{}", element.value());
            } else {
                print("n/a");
            }
        }
        print("\n");
    }
}
```

```
```cpp
int main()
{
    Grid<int> grid1 { 2, 2 };
    Grid<int> grid2 { 3, 3 };

    fillGrid(grid1);
    printGrid(grid1);
    fillGrid(grid2);
    printGrid(grid2);

    auto result { grid1 + grid2 };
    printGrid(result);
}
```
```

## 关于模板类型参数推导的更多内容

编译器根据传递给函数模板的参数推导函数模板参数的类型。无法推导的模板参数必须显式指定。

例如，以下 add() 函数模板需要三个模板参数：返回值的类型和两个操作数的类型：

```
```cpp
template <typename RetType, typename T1, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
```
```

你可以按如下方式调用这个函数模板，指定所有三个参数：

```
```cpp
auto result { add<long long, int, int>(1, 2) };
```
```

然而，由于模板参数 T1 和 T2 是函数的参数，编译器可以推导这两个参数，因此你可以通过仅指定返回值类型来调用 add()：

```
```cpp
auto result { add<long long>(1, 2) };
```
```

这只有在要推导的参数位于参数列表末尾时才有效。假设函数模板定义如下：

```
```cpp
template <typename T1, typename RetType, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
```
```

你必须指定 RetType，因为编译器无法推导该类型。然而，由于 RetType 是第二个参数，你也必须显式指定 T1：

```
```cpp
auto result { add<int, long long>(1, 2) };
```
```

你也可以为返回类型模板参数提供默认值，这样你就可以在不指定任何类型的情况下调用 add()：

```
```cpp
template <typename RetType = long long, typename T1, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
...
auto result { add(1, 2) };
```
```

## 函数模板的返回类型

继续 add() 函数模板的示例，让编译器推导返回值类型不是很好吗？固然很好；然而，返回类型取决于模板类型参数，那么你该如何做到这一点呢？例如，考虑以下函数模板：

```
```cpp
template <typename T1, typename T2>
RetType add(const T1& t1, const T2& t2) { return t1 + t2; }
```
```

在这个示例中，RetType 应该是表达式 t1+t2 的类型，但你不知道这个类型，因为你不知道 T1 和 T2 是什么。

如第 1 章所讨论，自 C++14 起，你可以要求编译器自动推导函数的返回类型。因此你可以简单地这样写 add()：

```
template <typename T1, typename T2>
auto add(const T1& t1, const T2& t2) { return t1 + t2; }
```

然而，使用 auto 推导表达式类型会剥离引用和 const 限定符，而 decltype 不会剥离这些限定符。这种剥离对于 add() 函数模板来说没问题，因为 operator+ 通常无论如何都会返回一个新对象，但这种剥离对于某些其他函数模板可能不可取，所以让我们看看如何避免它。

然而，在继续函数模板示例之前，让我们先使用非模板示例来看看 auto 和 decltype 之间的区别。假设你有以下函数：

```
const std::string message("Test");
const std::string& getString() { return message; }
```

你可以调用 getString() 并将结果存储在类型指定为 auto 的变量中，如下所示：

```
auto s1 { getString() };
```

因为 auto 会剥离引用和 const 限定符，s1 的类型是 string，因此会进行一次拷贝。如果你想要一个 const 引用，你可以显式地将其声明为引用并标记为 const，如下所示：

```
const auto& s2 { getString() };
```

另一种解决方案是使用 decltype()，它不会剥离任何内容：

```
decltype(getString()) s3 { getString() };
```

在这种情况下，s3 的类型是 const string；然而，存在代码重复，因为你需要指定两次 getString()，当 getString() 是一个更复杂的表达式时，这可能很麻烦。这通过 decltype(auto) 得到解决：

```
decltype(auto) s4 { getString() };
```

s4 也是 const string& 类型。

因此，有了这些知识，我们可以使用 decltype(auto) 编写 add() 函数模板，以避免剥离任何 const 和引用限定符：

```
template <typename T1, typename T2>
decltype(auto) add(const T1& t1, const T2& t2) { return t1 + t2; }
```

在 C++14 之前——即在支持函数返回类型推导和 decltype(auto) 之前——这个问题是使用 C++11 引入的 decltype( expression ) 来解决的。例如，你可能会认为可以写出以下内容：

```
template <typename T1, typename T2>
decltype(t1+t2) add(const T1& t1, const T2& t2) { return t1 + t2; }
```

然而，这是错误的。你在原型行的开头使用了 t1 和 t2，但此时它们尚未知晓。t1 和 t2 在语义分析器到达参数列表末尾时才会变得已知。

这个问题过去是使用替代函数语法来解决的。请注意，使用这种语法时，auto 用于原型行的开头，实际返回类型在参数列表之后指定（后置返回类型）；因此，参数的名称（及其类型，进而 t1+t2 的类型）是已知的：

```
template <typename T1, typename T2>
auto add(const T1& t1, const T2& t2) -> decltype(t1+t2)
{
    return t1 + t2;
}
```

另一种选择是使用 std::declval<>().()，它返回你请求的类型的右值引用。这不是一个完全构造的对象，因为没有调用构造函数！你不能在运行时使用该对象。你应该只将其与 decltype() 结合使用，例如。它在泛型代码中以及当你需要创建某种未知类型的对象时非常有用。在这种情况下，你不能调用任何合理的构造函数，因为你不知道未知类型支持哪些构造函数。让我们看一个示例。之前在原型行开头具有显式返回类型 decltype(t1+t2) 的 add() 代码片段无法编译，因为此时名称 t1 和 t2 尚未知晓。要解决这个问题，你可以按如下方式使用 declval<>()：

```
template <typename T1, typename T2>
decltype(std::declval<T1>() + std::declval<T2>()) add(const T1& t1, const T2& t2)
{
    return t1 + t2;
}
```

> 注意 现在 C++ 支持 auto 返回类型推导和 decltype(auto)，建议使用其中一种机制，而不是替代函数语法或 declval<>()。

## 缩写函数模板语法

缩写函数模板语法使编写函数模板更加容易。让我们再看看上一节中的 add() 函数模板：

```
template <typename T1, typename T2>
decltype(auto) add(const T1& t1, const T2& t2) { return t1 + t2; }
```

乍一看，这是一种相当冗长的语法，用于指定一个简单的函数模板。使用缩写函数模板语法，可以更优雅地写成如下形式：

```
decltype(auto) add(const auto& t1, const auto& t2) { return t1 + t2; }
```

使用这种语法，不再需要模板头 template<> 来指定模板参数。相反，之前实现使用 T1 和 T2 作为函数参数类型的地方，现在指定为 auto。这种缩写语法只是语法糖；编译器

