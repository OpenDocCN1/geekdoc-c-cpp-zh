

字符分类函数都将位掩码作为参数，该位掩码由 ctype_base 中定义的值的组合构成。如需创建位掩码，可以使用位操作运算符（|、&、~ 和 ^）。如果字符是掩码所标识的字符之一，则该字符匹配此掩码。

| 值 | 含义 |
| :--- | :--- |
| `ctype_base::alnum` | 测试字母和数字（等效于 `alpha|digit`） |
| `ctype_base::alpha` | 测试字母 |
| `ctype_base::blank` | 测试空格或制表符（自 C++11 起） |
| `ctype_base::cntrl` | 测试控制字符 |
| `ctype_base::digit` | 测试十进制数字 |
| `ctype_base::graph` | 测试标点字符、字母和数字（等效于 `alnum|punct`） |
| `ctype_base::lower` | 测试小写字母 |
| `ctype_base::print` | 测试可打印字符 |
| `ctype_base::punct` | 测试标点字符 |
| `ctype_base::space` | 测试空格字符 |
| `ctype_base::upper` | 测试大写字母 |
| `ctype_base::xdigit` | 测试十六进制数字 |

表 16.23. `ctype<>` 使用的字符掩码值

## 类型 `char` 的 `ctype<>` 特化

为了提高字符分类函数的性能，facet ctype 针对字符类型 char 进行了特化。这种特化不会将处理字符分类的函数（`is()`、`scan_is()` 和 `scan_not()`）委托给相应的虚函数。相反，这些函数通过内联方式使用表查找来实现。对于这种情况，提供了额外的成员（表 16.24）。⁶

| 表达式 | 效果 |
| :--- | :--- |
| `ctype<char>::table_size` | 返回表的大小（>=256） |
| `ctype<char>::classic_table()` | 返回“经典”C 语言环境的表 |
| `ctype<char>::table(delete=false)` | 使用表 `table` 创建 facet |
| `ct.table()` | 返回 facet `ct` 的当前表 |

表 16.24. `ctype<char>` 的额外成员

⁶ 在 C++11 之前，`ctype<char>::table()` 和 `ctype<char>::classic_table()` 被意外指定为 protected 而非 public 成员。

针对特定语言环境操作这些函数的行为，是通过将相应的掩码表作为构造函数参数传递来实现的：

```cpp
// create and initialize the table
std::ctype_base::mask mytable[std::ctype<char>::table_size] = {
}; ...
```

```cpp
// use the table for the ctype<char> facet ct
std::ctype<char> ct(mytable, false);
```

这段代码构造了一个 ctype<char> facet，它使用表 mytable 来确定字符的字符类。更准确地说，字符 c 的字符类由
mytable[static_cast<unsigned char>(c)]

静态成员 table_size 是由库实现定义的常量，用于给出查找表的大小。该大小至少为 256 个字符。ctype<char> 构造函数的第二个可选参数指示在销毁 facet 时是否应删除表。如果为 true，则在不再需要 facet 时，将使用 delete[] 释放传递给构造函数的表。

成员函数 table() 是一个 protected 成员函数，返回作为第一个参数传递给构造函数的表。静态 protected 成员函数 classic_table() 返回用于经典 C 语言环境中字符分类的表。

## 字符分类的全局便捷函数

预定义的全局函数提供了对 ctype<> facet 的便捷使用。表 16.25 列出了所有全局函数。请注意，对于正则表达式，也可以进行相同的字符分类（参见第 14.8 节，第 738 页）。

例如，以下表达式用于确定字符 c 在语言环境 loc 中是否为小写字母：
std::islower(c, loc)

它返回相应的 bool 类型值。

如果 c 在语言环境 loc 中是小写字母，则以下表达式返回转换为大写字母后的字符 c：
std::toupper(c, loc)

如果 c 不是小写字母，则第一个参数将原样返回。

表达式
std::islower(c, loc)

等效于以下表达式：
std::use_facet<std::ctype<char>>(loc).is(std::ctype_base::lower, c)

该表达式调用 facet ctype<char> 的成员函数 is()。is() 确定字符 c 是否满足作为位掩码传递的任何字符属性。

| 函数 | 效果 |
| :--- | :--- |
| `isalnum(c, loc)` | 返回 `c` 是否为字母或数字（等效于 `isalpha() || isdigit()`） |
| `isalpha(c, loc)` | 返回 `c` 是否为字母 |
| `isblank(c, loc)` | 返回 `c` 是否为空格或制表符（自 C++11 起） |
| `iscntrl(c, loc)` | 返回 `c` 是否为控制字符 |
| `isdigit(c, loc)` | 返回 `c` 是否为数字 |
| `isgraph(c, loc)` | 返回 `c` 是否为可打印的非空格字符（等效于 `isalnum() || ispunct()`） |
| `islower(c, loc)` | 返回 `c` 是否为小写字母 |
| `isprint(c, loc)` | 返回 `c` 是否为可打印字符（包括空白字符） |
| `ispunct(c, loc)` | 返回 `c` 是否为标点字符（即，它是可打印的，但不是空格、数字或字母） |
| `isspace(c, loc)` | 返回 `c` 是否为空格字符 |
| `isupper(c, loc)` | 返回 `c` 是否为大写字母 |
| `isxdigit(c, loc)` | 返回 `c` 是否为十六进制数字 |
| `tolower(c, loc)` | 将 `c` 从大写字母转换为小写字母 |
| `toupper(c, loc)` | 将 `c` 从小写字母转换为大写字母 |

表 16.25. 字符分类的全局便捷函数

第一个参数。位掩码的值在类 `ctype_base` 中定义。有关这些便捷函数的使用示例，请参见第 13.2.14 节（第 688 页）和第 15.13.3 节（第 833 页）。

字符分类的全局便捷函数对应于名称相同但仅带有第一个参数的 C 函数。它们定义在 `<ctype>` 和 `<ctype.h>` 中，并且始终使用当前的全局 C 语言环境。⁷ 使用它们更加方便：

```cpp
if (std::isdigit(c)) {
    ...
}
```

但是，使用它们时，无法在同一程序中使用不同的语言环境。此外，无法使用 C 函数来使用用户定义的 `ctype` facet。请参见第 13.2.14 节（第 684 页），了解一个示例，该示例演示了如何使用这些 C 函数将字符串中的所有字符转换为大写字母。

需要注意的是，C++ 便捷函数不应在性能至关重要的代码部分中使用。从语言环境中获取相应的 facet 并直接在该对象上使用函数要快得多。如果需要根据同一语言环境对许多字符进行分类，则可以进一步改进这一点，至少对于非 char 字符也是如此。可以使用函数 `is(beg, end, vec)` 来确定典型字符的掩码。该函数为范围 `[beg, end)` 中的每个字符确定一个描述字符属性的掩码。

⁷ 仅当上一次对 `locale::global()` 的调用使用了具名语言环境，并且此后未调用过 `setlocale()` 时，该语言环境才与全局 C++ 语言环境相同。否则，C 函数使用的语言环境与全局 C++ 语言环境不同。

生成的掩码存储在 `vec` 中与字符位置对应的位置上。然后可以使用此向量对字符进行快速查找。

## 字符编码转换

`codecvt<>` facet 用于在内部和外部字符编码之间进行转换。例如，它可以用于在 Unicode 和 EUC（扩展 UNIX 代码）之间进行转换，前提是 `C++` 标准库的实现支持相应的 facet。

该 facet 由类 `basic_filebuf` 使用，用于在内部表示和存储在文件中的表示之间进行转换。类 `basic_filebuf<char, traits>`（参见第 15.9.1 节，第 791 页）使用实例化 `codecvt<char, char, typename traits::state_type>` 来实现此目的。该 facet 从与 `basic_filebuf` 存储的语言环境中获取。这是 `codecvt` facet 的主要应用。只有在极少数情况下才需要直接使用此 facet。

第 16.1 节（第 850 页）介绍了字符编码的一些基础知识。要理解 `codecvt`，您需要知道字符编码有两种方法：一种是为每个字符使用固定字节数的字符编码（宽字符表示），另一种是每个字符使用可变字节数的字符编码（多字节表示）。

还需要知道，多字节表示使用所谓的 *移位状态* 来高效地表示字符。只有在该位置具有正确的移位状态时，才能正确解释一个字节。反过来，这只能通过遍历整个多字节字符序列来确定（有关更多详细信息，请参见第 16.1 节，第 850 页）。

`codecvt<>` facet 接受三个模板参数：

- 1. 用于内部表示的字符类型 `internT`
- 2. 用于表示外部表示的类型 `externT`
- 3. 用于表示转换过程中的中间状态的类型 `stateT`

中间状态可能由不完整的宽字符或当前的移位状态组成。C++ 标准对表示状态的对象中存储的内容没有限制。

内部表示始终使用每个字符固定字节数的表示。两种类型 `char` 和 `wchar_t` 主要用于程序内部。外部表示可以是使用固定大小或多字节表示的表示。当使用多字节表示时，第二个模板参数是用于表示多字节编码基本单元的类型。每个多字节字符存储在一个或多个此类型的对象中。通常，为此使用类型 `char`。

第三个参数是用于表示转换当前状态的类型。例如，如果其中一种字符编码是多字节编码，则需要此类型。在这种情况下，在处理一个字符时，如果源缓冲区耗尽或目标缓冲区已满，多字节字符的处理可能会终止。如果发生这种情况，转换的当前状态将存储在此类型的对象中。

与其他 facet 一样，标准要求支持的转换非常少。C++ 标准库仅支持以下两个实例化：

- 1. `codecvt<char, char, mbstate_t>`，它将本机字符集转换为自身（这是 `codecvt<>` facet 的一个退化版本）

