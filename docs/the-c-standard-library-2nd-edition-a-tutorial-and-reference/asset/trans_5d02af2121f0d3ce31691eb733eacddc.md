

这些语句尝试从 beg 和 end 之间的字符序列中解析对应于类型 T 的数值。预期数值的格式由参数 f s 定义。如果解析失败，err 会被修改为包含值 ios_base::failbit。否则，ios_base::goodbit 会被存储在 err 中，解析后的值存储在 val 中。val 的值仅在解析成功时才会被修改。如果序列被完全使用，get() 返回第二个参数（end）。否则，它返回指向第一个无法作为数值一部分解析的字符的迭代器。

num_get<> 方面支持读取 bool、long、unsigned short、unsigned int、unsigned long、float、double、long double 和 void* 类型对象的函数。有些类型在 num_get 方面中没有对应的函数；例如，unsigned short。原因是，写入类型为 unsigned short 的值产生的结果与写入提升为 unsigned long 的 unsigned short 值相同。但是，将值读取为 unsigned long 类型，然后将其转换为 unsigned short，可能会产生与直接将其读取为 unsigned short 类型不同的值。

标准要求 num_get<char> 和 num_get<wchar_t> 这两个实例化存储在每个 locale 中。此外，C++ 标准库支持所有以字符类型作为第一个模板参数、以输入迭代器类型作为第二个模板参数的实例化。

## 16.4.2 货币格式化

货币类别由 moneypunct、money_get 和 money_put 方面组成。moneypunct<> 方面定义货币值的格式。另外两个方面使用此信息来格式化或解析货币值。

### 货币标点

货币值的打印方式取决于上下文。不同文化社区使用的格式差异很大。细节示例包括货币符号的位置（如果有的话）、负值或正值的表示法、使用本国或国际货币符号，以及使用千位分隔符。为了提供必要的灵活性，格式的细节被拆分到 moneypunct 方面中。

moneypunct<> 方面是一个类模板，接受字符类型 charT 和一个默认值为 false 的布尔值作为参数。布尔值指示是使用本地（false）还是国际（true）货币符号。表 16.11 列出了 moneypunct<> 方面的成员。

以下程序演示了这些值在不同 locale 中可能有何不同：

```cpp
// i18n/moneypunct.cpp
#include <string>
#include <locale>
#include <exception>
#include <cstdlib>
```

| 表达式 | 含义 |
|---|---|
| mp.decimal_point() | 返回用作小数点的字符 |
| mp.thousands_sep() | 返回用作千位分隔符的字符 |
| mp.grouping() | 返回指定千位分隔符位置的字符串 |
| mp.curr_symbol() | 返回带有货币符号的字符串 |
| mp.positive_sign() | 返回带有正号的字符串 |
| mp.negative_sign() | 返回带有负号的字符串 |
| mp.frac_digits() | 返回小数位数 |
| mp.pos_format() | 返回用于非负值的格式 |
| mp.neg_format() | 返回用于负值的格式 |

表 16.11. money_punct<> 方面的成员

```cpp
using namespace std;

// output operator for pos_format() and neg_format():
ostream& operator<< (ostream& strm, money_punct<char>::pattern p)
{
    for (int i=0; i<4; ++i) {
        auto f = p.field[i];
        strm << (f==money_base::none ? "none" :
                 f==money_base::space ? "space" :
                 f==money_base::symbol ? "symbol" :
                 f==money_base::sign ? "sign" :
                 f==money_base::value ? "value" :
                 "????") << " ";
    }
    return strm;
}
```

```cpp
template <bool intl>
void printMoneyPunct (const string& localeName)
{
    locale loc(localeName);
    const money_punct<char,intl>& mp
        = use_facet<money_punct<char,intl>>(loc);
    cout << "money_punct in locale \\" << loc.name() << "\\" << endl;
    cout << " decimal_point: '" << mp.decimal_point() << "'" << endl;
    cout << " thousands_sep: '" << mp.thousands_sep() << "'" << endl;
    cout << " grouping: ";
}
```

```cpp
for (int i=0; i<mp.grouping().size(); ++i) {
    cout << static_cast<int>(mp.grouping()[i]) << ' ';
}
cout << endl;
cout << " curr_symbol: " << mp.curr_symbol() << endl;
cout << " positive_sign: " << mp.positive_sign() << endl;
cout << " negative_sign: " << mp.negative_sign() << endl;
cout << " frac_digits: " << mp.frac_digits() << endl;
cout << " pos_format: " << mp.pos_format() << endl;
cout << " neg_format: " << mp.neg_format() << endl;
}
```

```cpp
int main ()
{
    try {
        printMoneyPunct<false>("C");
        cout << endl;
        printMoneyPunct<false>("german");
        cout << endl;
        printMoneyPunct<true>("german");
    }
    catch (const std::exception& e) {
        cerr << "Exception: " << e.what() << endl;
        return EXIT_FAILURE;
    }
}
```

```
moneypunct in locale "C":
decimal_point:
thousands_sep:
grouping:
curr_symbol:
positive_sign:
negative_sign: -
frac_digits: 0
pos_format: symbol sign none value
neg_format: symbol sign none value
```

```
moneypunct in locale "German_Germany.1252":
decimal_point: ,
thousands_sep: .
grouping: 3
curr_symbol: €
positive_sign:
negative_sign: -
frac_digits: 2
pos_format: sign value space symbol
neg_format: sign value space symbol

moneypunct in locale "German_Germany.1252":
decimal_point: ,
thousands_sep: .
grouping: 3
curr_symbol: EUR
positive_sign:
negative_sign: -
frac_digits: 2
pos_format: symbol sign none value
neg_format: symbol sign none value
```

如您所见，德国格式更改了小数点和千位分隔符（用于对三位数字进行分组），并且根据第二个模板参数 intl，货币符号要么是欧元符号，要么是 EUR。还要注意，德国格式的不同之处在于欧元符号放在值之后，而 EUR 放在值之前且没有空格。有关这些格式的应用，请参见第 880 页。

### 货币标点详解

moneypunct<> 方面派生自类 money_base：

```cpp
namespace std {
class money_base {
public:
    enum part { none, space, symbol, sign, value };
    struct pattern {
        char field[4];
    };
};
}
```

类型 pattern 用于存储四个 part 类型的值，这些值构成描述货币值布局的模式。表 16.12 列出了可以放置在模式中的五个可能部分。

moneypunct<> 方面定义两个返回模式的函数：用于负值的 neg_format() 函数和用于非负值的 pos_format() 函数。在模式中，部分 sign、symbol 和 value 是必需的，并且部分 none 和 space 中必须出现一个。然而，这并不意味着会打印符号或货币符号。部分指示的位置上打印的内容取决于方面其他成员返回的值以及传递给格式化函数的格式标志。

| 值 | 含义 |
|---|---|
| none | 此位置可能出现空格，但不是必需的。 |
| space | 此位置至少需要一个空格。 |
| sign | 此位置可能出现符号。 |
| symbol | 此位置可能出现货币符号。 |
| value | 此位置出现值。 |

表 16.12. 货币布局模式的部分

只有值出现。它放置在模式中部分 value 所在位置。值恰好有 `frac_digits()` 个小数位，使用 `decimal_point()` 作为小数点，除非没有小数位，在这种情况下不使用小数点。

读取货币值时，输入中允许但不要求使用千位分隔符。如果存在，则根据 grouping() 检查其位置是否正确。如果 grouping() 为空，则不允许使用千位分隔符。用作千位分隔符的字符是 `thousands_sep()` 返回的字符。千位分隔符的放置规则与数值格式化的规则相同（参见第 16.4.1 节，第 870 页）。打印货币值时，千位分隔符始终根据 grouping() 返回的字符串插入。读取货币值时，除非分组字符串为空，否则千位分隔符是可选的。千位分隔符的正确位置在所有其他解析成功后进行检查。

请注意，`decimal_point()` 和 `thousands_sep()` 可能会返回 `'0'` 以表示没有（特殊）定义的字符。

部分 `space` 和 `none` 控制空格的放置。部分 `space` 用于至少需要一个空格的位置。在格式化期间，如果在格式标志中指定了 `ios_base::internal`，则填充字符会插入到 `space` 或 `none` 部分的位置。当然，只有在指定的最小宽度未被其他字符占用时才会进行填充。用作空格字符的字符作为参数传递给货币值格式化函数。如果格式化后的值不包含空格，`none` 可以放在最后位置。部分 `space` 和 `none` 不得作为模式中的第一部分出现，且 `space` 不得作为模式中的最后部分出现。

货币值的符号可能由多个字符组成。例如，在某些上下文中，值周围的括号用于指示负值。在模式中部分 `sign` 出现的位置，符号的第一个字符会出现。符号的所有其他字符会在所有其他组件之后出现在末尾。如果符号的字符串为空，则不会出现指示符号的字符。用作 `sign` 的字符由函数 `positive_sign()`（用于非负值）和 `negative_sign()`（用于负值）确定。

在部分 `symbol` 的位置，会出现货币符号。只有在格式化或解析期间使用的格式标志设置了 `ios_base::showbase` 标志时，符号才会出现。函数 `curr_symbol()` 返回的字符串用作货币符号，这是一个本地符号，当第二个模板参数为 `false`（默认值）时用于指示货币。否则，使用国际货币符号。在此针对德国的示例中

