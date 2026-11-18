

```
class FST, class FSA>
basic_string<charT, ST, SA>
regex_replace(const basic_string<charT, ST, SA>& s,
              const basic_regex<charT, traits>& e,
              const basic_string<charT, FST, FSA>& fmt,
              regex_constants::match_flag_type flags =
              regex_constants::match_default);
```

```
template <class BidirectionalIterator, class charT, class ST, class SA>
basic_string<charT, ST, SA>
regex_replace(const basic_string<charT, ST, SA>& s,
              const basic_regex<charT, traits>& e,
              const charT* fmt,
              regex_constants::match_flag_type flags =
              regex_constants::match_default);
```

```
template <class traits, class charT, class ST, class SA>
basic_string<charT, ST, SA>
regex_replace(const charT* s,
              const basic_regex<charT, traits>& e,
              const basic_string<charT, ST, SA>& fmt,
              regex_constants::match_flag_type flags =
              regex_constants::match_default);
```

```
template <class traits, class charT>
basic_string<charT>
regex_replace(const charT* s,
              const basic_regex<charT, traits>& e,
              const charT* fmt,
              regex_constants::match_flag_type flags =
              regex_constants::match_default);
```

```
// 28.12.1, class template regex_iterator:
template <class BidirectionalIterator,
          class charT = typename iterator_traits<
          BidirectionalIterator>::value_type,
          class traits = regex_traits<charT> >
class regex_iterator;
```

```
typedef regex_iterator<const char*>        cregex_iterator;
typedef regex_iterator<const wchar_t*>     wcregex_iterator;
typedef regex_iterator<string::const_iterator> sregex_iterator;
typedef regex_iterator<wstring::const_iterator> wsregex_iterator;
```

```
// 28.12.2, class template regex_token_iterator:
template <class BidirectionalIterator,
          class charT = typename iterator_traits<
          BidirectionalIterator>::value_type,
          class traits = regex_traits<charT> >
class regex_token_iterator;
```

```
typedef regex_token_iterator<const char*>        cregex_token_iterator;
typedef regex_token_iterator<const wchar_t*>     wcregex_token_iterator;
typedef regex_token_iterator<string::const_iterator> sregex_token_iterator;
typedef regex_token_iterator<wstring::const_iterator> wsregex_token_iterator;
}
```

## § 28.4

## 28.5 命名空间 std::regex_constants [re.const]

1 命名空间 std::regex_constants 包含正则表达式库使用的符号常量。该命名空间提供三种类型：syntax_option_type、match_flag_type 和 error_type，以及这些类型的若干常量。

### 28.5.1 位掩码类型 syntax_option_type [re.synopt]

```
namespace std {
namespace regex_constants {
typedef T1 syntax_option_type;
static constexpr syntax_option_type icase = unspecified ;
static constexpr syntax_option_type nosubs = unspecified ;
static constexpr syntax_option_type optimize = unspecified ;
static constexpr syntax_option_type collate = unspecified ;
static constexpr syntax_option_type ECMAScript = unspecified ;
static constexpr syntax_option_type basic = unspecified ;
static constexpr syntax_option_type extended = unspecified ;
static constexpr syntax_option_type awk = unspecified ;
static constexpr syntax_option_type grep = unspecified ;
static constexpr syntax_option_type egrep = unspecified ;
}
}
```

1 类型 syntax_option_type 是一种实现定义的位掩码类型（17.5.2.1.3）。设置其元素的效果列于表 138 中。类型 syntax_option_type 的有效值应恰好包含元素 ECMAScript、basic、extended、awk、grep、egrep、set 中的一个。

### 28.5.2 位掩码类型 regex_constants::match_flag_type [re.matchflag]

```
namespace std {
namespace regex_constants {
typedef T2 match_flag_type;
static constexpr match_flag_type match_default = 0;
static constexpr match_flag_type match_not_bol = unspecified ;
static constexpr match_flag_type match_not_eol = unspecified ;
static constexpr match_flag_type match_not_bow = unspecified ;
static constexpr match_flag_type match_not_eow = unspecified ;
static constexpr match_flag_type match_any = unspecified ;
static constexpr match_flag_type match_not_null = unspecified ;
static constexpr match_flag_type match_continuous = unspecified ;
static constexpr match_flag_type match_prev_avail = unspecified ;
static constexpr match_flag_type format_default = 0;
static constexpr match_flag_type format_sed = unspecified ;
static constexpr match_flag_type format_no_copy = unspecified ;
static constexpr match_flag_type format_first_only = unspecified ;
}
}
```

1 类型 regex_constants::match_flag_type 是一种实现定义的位掩码类型（17.5.2.1.3）。将正则表达式与字符序列 [first,last) 进行匹配，将按照正则表达式对象指定的语法规则进行，并根据为任何设置的位掩码元素列于表 139 中的效果进行修改。

### 表 138 — syntax_option_type 的效果

| Element | Effect(s) if set |
|---|---|
| icase | 指定对字符容器序列的正则表达式匹配不区分大小写。 |
| nosubs | 指定当正则表达式与字符容器序列匹配时，不将子表达式匹配存储在提供的 match_results 结构中。 |
| optimize | 指定正则表达式引擎应更关注正则表达式匹配的速度，而较少关注正则表达式对象构建的速度。否则，它对程序输出无可检测的影响。 |
| collate | 指定形式为 "[a-b]" 的字符范围应受区域设置影响。 |
| ECMAScript | 指定正则表达式引擎识别的语法应为 ECMA-262 中 ECMAScript 使用的语法，并按 28.13 进行修改。 |
| basic | 指定正则表达式引擎识别的语法应为 POSIX 基础定义和头部，第 9 节，正则表达式中基本正则表达式使用的语法。 |
| extended | 指定正则表达式引擎识别的语法应为 POSIX 基础定义和头部，第 9 节，正则表达式中扩展正则表达式使用的语法。 |
| awk | 指定正则表达式引擎识别的语法应为 POSIX 中实用程序 awk 使用的语法。 |
| grep | 指定正则表达式引擎识别的语法应为 POSIX 中实用程序 grep 使用的语法。 |
| egrep | 指定正则表达式引擎识别的语法应为 POSIX 中在给出 -E 选项时实用程序 grep 使用的语法。 |

### 表 139 — regex_constants::match_flag_type 在针对字符容器序列 [first, last) 获取匹配时的效果

| Element | Effect(s) if set |
|---|---|
| match_not_bol | 序列 [first,last) 中的第一个字符应被视为不在行首，因此正则表达式中的字符 `^` 不应匹配 [first,first)。 |
| match_not_eol | 序列 [first,last) 中的最后一个字符应被视为不在行尾，因此正则表达式中的字符 `$` 不应匹配 [last,last)。 |
| match_not_bow | 表达式 `\b` 不应匹配子序列 [first,first)。 |
| match_not_eow | 表达式 `\b` 不应匹配子序列 [last,last)。 |
| match_any | 如果可能多个匹配，则任何匹配均为可接受的结果。 |
| match_not_null | 表达式不应匹配空序列。 |
| match_continuous | 表达式仅应匹配以 first 开头的子序列。 |
| match_prev_avail | --first 是有效的迭代器位置。设置此标志时，正则表达式算法 28.11 和迭代器 28.12 将忽略标志 match_not_bol 和 match_not_bow。 |

