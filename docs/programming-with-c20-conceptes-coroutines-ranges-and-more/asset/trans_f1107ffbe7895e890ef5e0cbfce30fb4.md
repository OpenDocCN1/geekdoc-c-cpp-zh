

## 9.1 C++11: 用户自定义字面量

用户自定义字面量允许自 C++11 起使用用户自定义字面量为数据添加后缀。这将导致调用特殊运算符 operator"" _myLiteral，它转换或构造一个对象。它们仅适用于数字或字符等常量。

```
template<fixed_string Str>
constexpr auto operator"" _fs()
{
    return FormatString<Str>{};
}
```

这里我们可以看到，我们再次使用了将类类型作为非类型模板参数（NTPT）的新能力。对于 UDL _fs，我们定义了一个接受 fixed_string 并返回 auto 的运算符模板。在运算符内部，我们返回 FormatString 的一个新实例，它将 NTPT Str 作为模板参数传递。

```
print("%s, %s_fs", "Hello", "C++20");
```

这样看起来好多了。长类型名称和花括号都不见了。带有 UDL 的解决方案现在看起来像是可以展示给用户的东西。目前为止，一切都好。接口看起来不错。现在让我们看看如何添加增值部分。

### 9.4.3 检查格式字符串中的说明符数量

有了 FormatString 以及 UDL，我们现在有了 _fs，一种创建此类对象的好方法，还有 print，一个可接受格式参数的可变参数模板。借助 FormatString 中的 numArgs，我们也已经拥有了此类对象中格式说明符的数量。是时候使用这些信息了。在编译时进行此类检查，还有比 static_assert 更好的选择吗：

```
void print(auto fmt, const auto&... args)
{
    // Use the count of arguments and compare it to the size of the pack
    static_assert(fmt.numArgs == sizeof...(args));
    printf(fmt, args...);
}
```

在 6 中，我们看到一个 static_assert，它使用 FormatString 中的静态成员 numArgs，并将 numArgs 与 print 的参数包中的元素数量进行比较。为什么这个检查有效，而直接传递一个字符串在 static_assert 中却不行？如你所见，fmt 是一个函数参数。你可能也知道，参数永远不是 constexpr。因此它们不能用于 static_assert。然而，我声称第 258 页的清单 9.12 中的代码可以编译。代码能够编译的原因是，fmt 看起来像一个函数参数，好吧，它确实也是一个，但在 static_assert 中，我们并不使用参数的运行时值。我们使用参数类型的静态成员！这就是这里的区别。你可以将 fmt 的静态成员与类型特征（如 value 或 type）中的静态信息进行比较。多亏了 FormatString 的设计，我们需要的所有信息都存储为静态 constexpr 纯右值（prvalue）。这正是此方法的妙处！它看起来像一个函数参数，可以像函数参数一样传递，但它还包含可在 static_assert 中使用的静态数据成员。这种技术并不新鲜。正如我所指出的，它与类型特征是一样的。太棒的是，我们可以在 C++20 中将这种现有技术与字符串结合起来。但是，在过于兴奋之前，让我们继续。

### 9.4.4 检查类型和说明符是否匹配

尽管上一节的成就已经很出色，至少在我看来，我们还能做得更多。从 std::format 我们知道，验证给定说明符是否带有匹配的类型是可能的。我们的 print 函数也应该有这样的检查。

我们在这里再次走捷径，以便示例能适应本章。编写我们的检查所需的第一件事是一个辅助函数，它知道哪个说明符属于哪个类型。有更好的方法来做到这一点，不需要在单个函数中如此静态，但我在这里将展示的内容能让你了解大致情况。

```
template<typename T, typename U>
constexpr bool plain_same_v =  // Helper type-trait to strip the type down
    std::is_same_v<std::remove_cvref_t<T>,
        std::remove_cvref_t<U>>;

template<typename T>
constexpr static bool match(const char c)
{
    switch(c) {  // Our specifier to type mapping table
    case 'd': return plain_same_v<int, T>;
    case 'c': return plain_same_v<char, T>;
    case 'f': return plain_same_v<double, T>;
    case 's':  // Character strings are a bit more difficult
    return (plain_same_v<char,
        std::remove_all_extents_t<T>> and
        (plain_same_v<char,
        std::remove_all_extents_t<T>> and
        std::is_pointer_v<T>);
    default: return false;
    }
}
```

第 259 页的清单 9.13 中有一个函数模板，它接受一个类型模板参数和一个作为说明符的 `const char` 字符。类型特征 `plain_same_v`（在 4 中）是一个辅助工具，它在底层使用 `std::is_same`，但从类型中移除了所有 cv 限定符，因为此时我们只关心不带任何其他限定的基础类型。如果格式说明符和类型的配对匹配，函数 match 返回 true，否则返回 false。这是我们可以添加其他说明符-类型映射的地方。`std::format` 使用类模板进行此检查的方式要灵活得多，但我喜欢保持此示例简短。

现在我们有了这种映射函数，需要一种方法来获取给定索引处的说明符。这是在格式字符串中搜索百分号字符。我们再次使用新的 ranges 配合 `find` 在格式字符串中找到目标。我们在循环中执行此操作，次数等于提供的索引。

```
template<int I, typename CharT>
constexpr auto get(const std::span<const CharT>& str)
{
    auto    start = std::begin(str);
    const auto end  = std::end(str);

    for(int i = 0; i < I; ++i) {  // Do it I-times
        // Find the next percent sign
        start = std::ranges::find(start, end, '%');
        ++start;  // Without this we see the same percent sign
    }

    return *start;  // Return the format specifier character
}
```

函数 get 再次没什么特别的。我们可以在 C++11 模式下实现 get，用 std::find 替换 std::ranges::find。

现在我们手头有一些零件，接下来需要的是使用它们的代码。另一个名为 IsMatching 的函数模板，用于检查说明符-类型配对是否匹配。

与 C++ 中一贯的情况一样，编写 IsMatching 函数有很多种方法。我将使用带有模板头的 lambda，如第 210 页的 §7.4.1 所介绍，并配合 std::index_sequence。这种组合允许我使用折叠表达式，并为参数包中的每个参数展开 match<Ts>(get<I>(str))。以下是实现：

```
template<typename CharT, typename... Ts>
constexpr bool IsMatching(std::span<const CharT> str)
{
    return [&]<size_t... I>(std::index_sequence<I...>)
    {
        return ((match<Ts>(get<I>(str))) && ...);
    }
    (std::make_index_sequence<sizeof...(Ts)>());
}
```

![](img/803936c2944ddb5f3b4ce388d7d44814_262_0.png)

图 9.1：递归与折叠表达式，用于查找第一个不匹配的项。

我在这里更喜欢 lambda 方式并使用折叠表达式。相反，我们可以编写一个递归函数，每次拆分一个参数并检查它。然后参数会从最内层递归向外层检查，对于大量参数来说，这比折叠表达式解决方案耗时更多。在这里，检查实际上会在从最外层到最内层的第一个元素不匹配时立即结束。图 9.1 说明了这两种方法。

太棒了，我们拥有所需的所有构建块。我们的说明符-类型匹配检查所剩下的就是在 print 中使用这些部分：

```
template<typename... Args>
void print(auto fmt, const Args&... ts)
{
    // Use the count of arguments and compare it to the size of the pack
    static_assert(fmt.numArgs == sizeof...(Args));
    // cannot pass ts... because that is run-time
    static_assert(
        IsMatching<std::decay_t<decltype(fmt.fmt.data[0])>,
        Args...>(fmt.fmt.data));
    printf(fmt, ts...);
}
```

如你所见，说明符-类型匹配检查是通过第二个 static_assert 完成的。那个 static_assert 有点难读。首先，当我们调用 IsMatching 时，需要获取 fixed_string 的基础类型。但这次，有了 fmt，我们手头没有类型。我们需要 decltype 来获取 FormatString 中 fixed_string 第一个元素的类型。然后，我们再次需要从类型中剥离限定符和数组属性。这就是我们在 ① 中看到的部分。如果我们满足于例如使用 char 作为类型，就可以省去所有这些。然而，我选择使用泛型方法。在弄清楚该类型后，我们在 ② 中向 IsMatching 提供展开的格式参数包。最后，我们将 fixed_string 数据传递给 IsMatching。我们必须将展开的格式参数作为非函数参数提供的原因是，参数是运行时值。然而，它们的类型不是。记住，此时关注的是类型，而不是它们的内容。

恭喜，我们拥有一个在编译时检查以下内容的 print 函数：

- 格式说明符的数量与参数数量匹配；
- 所有格式说明符都与相应提供的参数匹配。

如果我们搞错了什么，编译器会立即提供帮助。这个解决方案还有另一个好处。我们现在不再需要为每个使用 print 的函数构建测试用例，以检查使用特定参数集调用是否抛出异常。多亏了编译时部分，每次和每个地方使用 print 时，一切都会自动检查。编译器在实例化 print 时必须这样做。当然，这并不意味着你应该停止编写单元测试。

### 9.4.5 启用更多用例并防止错误

目前为止我们拥有的非常出色。只是，在更大的项目中，可能需要提供来自例如 char 缓冲区的格式字符串，或者人们尝试用 const char* 调用 print。使用当前实现，这两种情况都可能导致难以解释的编译错误。让我们改进这一点。我们先从较简单的一个开始，为 char 缓冲区提供 print。当格式字符串在运行时创建时，这很有用。

```
void print(char* s, const auto&... ts)
{

