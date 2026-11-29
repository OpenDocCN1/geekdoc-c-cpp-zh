

```cpp
enum event {
    erase_event,
    imbue_event,
    copyfmt_event
};
using event_callback = void (*)(event, ios_base&, int index);
```

## 38.4.5 格式化

流I/O的格式由对象类型、流状态（§38.4.4）、格式状态（§38.4.5.1）、区域设置信息（第39章）以及显式操作（例如，操纵器；§38.4.5.2）的组合共同控制。

### 38.4.5.1 格式化状态

在 `<ios>` 中，标准库在类 `ios_base` 中定义了一组实现定义的位掩码类型 `fmtflags` 的格式化常量：

**ios_base 格式化 fmtflags 常量（§iso.27.5.3.1.2）**

| **ios_base 格式化 fmtflags 常量（§iso.27.5.3.1.2）** | | |
| :--- | :--- | :--- |
| **boolalpha** | 使用 **true** 和 **false** 的符号表示 | |
| **dec** | 整数基数为 10 | |
| **hex** | 整数基数为 16 | |
| **oct** | 整数基数为 8 | |
| **fixed** | 浮点格式 dddd.dd | |
| **scientific** | 科学计数格式 d.ddddd **ee** | |
| **internal** | 在前缀（如 **0**）和数字之间填充 | |
| **left** | 在值之后填充 | |
| **right** | 在值之前填充 | |
| **showbase** | 输出时，八进制数前加 **0** | |
| | 十六进制数前加 **0x** | |
| **showpoint** | 始终显示小数点（例如，123.） | |
| **showpos** | 正数显示 **0**（例如，+123） | |
| **skipws** | 输入时跳过空白 | |
| **unitbuf** | 每次输出操作后刷新 | |
| **uppercase** | 数值输出使用大写，例如 1.2E10 和 0X1A2 | |
| **adjustfield** | 设置值在其字段中的位置：**left**、**right** 或 **internal** | |
| **basefield** | 设置整数的基数：**dec**、**oct** 或 **hex** | |
| **floatfield** | 设置浮点格式：**scientific** 或 **fixed** | |

令人好奇的是，没有 `defaultfloat` 或 `hexfloat` 标志。要获取等效结果，请使用操纵器 `defaultfloat` 和 `hexfloat`（§38.4.5.2），或者直接操作 `ios_base`：

```cpp
ios_base::unsetf(ios_base::floatfield); // 使用默认的浮点格式
ios_base::setf(ios_base::scientific, ios_base::floatfield); // 使用十六进制浮点数
```

iostream 的格式状态可以通过其 `ios_base` 中提供的操作进行读取和写入（设置）。

**ios_base 格式化 fmtflags 操作（§iso.27.5.3.2）**

| 操作 | 描述 |
| :--- | :--- |
| `f=is.flags()` | **f** 是 `ios` 的格式化标志 |
| `f2=ios.flags(f)` | 将 `ios` 的格式化标志设置为 **f**；**f2** 是标志的旧值 |
| `f2=ios.setf(f)` | 将 `ios` 的格式化标志设置为 **f**；**f2** 是标志的旧值 |
| `f2=ios.setf(f,m)` | **f2**=ios.setf(f,m) |
| `ios.unsetf(f)` | 清除 `ios` 中的标志 |
| `n=ios.precision()` | **n** 是 `ios` 的精度 |
| `n2=ios.precision(n)` | 将 `ios` 的精度设置为 **n**；**n2** 是旧的精度 |
| `n=ios.width()` | **n** 是 `ios` 的宽度 |
| `n2=ios.width(n)` | 将 `ios` 的宽度设置为 **n**；**n2** 是旧的宽度 |

精度是一个整数，它决定了显示浮点数时使用的位数：

- *一般* 格式（**defaultfloat**）允许实现选择一个格式，以在可用空间内最好地保留值的样式来呈现该值。精度指定了最大位数。
- *科学* 格式（**scientific**）以小数点前一位数字和一个指数的形式呈现值。精度指定了小数点后的最大位数。
- *定点* 格式（**fixed**）将值呈现为整数部分，后跟小数点和分数部分。精度指定了小数点后的最大位数。例如，参见 §38.4.5.2。

浮点值是经过舍入的，而不仅仅是截断，并且 **precision()** 不影响整数输出。例如：

```cpp
cout.precision(8);
cout << 1234.56789 << ' ' << 1234.56789 << ' ' << 123456 << "\n";
```

```cpp
cout.precision(4);
cout << 1234.56789 << ' ' << 1234.56789 << ' ' << 123456 << "\n";
```

这产生：

```text
1234.5679 1234.5679 123456
1235 1235 123456
```

**width()** 函数指定接下来一次标准库 `<<` 数值、**bool**、C 风格字符串、字符、指针、**string** 和 **bitset**（§34.2.2）输出操作所使用的最少字符数。例如：

```cpp
cout.width(4);
cout << 12;         // 打印两个空格后跟 12
```

“填充”或“填充”字符可以通过 **fill()** 函数指定。例如：

```cpp
cout.width(4);
cout.fill('#');
cout << "ab";      // 打印 ##ab
```

默认的填充字符是空格字符，默认字段大小为 **0**，这意味着“需要多少字符就多少”。可以这样将字段大小重置为默认值：

```cpp
cout.width(0);  // “需要多少字符就多少”
```

调用 `width(n)` 将最少字符数设置为 `n`。如果提供了更多字符，它们都将打印出来。例如：

```cpp
cout.width(4);    // 设置宽度为 4
cout << "abcdef";   // 打印 abcdef
```

它不会将输出截断为 `abcd`。通常，宁愿得到一个看起来丑但正确的输出，也不要得到一个看起来好但错误的输出。

`width(n)` 调用仅影响紧随其后的 `<<` 输出操作。例如：

```cpp
cout.width(4);
cout.fill('#');
cout << 12 << ':' << 13;    // 打印 #12:13
```

这产生 `#12:13`，而不是 `#12###:#13`。

如果通过许多独立操作显式控制格式化选项变得繁琐，我们可以使用用户定义的操纵器将它们组合起来（§38.4.5.3）。

`ios_base` 还允许程序员设置 `iostream` 的 `locale`（第39章）：

**ios_base locale 操作（§iso.27.5.3.3）**

| 操作 | 描述 |
| :--- | :--- |
| `loc2=ios.imbue(loc)` | 将 `ios` 的 locale 设置为 `loc`；`loc2` 是 locale 的旧值 |
| `loc=ios.getloc()` | `loc` 是 `ios` 的 locale |

### 38.4.5.2 标准操纵器

标准库提供了对应于各种格式状态和状态更改的操纵器。标准操纵器定义在 `<ios>`、`<istream>`、`<ostream>` 以及 `<iomanip>`（对于带参数的操纵器）中：

**来自 `<ios>` 的 I/O 操纵器（§iso.27.5.6, §iso.27.7.4）（续）**

| 操纵器 | 描述 |
| :--- | :--- |
| `s<<boolalpha` | 使用 `true` 和 `false` 的符号表示（输入和输出） |
| `s<<noboolalpha` | `s.unsetf(ios_base::boolalpha)` |
| `s<<showbase` | 输出时八进制数前加 `0`，十六进制数前加 `0x` |
| `s<<noshowbase` | `s.unsetf(ios_base::showbase)` |
| `s<<showpoint` | 始终显示小数点 |
| `s<<noshowpoint` | `s.unsetf(ios_base::showpoint)` |
| `s<<showpos` | 正数显示 `+` |
| `s<<noshowpos` | `s.unsetf(ios_base::showpos)` |
| `s<<uppercase` | 数值输出使用大写，例如 `1.2E10` 和 `0X1A2` |
| `s<<nouppercase` | 数值输出使用小写，例如 `1.2e10` 和 `0x1a2` |
| `s<<unitbuf` | 每次输出操作后刷新 |
| `s<<nounitbuf` | 每次输出操作后不刷新 |

**来自 `<ios>` 的 I/O 操纵器（续）（§iso.27.5.6, §iso.27.7.4）**

| 操纵器 | 描述 |
| :--- | :--- |
| `s<<internal` | 在格式化模式中指定的位置填充 |
| `s<<left` | 在值后填充 |
| `s<<right` | 在值前填充 |
| `s<<dec` | 整数基数为 10 |
| `s<<hex` | 整数基数为 16 |
| `s<<oct` | 整数基数为 8 |
| `s<<fixed` | 浮点格式 dddd.dd |
| `s<<scientific` | 科学计数格式 d.ddddddd |
| `s<<hexfloat` | 尾数和指数使用基数 16，使用 p 开始指数，例如 A.1BEp-C 和 a.bcdef |
| `s<<defaultfloat` | 使用默认浮点格式 |
| `s>>skipws` `s>>noskipws` | 跳过空白；`s.unsetf(ios_base::skipws)` |

这些操作中的每一个都返回其第一个（流）操作数 s 的引用。例如：

```cpp
cout << 1234 << ',' << hex << 1234 << ',' << oct << 1234 << '\n';     // 打印 1234, 4d2, 2322
```

我们可以显式设置浮点数的输出格式：

```cpp
constexpr double d = 123.456;
```

```cpp
cout << d << ";" 
 << scientific << d << ";" 
 << hexfloat << d << ";" 
 << fixed << d << ";" 
 << defaultfloat << d << "\n";
```

这产生：

```text
123.456; 1.234560e+002; 0x1.1edd2f2p+6; 123.456000; 123.456
```

浮点格式是“粘性”的；也就是说，它对后续的浮点操作持续有效。

**来自 `<ostream>` 的 I/O 操纵器（§iso.27.5.6, §iso.27.7.4）**

| 操纵器 | 描述 |
| :--- | :--- |
| `os<<endl` | 放入 '\n' 并刷新 |
| `os<<ends` | 放入 '\0' |
| `os<<flush` | 刷新流 |

当 ostream 被销毁、当 tied() istream 需要输入（§38.4.4）时以及当实现认为有利时，ostream 会被刷新。显式刷新流是非常罕见的。类似地，`<<endl` 可以被视为与 `<<'\n'` 等效，但后者可能快一点。我发现 "Hello, World!\n" 比

```cpp
cout << "Hello, World!" << endl;
```

更容易阅读和书写。

如果你有频繁刷新的真正需求，请考虑使用 cerr 和 unitbuf。

