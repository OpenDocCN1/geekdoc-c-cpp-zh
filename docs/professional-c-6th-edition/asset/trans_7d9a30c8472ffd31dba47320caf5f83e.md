

从技术上讲，所有这些都定义在 std::literals 的子命名空间中，例如 std::literals::string_literals。但是，string_literals 和 literals 都是内联命名空间，它们会自动将内容提供给其父命名空间。因此，如果你想使用 s 字符串字面量，可以使用以下任意 using 指令：

```
using namespace std;
using namespace std::literals;
using namespace std::string_literals;
using namespace std::literals::string_literals;
```

## 用户定义字面量

用户定义的字面量应恰好以下划线开头。一些示例是 _i、_s、_km、_miles、_K 等等。

用户定义的字面量是通过编写字面量运算符来实现的。字面量运算符可以以原始模式或熟模式工作。在原始模式下，你的字面量运算符接收一系列字符，而在熟模式下，你的字面量运算符接收特定的已解释类型。例如，以 C++ 字面量 123 为例。原始字面量运算符将其接收为字符序列 '1'、'2'、'3'。熟模式字面量运算符将其接收为整数 123。字面量 0x23 被原始运算符接收为字符 '0'、'x'、'2'、'3'，而熟模式运算符接收整数 35。像 3.14 这样的字面量被原始运算符接收为 '3'、'.'、'1'、'1'、'4'，而熟模式运算符接收浮点值 3.14。

## 熟模式字面量运算符

熟模式字面量运算符应具有以下之一：

- 处理数值：一个类型为 unsigned long long、long double、char、wchar_t、char8_t、char16_t 或 char32_t 的参数
- 处理字符串：两个参数，第一个是 C 风格字符串，第二个字符串的长度，例如 (const char* str, std::size_t len)

例如，以下代码定义了一个存储米单位长度的 Length 类。构造函数是私有的，因为用户只能使用提供的用户定义字面量来构造 Length 实例。代码为用户定义字面量运算符 _km 和 _m 提供了熟模式字面量运算符。这两个都是 Length 的友元，以便它们可以访问私有构造函数。这些运算符的 "" 和下划线之间不能有任何空格。

```
// A class representing a length. The length is always stored in meters.
class Length
{
public:
    long double getMeters() const { return m_length; }
    // The user-defined literals _km and _m are friends of Length so they
    // can use the private constructor.
    friend Length operator"" _km(long double d);
    friend Length operator"" _m(long double d);
private:
    // Private constructor because users should only be able to construct a
    // Length using the provided user-defined literals.
    Length(long double length) : m_length { length } {}
    long double m_length;
};
```

```
Length operator ""_km(long double d) // Cooked _km literal operator
{
    return Length { d * 1000 }; // Convert to meters.
}
Length operator ""_m(long double d) // Cooked _m literal operator
{
    return Length { d };
}
```

这些字面量运算符可以如下使用：

```
Length d1 { 1.2_km };
auto d2 { 1.2_m };
println("d1 = {}m; d2 = {}m", d1.getMeters(), d2.getMeters());
```

输出如下：

d1 = 1200m; d2 = 1.2m

为了演示接受 `const char*` 和 `size_t` 的熟模式字面量运算符的变体，我们可以重新创建标准库提供的标准字符串字面量 `s`，以构造 `std::string`。我们将该字面量命名为 `_s`。

```
string operator ""_s(const char* str, size_t len)
{
    return string { str, len };
}
```

该字面量运算符可以如下使用：

```
string str1 { "Hello World"_s };
auto str2 { "Hello World"_s }; // str2 has as type string
```

如果没有 `_s` 字面量运算符，auto 类型推断将导致 `const char*`：

```
auto str3 { "Hello World" }; // str3 has as type const char*
```

## 原始模式字面量运算符

原始模式字面量运算符需要一个类型为 `const char*` 的参数，即以空字符结尾的 C 风格字符串。以下示例将先前的字面量运算符 `_m` 定义为原始字面量运算符：

```
Length operator ""_m(const char* str)
{
    // Implementation omitted; it requires parsing the C-style string
    // converting it to a long double, and constructing a Length.
    ...
}
```

使用此原始模式字面量运算符与使用熟模式版本相同。

> **注意** 原始模式字面量运算符仅适用于非字符串字面量。例如，`1.23_m` 可以使用原始模式字面量运算符实现，但 `"1.23"_m` 不行。后者需要一个具有两个参数的熟模式字面量：以空字符结尾的字符串及其长度。

## 摘要

本章总结了运算符重载的原理，并提供了重载各类运算符的示例和解释。理想情况下，本章教会你欣赏它所赋予的能力。在整本书中，运算符重载被用来提供抽象和易于使用的类接口。

现在是时候开始深入探讨 C++ 标准库了。下一章从 C++ 标准库提供的功能概述开始，随后是深入探讨库中特定功能的章节。

## 练习

通过解决以下练习，你可以练习本章讨论的内容。所有练习的答案均可随本书网站 www.wiley.com/go/proc++6e 上的代码下载获得。但是，如果你在某个练习上卡住了，请先重读本章的相关部分，尝试自己找到答案，再查看网站上的解答。

- **练习 15-1：** 实现一个 `AssociativeArray` 类模板。该类应在 `vector` 中存储若干元素，每个元素由键和值组成。键始终是 `string`，而值的类型可以使用模板类型参数指定。提供重载的下标运算符，以便可以根据键检索元素。在 `main()` 函数中测试你的实现。注意：此练习只是为了练习使用非整数索引实现下标运算符。在实际中，你应该直接使用标准库提供的 `std::map` 类模板（在第 18 章中讨论）来实现这种关联数组。
- **练习 15-2：** 获取你在练习 13-2 中的 `Person` 类实现，并为其添加插入运算符和提取运算符的实现。确保你的提取运算符可以读回插入运算符写出的内容。
- **练习 15-3：** 为练习 15-2 的解决方案添加一个 `string` 转换运算符。该运算符仅返回由该人的名和姓构造的字符串。
- **练习 15-4：** 从练习 15-3 的解决方案开始，添加一个用户定义字面量运算符 `_p`，它从字符串字面量构造一个 `Person`。它应支持姓氏中包含空格，但不支持名中包含空格。例如，`"Peter Van Weert"_p` 应产生一个 `Person` 对象，其名为 Peter，姓为 Van Weert。

## C++ 标准库概述

### 本章内容？

- 标准库中使用的编码原则
- 标准库提供的功能的高级概述

### 本章的 WILEY.COM 下载

请注意，本章的所有代码示例均可在本书网站 www.wiley.com/go/proc++6e 的“下载代码”选项卡中，作为本章代码下载的一部分获得。

作为 C++ 程序员，你将使用的最重要的库是 C++ 标准库。顾名思义，该库是 C++ 标准的一部分，因此任何符合标准的编译器都应包含它。标准库并非单一整体；它包含几个不同的组件，其中一些你可能已经在使用。你甚至可能认为它们是核心语言的一部分。所有标准库类和函数都在 std 命名空间或其子命名空间中声明。

C++ 标准库的核心是其泛型容器和算法。有些人仍然将库的这个子集称为标准模板库，简称 STL，因为它最初基于一个名为标准模板库的第三方库，该库大量使用了模板。但是，STL 并非 C++ 标准本身定义的术语，因此本书不使用它。标准库的强大之处在于，它以一种方式提供泛型容器和泛型算法，使得大多数算法可以在大多数容器上工作，而不容器存储什么类型的数据。性能是一个重要的方面
