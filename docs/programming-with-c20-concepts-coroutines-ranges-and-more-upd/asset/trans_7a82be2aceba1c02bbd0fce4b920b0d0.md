

![](img/635f34fb26e1a64d26e9e1f28a5b522d_154_0.png)

图 5.1: std::format 的标准格式说明符。

需要指定字符串的宽度，我们通过在花括号中使用 `{:10}` 来实现。我们仍然省略类型，让库自行推断。

对于以下参数，我们需要指定类型，因为我们需要在指定宽度的同时指定小数位数。我们还可以看到，对齐方式由 `>` 控制。`std::format` 还为我们提供了哪些其他选项？

### 5.2.1 std::format 格式说明符

我们已经确定，`std::format` 使用花括号来指定格式参数。我们可以在这些花括号中指定期望的类型及其格式。上一页代码示例清单 5.10（第 153 页）中已经展示了几个示例。如果在显式命名类型时对系统撒谎，我们会得到 `format_error` 异常。我们还可以进一步控制对齐、填充、填充字符，以及格式化是否使用当前系统区域设置。图 5.1 详细概述了选项及其顺序。我们将在以下各节中介绍这些选项。

默认情况下，`std::format` 自带 17 个不同的格式说明符，让我们对所需输出拥有完全控制权。我们现在有选项来打印整数的二进制表示。浮点数允许各种输出格式，例如科学计数法或定点格式。包括可用前缀在内的完整列表，在第 155 页的表 5.1 中提供。

表 5.1: 支持的 std::format 格式说明符

| 类型 | 前缀 | 含义 | 可选 |
| :--- | :--- | :--- | :--- |
| b | %b | 二进制表示 | |
| B | %B | 二进制表示 | |
| c | | 单个字符 | ✓ |
| d | | 整数或字符 | ✓ |
| o | % | 八进制表示 | |
| x | %x | 十六进制表示 | |
| X | %X | 与 x 相同，但使用大写字母 | |
| s | | 将字符串复制到输出，或对布尔值为真/假 | ✓ |
| a | %x | 将浮点数打印为十六进制表示 | |
| A | %X | 与 a 相同，但使用大写字母 | |
| e | | 以默认精度 6 的科学格式打印浮点数 | |
| E | | 与 e 相同，只是指数用 E 表示 | |
| f | | 精度为 6 的浮点数定点格式 | |
| F | | 与 f 相同，只是指数用 E 表示 | |
| g | | 精度为 6 的浮点数标准格式 | ✓ |
| G | | 与 g 相同，只是指数用 E 表示 | |
| p | %x | 指针地址的十六进制表示 | ✓ |

### 5.2.2 转义

使用格式字符串时，我们会遇到一种情况：希望格式字符串中包含一个作为格式说明符标记的字符。例如，使用 printf 时，我们需要通过将 `%` 翻倍来对其进行转义。当然，这是像 iostream 这样没有格式字符串的系统的一个优势。由于 `std::format` 使用花括号来标记格式说明符，因此一旦我们希望在格式字符串中包含这样的字符，就需要对它们进行转义。这种做法与 printf 类似。起始和结束标记只是被复制。

```
std::format("Having the } in a {}.", "string");
```

### 5.2.3 本地化

默认情况下，`std::format` 的所有格式化都与区域设置无关。这意味着更改系统区域设置不会改变浮点数的数字分隔符。千位分隔符也是如此。

如果我们希望某个特定参数以本地化格式打印，必须在类型之前向格式说明符添加 `L`。这样，系统当前的区域设置将用于格式化该参数。如果我们只需要为一次格式化更改区域设置，并且应该是特定的区域设置，可以使用一个将 `std::locale` 作为第一个参数的 `std::format` 重载。

下面是一个简短的程序，它使用不同的方法将本地化应用于双精度浮点数 `pi` 和整数 `1'024`。

```
1 const double pi = 3.14;
2 const int i = 1'024;
3
4 Create a German locale
5 const auto locDE = std::locale("de_DE.UTF-8"s);
6 Create a US locale
7 const auto locUS = std::locale("en_US.UTF-8"s);
8
9 std::cout << "double with format(loc, ...)\n";
10 std::cout << std::format(locUS, " in US: {L}\n", pi);
11 std::cout << std::format(locDE, " in DE: {L}\n", pi);
12
13 std::cout << "\nint with format(loc, ...)\n";
14 std::cout << std::format(locUS, "1'024 in US: {L}\n", i);
15 std::cout << std::format(locDE, "1'024 in DE: {L}\n", i);
16
17 Simulate a different system locale
18 std::locale::global(locUS);
19 std::cout
20 << "\nint with format(...) after setting global loc\n";
21 std::cout << std::format("1'024 in US: {L}\n", i);
```

在第 4 和 5 行中，我们创建了两个区域设置，一个用于德语，一个用于英语。然后，这两个区域设置与 `std::format` 和 `:L` 一起用于格式化 π 和整数。之后，在第 6 行中模拟了不同的系统区域设置，并再次打印整数。这次使用不带专用区域设置的 `std::format`。该程序的输出如下：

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

总结一下，没有 `L` 时，`std::format` 的输出与区域设置无关。仅使用 `L` 时，`std::format` 使用系统区域设置。要创建特定的本地化格式，可以使用 `std::locale` 设置一个区域设置，并将此区域设置作为第一个参数传递给 `std::format`。

### 5.2.4 格式化浮点数

`std::format` 对浮点数的默认格式化很有趣。其理念是保留提供的值，但仅显示所需部分。这是什么意思？例如，如果你有一个小数点后带有尾随零的浮点数，这些零会被删除。但是，如果小数点后只有一个数字，则后面的零会被保留。下面是一些说明我观点的代码：

```
const double pi = 3.1400;
const double num = 2.0;

std::string s = std::format("pi {}, num {}", pi, num);
```

下面是完整输出：

```
$ ./a.out
pi 3.14, num 2
```

正如我们所见，数字的输出则是 3.14 和 2.0。这正是我们提供的内容，分隔符后没有添加额外的零。

## 5.3 格式化自定义类型

让我们进一步探索 `std::format` 的强大功能。`std::format` 示例缺乏可重用性。对于 iostream，我们可以为我们的类型提供 `operator<<` 的重载。printf 允许在 GNU libc 中注册自定义转换函数，但这有点笨拙。`std::format` 在这里为我们提供了什么？

好消息是，`std::format` 为自定义格式化程序提供了定义明确的 API，很像 iostream。由于 `std::format` 没有流运算符，有一个结构模板 `std::formatter<T>`，我们需要为我们的类型对其进行特化。此类型提供了我们必须实现的两个方法：

- constexpr auto parse(format_parse_context& ctx)
- auto format(const T& t, format_context& ctx)

### 5.3.1 编写自定义格式化程序

第一个是 `parse`，它允许我们解析格式说明符。目前，我们可以说不想在那里做任何特殊的事情。

第二个方法 `format` 执行数据的实际格式化。作为第一次尝试，我们只需将现有的 `std::format` 行移动到此方法中。在 `format` 中，我们随后使用 `std::format_to` 将数据格式化到现有的 `format_context ctx` 中。在代码中，我们有以下内容：

```
template<
struct std::formatter<StockIndex> {
constexpr auto parse(auto& ctx) { return ctx.begin(); } }

auto format(const StockIndex& index, auto& ctx) const
{
return std::format_to(ctx.out(),
            "{:10} {:>8.2f} {:>6.2f} {:.2f}%",
            index.name(),
            index.points(),
            index.pointsDiff(),
            index.pointsPercent());
        }
    };
```

现在，我们必须将空花括号和一个 `StockIndex` 对象传递给 `std::format`。就像之前的 `iostream` 一样，我们现在有一种可重用且一致的方式来格式化我们的股票指数数据。

```
for (const auto& index : GetIndices()) {
    std::cout << std::format("{}\n", index);
}
```

现在，你是否好奇我们是否可以比 iostream 做得更好？作为一位细心的读者，你已经注意到了我迄今未详细介绍的 `parse` 方法。

### 5.3.2 解析自定义格式说明符

`parse` 方法为我们提供了对所需输出的精细控制。假设在这个练习中，我们想要的不仅仅是打印股票指数中的所有信息。我们希望有以下选项：

- 与之前一样打印完整信息，使用空花括号。
- 与之前一样打印完整信息，但在点数和百分比差值前加上加号，使用 `p` 作为格式说明符。
- 打印指数名称和当前点数，使用 `s` 作为格式说明符。

通过解析在 `parse` 中作为 `format_parse_context` 提供的格式说明符，我们可以根据此信息更改 `std::format` 的行为。

```
template<>
struct std::formatter<StockIndex> {
```

