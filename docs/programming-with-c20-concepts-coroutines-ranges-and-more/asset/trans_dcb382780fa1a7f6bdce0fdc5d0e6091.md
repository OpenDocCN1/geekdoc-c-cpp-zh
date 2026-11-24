

```
constexpr bool plain_same_v = // Helper type-trait to strip the type
std::is_same_v<std::remove_cvref_t<T>,
std::remove_cvref_t<U>>;
template<typename T>
constexpr static bool match(const char c)
{
switch(c) { // Our specifier to type mapping table
case 'd': return plain_same_v<int, T>;
case 'c': return plain_same_v<char, T>;
case 'f': return plain_same_v<double, T>;
case 's': // Character strings are a bit more difficult
return (plain_same_v<char,
std::remove_all_extents_t<T>> and
std::is_array_v<T>) or
(plain_same_v<char,
std::remove_all_extents_t<T>> and
std::is_pointer_v<T>);
default: return false;
}
}
```

在第 259 页的清单 9.13 中，有一个函数模板，它接受一个类型模板参数和一个 const char 字符作为说明符。类型特征 plain_same_v（在 4 中）是一个辅助工具，它在底层使用 std::is_same_v，但会从类型中移除所有 cv-限定符，因为此时我们只关心不带任何其他限定符的基础类型。如果格式说明符和类型这一对匹配，函数 match 返回 true，否则返回 false。这就是我们可以添加其他说明符-类型映射的地方。std::format 使用类模板进行此检查的方式要灵活得多，但我希望保持此示例简短。

有了这种映射函数后，我们需要一种方法来获取给定索引处的说明符。这是在格式字符串中查找百分号字符。我们再次使用新的 ranges 配合 find 在格式字符串中查找目标。我们在一个循环中执行此操作，次数等于提供的索引。

```cpp
template<int I, typename CharT>
constexpr auto get(const std::span<const CharT>& str)
{
    auto     start = std::begin(str);
    const auto end = std::end(str);

    for(int i = 0; i < I; ++i) {  // Do it I-times
        // Find the next percent sign
        start = std::ranges::find(start, end, '%');
        ++start;  // Without this we see the same percent sign
    }

    return *start;  // Return the format specifier character
}
```

函数 get 同样并无特别之处。我们可以在 C++11 模式下实现 get，将 std::ranges::find 替换为 std::find。

现在我们手头有一些零件，接下来需要的是使用它们的代码。另一个名为 IsMatching 的函数模板，用于检查说明符-类型对是否匹配。

和 C++ 中一贯的情况一样，编写函数 IsMatching 有很多种方法。我将使用带有模板头的 lambda，如第 210 页 §7.4.1 中介绍的，并配合 std::index_sequence。这种组合允许我使用折叠表达式，并为参数包中的每个参数展开 match<Ts>(get<I>(str))。下面是实现：

```cpp
template<typename CharT, typename... Ts>
constexpr bool IsMatching(std::span<const CharT> str)
{
    return [&]<size_t... I>(std::index_sequence<I...>)
    {
        return ((match<Ts>(get<I>(str))) && ...);
    }
    (std::make_index_sequence<sizeof...(Ts)>{});
}
```

![](img/bbaff37bce544830ce49dff9e08d5e59_262_0.png)

图 9.1：递归与折叠表达式，用于查找第一个不匹配的项。

我在这里更喜欢 lambda 方式并使用折叠表达式。或者，我们可以编写一个递归函数，每次拆分一个参数并进行检查。然后参数会从最内层递归向外层进行检查，对于大量参数来说，这比折叠表达式方案耗时更长。在这里，检查实际上会在从最外层到最内层的第一个不匹配元素出现时立即结束。图 9.1 说明了这两种方法。

太棒了，我们拥有所需的所有构建块。我们说明符-类型检查所剩下的就是在 print 中使用这些部分：

```
template<typename... Args>
void print(auto fmt, const Args&... ts)
{
    // Use the count of arguments and compare it to the size of the pack
    static_assert(fmt.numArgs == sizeof...(Args));
}
// cannot pass ts... because that is run-time
static_assert(
    IsMatching<std::decay_t<decltype(fmt.fmt.data[0])>,
    Args...>(fmt.fmt.data));
}
printf(fmt, ts...);
}
```

如你所见，说明符-类型检查是通过第二个 static_assert 完成的。这个 static_assert 有点难读。首先，当我们调用 IsMatching 时，需要获取 fixed_string 的基础类型。但这次，使用 fmt 时，我们手头没有类型。我们需要 decltype 来获取 FormatString 中 fixed_string 第一个元素的类型。然后，我们再次需要从类型中剥离限定符和数组属性。这就是我们在 ➋ 中看到的部分。如果我们满足于例如将 char 作为类型，就可以省略所有这些。然而，我选择使用泛型方法。弄清楚该类型后，我们在 ➌ 中向 IsMatching 提供展开的格式参数包。最后，我们将 fixed_string 数据传递给 IsMatching。之所以必须将展开的格式参数作为非函数参数提供，是因为参数是运行时值。然而，它们的类型不是。请记住，此时关注的是类型，而不是它们的内容。

恭喜，我们有一个 print 函数，它在编译时检查：

- 格式说明符的数量与参数数量匹配；
- 所有格式说明符都与相应提供的参数匹配。

如果搞混了什么，编译器会立即提供帮助。这个解决方案还有另一个好处。我们现在不再需要为每个使用 print 的函数构建测试用例，以检查使用特定参数集调用是否会抛出异常。得益于编译时部分，每次使用 print 时，所有内容都会在每个位置自动检查。编译器在实例化 print 时必须这样做。当然，这并不意味着你应该停止编写单元测试。

## 9.4.5 启用更多用例并防止错误

目前为止我们拥有的非常出色。不过，在更大的项目中，可能需要提供来自例如 char 缓冲区的格式字符串，或者有人尝试用 const char* 调用 print。使用当前实现，这两种情况都可能导致难以解释的编译错误。让我们改进这一点。我们先从较简单的一个开始，为 char 缓冲区提供 print。当格式字符串在运行时创建时，这很有用。

```
void print(char* s, const auto&... ts)
{
```

```cpp
printf(s, ts...);
}
```

这里没有什么特别的。我们只是为 print 提供一个重载，同样是一个可变参数模板，将所有数据直接传递给 printf。需要简要考虑的部分是，对于那个 print 重载，我们接受什么类型的格式字符串？如你在第 263 页的清单 9.17 中已经看到的，print 接受一个 char*。此时我们假设所有在运行时创建的格式字符串都不是 const。

下一步是为人们忘记添加 _f/s 或我们的 UDL 的情况实现另一个重载。我们希望通过有用的错误消息来防止这些意外。下面是我选择的实现。

```cpp
// Helper, returns always false
template<typename...>
constexpr bool always_false_v = false;

template<typename... Ts>
void print(const char* s, const Ts&...)
{
    // Use the helper to trigger the assert whenever this template is instantiated
    static_assert(always_false_v<Ts...>, "Please use _fs");
}
```

在 4 中，我们看到一个辅助变量模板 always_false_v，我真希望 STL 中有它。always_false_v 确保无论我们向其传递什么类型的模板参数，该变量始终设置为 false。我知道这听起来有点疯狂。我们马上就会看到 always_false_v 的用法。

这个 print 重载，同样是一个可变参数模板，接受 const char* 作为格式参数。这个重载的函体只包含一个 static_assert，它告知用户将 UDL 添加到他们的常量格式字符串中。在这个 static_assert 中，我们也看到了我们的 always_false_v 辅助工具，可变参数包被传递给它。我们在这里需要 always_false_v，因为否则，即使编译器只是解析包含这个 print 的文件，static_assert 也会始终触发。always_false_v 确保 static_assert 仅在 print 获得

