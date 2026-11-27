

template <class ForwardIterator>
basic_regex(ForwardIterator first, ForwardIterator last,
flag_type f = regex_constants::ECMAScript);
```

- 17 抛出：如果序列 [first, last) 不是有效的正则表达式，则抛出 regex_error。
- 18 效果：构造 basic_regex 类的一个对象；该对象的内部有限状态机由字符序列 [first, last) 中包含的正则表达式构造，并根据 f 中指定的标志进行解释。
- 19 后置条件：flags() 返回 f。mark_count() 返回表达式中标记子表达式的数量。

```
basic_regex(initializer_list<charT> il, flag_type f = regex_constants::ECMAScript);
```

- 20 效果：与 basic_regex(il.begin(), il.end(), f) 相同。

## 28.8.3 basic_regex 赋值

```
basic_regex& operator=(const basic_regex& e);
```

- 1 效果：将 e 复制到 *this 并返回 *this。
- 2 后置条件：flags() 和 mark_count() 分别返回 e.flags() 和 e.mark_count()。

```
basic_regex& operator=(basic_regex&& e) noexcept;
```

- 3 效果：从 e 移动赋值到 *this 并返回 *this。
- 4 后置条件：flags() 和 mark_count() 分别返回赋值前 e.flags() 和 e.mark_count() 的值；e 处于具有未指定值的有效状态。

```
basic_regex& operator=(const charT* ptr);
```

- 5 要求：ptr 不得为空指针。
- 6 效果：返回 assign(ptr)。

```
basic_regex& operator=(initializer_list<charT> il);
```

- 7 效果：返回 assign(il.begin(), il.end())。

```
template <class ST, class SA>
basic_regex& operator=(const basic_string<charT, ST, SA>& p);
```

- 8 效果：返回 assign(p)。

```
basic_regex& assign(const basic_regex& that);
```

- 9 效果：等效于 *this = that。
- 10 返回：*this。

```
basic_regex& assign(basic_regex&& that) noexcept;
```

- 11 效果：等效于 *this = std::move(that)。
- 12 返回：*this。

```
basic_regex& assign(const charT* ptr, flag_type f = regex_constants::ECMAScript);
```

- 13 返回：assign(string_type(ptr), f)。

```
basic_regex& assign(const charT* ptr, size_t len, flag_type f = regex_constants::ECMAScript);
```

- 14 返回：assign(string_type(ptr, len), f)。

```
template <class string_traits, class A>
basic_regex& assign(const charT* ptr, size_type count,
flag_type f = regex_constants::ECMAScript);
```

- 15 抛出：如果 s 不是有效的正则表达式，则抛出 regex_error。
- 16 返回：*this。
- 17 效果：赋值字符串 s 中包含的正则表达式，并根据 f 中指定的标志进行解释。如果抛出异常，*this 保持不变。
- 18 后置条件：如果未抛出异常，flags() 返回 f，mark_count() 返回表达式中标记子表达式的数量。

```
template <class InputIterator>
basic_regex& assign(InputIterator first, InputIterator last,
flag_type f = regex_constants::ECMAScript);
```

- 19 要求：类型 InputIterator 必须满足输入迭代器（24.2.3）的要求。
- 20 返回：assign(string_type(first, last), f)。

```
basic_regex& assign(initializer_list<charT> il,
flag_type f = regex_constants::ECMAScript);
```

- 21 效果：与 assign(il.begin(), il.end(), f) 相同。
- 22 返回：*this。

## 28.8.4 basic_regex 常量操作 [re.regex.operations]

```
unsigned mark_count() const;
```

- 1 效果：返回正则表达式中标记子表达式的数量。

```
flag_type flags() const;
```

- 2 效果：返回传递给对象构造函数或上一次 assign 调用的正则表达式语法标志的副本。

## 28.8.5 basic_regex 区域设置 [re.regex.locale]

```
locale_type imbue(locale_type loc);
```

- 1 效果：返回 traits_inst.imbue(loc) 的结果，其中 traits_inst 是存储在对象中的模板类型参数 traits 的一个（默认初始化）实例。调用 imbue 后，basic_regex 对象不匹配任何字符序列。

```
locale_type getloc() const;
```

- 2 效果：返回 traits_inst.getloc() 的结果，其中 traits_inst 是存储在对象中的模板参数 traits 的一个（默认初始化）实例。

## 28.8.6 basic_regex 交换 [re.regex.swap]

```
void swap(basic_regex& e);
```

- 1 效果：交换两个正则表达式的内容。
- 2 后置条件：*this 包含原先在 e 中的正则表达式，e 包含原先在 *this 中的正则表达式。
- 3 复杂度：常数时间。

## 28.8.7 basic_regex 非成员函数

### 28.8.7.1 basic_regex 非成员 swap

```
template <class charT, class traits>
void swap(basic_regex<charT, traits>& lhs, basic_regex<charT, traits>& rhs);
```

- 1. 效果：调用 lhs.swap(rhs)。

## 28.9 类模板 sub_match

类模板 sub_match 表示由特定标记子表达式匹配的字符序列。

```
namespace std {
template <class BidirectionalIterator>
class sub_match : public pair<BidirectionalIterator, BidirectionalIterator> {
public:
    using value_type = typename iterator_traits<BidirectionalIterator>::value_type;
    using difference_type = typename iterator_traits<BidirectionalIterator>::difference_type;
    using iterator = BidirectionalIterator;
    using string_type = basic_string<value_type>;

    bool matched;

    constexpr sub_match();

    difference_type length() const;
    operator string_type() const;
    string_type str() const;

    int compare(const sub_match& s) const;
    int compare(const string_type& s) const;
    int compare(const value_type* s) const;
};
```

### 28.9.1 sub_match 成员

```
constexpr sub_match();
```

- 1. 效果：对 pair 基类子对象和成员 matched 进行值初始化。

```
difference_type length() const;
```

- 2. 返回：matched ? distance(first, second) : 0。

```
operator string_type() const;
```

- 3. 返回：matched ? string_type(first, second) : string_type()。

```
string_type str() const;
```

- 4. 返回：matched ? string_type(first, second) : string_type()。

```
int compare(const sub_match& s) const;
```

- 5. 返回：str().compare(s.str())。

```
int compare(const string_type& s) const;
```

- 6 返回：str().compare(s)。

```
int compare(const value_type* s) const;
```

- 7 返回：str().compare(s)。

## 28.9.2 sub_match 非成员运算符 [re.submatch.op]

```
template <class BiIter>
bool operator==(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 1 返回：lhs.compare(rhs) == 0。

```
template <class BiIter>
bool operator!=(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 2 返回：lhs.compare(rhs) != 0。

```
template <class BiIter>
bool operator<(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 3 返回：lhs.compare(rhs) < 0。

```
template <class BiIter>
bool operator<=(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 4 返回：lhs.compare(rhs) <= 0。

```
template <class BiIter>
bool operator>(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 5 返回：lhs.compare(rhs) > 0。

```
template <class BiIter>
bool operator>=(const sub_match<BiIter>& lhs, const sub_match<BiIter>& rhs);
```

- 6 返回：lhs.compare(rhs) >= 0。

```
template <class BiIter, class ST, class SA>
bool operator==(const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& lhs,
const sub_match<BiIter>& rhs);
```

- 7 返回：
rhs.compare(typename sub_match<BiIter>::string_type(lhs.data(), lhs.size())) == 0

```
template <class BiIter, class ST, class SA>
bool operator!=(const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& lhs,
const sub_match<BiIter>& rhs);
```

- 8 返回：
!(lhs == rhs)。

```
template <class BiIter, class ST, class SA>
bool operator<(const basic_string<typename iterator_traits<BiIter>::value_type, ST, SA>& lhs,
const sub_match<BiIter>& rhs);
```

- 9 返回：
rhs.compare(typename sub_match<BiIter>::string_type(lhs.data(), lhs.size())) > 0

```
template <class BiIter, class ST, class SA>

