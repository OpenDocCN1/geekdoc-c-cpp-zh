

## 28.8 类模板 basic_regex [re.regex]

对于 char 类似类型 charT，类模板 basic_regex 的特化表示由 charT 字符序列构造的正则表达式。在 28.8 的其余部分中，charT 表示给定的 char 类似类型。正则表达式的存储由类 basic_regex 的成员函数根据需要分配和释放。

basic_regex 类型特化的对象负责将 charT 对象序列转换为内部表示。未指定此表示的形式，也未指定操作正则表达式的算法如何访问它。[ 注意：实现通常会将某些函数模板声明为 basic_regex 的友元以实现此功能 — 结束注意 ]

本条款中描述的函数通过抛出 regex_error 类型的异常来报告错误。

```cpp
namespace std {
template< class charT,
          class traits = regex_traits<charT> >
class basic_regex {
public:
// types:
typedef          charT            value_type;
typedef          traits           traits_type;
typedef typename traits::string_type string_type;
typedef          regex_constants::syntax_option_type flag_type;
typedef typename traits::locale_type locale_type;

// 28.8.1, constants:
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

// 28.8.2, construct/copy/destroy:
basic_regex();
explicit basic_regex(const charT* p,
                         flag_type f = regex_constants::ECMAScript);
basic_regex(const charT* p, size_t len, flag_type f = regex_constants::ECMAScript);
basic_regex(const basic_regex&);
basic_regex(basic_regex&&) noexcept;

template< class ST, class SA>
explicit basic_regex(const basic_string<charT, ST, SA>& p,
                     flag_type f = regex_constants::ECMAScript);
template <class ForwardIterator>
basic_regex(ForwardIterator first, ForwardIterator last,
            flag_type f = regex_constants::ECMAScript);
basic_regex(initializer_list<charT>,
            flag_type f = regex_constants::ECMAScript);
~basic_regex();
basic_regex& operator=(const basic_regex&);
basic_regex& operator=(basic_regex&&) noexcept;
basic_regex& operator=(const charT* ptr);
basic_regex& operator=(initializer_list<charT> il);
template <class ST, class SA>
basic_regex& operator=(const basic_string<charT, ST, SA>& p);

// 28.8.3, assign:
basic_regex& assign(const basic_regex& that);
basic_regex& assign(basic_regex&& that) noexcept;
basic_regex& assign(const charT* ptr);
basic_regex& assign(const charT* p, size_t len, flag_type f = regex_constants::ECMAScript);
template <class ST, class SA>
basic_regex& assign(const basic_string<charT, ST, SA>& s,
                    flag_type f = regex_constants::ECMAScript);
template <class InputIterator>
basic_regex& assign(InputIterator first, InputIterator last,
                    flag_type f = regex_constants::ECMAScript);
basic_regex& assign(initializer_list<charT>,
                    flag_type f = regex_constants::ECMAScript);

// 28.8.4, const operations:
unsigned mark_count() const;
flag_type flags() const;

// 28.8.5, locale:
locale_type imbue(locale_type loc);
locale_type getloc() const;

// 28.8.6, swap:
void swap(basic_regex&);
};
}
```

### 28.8.1 basic_regex 常量 [re.regex.const]

```cpp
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
```

静态常量成员作为 regex_constants 命名空间中声明的常量的同义词提供。

### 28.8.2 basic_regex 构造函数 [re.regex.construct]

```cpp
basic_regex();
```

- 1. 效果：构造一个不匹配任何字符序列的 basic_regex 类对象。

```cpp
basic_regex(const charT* p, flag_type f = regex_constants::ECMAScript);
```

- 2. 要求：p 不得为空指针。
- 3. 抛出：如果 p 不是有效的正则表达式，则抛出 regex_error。
- 4. 效果：构造一个 basic_regex 类对象；该对象的内部有限状态机由由 p 指定的首元素且长度为 char_traits<charT>::length(p) 的 charT 数组中包含的正则表达式构造，并根据标志 f 进行解释。
- 5. 后条件：flags() 返回 f。mark_count() 返回表达式中标记子表达式的数量。

```cpp
basic_regex(const charT* p, size_t len, flag_type f);
```

- 6. 要求：p 不得为空指针。
- 7. 抛出：如果 p 不是有效的正则表达式，则抛出 regex_error。
- 8. 效果：构造一个 basic_regex 类对象；该对象的内部有限状态机由字符序列 [p,p+len) 中包含的正则表达式构造，并根据 f 中指定的标志进行解释。
- 9. 后条件：flags() 返回 f。mark_count() 返回表达式中标记子表达式的数量。

```cpp
basic_regex(const basic_regex& e);
```

- 10. 效果：构造对象 e 的副本形式的 basic_regex 类对象。
- 11. 后条件：flags() 和 mark_count() 分别返回 e.flags() 和 e.mark_count()。

```cpp
basic_regex(basic_regex&& e) noexcept;
```

- 12. 效果：从 e 移动构造 basic_regex 类对象。
- 13. 后条件：flags() 和 mark_count() 分别返回构造前 e.flags() 和 e.mark_count() 的值。e 处于具有未指定值的有效状态。

```cpp
template <class ST, class SA>
basic_regex(const basic_string<charT, ST, SA>& s,
            flag_type f = regex_constants::ECMAScript);
```

- 14. 抛出：如果 s 不是有效的正则表达式，则抛出 regex_error。
- 15. 效果：构造一个 basic_regex 类对象；该对象的内部有限状态机由字符串 s 中包含的正则表达式构造，并根据 f 中指定的标志进行解释。
- 16. 后条件：flags() 返回 f。mark_count() 返回表达式中标记子表达式的数量。

```cpp
template <class ForwardIterator>
basic_regex(ForwardIterator first, ForwardIterator last,
            flag_type f = regex_constants::ECMAScript);
```

- 17. 抛出：如果序列 [first,last) 不是有效的正则表达式，则抛出 regex_error。
- 18. 效果：构造一个 basic_regex 类对象；该对象的内部有限状态机由字符序列 [first,last) 中包含的正则表达式构造，并根据 f 中指定的标志进行解释。
- 19. 后条件：flags() 返回 f。mark_count() 返回表达式中标记子表达式的数量。

```cpp
basic_regex(initializer_list<charT> il,
            flag_type f = regex_constants::ECMAScript);
```

- 20. 效果：与 basic_regex(il.begin(), il.end(), f) 相同。

### 28.8.3 basic_regex 赋值 [re.regex.assign]

```cpp
basic_regex& operator=(const basic_regex& e);
```

- 1. 效果：返回 assign(e)。

```cpp
basic_regex& operator=(basic_regex&& e) noexcept;
```

- 2. 效果：返回 assign(std::move(e))。

```cpp
basic_regex& operator=(const charT* ptr);
```

- 3. 要求：ptr 不得为空指针。
- 4. 效果：返回 assign(ptr)。

```cpp
basic_regex& operator=(initializer_list<charT> il);
```

- 5. 效果：返回 assign(il.begin(), il.end())。

```cpp
template <class ST, class SA>
basic_regex& operator=(const basic_string<charT, ST, SA>& p);
```

- 6. 效果：返回 assign(p)。

```cpp
basic_regex& assign(const basic_regex& that);
```

- 7. 效果：将 that 复制到 *this 并返回 *this。

