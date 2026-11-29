

| sub_match<Bi> 操作 |
| --- |
| sub_match sm (); 默认构造函数：一个空序列；constexpr |
| n=sm.length() n 是匹配的字符数 |
| s=sm 将 sub_match 隐式转换为 basic_string； |
| s 是包含匹配字符的 basic_string |
| s=sm.str() s 是包含匹配字符的 basic_string |
| x=sm.compare(x) 字典序比较：sm.str().compare(x); |
| x 可以是 sub_match、basic_string 或 C 风格字符串 |
| x==y x 是否等于 y？x 和 y 可以是 sub_match 或 basic_string |
| x!=y !(x==y) |
| x<y x 在字典序上位于 y 之前 |
| x>y y<x |
| x<=y !(x>y) |
| x>=y !(x<y) |
| sm.matched 如果 sm 包含匹配项则为 true；否则为 false |

For example:

```
regex pat("<'(.+)>'(<'(.+)>'<");
string s = "Always look for the <b> bright </b> side of <b> death </b>";
if (regex_search(s,m,pat))
if (m[1]==m[3]) cout << "match\n";
```

The output is match.

A match_results is a container of sub_matches:

```
template<class Bi, class A = allocator<sub_match<Bi>>>
class match_results {
public:
using value_type = sub_match<Bi>;
using const_reference = const value_type&;
using reference = const reference;
using const_iterator = /* implementation-defined */;
using iterator = const_iterator;
using difference_type = typename iterator_traits<Bi>::difference_type;
using size_type = typename allocator_traits<A>::size_type;
using allocator_type = A;
using char_type = typename iterator_traits<Bi>::value_type;
using string_type = basic_string<char_type>;
match_results(); // not virtual
// ...
};
```

Bi must be a bidirectional iterator (§33.1.2).

As for basic_string and basic_ostream, a few standard aliases are provided for the most common match_results:

```
using cmatch = match_results<const char*>;          // C-style string
using wcmatch = match_results<const wchar_t*>;      // wide C-style string
using smatch = match_results<string::const_iterator>; // string
using wsmatch = match_results<wstring::const_iterator>; // wstring
```

A match_results provides access to its match string, its sub_matches, and the characters before and after the match:

| | m[0] | m[1] | ... | m[m.size()] | |
|---|---|---|---|---|---|
| m.prefix() | | | | | m.suffix() |

A match_results provides a conventional set of operations:

| regex<C,Tr> 匹配和子匹配（§iso.28.9, §iso.28.10） | |
|---|---|
| match_results m{}; | 默认构造函数：使用 allocator_type{} |
| match_results m (a); | 使用分配器 a；explicit |
| match_results m (m2); | 拷贝和移动构造函数 |
| m2=m | 拷贝赋值 |
| m2=move(m) | 移动赋值 |
| ~match_results() | 析构函数：释放所有资源 |
| m.ready() | m 是否持有完整匹配？ |
| m.size() | n=1 是 m 中子表达式的数量；如果没有匹配，则 n==0 |
| m.max_size() | n 是 m 可能的最大 sub_match 数量 |
| m.empty() | m.size()==0？ |
| r=m[i] | r 是 m 的第 i 个 sub_match 的 const 引用；m[0] 表示完整匹配；如果 b>=size()，m[] 指向表示未匹配子表达式的 sub_match。 |
| n=m.length() | n=m[i].length()；m[] 的字符数 |
| n=m.length(0) | n=m.length(0)； |
| pos=m.position() | pos=m[i].first；m[] 的第一个字符 |
| pos=m.position(0) | pos=position(0)； |
| s=m.str() | s=m[i].str()；m[] 的字符串表示 |
| s=m.str(0) | s=m.str(0)； |
| sm=m.prefix() | sm 是表示输入字符串中匹配之前未被 m 匹配的字符的 sub_match |
| sm=m.suffix() | sm 是表示输入字符串中匹配之后未被 m 匹配的字符的 sub_match |

| regex<C,Tr> 匹配和子匹配（续）（§iso.28.9, §iso.28.10） |
|---|
| p = m.begin() | p 指向 m 的第一个 sub_match |
| p = m.end() | p 指向 m 最后一个 sub_match 之后的位置 |
| p = m.cbegin() | p 指向 m 的第一个 sub_match（const 迭代器） |
| p = m.cend() | p 指向 m 最后一个 sub_match 之后的位置（const 迭代器） |
| a=m.get_allocator() | a 是 m 的分配器 |
| m.swap(m2) | 交换 m 和 m2 的状态 |
| m==m2 | m 和 m2 的 sub_match 值是否相等？ |
| m!=m2 | !(m==m2) |

We can subscript a regex_match to access a sub_match, for example, m[j]. If a subscript, i, refers to a nonexistent sub_match, the result of m[j] represents an unmatched sub_match. For example:

```
void test() {
    regex pat ("(AAAA)(BBB)?");
    string s = "AAAA";
    smatch m;
    regex_search(s,m,pat);
    cout << boolalpha;
    cout << m[0].matched << '\n'; // true: we found a match
    cout << m[1].matched << '\n'; // true: there was a first sub_match
    cout << m[2].matched << '\n'; // false: no second sub_match
    cout << m[3].matched << '\n'; // false: there couldn't be a third sub_match for pat
}
```

## 37.2.2 格式化

In regex_replace(), formatting is done using a format() function:

| regex<C,Tr> 格式化（§iso.28.10.5） |
|---|
| out=m.format(out,b,e,flags) | 将 [b,e) 复制到 out；用 m 中的子匹配替换格式字符 out=m.format(out,b,e,regex_constants::format_default) |
| out=m.format(out,b,e) | out=m.format(out,b,e,regex_constants::format_default) |
| out=m.format(out,fmt,flags) | fmt 可以是 basic string 或 C 风格字符串 out=m.format(out,fmt,regex_constants::format_default) |
| out=m.format(out,fmt) | 将 s 构造为 fmt 的副本；用 m 中的子匹配替换格式字符；fmt 可以是 basic string 或 C 风格字符串 s=m.format(fmt,regex_constants::format_default) |
| s=m.format(fmt) | s=m.format(fmt,regex_constants::format_default) |

Formats can contain formatting characters:

| Format Substitution Notation | |
|---|---|
| $& | 匹配项 |
| $` | 前缀 |
| $' | 后缀 |
| $i | 第 i 个子匹配，例如 $1 |
| $ii | 第 i 个子匹配，例如 $12 |
| $$ | 不是匹配项，$ 字符 |

For an example, see §37.3.3.

The details of formatting done by `format()` are controlled by a set of options (flags):

| regex<C, Tr> 格式化选项（regex_constants::match_flag_type; §iso.28.5.2） | |
|---|---|
| format_default | 使用 ECMAScript (ECMA-262) 规则（§iso.28.13） |
| format_sed | 使用 POSIX sed 表示法 |
| format_no_copy | 仅复制匹配项 |
| format_first_only | 仅替换正则表达式的第一次出现 |

## 37.3 正则表达式函数

The functions for applying regular expression patterns to data are `regex_search()` for searching in a sequence of characters, `regex_match()` for matching a fixed-length sequence of characters, and `regex_replace()` for doing replacement of patterns.

The details of matching are controlled by a set of options (flags):

| regex<C, Tr> 匹配选项（regex_constants::match_flag_type; §iso.28.5.2） | |
|---|---|
| match_not_bol | 字符 ^ 不被视为表示“行首” |
| match_not_eol | 字符 $ 不被视为表示“行尾” |
| match_not_bow | \b 不匹配子序列 [first,first) |
| match_not_eow | \b 不匹配子序列 [last,last) |
| match_any | 如果可能多个匹配，则任何匹配均可接受 |
| match_not_null | 不匹配空序列 |
| match_continuous | 仅匹配从 first 开始的子序列 |
| match_prev_avail | --first 是有效的迭代器位置 |

## 37.3.1 regex_match()

To look for a pattern matching a whole sequence with a known length, such as a line of text, use `regex_match()`:

### Regular Expression Matching (§iso.28.11.2)

Matching is controlled by match_flag_type options (§37.3)

| Signature | Description |
|---|---|
| `regex_match(b,e,m,pat,flags)` | 输入 [b,e) 是否匹配正则表达式模式 pat？将结果放入 match_results m；使用选项 flags |
| `regex_match(b,e,m,pat)` | regex_match(b,e,m,pat,regex_constants::match_default) |
| `regex_match(b,e,pat,flags)` | 输入 [b,e) 是否匹配正则表达式模式 pat？使用选项 flags |
| `regex_match(b,e,pat)` | regex_match(b,e,pat,regex_constants::match_default) |
| `regex_match(x,m,pat,flags)` | 输入 x 是否匹配正则表达式模式 pat？x 可以是 basic_string 或 C 风格字符串；将结果放入 match_results m；使用选项 flags |
| `regex_match(x,m,pat)` | regex_match(x,m,pat,regex_constants::match_default) |
| `regex_match(x,pat,flags)` | 输入 x 是否匹配正则表达式模式 pat？x 可以是 basic_string 或 C 风格字符串；使用选项 flags |
| `regex_match(x,pat)` | regex_match(x,pat,regex_constants::match_default) |

As an example, consider a naive program for validating the format of a table. If the table format is as expected, the program writes "all is well" to cout; if not, it writes error messages to cerr. A table is a series of rows, each with four tab-separated fields, except for the first (title row) which may have only three fields.

| 班级 | 男生 | 女生 | 总计 |
|---|---|---|---|
| 1a | 12 | 15 | 27 |
| 1b | 16 | 14 | 30 |
| 总计 | 28 | 29 | 57 |

The numbers are supposed to add up horizontally and vertically.

The program reads the title line and then does the sums for each line until it reaches the final line labeled "Total":

```
int main()
{
    ifstream in{"table.txt"};     // input file
    if (!in) cerr << "no file\n";

    string line;                 // input buffer
    int lineno = 0;

    regex header {R"(\w+)(\n(\w+)+)*$)"};   // tab-separated words
    regex row {R"((\w+)\t(\w+)\t(\d+)\t(\d+))"};   // label followed by three tab-separated numbers
    if (getline(in,line)) {   // check and discard the header line
        smatch matches;
        if (regex_match(line,matches,header))
            cerr << "no header\n";
    }
    int boys = 0;      // running totals
    int girls = 0;
```

