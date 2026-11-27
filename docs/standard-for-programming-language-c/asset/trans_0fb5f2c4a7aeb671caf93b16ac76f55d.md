

```
assert(any_cast<int>(x) == 10);

x = "Meow";
assert(strcmp(any_cast<const char*>(x), "Meow") == 0); // x holds const char*
any_cast<const char&>(x) = "Harry";
assert(strcmp(any_cast<const char*>(x), "Harry") == 0);

x = string("Meow"); // x holds string
string s, s2("Jane");
s = move(any_cast<string&>(x)); // move from any
assert(s == "Meow");
any_cast<string&>(x) = move(s2); // move to any
assert(any_cast<const string&>(x) == "Jane");

string cat("Meow");
const any y(cat); // const y holds string
assert(any_cast<const string&>(y) == cat);

any_cast<string&>(y); // error; cannot
// any_cast away const
—end example]
```

```
template<class T>
const T* any_cast(const any* operand) noexcept;
template<class T>
T* any_cast(any* operand) noexcept;
```

8 返回：如果 operand != nullptr && operand->type() == typeid(T)，则返回指向 operand 包含的对象的指针；否则，返回 nullptr。

```
[Example:
bool is_string(const any& operand) {
    return any_cast<string>(&operand) != nullptr;
}
—end example]
```

## 20.9 Bitsets

### 20.9.1 头文件 <bitset> 概要

```
#include <string>
#include <iosfwd> // for istream (27.7.1), ostream (27.7.2), see 27.3.1

namespace std {
template <size_t N> class bitset;

// 20.9.4, bitset operators
template<size_t N>
bitset<N> operator&(const bitset<N>&lhs, const bitset<N>&rhs) noexcept;
template<size_t N>
bitset<N> operator|(const bitset<N>&lhs, const bitset<N>&rhs) noexcept;
template<size_t N>
bitset<N> operator^(const bitset<N>&lhs, const bitset<N>&rhs) noexcept;
template<class charT, class traits, size_t N>
basic_istream<charT, traits>&
operator>>(basic_istream<charT, traits>& is, bitset<N>& x);
template <class charT, class traits, size_t N>
    basic_ostream<charT, traits>&
    operator<<(basic_ostream<charT, traits>& os, const bitset<N>& x);
}
```

1 头文件 <bitset> 定义了一个类模板及多个相关函数，用于表示和操作固定大小的位序列。

### 20.9.2 类模板 bitset [template.bitset]

```
namespace std {
template<size_t N> class bitset {
    public:
    // bit reference:
    class reference {
        friend class bitset;
        reference() noexcept;
    public:
        ~reference() noexcept;
        reference& operator=(bool x) noexcept;       // for b[j] = x;
        reference& operator=(const reference&) noexcept; // for b[i] = b[j];
        bool operator~() const noexcept;             // flips the bit
        operator bool() const noexcept;              // for x = b[i];
        reference& flip() noexcept;                  // for b[i].flip();
    };

    // 20.9.2.1 constructors
    constexpr bitset() noexcept;
    constexpr bitset(unsigned long long val) noexcept;
    template<class charT, class traits, class Allocator>
      explicit bitset(
        const basic_string<charT, traits, Allocator>& str,
        typename basic_string<charT, traits, Allocator>::size_type pos = 0,
        typename basic_string<charT, traits, Allocator>::size_type n =
          basic_string<charT, traits, Allocator>::npos,
        charT zero = charT('0'), charT one = charT('1'));
    template<class charT>
      explicit bitset(
        const charT* str,
        typename basic_string<charT>::size_type n = basic_string<charT>::npos,
        charT zero = charT('0'),
        charT one = charT('1'));

    // 20.9.2.2 bitset operations
    bitset<N>& operator=(const bitset<N>& rhs) noexcept;
    bitset<N>& operator=(const bitset<N>&& rhs) noexcept;
    bitset<N>& operator=(const bitset<N>&& rhs) noexcept;
    bitset<N>& operator&=(const bitset<N>& rhs) noexcept;
    bitset<N>& operator&=(size_t pos) noexcept;
    bitset<N>& operator&=(bool val) noexcept;
    bitset<N>& set() noexcept;
    bitset<N>& set(size_t pos, bool val = true);
    bitset<N>& reset() noexcept;
    bitset<N>& reset(size_t pos);
    bitset<N>& operator~() const noexcept;
    bitset<N>& flip() noexcept;
    bitset<N>& flip(size_t pos);

    // element access:
    constexpr bool operator[](size_t pos) const; // for b[1];
    reference operator[](size_t pos); // for b[1];

    unsigned long to_ulong() const;
    unsigned long long to_ullong() const;
    template <class charT = char,
              class traits = char_traits<charT>,
              class Allocator = allocator<charT>>
    basic_string<charT, traits, Allocator>
    to_string(charT zero = charT('0'), charT one = charT('1')) const;

    size_t count() const noexcept;
    constexpr size_t size() const noexcept;
    bool operator==(const bitset<N>& rhs) const noexcept;
    bool operator!=(const bitset<N>& rhs) const noexcept;
    bool test(size_t pos) const;
    bool all() const noexcept;
    bool any() const noexcept;
    bool none() const noexcept;
    bitset<N>& operator<<(size_t pos) const noexcept;
    bitset<N>& operator>>(size_t pos) const noexcept;
};
```

```
// 20.9.3, hash support
template <class T> struct hash;
template <size_t N> struct hash<bitset<N>>;
};
```

- 1 类模板 bitset<> 描述了一个可以存储由固定数量位 N 组成的序列的对象。

- 2 每个位表示值零（重置）或值一（设置）。切换位是指将值零改为一，或将值一改为零。每个位都有一个非负位置 pos。在类 bitset<> 的对象与某种整型值之间进行转换时，位位置 pos 对应于位值 1 << pos。两个或多个位对应的整型值是它们位值之和。

- 3 本小节中描述的函数可以报告三种错误，每种错误都与一个不同的异常相关联：
  - (3.1) — 无效参数错误与 invalid_argument (19.2.4) 类型的异常相关联；
  - (3.2) — 超出范围错误与 out_of_range (19.2.6) 类型的异常相关联；
  - (3.3) — 溢出错误与 overflow_error (19.2.9) 类型的异常相关联。

### 20.9.2.1 bitset 构造函数 [bitset.cons]

- 1 效果：构造一个类 bitset<> 的对象，将所有位初始化为零。

- 2 效果：构造一个类 bitset<N> 的对象，将前 M 个位位置初始化为 val 中的相应位值。M 是 N 与 unsigned long long 的值表示（3.9）中的位数中较小的一个。如果 M < N，则其余位位置初始化为零。

```
template <class charT, class traits, class Allocator>
explicit
bitset(const basic_string<charT, traits, Allocator>& str,
typename basic_string<charT, traits, Allocator>::size_type pos = 0,
typename basic_string<charT, traits, Allocator>::size_type n =
basic_string<charT, traits, Allocator>::npos,
char zero = charT('0'), char one = charT('1'));
```

- 3 抛出：如果 pos > str.size()，则抛出 out_of_range；如果发现无效字符，则抛出 invalid_argument（见下文）。

- 4 效果：确定初始化字符串的有效长度 rlen 为 n 与 str.size() - pos 中较小的一个。
  然后，如果 str 中从位置 pos 开始的 rlen 个字符中有任何字符不是零或一，则该函数抛出 invalid_argument。该函数使用 traits::eq() 比较字符值。
  否则，该函数构造一个类 bitset<N> 的对象，将前 M 个位位置初始化为由字符串 str 中相应字符确定的值。M 是 N 与 rlen 中较小的一个。

- 5 如果构造对象中对应的字符（从位置 pos 开始的 str 中）为零，则该元素的值为零。否则，该元素的值为一。字符位置 pos + M - 1 对应于位位置零。随后递减的字符位置对应于递增的位位置。

- 6 如果 M < N，则其余位位置初始化为零。

```
template <class charT>
explicit bitset(
const charT* str,
typename basic_string<charT>::size_type n = basic_string<charT>::npos,
charT zero = charT('0'), charT one = charT('1'));
```

- 7 效果：构造一个类 bitset<N> 的对象，仿佛通过以下方式：
  bitset<
  n == basic_string<charT>::npos
  ? basic_string<charT>(str)
  : basic_string<charT>(str, n),
  0, n, zero, one)

### 20.9.2.2 bitset 成员

```
bitset<N>& operator&=(const bitset<N>& rhs) noexcept;
```

- 1 效果：清除 *this 中 rhs 对应位为零的每个位，其他位保持不变。

- 2 返回：*this。

```
bitset<N>& operator|=(const bitset<N>& rhs) noexcept;
```

- 3 效果：设置 *this 中 rhs 对应位为一的每个位，其他位保持不变。

- 4 返回：*this。

```
bitset<N>& operator^=(const bitset<N>& rhs) noexcept;
```

- 5 效果：切换 *this 中 rhs 对应位为一的每个位，其他位保持不变。

- 6 返回：*this。

