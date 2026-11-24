

信息。不过，这次，我们要看的是一种略有不同的模式。请看一种可能的实现：

```
Log function taking function, line, and variadic arguments
void Log(LogLevel
    level,
    std::source_location location,
    std::string_view fmt,
    const auto&... args)
{
    std::clog << std::format("{{}}:{{}}: ",
        static_cast<unsigned int>(level),
        location.function_name(),
        location.line())
    << std::vformat(fmt, std::make_format_args(args...))
    << '\n';
}

Macro wrapper to call Log
#define LOG(level, fmt, ...)
    Log(level, std::source_location::current(), fmt, __VA_ARGS__)
```

与 Assert 不同的是，Log 需要可变数量的参数。正因为如此，我们无法将 std::source_location 放在最后一个参数并为其设置默认值。如你所见，仍有一个 LOG 宏将 std::source_location 转发给 Log 函数。这种方法可能仍然比 C++17 好一点，但由于有了宏，并不是我们想要的。

让我们稍微思考一下这个情况。我们知道 std::source_location::current() 会检索函数被调用处的源代码信息。我们在 Assert 中通过默认参数解决了这个问题，该默认参数在调用 Assert 的位置生效。对于 Log，我们需要类似的东西，但可变参数阻碍了我们之前的解决方案。我们可以利用或滥用 C++ 的另一个特性来实现我们想要的效果。隐式转换允许我们就地创建临时对象，并且我们可以在构造函数中使用默认参数。在深入细节之前，让我先展示这段代码：

```
struct Format {
  std::string_view fmt;
  std::source_location loc;

  // Constructor allowing implicit conversion
  Format(
  const char* _fmt,
  std::source_location _loc = std::source_location::current())
  : fmt(_fmt)
  , loc(_loc)
  {}
};

// Log now takes Format which implicitly adds source location information
void Log(LogLevel level, Format fmt, const auto&... args)
{
    std::clog << std::format("{{}}:{{}}:{{}} ",
        static_cast<unsigned int>(level),
        fmt.loc.function_name(),
        fmt.loc.line())
    << std::vformat(fmt.fmt,
        std::make_format_args(args...))
    << '\n';
}
```

这里有一个新的 Format 类型，它包含一个 std::string_view 和一个 std::source_location。Format 的构造函数允许隐式转换，并将 std::source_location 作为第二个参数，默认值为 source_location::current。每当编译器仅使用 const char* 创建 Format 的临时对象时，该对象也会包含其创建位置的源代码信息。

Log 现在将 Format 作为第二个参数，std::source_location 从参数列表中消失了。Log 的内部也有轻微修改。我们现在需要使用 fmt，它包含格式和源代码信息。除此之外，代码保持不变，只是宏不见了。

## 10.6 所有关联容器的 contains

STL 提供了各种容器。以键值对形式组织数据的容器称为关联容器。我们可以进一步区分有序关联容器和无序关联容器。在 C++ 中，我们有以下关联容器：

- std::set
- std::map
- std::multiset
- std::multimap
- std::unordered_set
- std::unordered_multiset
- std::unordered_map
- std::unordered_multimap

在本节中，我将以 std::map 作为关联容器的示例。当我们使用这种容器时，一个常见的任务是检查某个特定键是否已经存在于容器中。我不是指在插入操作后检查操作是否成功。我指的是我们只想知道某个特定键是否存在的情况。基于该信息，例如，如果键不存在，我们会提示用户输入一个值。在 C++17 中，检查键是否存在通常是通过 find 完成的：

```
const std::map<int, std::string> cppStds = {
    {11, "C++11"},
    {14, "C++14"},
    {17, "C++17"},
    {20, "C++20"}};

const int key = 20;

if (cppStds.find(key) != cppStds.end()) {
    std::cout << "Found\n";
} else {
    std::cout << "Not found\n";
}
```

有时，人们使用 count 方法来解决同样的任务。然而，这仅对 std::map 和 std::set 工作良好。在那里，find 和 count 对容器大小都具有对数复杂度。对于 std::multimap 和 std::multiset，情况不同。多容器的 count 具有对数复杂度，加上在找到的元素数量上的线性复杂度。count 的好处在于它返回一个可转换为布尔值的迭代器。我们可以直接在 if 中使用 count 的结果，而不需要像在第 282 页的清单 10.17 中使用 find 时那样写取反操作，因为 find 返回一个迭代器。从性能方面来看，find 是更通用的方法，对所有容器的性能相同。从教学角度来看，find 是一个教学噩梦。从程序员的角度来看，无法在代码中表达我们的意图是一个噩梦。C++20 让我们解脱了。我们终于有了适用于所有关联容器的 contains 方法。

```
const std::map<int, std::string> cppStds = {{11, "C++11"},
    {14, "C++14"},
    {17, "C++17"},
    {20, "C++20"}};

const int key = 20;

if (cppStds.contains(key)) {
    std::cout << "Found\n";
} else {
    std::cout << "Not found\n";
}
```

C++20 中的代码简洁清晰，准确表达了我们的意图。通过使用 contains，我们还确保在测试容器是否包含某个键时，始终获得最佳性能。

## 10.7 std::string 的 starts_with 和 ends_with

STL 中一种常用的类型是 std::string。这个可爱的数据类型有许多有用的方法来修改和搜索字符串。然而，一个非常常见的任务是检查字符串是否以某个字符串开头或结尾。这里有一个示例，我们检查字符串 "Hello, C++20" 是否以 "Hello" 开头：

```
const std::string s("Hello, C++20");
if(s.find("Hello") != std::string::npos) { puts("Found!"); }
```

我隐约记得第一次需要解决这个，嗯，任务时的情景。我惊讶地发现 C++ 中 std::string 没有 starts_with 函数。过了一会儿，我意识到 string::npos 存在。还有另一个不太理想的地方。在正例中，我们找到了字符串，但条件却是不等于 (!=)。我们在第 282 页的 §10.6 中见过这种模式。阅读代码时，不等于部分令人困惑。我有时会收到反馈，说我的代码是错的，因为我不小心把正例和负例搞反了。我完全理解这种反馈。我自己也要看两遍。我写过几个封装该代码并命名为 starts_with 的实现。在互联网上快速搜索发现，我并不孤单。starts_with 很可能是被实现次数最多的函数之一。

C++20 现在终于通过向 std::string 添加备受期待的两个成员函数 starts_with 和 ends_with 解决了这个问题。之前的代码变成了这样：

```
const std::string s("Hello, C++20");
if(s.starts_with("Hello")) { puts("Found!"); }
if(s.ends_with("C++20")) { puts("Found!"); }
```

对我来说，这段代码现在清晰多了。我们可以在代码中表达我们的意图。不需要说 find 并将结果与另一个（可能不太常用的）常量进行不等比较。我们现在可以毫无取反地表达我们的意思。有时候，如果不总是，小事情也很重要。遗憾的是，同样备受期待的 contains 函数错过了 C++20 的发布时间窗口。

## Cliff notes

- 当你需要以明确定义的行为将一种类型按位转换为另一种类型时，请使用 std::bit_cast。
- 我们可以使用 std::endian 在编译时检测字节序。
- 当你想要从 C 风格字符串创建 std::array 时，请使用 std::to_array。
- source_location::current 是一个特殊的新函数，它提供调用者的源代码位置信息。
- 请记住，std::source_location::column 可能会返回零，因为该值是实现定义的。
- 为了获得最佳性能，在测试容器是否包含某个键时，请始终优先使用所有关联容器的 contains。
- 对于 std::string，请使用 starts_with 或 ends_with 来表达你的意图。

