
给定输入

```
2
summer
```

该程序响应：

```
2
summer
```

为了得到这个结果，我们必须从 `Season_io` 派生一个类 `US_season_io`，并定义季节的适当字符串表示：

```cpp
class US_season_io : public Season_io {
    static const string seasons[];
public:
    const string& to_str(Season) const;
    bool from_str(const string&, Season&) const;
    // note: no US_season_io::id
};
```

```cpp
const string US_season_io::seasons[] = {
    "spring",
    "summer",
    "fall",
    "winter"
};
```

然后，我们重写 `Season_io` 中在字符串表示和枚举值之间进行转换的函数：

```cpp
const string& US_season_io::to_str(Season x) const
{
    if (x<spring || winter<x) {
        static const string ss = "no-such-season";
        return ss;
    }
    return seasons[x];
}

bool US_season_io::from_str(const string& s, Season& x) const
{
    const string* p = find(begin(seasons),end(seasons),s);
    if (p==end)
        return false;
    x = Season(p-begin(seasons));
    return true;
}
```

### 第 39.3.2 节 一个简单的用户自定义 facet

注意，由于 `US_season_io` 只是 `Season_io` 接口的一个实现，我没有为 `US_season_io` 定义 id。事实上，如果我们希望 `US_season_io` 被用作 `Season_io`，我们就不能给 `US_season_io` 它自己的 id。对 locale 的操作，例如 `has_facet`（§39.3.1），依赖于实现相同概念的 facet 由相同的 id 标识（§39.3）。

唯一有趣的实现问题是，如果要求输出一个无效的 `Season`，应该怎么做。

当然，这种情况不应该发生。然而，对于一个简单的用户自定义类型，发现无效值并不罕见，因此把这种可能性考虑进去是现实的。我本可以抛出异常，但在处理供人阅读的简单输出时，为越界值生成一个“越界”表示通常很有帮助。注意，对于输入，错误处理策略留给 `>>` 运算符；而对于输出，facet 函数 `to_str()` 实现了一种错误处理策略。这样做是为了说明设计上的备选方案。在“生产设计”中，facet 函数要么对输入和输出都实现错误处理，要么只报告错误，让 `>>` 和 `<<` 去处理。

这种 `Season_io` 设计依赖派生类来提供特定于 locale 的字符串。另一种设计是让 `Season_io` 本身从特定于 locale 的存储库中检索这些字符串（见 §39.4.7）。让单个 `Season_io` 类通过构造函数参数接收季节字符串的可能性留作练习。

### 第 39.3.3 节 locale 和 facet 的用途

标准库中 locale 的主要用途是在 I/O 流中。然而，locale 机制是一种通用的、可扩展的机制，用于表示文化敏感信息。`messages` facet（§39.4.7）就是一个与 I/O 流无关的 facet 示例。对 `iostream` 库的扩展，甚至是不基于流的 I/O 设施，都可能利用 locale。此外，用户可以把 locale 用作组织任意文化敏感信息的一种便捷方式。

由于 locale/facet 机制的通用性，用户自定义 facet 的可能性是无限的。可能的候选对象包括日期、时区、电话号码、社会安全号码（个人识别号码）、产品代码、温度、一般的（单位，值）对、邮政编码（zip codes）、服装尺码以及 ISBN 号码。

与所有其他强大的机制一样，facet 应谨慎使用。某物可以表示为 facet，并不意味着这是表示它的最佳方式。在为文化相关依赖选择表示形式时，需要考虑的关键问题仍然是——各项决策如何影响编写代码的难度、阅读所生成代码的容易程度、所生成程序的可维护性，以及所生成 I/O 操作在时间和空间上的效率。

## 39.4 标准 facet

在 `<locale>` 中，标准库提供了这些 facet：标准 facet（§iso.22.3.1.1.1）

| 类别 | 描述 | Facet | 节 |
| :--- | :--- | :--- | :--- |
| **排序** | 字符串比较 | `collate<C>` | §39.4.1 |
| **数值** | 数值格式化 | `numpunct<C>`<br>`num_get <C,In>`<br>`num_put<C,Out>` | §39.4.2 |
| **货币** | 货币格式化 | `moneypunct<C>`<br>`moneypunct<C,International>`<br>`money_get<C,In>`<br>`money_put<C,Out>` | §39.4.3 |
| **时间** | 日期和时间格式化 | `time_put<C,Out>`<br>`time_put_byname<C,Out>`<br>`time_get<C,In>` | §39.4.4 |
| **字符分类** | 字符分类 | `ctype<C>`<br>`codecvt<In,Ex,SS>`<br>`codecvt_byname<In,Ex,SS>` | §39.4.5 |
| **消息** | 消息检索 | `messages<C>` | §39.4.7 |

详细信息在引用的子节中说明。

在实例化此表中的 facet 时，C 必须是字符类型（§36.1）。这些 facet 保证为 `char` 或 `wchar_t` 定义。此外，`ctype<C>` 保证支持 `char16_t` 和 `char32_t`。需要标准 I/O 处理另一种字符类型 X 的用户必须依赖特定于实现的 facet 特化，或为 X 提供合适的 facet 版本。

例如，可能需要 `codecvt<X,char,mbstate_t>`（§39.4.6）来控制 X 和 `char` 之间的转换。

`International` 可以是 `true` 或 `false`；`true` 表示使用货币符号的三字符（加上零终止符）“国际化”表示（§39.4.3.1），例如 USD 和 BRL。

一个移位状态参数 **SS** 用于表示多字节字符表示的移位状态（§39.4.6）。在 `<cwchar>` 中，**mbstate_t** 被定义为表示在实现定义的一组受支持的多字节字符编码规则中可能出现的任何转换状态。对于任意字符类型 **X**，与 **mbstate_t** 等价的是 **char_traits<X>::state_type**（§36.2.2）。

**In** 和 **Out** 分别是输入迭代器和输出迭代器（§33.1.2，§33.1.4）。为 **_put** 和 **_get** facet 提供这些模板实参，使程序员能够提供访问非标准缓冲区的 **facet**（§39.4.2.2）。与 **iostreams** 关联的缓冲区是流缓冲区，因此为它们提供的迭代器是 **ostream_iterators**（§38.6.3，§39.4.2.2）。因此，函数 **failed()** 可用于错误处理（§38.6.3）。

每个标准 facet 都有一个 **_byname** 版本。**F_byname** facet 派生自 facet **F**。

**F_byname** 提供与 **F** 相同的接口，只是它增加了一个构造函数，该构造函数接受一个字符串参数，用于命名一个 **locale**（例如，见 §39.4.1）。**F_byname(name)** 为在 **locale(name)** 中定义的 **F** 提供适当的语义。例如：

```cpp
sort(v.begin(),v.end(),collate_byname{"da_DK"}); // sort v using character comparison from "da_DK"
```

其思想是从程序执行环境中某个具名 **locale**（§39.2.1）选取标准 **facet** 的一个版本。这意味着，与不需要查询环境的构造函数相比，**_byname** 构造函数非常慢。构造一个 **locale** 然后访问其 **facets**，几乎总是比在程序中的许多地方使用 **_byname facets** 更快。因此，从环境中读取一次 **facet**，然后反复使用主内存中的副本，通常是个好主意。例如：

```cpp
locale dk {"da_DK"};

// read the Danish locale (including all of its facets) once

// then use the dk locale and its facets as needed

void f(vector<string>& v, const locale& loc)
{
    const collate<char>& col {use_facet<collate<char>>(dk)};
    const ctype<char>& ctyp {use_facet<ctype<char>>(dk)};
    locale dk1 {loc,&col};
    
    // use Danish string comparison
    
    locale dk2 {dk1,&ctyp}; // use Danish character classification and string comparison
    sort(v.begin(),v.end(),dk2);

    // ...
}
```

这个 `dk2` locale 将使用丹麦风格的字符串，但会保留数字的默认约定。

类别的概念提供了一种更简单的方式来操作 locale 中的标准 facet。例如，给定 `dk` locale，我们可以构造一个 locale，它按照丹麦语的规则读取和比较字符串（丹麦语比英语多三个元音），但保留 C++ 中使用的数字语法：

```cpp
locale dk_us(locale::classic(),dk,collate|ctype);
// Danish letters, American numbers
```
