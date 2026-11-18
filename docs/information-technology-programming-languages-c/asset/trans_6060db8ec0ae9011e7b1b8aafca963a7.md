

## 表 133 — 字符类名称和对应的 ctype 掩码

| 窄字符名称 | 宽字符名称 | 对应的 ctype_base::mask 值 |
|---|---|---|
| "alnum" | L"alnum" | ctype_base::alnum |
| "alpha" | L"alpha" | ctype_base::alpha |
| "blank" | L"blank" | ctype_base::blank |
| "cntrl" | L"cntrl" | ctype_base::cntrl |
| "digit" | L"digit" | ctype_base::digit |
| "d" | L"d" | ctype_base::digit |
| "graph" | L"graph" | ctype_base::graph |
| "lower" | L"lower" | ctype_base::lower |
| "print" | L"print" | ctype_base::print |
| "punct" | L"punct" | ctype_base::punct |
| "space" | L"space" | ctype_base::space |
| "s" | L"s" | ctype_base::space |
| "upper" | L"upper" | ctype_base::upper |
| "w" | L"w" | ctype_base::alnum |
| "xdigit" | L"xdigit" | ctype_base::xdigit |

3 本条款中描述的函数通过抛出类型为 regex_error 的异常来报告错误。

```
namespace std {
template <class charT, class traits = regex_traits<charT>>
class basic_regex {
public:
// types:
using value_type = charT;
using traits_type = traits;
using string_type = typename traits::string_type;
using flag_type = regex_constants::syntax_option_type;
using locale_type = typename traits::locale_type;

// 31.8.1, constants
static constexpr regex_constants::syntax_option_type
icase = regex_constants::icase;
static constexpr regex_constants::syntax_option_type
nosubs = regex_constants::nosubs;
static constexpr regex_constants::syntax_option_type
optimize = regex_constants::optimize;
static constexpr regex_constants::syntax_option_type
collate = regex_constants::collate;
static constexpr regex_constants::syntax_option_type
ECMAScript = regex_constants::ECMAScript;
static constexpr regex_constants::syntax_option_type
basic = regex_constants::basic;
static constexpr regex_constants::syntax_option_type
extended = regex_constants::extended;
static constexpr regex_constants::syntax_option_type
awk = regex_constants::awk;
static constexpr regex_constants::syntax_option_type
grep = regex_constants::grep;
static constexpr regex_constants::syntax_option_type
egrep = regex_constants::egrep;
static constexpr regex_constants::syntax_option_type
multiline = regex_constants::multiline;
```

## 31.8.2 构造/复制/销毁

```
basic_regex();
explicit basic_regex(const charT* p, flag_type f = regex_constants::ECMAScript);
basic_regex(const charT* p, size_t len, flag_type f = regex_constants::ECMAScript);
basic_regex(const basic_regex&);
basic_regex(basic_regex&&) noexcept;
template <class ST, class SA>
explicit basic_regex(const basic_string<charT, ST, SA>& p,
flag_type f = regex_constants::ECMAScript);
template <class ForwardIterator>
basic_regex(ForwardIterator first, ForwardIterator last,
flag_type f = regex_constants::ECMAScript);
basic_regex(initializer_list<charT>, flag_type = regex_constants::ECMAScript);
~basic_regex();
```

## 31.8.3 赋值

```
basic_regex& operator=(const basic_regex&);
basic_regex& operator=(basic_regex&&) noexcept;
basic_regex& operator=(const charT* ptr);
basic_regex& operator=(initializer_list<charT> il);
template <class ST, class SA>
basic_regex& operator=(const basic_string<charT, ST, SA>& p);
```

## 31.8.4 const 操作

```
unsigned mark_count() const;
flag_type flags() const;
```

## 31.8.5 区域设置

```
locale_type imbue(locale_type loc);
locale_type getloc() const;
```

## 31.8.6 交换

```
void swap(basic_regex&);
};
```

```
template<class ForwardIterator>
basic_regex(ForwardIterator, ForwardIterator,
 regex_constants::syntax_option_type = regex_constants::ECMAScript)
  -> basic_regex<typename iterator_traits<ForwardIterator>::value_type>;
}
```

## 31.8.1 basic_regex 常量

```
static constexpr regex_constants::syntax_option_type icase = regex_constants::icase;
static constexpr regex_constants::syntax_option_type nosubs = regex_constants::nosubs;
static constexpr regex_constants::syntax_option_type optimize = regex_constants::optimize;
static constexpr regex_constants::syntax_option_type collate = regex_constants::collate;
static constexpr regex_constants::syntax_option_type ECMAScript = regex_constants::ECMAScript;
static constexpr regex_constants::syntax_option_type basic = regex_constants::basic;
static constexpr regex_constants::syntax_option_type extended = regex_constants::extended;
static constexpr regex_constants::syntax_option_type awk = regex_constants::awk;
static constexpr regex_constants::syntax_option_type grep = regex_constants::grep;
static constexpr regex_constants::syntax_option_type egrep = regex_constants::egrep;
static constexpr regex_constants::syntax_option_type multiline = regex_constants::multiline;
```

这些静态成员常量作为在命名空间 regex_constants 中声明的常量的同义词提供。

## 31.8.2 basic_regex 构造函数

```
basic_regex();
```

- 效果：构造一个不匹配任何字符序列的 basic_regex 类对象。

```
explicit basic_regex(const charT* p, flag_type f = regex_constants::ECMAScript);
```

- 要求：p 不得为空指针。
- 抛出：如果 p 不是有效的正则表达式，则抛出 regex_error。
- 效果：构造一个 basic_regex 类对象；该对象的内部有限状态机由 p 指向的数组中 char_traits<charT>::length(p) 个字符的正则表达式构造，并根据标志 f 进行解释。
- 后条件：flags() 返回 f。mark_count() 返回表达式中标记子表达式的数量。

```
basic_regex(const charT* p, size_t len, flag_type f);
```

- 要求：p 不得为空指针。
- 抛出：如果 p 不是有效的正则表达式，则抛出 regex_error。
- 效果：构造一个 basic_regex 类对象；该对象的内部有限状态机由字符序列 [p, p+len) 中的正则表达式构造，并根据 f 中指定的标志进行解释。
- 后条件：flags() 返回 f。mark_count() 返回表达式中标记子表达式的数量。

```
basic_regex(const basic_regex& e);
```

- 效果：构造对象 e 的副本的 basic_regex 类对象。
- 后条件：flags() 和 mark_count() 分别返回 e.flags() 和 e.mark_count()。

```
basic_regex(basic_regex&& e) noexcept;
```

- 效果：从 e 移动构造一个 basic_regex 类对象。
- 后条件：flags() 和 mark_count() 分别返回构造前 e.flags() 和 e.mark_count() 的值。e 处于具有未指定值的有效状态。

```
template <class ST, class SA>
explicit basic_regex(const basic_string<charT, ST, SA>& s,
flag_type f = regex_constants::ECMAScript);
```

- 抛出：如果 s 不是有效的正则表达式，则抛出 regex_error。
- 效果：构造一个 basic_regex 类对象；该对象的内部有限状态机由字符串 s 中的正则表达式构造，并根据 f 中指定的标志进行解释。
- 后条件：flags() 返回 f。mark_count() 返回表达式中标记子表达式的数量。

```
template <class ForwardIterator>
basic_regex(ForwardIterator first, ForwardIterator last,
flag_type f = regex_constants::ECMAScript);
```

- 抛出：如果序列 [first, last) 不是有效的正则表达式，则抛出 regex_error。
- 效果：构造一个 basic_regex 类对象；该对象的内部有限状态机由字符序列 [first, last) 中的正则表达式构造，并根据 f 中指定的标志进行解释。
- 后条件：flags() 返回 f。mark_count() 返回表达式中标记子表达式的数量。

```
basic_regex(initializer_list<charT> il, flag_type f = regex_constants::ECMAScript);
```

- 效果：与 basic_regex(il.begin(), il.end(), f) 相同。

## 31.8.3 basic_regex 赋值 [re.regex.assign]

```
basic_regex& operator=(const basic_regex& e);
```

- 效果：将 e 复制到 *this 并返回 *this。
- 后条件：flags() 和 mark_count() 分别返回 e.flags() 和 e.mark_count()。

```
basic_regex& operator=(basic_regex&& e) noexcept;
```

- 效果：从 e 移动赋值到 *this 并返回 *this。
- 后条件：flags() 和 mark_count() 分别返回赋值前 e.flags() 和 e.mark_count() 的值。e 处于具有未指定值的有效状态。

```
basic_regex& operator=(const charT* ptr);
```

- 要求：ptr 不得为空指针。
- 效果：返回 assign(ptr)。

```
basic_regex& operator=(initializer_list<charT> il);
```

- 效果：返回 assign(il.begin(), il.end())。

