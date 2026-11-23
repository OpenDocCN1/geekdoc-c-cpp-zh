

```
println!("{}", get<0>(v));
} catch (const bad_variant_access& ex) {
    println!("Exception: {}"s, ex.what());
}
```

输出如下：

```
An std::string
Exception: bad variant access
```

为避免异常，请使用 `std::get_if<index>()` 或 `get_if<T>()` 辅助函数。这些函数接受一个 `variant` 指针，并返回请求值的指针，出错时返回 `nullptr`：

```
string* theString { get_if<string>(&v) };
int* theInt { get_if<int>(&v) };
println!("Retrieved string: {}"s, (theString ? *theString : "n/a"s));
println!("Retrieved int: {}"s, (theInt ? to_string(*theInt) : "n/a"s));
```

输出如下：

```
Retrieved string: An std::string
Retrieved int: n/a
```

可使用 `std::visit()` 辅助函数将访问者模式应用于 `variant`。访问者必须是一个可调用对象，例如函数、lambda 表达式或函数对象，能够接受 `variant` 中可能存储的任何类型。第一个示例仅使用一个泛型 lambda（可接受任何类型）作为传递给 `visit()` 的第一个参数的可调用对象：

```
visit([](auto& value) { println!("Value = {}"s, value); }, v);
```

输出如下：

```
Value = An std::string
```

如果要以不同方式处理 `variant` 中存储的每种类型，则可以编写自己的访问者类。假设你有以下访问者类，它为 `variant` 中的每种可能类型定义了若干个重载的函数调用运算符。此实现将所有函数调用运算符标记为 `static`（自 C++23 起可行），因为它们不需要访问 `MyVisitor` 的任何非静态成员函数或数据成员。

```
class MyVisitor
{
    public:
        static void operator()(int i) { println!("int: {}"s, i); }
        static void operator()(const string& s) { println!("string: {}"s, s); }
        static void operator()(float f) { println!("float: {}"s, f); }
};
```

可以像下面这样将其与 `std::visit()` 一起使用：

```
visit(MyVisitor{}, v);
```

结果是根据 `variant` 中当前存储的值调用相应的重载函数调用运算符。本示例的输出如下：

```
string: An std::string
```

`variant` 不能存储数组，并且与第 1 章 "A Crash Course in C++ and the Standard Library" 中介绍的 `optional` 类似，它不能存储引用。你可以存储指针，或者 `reference_wrapper<T>` 或 `reference_wrapper<const T>` 的实例（参见第 18 章 "Standard Library Containers"）。

> 注意：自 C++23 起，`variant` 是一个 `constexpr` 类，因此可在编译时使用。有关 `constexpr` 类的更多信息，请参见第 9 章 "Mastering Classes and Objects"。

## 任意类型 (std::any)

`std::any` 定义于 `<any>` 中，是一个可以包含任意类型单个值的类。你可以使用 `any` 构造函数或 `std::make_any()` 辅助函数创建其实例。构造完成后，你可以询问 `any` 实例是否包含值以及所包含值的类型。要访问所包含的值，需要使用 `any_cast()`，失败时会抛出 `bad_any_cast` 类型的异常。示例如下：

```
any empty;
any anint { 3 };
any aString { "An std::string" };

println("empty.has_value = {}", empty.has_value());
println("anint.has_value = {}", anint.has_value());

println("anint wrapped type = {}", anint.type().name());
println("aString wrapped type = {}", aString.type().name());

int theInt { any_cast<int>(anint) };
println("{}", theInt);

try {
    int test { any_cast<int>(aString) };
    println("{}", test);
} catch (const bad_any_cast& ex) {
    println("Exception: {}", ex.what());
}
```

输出如下。请注意，`aString` 的包装类型取决于编译器。

```
empty.has_value = false
anint.has_value = true

anint wrapped type = int
aString wrapped type = class std::basic_string<char,struct std::char_traits<char>,class std::allocator<char>>

3
Exception: Bad any_cast
```

你可以为 `any` 实例赋予新值，甚至可以赋予不同类型的新值：

```
any something { 3 }; // Now it contains an integer.
something = "An std::string"; // Now the same instance contains a string.
```

`any` 的实例可以存储在标准库容器中。这样你就可以在单个容器中存储异构数据。唯一的缺点是，你需要执行显式的 `any_cast` 来检索特定值，如下例所示：

```
vector<any> v;
v.push_back(42);
v.push_back("An std::string");
println("{}", any_cast<string>(v[1]));
```

与 `optional` 和 `variant` 类似，你不能在 `any` 实例中存储引用。同样，你可以存储指针，或者 `reference_wrapper<T>` 或 `reference_wrapper<const T>` 的实例。

## 元组

`std::pair` 类定义于 `<utility>` 中，并在第 1 章中介绍，它可以存储恰好两个值，每个值都有特定类型。每个值的类型必须在编译时已知。简要回顾如下：

```
pair<int, string> p1 { 16, "Hello World" };
pair p2 { true, 0.123f }; // Using CTAD.
println("p1 = ({}, {})", p1.first, p1.second);
println("p2 = ({}, {})", p2.first, p2.second);
```

输出如下：

```
p1 = (16, Hello World)
p2 = (true, 0.123)
```

自 C++23 起，`std::format()` 和 `print()` 函数对 `pair` 提供完整支持。例如，前面代码片段中的两条 `println()` 语句可以写成如下形式：

```
println("p1 = {}", p1);
println("p2 = {}", p2);
```

输出如下，字符串用双引号括起来：

```
p1 = (16, "Hello World")
p2 = (true, 0.123)
```

`std::tuple` 定义于 `<tuple>` 中，是 `pair` 的泛化。它允许你存储任意数量的值，每个值都有其特定类型。与 `pair` 类似，`tuple` 具有固定大小和固定值类型，这些类型在编译时确定。

可以使用 `tuple` 构造函数创建 `tuple`，同时指定模板类型和实际值。例如，以下代码创建一个 `tuple`，其第一个元素是整数，第二个元素是字符串，最后一个元素是布尔值：

```
using MyTuple = tuple<int, string, bool>;
MyTuple t1 { 16, "Test", true };
```

与 `pair` 类似，自 C++23 起，`std::format()` 和 `print()` 函数完全支持 `tuple`：

```
println("t1 = {}", t1);
// Outputs: t1 = (16, "Test", true)
```

`std::get<i>()` 用于从 `tuple` 中获取第 `i` 个元素，其中 `i` 是从零开始的索引；也就是说，`<0>` 是 `tuple` 的第一个元素，`<1>` 是第二个元素，以此类推。返回的值具有该索引在 `tuple` 中的正确类型：

```
println("t1 = ({}, {}, {})", get<0>(t1), get<1>(t1), get<2>(t1));
// Outputs: t1 = (16, Test, true)
```

你可以使用来自 `<typeinfo>` 的 `typeid()` 检查 `get<i>()` 是否返回正确类型。以下输出确认 `get<1>(t1)` 返回的值确实是 `std::string`（如前所述，`typeid().name()` 返回的确切字符串取决于编译器）：

```
println("Type of get<1>(t1) = {}", typeid(get<1>(t1)).name());
// Outputs: Type of get<1>(t1) = class std::basic_string<char>,
// struct std::char_traits<char>, class std::allocator<char> >
```

你可以使用 `std::tuple_element` 类模板根据元素的索引在编译时获取元素的类型。`tuple_element` 要求你指定 `tuple` 的类型（本例中为 `MyTuple`），而不是像 `t1` 这样的实际 `tuple` 实例。示例如下：

```
println("Type of element with index 2 = {}", typeid(tuple_element<2, MyTuple>::type).name());
// Outputs: Type of element with index 2 = bool
```

你也可以使用 `std::get<T>()` 根据类型从 `tuple` 中检索元素，其中 `T` 是你要检索的元素的类型，而不是索引。如果 `tuple` 有多个请求类型的元素，编译器会生成错误。例如，你可以像下面这样从 `t1` 中检索字符串元素：

```
println("String = {}", get<string>(t1));
// Outputs: String = Test
```

遗憾的是，遍历 `tuple` 的值并不简单。你无法编写一个简单的循环并调用类似 `get<i>(mytuple)` 的内容，因为 `i` 的值必须在编译时已知。一种可能的解决方案是使用模板元编程，第 26 章 "Advanced Templates" 将详细讨论这一点，并附带打印 `tuple` 值的示例。

可以使用 `std::tuple_size` 类模板查询 `tuple` 的大小。与 `tuple_element` 类似，`tuple_size` 要求你指定 `tuple` 的类型，而不是实际的 `tuple`：

```
println("Tuple Size = {}", tuple_size<MyTuple>::value);
// Outputs: Tuple Size = 3
```

如果你不知道 `tuple` 的确切类型，可以始终使用 `decltype()` 来查询其类型，如下所示：

```
println("Tuple Size = {}", tuple_size<decltype(t1)>::value);
// Outputs: Tuple Size = 3
```

借助类模板参数推导（CTAD），在构造 `tuple` 时可以省略模板类型参数，并让编译器根据传递给构造函数的参数类型自动推导它们。例如，以下代码定义了与之前相同的 `t1` `tuple`，包含一个整数、一个字符串和一个布尔值。请注意，现在必须使用字符串字面量 `"Test"s` 来确保它是 `std::string`：

```
tuple t1 { 16, "Test", true };
```

