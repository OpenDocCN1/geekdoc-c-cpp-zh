

## 25.4.1.3.2 ctype<char> 成员

- 1. 在以下成员描述中，对于无符号 char 值 v，其中 v >= table_size，假设 table()[v] 具有特定于实现的值（对于每个这样的值 v 可能不同），而不执行数组查找。

```
explicit ctype(const mask* tbl = nullptr, bool del = false, size_t refs = 0);
```

- 2. 要求：tbl 为 0 或至少包含 table_size 个元素的数组。

- 3. 效果：将其 refs 参数传递给其基类构造函数。

```
bool is(mask m, char c) const;
const char* is(const char* low, const char* high, mask* vec) const;
```

- 4. 效果：第二种形式，对于范围 [low, high) 中的所有 *p，将 table()[ (unsigned char)*p] 的值赋给 vec[p - low]。

- 5. 返回：第一种形式返回 table()[ (unsigned char)c ] & m；第二种形式返回 high。

```
const char* scan_is(mask m, const char* low, const char* high) const;
```

- 6. 返回：范围 [low, high) 中最小的 p，使得 table()[ (unsigned char) *p ] & m 为 true。

- 7. 返回：范围 [low, high) 中最小的 p，使得 table()[ (unsigned char) *p ] & m 为 false。

```
const char* scan_not(mask m, const char* low, const char* high) const;
```

- 8. 返回：分别返回 do_toupper(c) 或 do_toupper(low, high)。

```
char toupper(char c) const;
const char* toupper(char* low, const char* high) const;
```

- 9. 返回：分别返回 do_tolower(c) 或 do_tolower(low, high)。

```
char tolower(char c) const;
const char* tolower(char* low, const char* high) const;
```

- 10. 返回：分别返回 do_widen(c) 或 do_widen(low, high, to)。

```
char widen(char c) const;
const char* widen(const char* low, const char* high, char* to) const;
```

- 11. 返回：分别返回 do_narrow(c, dfault) 或 do_narrow(low, high, dfault, to)。

```
char narrow(char c, char dfault) const;
const char* narrow(const char* low, const char* high, char dfault, char* to) const;
```

- 12. 返回：第一个构造函数参数，如果它非零，否则返回 classic_table()。

```
const mask* table() const noexcept;
```

## 25.4.1.3.3 ctype<char> 静态成员

- 1. 返回：指向大小为 table_size 的数组的首元素的指针，该数组表示 "C" 区域设置中字符的分类。

## 25.4.1.3.4 ctype<char> 虚函数

```
char do_toupper(char) const;
const char* do_toupper(char* low, const char* high) const;
char do_tolower(char) const;
const char* do_tolower(char* low, const char* high) const;

virtual char do_widen(char c) const;
virtual const char* do_widen(const char* low, const char* high, char* to) const;
virtual char do_narrow(char c, char dfault) const;
virtual const char* do_narrow(const char* low, const char* high,
char dfault, char* to) const;
```

- 1. 这些函数的描述与 ctype 类模板（25.4.1.1）中同名成员的描述相同。

## 25.4.1.4.1 类模板 codecvt

```
namespace std {
class codecvt_base {
public:
enum result { ok, partial, error, noconv };
};

template <class internT, class externT, class stateT>
class codecvt : public locale::facet, public codecvt_base {
public:
using intern_type = internT;
using extern_type = externT;
using state_type = stateT;

explicit codecvt(size_t refs = 0);

result out(
stateT& state,
const internT* from, const internT* from_end, const internT*& from_next,
externT* to, externT* to_end, externT*& to_next) const;

result unshift(
stateT& state,
externT* to, externT* to_end, externT*& to_next) const;

result in(
stateT& state,
const externT* from, const externT* from_end, const externT*& from_next,
internT* to, internT* to_end, internT*& to_next) const;

int encoding() const noexcept;
bool always_noconv() const noexcept;
int length(stateT&, const externT* from, const externT* end, size_t max) const;
int max_length() const noexcept;

static locale::id id;

protected:
~codecvt();
virtual result do_out(
stateT& state,
const internT* from, const internT* from_end, const internT*& from_next,
externT* to, externT* to_end, externT*& to_next) const;
virtual result do_in(
stateT& state,
const externT* from, const externT* from_end, const externT*& from_next,
internT* to, internT* to_end, internT*& to_next) const;
virtual result do_unshift(
stateT& state,
externT* to, externT* to_end, externT*& to_next) const;
virtual int do_encoding() const noexcept;
virtual bool do_always_noconv() const noexcept;
virtual int do_length(stateT&, const externT* from, const externT* end, size_t max) const;
virtual int do_max_length() const noexcept;
};
```

- 1. 类 codecvt<internT, externT, stateT> 用于在一种字符编码与另一种字符编码之间进行转换，例如从宽字符转换为多字节字符，或在宽字符编码（如 Unicode 和 EBC）之间转换。

- 2. stateT 参数选择正在映射的字符编码对。

- 3. 表 69（25.3.1.1.1）中要求的特化版本转换实现定义的本机字符集。codecvt<char, char, mbstate_t> 实现退化转换；它根本不进行转换。特化版本 codecvt<char16_t, char, mbstate_t> 在 UTF-16 和 UTF-8 编码形式之间转换，特化版本 codecvt<char32_t, char, mbstate_t> 在 UTF-32 和 UTF-8 编码形式之间转换。codecvt<wchar_t, char, mbstate_t> 在窄字符和宽字符的本机字符集之间转换。基于 mbstate_t 的特化版本在库实现者已知的编码之间执行转换。可以通过对用户定义的 stateT 类型进行特化来转换其他编码。stateT 类型的对象可以包含任何有助于与专用 do_in 或 do_out 成员通信的状态。

## 25.4.1.4.1 codecvt 成员 [locale.codecvt.members]

```
result out(
stateT& state,
const internT* from, const internT* from_end, const internT*& from_next,
externT* to, externT* to_end, externT*& to_next) const;
```

- 1. 返回：do_out(state, from, from_end, from_next, to, to_end, to_next)。

```
result unshift(stateT& state, externT* to, externT* to_end, externT* to_next) const;
```

- 2. 返回：do_unshift(state, to, to_end, to_next)。

```
result in(
stateT& state,
const externT* from, const externT* from_end, const externT*& from_next,
internT* to, internT* to_end, internT*& to_next) const;
```

- 3. 返回：do_in(state, from, from_end, from_next, to, to_end, to_next)。

```
int encoding() const noexcept;
```

- 4. 返回：do_encoding()。

```
bool always_noconv() const noexcept;
```

- 5. 返回：do_always_noconv()。

```
int length(stateT& state, const externT* from, const externT* from_end, size_t max) const;
```

- 6. 返回：do_length(state, from, from_end, max)。

```
int max_length() const noexcept;
```

- 7. 返回：do_max_length()。

## 25.4.1.4.2 codecvt 虚函数

```
result do_out(
 stateT& state,
 const internT* from, const internT* from_end, const internT*& from_next,
 externT* to, externT* to_end, externT*& to_next) const;
```

```
result do_in(
 stateT& state,
 const externT* from, const externT* from_end, const externT*& from_next,
 internT* to, internT* to_end, internT*& to_next) const;
```

- 1. 要求：(from <= from_end && <= to_end) 定义明确且为真：state 已初始化，如果位于序列开头，否则等于转换序列中前面字符的结果。

- 2. 效果：转换源范围 [from, from_end) 中的字符，将结果放置在从目标 to 开始的顺序位置中。转换的源元素不超过 (from_end – from) 个，存储的目标元素不超过 (to_end – to) 个。如果遇到无法转换的字符，则停止。它始终使 from_next 和 to_next 指针指向最后成功转换的元素之后的一个位置。如果返回 noconv，则 internT 和 externT 是相同类型，且转换后的序列与输入序列 [from, from_next) 相同。to_next 设置为等于 to，state 的值保持不变，且 [to, to_end) 中的值没有任何更改。

- 3. 由 basic_filebuf（30.9）使用的 codecvt facet 应具有以下属性：如果 do_out(state, from, from_end, from_next, to, to_end, to_next) 将返回 ok（其中 from != from_end），则 do_out(state, from, from + 1, from_next, to, to_end, to_next) 也应返回 ok；并且如果 do_in(state, from, from_end, from_next, to, to_end, to_next) 将返回 ok（其中 to != to_end），则 do_in(state, from, from_end, from_next, to, to + 1, to_next) 也应返回 ok。[注：由于对 state 的操作，它可以返回 ok 或 partial 并设置 from_next == from 和 to_next == to。——注结束]

- 4. 备注：其对 state 的操作未指定。[注：此参数可用于，例如，维护移位状态、指定转换选项（如仅计数）或识别查找偏移量的缓存。——注结束]

- 5. 返回：一个枚举值，如表 71 所总结。

236) 非正式地说，这意味着 basic_filebuf 假设从内部字符到外部字符的映射是 1 对 N：由 basic_filebuf 使用的 codecvt facet 必须能够一次转换一个内部字符。

