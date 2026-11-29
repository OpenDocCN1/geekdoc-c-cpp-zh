

(\d*:)?(\d+) // 12:3, 1:23, 123, :123

不是 123：

(\bs|BS) // bs, BS

不是 bS

[aeiouy] // a, o, u

一个英文元音，不是 x

[âêiouy] // x, k

不是英文元音，不是 e

[aêiouy] // a, ê, o, u

一个英文元音或 ê

## 1056 正则表达式

### 第 37 章

一个组（子模式）如果可能由 sub_match 表示，则用括号界定。如果你需要不定义子模式的括号，使用 `(?` 而不是普通的 `(`。例如：`(\s|:|,)*(\d*)`

```
// spaces, colons, and/or commas followed by a number
```

假设我们对数字之前的字符（大概是分隔符）不感兴趣，我们可以写成：

```
(?:\s|:|,)*(\d*)
// spaces, colons, and/or commas followed by a number
```

这将使正则表达式引擎不必存储前面的字符：`(?:` 变体只有一个子模式。

### 正则表达式分组示例

- `\d*\s\w+`
  - 没有组（子模式）

- `(\d*)\s(\w+)`
  - 两个组

- `(\d*)(\s(\w+))+`
  - 两个组（组不嵌套）

- `(\s*\w*)+`
  - 一个组，但有一个或多个子模式；只有最后一个子模式被保存为 sub_match

- `<(. * ?)>(. * ?)</\1>`
  - 三个组；`\1` 表示“与组 1 相同”

最后那个模式对解析 XML 很有用。它能找到标签/结束标签标记。注意我在标签和结束标签之间的子模式使用了非贪婪匹配（惰性匹配）`.*?`。如果我使用普通的 `.*`，这个输入就会引发问题：

`<b>bright</b> side of <b>life</b>.`

对第一个子模式的贪婪匹配会把第一个 `<` 与最后一个 `>` 匹配起来。对第二个子模式的贪婪匹配会把第一个 `<b>` 与最后一个 `</b>` 匹配起来。两者都是正确的行为，但不太可能是程序员想要的。

可以使用选项来改变正则表达式记法的细节（§37.2）。例如，如果使用 `regex_constants::grep`，`a?x:y` 是五个普通字符组成的序列，因为在 grep 中 `?` 不表示“可选”。

关于正则表达式更详尽的介绍，参见 [Friedl, 1997]。

## 37.2 regex

正则表达式是一个*匹配引擎*（通常是状态机），由字符序列构造而成，例如一个字符串：

```cpp
template<class C, class traits = regex_traits<C>>
class basic_regex {
public:
    using value_type = C;
    using traits_type = traits;
    using string_type = typename traits::string_type;
    using flag_type = regex_constants::syntax_option_type;
    using locale_type = typename traits::locale_type;
    
    basic_regex(); // not virtual; basic_regex is not meant to be used as a base class
    // ...
};
```

regex_traits 在 §37.5 中介绍。

与 string 一样，regex 是使用 chars 的版本的别名：`using regex = basic_regex<char>;`

正则表达式模式的含义由 syntax_option_type 常量控制，这些常量在 regex_constants 和 regex 中定义相同：

### basic_regex<C,Tr> 成员常量（syntax_option_type，§iso.28.5.1）

- **icase**
  - 匹配时不使用大小写

- **nosubs**
  - 匹配结果中不存储子表达式匹配

- **optimize**
  - 优先快速匹配而非快速构造正则表达式对象

- **collate**
  - 形如 [a-b] 的字符范围与区域设置（locale）相关

- **ECMAScript**
  - 正则表达式文法是 ECMA-262 中 ECMAScript 所使用的文法（有少量修改；§iso.28.13）

- **basic**
  - 正则表达式文法是 POSIX 中基本正则表达式所使用的文法

- **extended**
  - 正则表达式文法是 POSIX 中扩展正则表达式所使用的文法

- **awk**
  - 正则表达式文法是 POSIX awk 所使用的文法

- **grep**
  - 正则表达式文法是 POSIX grep 所使用的文法

- **egrep**
  - 正则表达式文法是 POSIX grep -E 所使用的文法

除非有充分理由，否则使用默认值。充分的理由包括存在大量使用非默认记法的现有正则表达式。

regex 对象可以从字符串或类似的字符序列构造：

### basic_regex<C,Tr> 构造函数（§iso.28.8.2）

- `basic_regex r {};`
  - 默认构造函数：空模式；标志设置为 `regex_constants::ECMAScript`

- `basic_regex r {x, flags};`
  - x 可以是 basic_regex、string、C 风格字符串或 initializer_list<value_type>
  - 使用 flags 定义的记法；explicit

- `basic_regex r {x};`
  - `basic_regex{x, regex_constants::ECMAScript};`
  - explicit

- `basic_regex r {p, n, flags};`
  - 使用 flags 定义的记法，从 [p:p+n) 中的字符构造 r

- `basic_regex r {p, n};`
  - `basic_regex{p, n, regex_constants::ECMAScript}`

- `basic_regex r {b, e, flags}`
  - 使用 flags 定义的记法，从 [b:e) 中的字符构造 r

- `basic_regex r {b, e};`
  - `basic_regex{b, e, regex_constants::ECMAScript}`

regex 的主要用途是通过 search、match 和 replace 函数（§37.3），但对 regex 本身也有一些操作：

## 1058 正则表达式

### 第 37 章

### basic_regex<C,Tr> 操作（§iso.28.8）

- `r = x`
  - 复制赋值：x 可以是 basic_regex、C 风格字符串、basic_string 或 initializer_list<value_type>

- `r = move(r2)`
  - 移动赋值

- `r = r.assign(r2)`
  - 复制或移动

- `r = r.assign(x, flags)`
  - 复制或移动；将 r 的标志设置为 flags
  - x 可以是 basic_string、C 风格字符串或 initializer_list<value_type>

- `r = r.assign(x)`
  - `r = r.assign(x, regex_constants::ECMAScript)`

- `r = r.assign(p, n, flags)`
  - 将 r 的模式设置为 [p:p+n)，将 r 的标志设置为 flags

- `r = r.assign(b, e, flags)`
  - 将 r 的模式设置为 [b:e)，将 r 的标志设置为 flags

- `r = r.assign(b, e)`
  - `r = r.assign(b, e, regex_constants::ECMAScript)`

- `n = r.mark_count()`
  - n 是 r 中带标记的子表达式数量

- `x = r.flags()`
  - x 是 r 的标志

- `loc2 = r.imbue(loc)`
  - r 获得区域设置 loc；loc2 是 r 之前的区域设置

- `loc = r.getloc()`
  - loc 是 r 的区域设置

- `r.swap(r2)`
  - 交换 r 和 r2 的值

你可以通过调用 `getloc()` 确定 regex 的区域设置，并通过 `flags()` 了解使用了哪些标志，但不幸的是没有（标准的）方法读取其模式。如果你需要输出模式，请保留用于初始化的字符串的副本。例如：

```cpp
regex pat1 {R"(\w+\d*)"}; // no way of outputting the pattern in pat1
string s {R"(\w+\d*)"};
regex pat2 {s};
cout << s << '\n';
// the pattern in pat2
```

### 37.2.1 匹配结果

正则表达式匹配的结果收集在 match_results 对象中，该对象包含一个或多个 sub_match 对象：

```cpp
template< class Bi >
class sub_match : public pair<Bi,Bi> {
public:
    using value_type = typename iterator_traits<Bi>::value_type;
    using difference_type = typename iterator_traits<Bi>::difference_type;
    using iterator = Bi;
    using string_type = basic_string<value_type>;
    bool matched; // true if *this contains a match
    // ...
};
```

Bi 必须是双向迭代器（§33.1.2）。sub_match 可以看作是指向被匹配字符串的一对迭代器。

## 第 37.2.1 节

## 匹配结果

## 1059

### sub_match<Bi> 操作

- `sub_match sm {};`
  - 默认构造函数：空序列；constexpr

- `n = sm.length()`
  - n 是匹配的字符数

- `s = sm`
  - 将 sub_match 隐式转换为 basic_string；s 是包含所匹配字符的 basic_string

- `s = sm.str()`
  - s 是包含所匹配字符的 basic_string

- `x = sm.compare(x)`
  - 字典序比较：sm.str().compare(x)；x 可以是 sub_match、basic_string 或 C 风格字符串

- `x == y`
  - x 是否等于 y？x 和 y 可以是 sub_match 或 basic_string

- `x != y`
  - `!(x==y)`

- `x < y`
  - x 在字典序上位于 y 之前

- `x > y`
  - y < x

- `x <= y`
  - `!(x>y)`

- `x >= y`
  - `!(x<y)`

- `sm.matched`
  - 如果 sm 包含匹配则为 true；否则为 false

例如：

```cpp
regex pat ("<(.*?)>(.*?)</(.*?)>"); 
string s = "Always look for the <b> bright </b> side of <b> death </b>"; 
if (regex_search(s, m, pat))
    if (m[1] == m[3]) 
        cout << "match\n";
```

输出为 match。

match_results 是 sub_match 的容器：

```cpp
template<class Bi, class A = allocator<sub_match<Bi>>>
class match_results {
public:
    using value_type = sub_match<Bi>;
    using const_reference = const value_type&;
    using reference = const_reference;
    using const_iterator = /* implementation-defined */;
    using iterator = const_iterator;
    using difference_type = typename iterator_traits<Bi>::difference_type;
    using size_type = typename allocator_traits<A>::size_type;
    using allocator_type = A;
    using char_type = typename iterator_traits<Bi>::value_type;
    using string_type = basic_string<char_type>;
    ~match_results(); // not virtual
    // ...
};
```

