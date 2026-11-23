
使用 CTAD，你无法显式指定元组中存储的类型，因此不能使用 & 来指定引用。如果你想使用 CTAD 生成一个包含非 const 引用或 const 引用的元组，则需要分别使用 ref() 或 cref()，两者都定义在 <functional> 中。这些会创建 reference_wrapper<T> 或 reference_wrapper<const T> 的实例。例如，以下语句生成的元组类型为 tuple<int, double, const double, string>：

```
double d { 3.14 };
string str1 { "Test" };
tuple t2 { 16, ref(d), cref(d), ref(str1) };
```

要测试 t2 中存储的双精度引用，以下代码首先将双精度变量的值写入控制台。对 get<1>(t2) 的调用返回对 d 的引用，因为 ref(d) 用于第二个（索引 1）元组元素。第二条语句更改被引用变量的值，最后一条语句显示 d 的值确实通过元组中存储的引用被更改。请注意，第三行无法编译，因为 cref(d) 用于第三个元组元素；也就是说，它是 d 的 const 引用：

```
println("d = {} ", d);
get<1>(t2) *= 2;
// ERROR because of cref().
println("d = {} ", d);
// Outputs:
// d = 3.14
// d = 6.28
```

如果没有类模板参数推导，你可以使用 std::make_tuple() 函数模板来创建元组。由于它是函数模板，支持函数模板参数推导，因此也允许你仅通过指定实际值来创建元组。类型会在编译时自动推导。以下是示例：

```
auto t2 { make_tuple(16, ref(d), cref(d), ref(str1) ); }
```

## 解构元组

将元组分解为其各个元素有两种方式：结构化绑定和 std::tie()。

## 结构化绑定

结构化绑定自 C++17 起可用，它可以轻松地将元组分解为独立的变量。例如，以下代码定义了一个由整数、字符串和布尔值组成的元组，然后使用结构化绑定将其分解为三个不同的变量：

```
tuple t1 { 16, "Test's", true };
auto [i, str, b] { t1 };
println("Decomposed: i = {}, str = \"{}\", b = {}", i, str, b);
```

你也可以将元组分解为引用，从而允许你通过这些引用修改元组的内容。以下是示例：

```
auto [i2, str2, b2] { t1 };
i2 *= 2;
str2 = "Hello World";
b2 = !b2;
```

使用结构化绑定时，在分解元组时不能忽略特定元素。如果你的元组有三个元素，那么你的结构化绑定需要三个变量。

## tie

如果你想在不使用结构化绑定的情况下分解元组，可以使用 std::tie() 实用函数，它生成一个引用元组。以下示例首先创建一个由整数、字符串和布尔值组成的元组。然后它创建三个变量——一个整数、一个字符串和一个布尔值——并将这些变量的值写入控制台。tie(i, str, b) 调用创建一个包含对 i 的引用、对 str 的引用和对 b 的引用的元组。赋值运算符用于将元组 t1 赋值给 tie() 的结果。因为 tie() 的结果是一个引用元组，所以赋值实际上会更改三个独立变量中的值，这从赋值后输出的值中可以看出：

```
tuple t1 { 16, "Test's", true };
int i { 0 };
string str;
bool b { false };
println("Before: i = {}, str = \"{}\", b = {}", i, str, b);
tie(i, str, b) = t1;
println("After: i = {}, str = \"{}\", b = {}", i, str, b);
```

结果如下：

Before: i = 0, str = "", b = false
After: i = 16, str = "Test's", b = true

使用 tie() 你可以忽略不希望被分解的某些元素。对于被分解的元素，不要使用变量名，而是使用特殊的 std::ignore 值。例如，可以通过将前一个示例中的 tie() 语句替换为以下示例来忽略 t1 元组的字符串元素：

```
tie(i, ignore, b) = t1;
```

## 连接

你可以使用 std::tuple_cat() 将两个元组连接为一个。在以下示例中，t3 的类型是 tuple<int, string, bool, double, string>：

```
tuple t1 { 16, "Test's", true };
tuple t2 { 3.14, "string 2's" };
auto t3 { tuple_cat(t1, t2) };
println("{}", t3);
```

输出如下：

t3 = (16, "Test's", true, 3.14, "string 2's")

## 比较

元组支持所有比较运算符。为了使比较运算符正常工作，元组中存储的元素类型也应支持这些运算符。以下是示例：

```
tuple t1 { 123, "def" };
tuple t2 { 123, "abc" };
if (t1 < t2) { println("t1 < t2"); }
else { println("t1 >= t2"); }
```

输出如下：

```
t1 >= t2
```

元组比较可用于轻松为具有多个数据成员的自定义类型实现字典序比较运算符。例如，假设你有以下带有三个数据成员的类：

```
class Foo
{
public:
    explicit Foo(int i, string s, bool b)
        : m_int { i }, m_str { move(s) }, m_bool { b } {}
private:
    int m_int;
    string m_str;
    bool m_bool;
};
```

通过显式默认 `operator<=>`，可以轻松正确实现比较 `Foo` *所有* 数据成员的完整比较运算符集，如下所示：

```
auto operator<=>(const Foo& rhs) const = default;
```

这会自动比较所有数据成员。但是，如果类的语义是两个实例之间的比较应仅考虑数据成员的一个子集，那么为这样的类正确实现一整套比较运算符就并非易事！但是，借助 `std::tie()` 和三路比较运算符（`operator<=>`），它变得简单了，只需一行代码。以下是针对 `Foo` 的 `operator<=>` 实现，它仅比较 `m_int` 和 `m_str` 数据成员，忽略 `m_bool`：

```
auto operator<=>(const Foo& rhs) const
{
    return tie(m_int, m_str) <=> tie(rhs.m_int, rhs.m_str);
}
```

以下是其用法示例：

```
Foo f1 { 42, "Hello", false };
Foo f2 { 42, "World", false };
println("{}", (f1 < f2)); // Outputs true
println("{}", (f2 > f1)); // Outputs true
```

## make_from_tuple

std::make_from_tuple<T>() 构造给定类型 `T` 的对象，将给定元组的元素作为参数传递给 `T` 的构造函数。例如，假设你有以下类：

```
class Foo
{
public:
    explicit Foo(string str, int i) : m_str { move(str) }, m_int { i } {}
private:
    string m_str;
    int m_int;
};
```

你可以按如下方式使用 make_from_tuple()：

```
tuple myTuple { "Hello world.", 42 };
auto foo { make_from_tuple<Foo>(myTuple) };
```

从技术上讲，传递给 make_from_tuple() 的参数不必是元组，但必须是支持 std::get<>() 和 tuple_size 的东西。std::array 和 pair 也都满足这些要求。

这个函数在日常使用中并不十分实用，但在使用模板和模板元编程编写泛型代码时非常有用。

## apply

std::apply() 调用给定的可调用对象，将给定元组的元素作为参数传递。以下是示例：

```
int add(int a, int b) { return a + b; }
...
println("{}", apply(add, tuple { 39, 3 }));
```

与 make_from_tuple() 类似，这个函数在使用模板和模板元编程编写泛型代码时比在日常使用中更有用。

## 可选：单子操作

第 1 章介绍了 std::optional 的基础知识。C++23 向 optional 添加了三个新成员函数，统称为单子操作。这些操作允许你在 optional 上链式调用操作，而无需在应用每个操作之前检查 optional 是否包含值。

以下单子操作可用：

- transform(F)：如果 *this 包含值，则返回包含使用 *this 的值作为参数调用 F 的结果的 optional；否则，返回一个空 optional
- and_then(F)：如果 *this 包含值，则返回使用 *this 的值作为参数调用 F 的结果（必须是 optional）；否则，返回一个空 optional
- or_else(F)：如果 *this 包含值，则返回 *this；否则，返回调用 F 的结果（必须是 optional）

让我们看一个示例。以下函数解析给定字符串中的整数，并将结果作为 optional 返回。如果字符串无法解析为整数，则返回一个空 optional。

```
optional<int> Parse(const string& str)
{
    try { return stoi(str); }
    catch (...) { return {}; }
}
```

以下循环会反复要求用户提供一些输入。调用 Parse() 来解析用户的输入。如果输入成功解析为整数，则使用 and_then() 将整数加倍，并使用 transform() 将其转换回字符串。如果输入无法解析，则使用 or_else() 
