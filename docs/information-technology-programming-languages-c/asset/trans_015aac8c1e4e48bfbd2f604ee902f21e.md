

## 25.4.1.1 类模板 ctype

```
namespace std {
template <class charT>
class ctype : public locale::facet, public ctype_base {
public:
    using char_type = charT;

    explicit ctype(size_t refs = 0);

    bool is(mask m, charT c) const;
    const charT* is(const charT* low, const charT* high, mask* vec) const;
    const charT* scan_is(mask m, const charT* low, const charT* high) const;
    const charT* scan_not(mask m, const charT* low, const charT* high) const;
    charT toupper(charT c) const;
    const charT* toupper(charT* low, const charT* high) const;
    charT tolower(charT c) const;
    const charT* tolower(charT* low, const charT* high) const;

    charT widen(char c) const;
    const charT* widen(const charT* low, const charT* high, char* to) const;
    char narrow(char c, char dfault) const;
    const charT* narrow(const charT* low, const charT* high, char dfault, char* to) const;

    static locale::id id;

protected:
    ~ctype();
    virtual bool do_is(mask m, charT c) const;
    virtual const charT* do_is(const charT* low, const charT* high, mask* vec) const;
    virtual const charT* do_scan_is(mask m, const charT* low, const charT* high) const;
    virtual const charT* do_scan_not(mask m, const charT* low, const charT* high) const;
    virtual charT do_toupper(charT) const;
    virtual const charT* do_toupper(charT* low, const charT* high) const;
    virtual charT do_tolower(charT) const;
    virtual const charT* do_tolower(charT* low, const charT* high) const;
    virtual charT do_widen(char c) const;
    virtual const charT* do_widen(const char* low, const char* high, charT* dest) const;
    virtual char do_narrow(char c, char dfault) const;
    virtual const charT* do_narrow(const charT* low, const charT* high, char dfault, char* dest) const;
};
};
```

1 类 ctype 封装了 C 库 <cctype> 的功能。istream 成员在输入解析期间对字符分类必须使用 ctype<>。

2 表 69（25.3.1.11）中要求的特化，即 ctype<char> 和 ctype<wchar_t>，实现了与实现的本机字符集相适应的字符分类。

### 25.4.1.1.1 ctype 成员

```
bool is(mask m, charT c) const;
const charT* is(mask m, const charT* low, const charT* high, mask* vec) const;
const charT* scan_is(mask m, const charT* low, const charT* high) const;
```

1 返回：do_is(m, c) 或 do_is(low, high, vec)。

2 返回：do_scan_is(m, low, high)。
const charT* scan_not(mask m, const charT* low, const charT* high) const;

3 返回：do_scan_not(m, low, high)。
charT toupper(charT) const;
const charT* toupper(charT* low, const charT* high) const;

4 返回：do_toupper(c) 或 do_toupper(low, high)。
charT tolower(charT c) const;
const charT* tolower(charT* low, const charT* high) const;

5 返回：do_tolower(c) 或 do_tolower(low, high)。
charT widen(char c) const;
const charT* widen(const charT* low, const charT* high, char* to) const;

6 返回：do_widen(c) 或 do_widen(low, high, to)。
charT narrow(charT c, char dfault) const;
const charT* narrow(const charT* low, const charT* high, char dfault, char* to) const;

7 返回：do_narrow(c, dfault) 或 do_narrow(low, high, dfault, to)。

### 25.4.1.1.2 ctype 虚函数 [locale.ctype.virtuals]

```
bool do_is(mask m, charT c) const;
const charT* do_is(const charT* low, const charT* high, mask* vec) const;
```

1 效果：对字符或字符序列进行分类。对于每个参数字符，识别类型为 ctype_base::mask 的值 M。第二种形式为范围 [low, high) 中的每个 *p 识别类型为 ctype_base::mask 的值 M，并将其放入 vec[p - low]。

2 返回：第一种形式返回表达式 (M & m) != 0 的结果；即，如果字符具有指定特征，则为 true。第二种形式返回 high。

```
const charT* do_scan_is(mask m, const charT* low, const charT* high) const;
```

3 效果：在缓冲区中查找符合分类 m 的字符。

4 返回：范围 [low, high) 中使 is(m, *p) 返回 true 的最小指针 p；否则，返回 high。

```
const charT* do_scan_not(mask m, const charT* low, const charT* high) const;
```

5 效果：在缓冲区中查找不符合分类 m 的字符。

6 返回：范围 [low, high) 中（如果存在）使 is(m, *p) 返回 false 的最小指针 p；否则，返回 high。

```
charT do_toupper(charT c) const;
const charT* do_toupper(charT* low, const charT* high) const;
```

7 效果：将字符或字符转换为大写。第二种形式将范围 [low, high) 中每个存在相应大写字符的 *p 替换为该字符。

8 返回：如果已知存在相应的大写字符，第一种形式返回该字符，否则返回其参数。第二种形式返回 high。

```
charT do_tolower(charT c) const;
const charT* do_tolower(charT* low, const charT* high) const;
```

效果：将字符或字符转换为小写。第二种形式将范围 [low, high) 中每个存在相应小写字符的 *p 替换为该字符。
返回：如果已知存在相应的小写字符，第一种形式返回该字符，否则返回其参数。第二种形式返回 high。

```
charT do_widen(char c) const;
const charT* do_widen(const char* low, const char* high, charT* dest) const;
```

效果：将 char 值或 char 值序列应用最简单合理的转换，得到相应的 charT 值或值。233 要求唯一转换的字符仅限于基本源字符集（5.3）中的字符。
对于任何带有 ctype<char> 方面 ctc 和有效 ctype_base::mask 值 M 的具名 ctype 类别，(ctc.is(M, c) || !is(M, do_widen(c)) ) 为真。234
第二种形式转换范围 [low, high) 中的每个字符 *p，并将结果放入 dest[p - low]。

返回：第一种形式返回转换后的值。第二种形式返回 high。
char do_narrow(charT c, char dfault) const;
const charT* do_narrow(const charT* low, const charT* high, char dfault, char* dest) const;

效果：将 charT 值或 charT 值序列应用最简单合理的转换，得到相应的 char 值或值。
对于基本字符集（5.3）中的任何字符 c，该转换满足
do_widen(do_narrow(c, 0)) == c
然而，对于任何带有 ctype<char> 方面 ctc 和 ctype_base::mask 值 M 的具名 ctype 类别，
(is(M, c) || !ctc.is(M, do_narrow(c, dfault)) )
为真（除非 do_narrow 返回 dfault）。此外，对于任何数字字符 c，表达式 (do_narrow(c, dfault) - '0') 求得该字符的数字值。第二种形式转换范围 [low, high) 中的每个字符 *p，并将结果（或 dfault，如果没有可用的简单转换）放入 dest[p - low]。

返回：第一种形式返回转换后的值；如果没有可用的映射，则返回 dfault。第二种形式返回 high。

### 25.4.1.1.2 类模板 ctype_byname

```
namespace std {
template <class charT>
class ctype_byname : public ctype<charT> {
public:
using mask = typename ctype<charT>::mask;
explicit ctype_byname(const char*, size_t refs = 0);
explicit ctype_byname(const string&, size_t refs = 0);
protected:
~ctype_byname();
};
}
```

233) do_widen 的 char 参数旨在接受源自字符字面量的值，以转换为区域设置的编码。
234) 换句话说，转换后的字符不是 c 不是其成员的任何字符分类的成员。

## 25.4.1.3 ctype 特化

```
namespace std {
template <>
class ctype<char> : public locale::facet, public ctype_base {
public:
    using char_type = char;

    explicit ctype(const mask* tab = nullptr, bool del = false, size_t refs = 0);

    bool is(mask m, char c) const;
    const char* is(const char* low, const char* high, mask* vec) const;
    const char* scan_is(mask m, const char* low, const char* high) const;
    const char* scan_not(mask m, const char* low, const char* high) const;

    char toupper(char c) const;
    const char* toupper(char* low, const char* high) const;
    char tolower(char c) const;
    const char* tolower(char* low, const char* high) const;

    char widen(char c) const;
    const char* widen(const char* low, const char* high, char* to) const;
    char narrow(char c, char dfault) const;
    const char* narrow(const char* low, const char* high, char* to, char dfault) const;

    static locale::id id;
    static size_t table_size = implementation-defined;

    const mask* table() const noexcept;
    static const mask* classic_table() noexcept;

protected:
    ~ctype();
    virtual char do_toupper(char c) const;
    virtual const char* do_toupper(char* low, const char* high) const;
    virtual char do_tolower(char c) const;
    virtual const char* do_tolower(char* low, const char* high) const;

    virtual char do_widen(char c) const;
    virtual const char* do_widen(const char* low, const char* high, char* to) const;
    virtual char do_narrow(char c, char dfault) const;
    virtual const char* do_narrow(const charT* low, const charT* high, char dfault, char* dest) const;
};
}
```

1 提供 ctype<char> 特化，以便 char 类型的成员函数可以内联实现。235 成员 table_size 的实现定义值至少为 256。

### 25.4.1.3.1 ctype<char> 析构函数

```
~ctype();
```

1 效果：如果构造函数的第一个参数非零，且第二个参数为真，则执行 delete [] table()。

235) 仅提供 char（非 unsigned char）形式。该特化在标准中指定，而非作为实现细节，因为它影响 ctype<char> 的派生接口。

