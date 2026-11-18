

### 28.2.4 匹配 [defns.regex.matched]

当序列中的字符与模式所定义的字符序列对应时，正则表达式匹配一个由零个或多个字符组成的序列。

### 28.2.5 主等价类 [defns.regex.primary.equivalence.class]

主等价类：一组共享相同主排序键的一个或多个字符，即仅取决于字符形状，而不取决于变音符号、大小写或区域设置特定定制的排序键权重。

### 28.2.6 正则表达式 [defns.regex.regular.expression]

从一组字符串中选择特定字符串的模式。

### 28.2.7 子表达式 [defns.regex.subexpression]

由圆括号标记的正则表达式子表达式。

## 28.3 Requirements [re.req]

- 1. 本小节定义了表示正则表达式特性的类的要求。[注：在第 28.7 节中定义的类模板 regex_traits 满足这些要求。——注 结束]
- 2. 在第 28.8 节中定义的类模板 basic_regex，需要一组相关的类型和函数来完成其语义的定义。这些类型和函数作为 basic_regex 类模板所使用的模板参数 traits 中的一组成员 typedef 和函数提供。本小节定义了这些成员所保证的语义。
- 3. 要为字符容器 CharT 及其相关的正则表达式特性类 Traits 特化类模板 basic_regex，请使用 basic_regex<charT, Traits>。
- 4. 在表 137 中，X 表示为字符容器类型 charT 定义类型和函数的特性类；u 是类型 X 的对象；v 是类型 const X 的对象；p 是类型 const charT* 的值；f1 和 f2 是输入迭代器；F1 和 F2 是正向迭代器；c 是类型 const charT 的值；s 是类型 X::string_type 的对象；cs 是类型 const X::string_type 的对象；b 是类型 bool 的值；I 是类型 int 的值；cl 是类型 X::char_class_type 的对象，loc 是类型 X::locale_type 的对象。

Table 137 — 正则表达式特性类要求

| 表达式 | 返回类型 | 断言/注释 前置/后置条件 |
| :--- | :--- | :--- |
| X::char_type | charT | 类模板 basic_regex 实现中使用的字符容器类型。 |
| X::string_type | std::basic_string<charT> | |
| X::locale_type | 可拷贝构造的类型 | 表示特性类所使用的区域设置的类型。 |
| X::char_class_type | 位掩码类型 (17.5.2.1.3)。 | 表示特定字符分类的位掩码类型。 |
| X::length(p) | std::size_t | 返回最小的 i，使得 p[i] == 0。复杂度与 i 呈线性关系。 |
| v.translate(c) | X::char_type | 返回一个字符，使得对于任何被视为与 c 等价的字符 d，则 v.translate(c) == v.translate(d)。 |
| v.translate_nocase(c) | X::char_type | 对于所有在不区分大小写的比较中被视为与 c 等价的字符 C，则 v.translate_nocase(c) == v.translate_nocase(C)。 |
| v.transform(F1, F2) | X::string_type | 返回由迭代器范围 [F1,F2) 指定的字符序列的排序键，使得如果字符序列 (G1,G2) 排在字符序列 (H1,H2) 之前，则 v.transform(G1, G2) < v.transform(H1, H2)。 |
| v.transform_primary(F1, F2) | X::string_type | 返回由迭代器范围 [F1,F2) 指定的字符序列的主排序键，使得在不考虑字符大小写的情况下，如果字符序列 (G1,G2) 排在字符序列 (H1,H2) 之前，则 v.transform_primary(G1, G2) < v.transform_primary(H1, H2)。 |
| v.lookup_collatename(F1, F2) | X::string_type | 返回一个字符序列，表示由迭代器范围 [F1,F2) 指定的字符序列组成的排序元素。如果字符序列不是有效的排序元素，则返回空字符串。 |
| v.lookup_classname(F1, F2, b) | X::char_class_type | 将由迭代器范围 [F1,F2) 指定的字符序列转换为可随后传递给 isctype 的位掩码类型的值。lookup_classname 返回的值可以按位或组合；生成的值表示属于相应字符类中的任意一类。如果 b 为 true，则返回的位掩码适用于不区分大小写地匹配字符。如果字符序列不是 X 识别的字符类名称，则返回 0。返回的值应与序列中的字符大小写无关。 |
| v.istype(c, cl) | bool | 如果字符 c 是 cl 指定的字符类之一的成员，则返回 true，否则返回 false。 |
| v.value(c, I) | int | 如果字符 c 是基数 I 中的有效数字，则返回 c 在基数 I 中表示的值；否则返回 -1。[注：I 的值仅为 8、10 或 16。——注 结束] |
| u.imbue(loc) | X::locale_type | 将区域设置 loc 应用于 u，并返回 u 之前使用的区域设置（如果有）。 |
| v.getloc() | X::locale_type | 返回 v 当前使用的区域设置（如果有）。 |

- 5 [注：当类模板 regex_traits 为 char 或 wchar_t 特化时，满足正则表达式特性类的要求。该类模板在头文件 <regex> 中描述，并在第 28.7 节中描述。——注 结束]

## 28.4 头文件 <regex> 概要 [re.syn]

```cpp
#include <initializer_list>

namespace std {
// 28.5, regex constants:
namespace regex_constants {
    enum error_type;
} // namespace regex_constants

// 28.6, class regex_error:
class regex_error;

// 28.7, class template regex_traits:
template <class charT> struct regex_traits;

// 28.8, class template basic_regex:
template <class charT, class traits = regex_traits<charT> > class basic_regex;

typedef basic_regex<char>      regex;
typedef basic_regex<wchar_t>  wregex;

// 28.8.6, basic_regex swap:
template <class charT, class traits>
void swap(basic_regex<charT, traits>& e1, basic_regex<charT, traits>& e2);

// 28.9, class template sub_match:
template <class BidirectionalIterator>
class sub_match;

typedef sub_match<const char*>    csub_match;
typedef sub_match<const wchar_t*> wcsub_match;
typedef sub_match<string::const_iterator> ssub_match;
typedef sub_match<wstring::const_iterator> wssub_match;

// 28.9.2, sub_match non-member operators:
template <class Biter>
bool operator==(const sub_match<Biter>& lhs, const sub_match<Biter>& rhs);
template <class Biter>
bool operator!=(const sub_match<Biter>& lhs, const sub_match<Biter>& rhs);
template <class Biter>
bool operator<(const sub_match<Biter>& lhs, const sub_match<Biter>& rhs);
template <class Biter>
bool operator>(const sub_match<Biter>& lhs, const sub_match<Biter>& rhs);
template <class Biter>
bool operator<=(const sub_match<Biter>& lhs, const sub_match<Biter>& rhs);
template <class Biter>
bool operator>=(const sub_match<Biter>& lhs, const sub_match<Biter>& rhs);

template <class Biter, class ST, class SA>
bool operator==(
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& lhs,
    const sub_match<Biter>& rhs);
template <class Biter, class ST, class SA>
bool operator!=(
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& lhs,
    const sub_match<Biter>& rhs);
template <class Biter, class ST, class SA>
bool operator<(
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& lhs,
    const sub_match<Biter>& rhs);
template <class Biter, class ST, class SA>
bool operator>(
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& lhs,
    const sub_match<Biter>& rhs);
template <class Biter, class ST, class SA>
bool operator<=(
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& lhs,
    const sub_match<Biter>& rhs);
template <class Biter, class ST, class SA>
bool operator>=(
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& lhs,
    const sub_match<Biter>& rhs);

template <class Biter, class ST, class SA>
bool operator==(
    const sub_match<Biter>& lhs,
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& rhs);
template <class Biter, class ST, class SA>
bool operator!=(
    const sub_match<Biter>& lhs,
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& rhs);
template <class Biter, class ST, class SA>
bool operator<(
    const sub_match<Biter>& lhs,
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& rhs);
template <class Biter, class ST, class SA>
bool operator>(
    const sub_match<Biter>& lhs,
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& rhs);
template <class Biter, class ST, class SA>
bool operator<=(
    const sub_match<Biter>& lhs,
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& rhs);
template <class Biter, class ST, class SA>
bool operator>=(
    const sub_match<Biter>& lhs,
    const basic_string<
    typename iterator_traits<Biter>::value_type, ST, SA>& rhs);
```

