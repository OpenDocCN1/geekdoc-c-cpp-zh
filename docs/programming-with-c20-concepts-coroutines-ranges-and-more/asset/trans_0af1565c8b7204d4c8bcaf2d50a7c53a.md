

![](img/bbaff37bce544830ce49dff9e08d5e59_155_0.png)

图 5.1: std::format 的标准格式说明符。

### 5.2.2 转义

使用格式字符串时，我们会遇到这样一种情况：希望格式字符串中包含一个作为格式说明符标记的字符。例如，使用 printf 时，需要通过将 % 翻倍来对其进行转义。这当然是像 iostream 这样没有格式字符串的系统的一个优势。由于 std::format 使用花括号来标记格式说明符，因此只要我们希望在格式字符串中包含这样的字符，就需要对其进行转义。这种做法与 printf 类似，即将起始和结束标记简单地复制一份。

```
std::format("Having the }} in a {}.", "string");
```

### 5.2.3 本地化

默认情况下，std::format 的所有格式化都与区域设置无关。这意味着更改系统的区域设置不会改变浮点数的数字分隔符。千位分隔符也是如此。

如果希望某个参数以本地化格式打印，需要在类型之前向格式说明符添加 L。这样，系统当前的区域设置将用于格式化该参数。如果只需要针对某一次格式化更改区域设置，并且该区域设置是特定的，可以使用 std::format 的一个重载，该重载将 std::locale 作为第一个参数。

下面是一个简短的程序，演示了将本地化应用于 double π 和整数 1024 的不同方式。

```
const double pi = 3.14;
const int i = 1'024;
```

```
// A Create a German locale
const auto locDE = std::locale("de_DE.UTF-8"s);
// B Create a US locale
const auto locUS = std::locale("en_US.UTF-8"s);

std::cout << "double with format(loc, ...)\n";
std::cout << std::format(locUS, " in US: {:L}\n", pi);
std::cout << std::format(locDE, " in DE: {:L}\n", pi);

std::cout << "\nint with format(loc, ...)\n";
std::cout << std::format(locUS, "1'024 in US: {:L}\n", 1);
std::cout << std::format(locDE, "1'024 in DE: {:L}\n", 1);

// C Simulate a different system locale
std::locale::global(locUS);
std::cout
<< "\nint with format(...) after setting global loc\n";
std::cout << std::format("1'024 in US: {:L}\n", 1);
```

在 [A] 和 [B] 中，我们创建了两个区域设置，一个用于德语，一个用于英语（美国）。然后将这两个区域设置与 std::format 和 :L 一起用于格式化 π 和整数。之后，在 [C] 中模拟了不同的系统区域设置，并再次打印整数。这次使用的是不带专用区域设置的 std::format。该程序的输出如下：

```
$ ./a.out
double with format(loc, ...)
in US: 3.14
in DE: 3,14

int with format(loc, ...)
1'024 in US: 1,024
1'024 in DE: 1024

int with format(...) after setting global loc
1'024 in US: 1,024
```

总结一下，没有 L 时，std::format 的输出与区域设置无关。仅使用 L 时，std::format 使用系统区域设置。要创建特定的本地化格式，可以使用 std::locale 设置一个区域设置，并将该区域设置作为第一个参数传递给 std::format。

表 5.1: 支持的 std::format 说明符

| 类型 | 前缀 | 含义 | 可选 |
| :--- | :--- | :--- | :--- |
| b | 0b | 二进制表示 | |
| B | 0B | 二进制表示 | |
| c | | 单个字符 | ✓ |
| d | | 整数或字符 | ✓ |
| o | 0 | 八进制表示 | |
| x | 0x | 十六进制表示 | |
| X | 0X | 与 x 相同，但使用大写字母 | |
| s | | 将字符串复制到输出，或对 bool 输出 true/false | ✓ |
| a | 0x | 将浮点数打印为十六进制表示 | |
| A | 0X | 与 a 相同，但使用大写字母 | |
| e | | 以科学格式打印浮点数，默认精度为 6 | |
| E | | 与 e 相同，只是指数用 E 表示 | |
| f | | 固定格式的浮点数，精度为 6 | |
| F | | 与 f 相同，只是指数用 E 表示 | |
| g | | 浮点数的标准格式，精度为 6 | ✓ |
| G | | 与 g 相同，只是指数用 E 表示 | |
| p | 0x | 指针地址的十六进制表示 | ✓ |

### 5.2.4 格式化浮点数

std::format 对浮点数的默认格式化很有趣。其理念是保留提供的值，但仅显示所需部分。这是什么意思？例如，如果你有一个小数点后带有尾随零的浮点数，这些零会被删除。但是，如果小数点后只有一位，则会保留后面的零。下面是一些说明我观点的代码：

```
const double pi = 3.1400;
const double num = 2.0;

std::string s = std::format("pi {}, num {}", pi, num);
```

下面是完整的输出：

```
$ ./a.out
pi 3.14, num 2.0
```

如我们所见，数字的输出则为 3.14 和 2.0。这正是我们提供的内容，分隔符后没有添加额外的零。

## 5.3 格式化自定义类型

让我们进一步探索 std::format 的强大功能。std::format 的示例缺乏可重用性。对于 iostream，我们可以为我们的类型提供 operator<< 的重载。printf 确实允许在 GNU libc 中注册自定义转换函数，但这有些笨拙。std::format 在那里为我们提供了什么？

好消息是，std::format 为自定义格式化程序提供了定义良好的 API，类似于 iostream。由于 std::format 没有流运算符，因此有一个结构模板 std::formatter<T>，我们需要为我们的类型对其进行特化。此类型提供了我们必须实现的两个方法：

- constexpr auto parse(format_parse_context& ctx)
- auto format(const T& t, format_context& ctx)

### 5.3.1 编写自定义格式化程序

第一个是 parse，它允许我们解析格式说明符。目前，我们假设不想在那里做任何特殊的事情。

第二个方法 format 执行数据的实际格式化。作为第一次尝试，我们只需将现有的 std::format 行移动到此方法中。在 format 中，我们使用 std::format_to 将数据格式化到现有的 format_context ctx 中。在代码中，我们有如下内容：

```
template<>
struct std::formatter<StockIndex> {
    constexpr auto parse(format_parse_context& ctx)
    {
        return ctx.begin();
    }

    auto format(const StockIndex& index, format_context& ctx)
    {
        return std::format_to(ctx.out(),
            "{{:10}} {:8.2f} {:>6.2f} {:.2f}%",
            index.name(),
            index.points(),
            index.pointsDiff(),
            index.pointsPercent());
    }
};
```

现在我们要做的就是将空花括号和一个 StockIndex 对象传递给 std::format。就像之前的 iostream 一样，我们现在有了一种可重用且一致的方式来格式化我们的股票指数数据：

```
for(const auto& index : GetIndices()) {
    std::cout << std::format("{}\n", index);
}
```

现在，你是否好奇我们是否能比 iostream 做得更好？作为一位细心的读者，你已经注意到了我迄今未详细介绍的 parse 方法。

### 5.3.2 解析自定义格式说明符

parse 方法为我们提供了对所需输出的精细控制。在这个练习中，假设我们想要的不仅仅是打印股票指数中的所有信息。我们希望有以下选项：

- 与之前一样打印所有信息，使用空花括号。
- 与之前一样打印所有信息，但在点数和百分比差值前加上加号，使用 p 作为格式说明符。
- 打印指数名称和当前点数，使用 s 作为格式说明符。

通过解析 parse 中作为 format_parse_context 提供的格式说明符，我们可以根据此信息更改 std::format 的行为。

```
template<>
struct std::formatter<StockIndex> {
    enum class IndexFormat { Normal, Short, WithPlus };
    IndexFormat indexFormat{IndexFormat::Normal};
    constexpr auto parse(format_parse_context& ctx)
    {
        auto it = ctx.begin();
        auto end = ctx.end();
        if((it != end) && (*it == 's')) {
            indexFormat = IndexFormat::Short;
            ++it;
        }
```

