

## 39.4.5 字符分类

```cpp
istream& operator>>(istream& is, Date& d)
{
    if (istream::sentry guard(is)) {
        ios_base::iostate err = goodbit;
        struct tm t;
        use_facet<time_get<char>>(is.getloc()).get_date(is,0,is,err,&t); // read into t
        if (!err) {
            Month m = static_cast<Month>(t.tm_mon+1);
            d = Date(t.tm_day,m,t.tm_year+1900);
        }
        is.setstate(err);
    }
    return is;
}
```

**+1900** 是必需的，因为年份 **1900** 是 **tm** 的零年（§43.6）。提供了 **time_get** 的 **byname** 版本（§39.4、§39.4.1）：

```cpp
template<class C, class In = istreambuf_iterator<C>>
class time_get_byname : public time_get<C, In> {
// ...
};
```

从输入中读取字符时，通常需要对它们进行分类，才能理解所读取的内容。例如，要读取一个数字，输入例程需要知道哪些字母是数字。类似地，§10.2.2 展示了标准字符分类函数在解析输入中的一种用法。

当然，字符的分类取决于所使用的字母表。因此，提供了一个 facet **ctype** 来表示 **locale** 中的字符分类。

字符类别由一个名为 **mask** 的枚举来描述：

```cpp
class ctype_base {
public:
    enum mask {
        // the actual values are implementation-defined
        space = 1,           // whitespace (in "C" locale: ' ', '\n', '\t', ...)
        print = 1<<1,       // printing characters
        cntrl = 1<<2,       // control characters
        upper = 1<<3,       // uppercase characters
        lower = 1<<4,       // lowercase characters
        alpha = 1<<5,       // alphabetic characters
        digit = 1<<6,       // decimal digits
        punct = 1<<7,       // punctuation characters
        xdigit = 1<<8,      // hexadecimal digits
        blank = 1<<9,       // space and horizontal tab
        alnum = alpha|digit, // alphanumeric characters
        graph = alnum|punct
    };
};
```

```cpp
template<class C>
class ctype : public locale::facet, public ctype_base {
public:
    using char_type = C;
    // ...
};
```

这个 `mask` 不依赖于特定的字符类型。因此，该枚举被放在一个（非模板的）基类中。

显然，`mask` 反映了传统的 C 和 C++ 分类（§36.2.1）。然而，对于不同的字符集，不同的字符值会落入不同的类别。例如，对于 ASCII 字符集，整数值 `125` 表示字符 `]`，它是一个标点符号字符（`punct`）。然而，在丹麦国家字符集中，`125` 表示元音 `ä`，在丹麦语 `locale` 中它必须被归类为 `alpha`。

这种分类被称为“掩码（mask）”，因为对于小字符集，字符分类的传统高效实现是一个表，其中每个条目保存表示分类的位。例如：

```cpp
table['P'] = upper|alpha
table['a'] = lower|alpha
table['1'] = digit
table[' '] = space|blank
```

在这种实现下，如果字符 `c` 是 `m`，则 `table[c]&m` 非零，否则为 `0`。

`ctype` facet 的定义如下：

```cpp
ctype<> facet (§10.22.4.1.1)
bool is(mask m, C c) const;
const C* is(const C* b, const C* e, mask* v) const;
const C* scan_is(mask m, const C* b, const C* e) const;
const C* scan_not(mask m, const C* b, const C* e) const;
C toupper(C c) const;
const C* toupper(C* b, const C* e) const;
C tolower(C c) const;
const C* tolower(C* b, const C* e) const;
C widen(char c) const;
const C* widen(const char* b, const char* e, C* b2) const;
char narrow(C c, char def) const;
const C* narrow(const C* b, const C* e, char def, char* b2) const;
```

调用 `is(m, c)` 测试字符 `c` 是否属于分类 m。例如：

```cpp
int count_spaces(const string& s, const locale& loc)
{
    const ctype<char>& ct = use_facet<ctype<char>>(loc);
    int i = 0;
    for (auto p = s.begin(); p != s.end(); ++p)
        if (ct.is(ctype_base::space, *p)) // whitespace as defined by ct
            ++i;
    return i;
}
```

注意，也可以使用 `is(m,c)` 来检查一个字符是否属于若干分类之一。例如：

```cpp
ct.is(ctype_base::space | ctype_base::punct, c);
// is c whitespace or punctuation in ct?
```

调用 `is(b, e, v)` 确定 [b, e) 中每个字符的分类，并将其放在数组 v 中相应的位置。

调用 `scan_is(m, b, e)` 返回指向 [b, e) 中第一个属于 m 的字符的指针。如果没有字符被归类为 m，则返回 e。与标准 facet 一贯的做法一样，公有成员函数通过调用其 do_ 虚函数来实现。一个简单的实现可能是：

```cpp
template<class C>
const C* ctype<C>::do_scan_is(mask m, const C* b, const C* e) const
{
    while (b != e && !is(m, *b))
        ++b;
    return b;
}
```

调用 `scan_not(m, b, e)` 返回指向 [b, e) 中第一个不属于 m 的字符的指针。如果所有字符都被归类为 m，则返回 e。

调用 `toupper(c)` 返回 c 的大写形式（如果所使用的字符集中存在这样的形式），否则返回 c 本身。

调用 `toupper(b, e)` 将范围 [b, e) 中的每个字符转换为大写，并返回 e。一个简单的实现可能是：

```cpp
template<class C>
const C* ctype<C>::to_upper(C* b, const C* e)
{
    for (; b != e; ++b)
        *b = toupper(*b);
    return e;
}
```

`tolower(c)` 函数与 `toupper(c)` 类似，只是它们转换为小写。

调用 `widen(c)` 将字符 c 转换为对应的 C 值。如果 C 的字符集提供了多个与 c 对应的字符，标准规定应使用“最简单合理的转换”。例如：

```cpp
wcout << use_facet<ctype<wchar_t>>(wcout.getloc()).widen('e');
```

将输出 wcout 的 locale 中字符 e 的一个合理等价物。

```cpp
char EBCDIC_e = use_facet<ctype<char>>(ebcdic).widen('e');
```

调用 `widen(b, e, v)` 取范围 [b, e) 中的每个字符，并将加宽后的版本放在数组 v 中相应的位置。

调用 `narrow(c, def)` 产生一个与 C 类型中的字符 c 相对应的 char 值。同样，应使用“最简单合理的转换”。如果不存在这样的对应 char，则返回 def。

调用 `narrow(b, e, v, def)` 取范围 [b, e) 中的每个字符，并将缩窄后的版本放在数组 v 中相应的位置。

总体思路是，narrow() 从较大的字符集转换为较小的字符集，而 widen() 执行逆操作。对于来自较小字符集的字符 c，我们期望：

```cpp
c == narrow(widen(c),0) // if not guaranteed
```

只要 c 所表示的字符在“较小的字符集”中只有一种表示，这一点就成立。然而，这并没有保证。如果 char 所表示的字符不是较大字符集（C）所表示字符的子集，那么我们就应该预期会出现异常，以及以通用方式处理字符的代码可能遇到的问题。

类似地，对于来自较大字符集的字符 ch，我们可能期望：

```cpp
widen(narrow(ch,def)) == ch // if not guaranteed
widen(narrow(ch,def)) == widen(def) // if not guaranteed
```

然而，尽管情况往往如此，但对于在较大字符集中由多个值表示、而在较小字符集中只表示一次的字符，这一点无法保证。例如，数字（如 7）在大型字符集中通常有多个独立的表示。其原因通常是，大型字符集包含若干传统字符集作为子集，并且来自较小集合的字符被复制以便转换。

对于基本源字符集（§6.1.2）中的每个字符，都保证

```cpp
widen(narrow(ch_lit,0)) == ch_lit
```

例如：

```cpp
widen(narrow('x',0)) == 'x'
```

narrow() 和 widen() 函数尽可能尊重字符分类。例如，如果 `is(alpha,c)`，那么只要 alpha 是所用 locale 的有效掩码，就有 `is(alpha, narrow(c,'a'))` 和 `is(alpha, widen(c))`。

总体上使用 ctype facet、特别是使用 narrow() 和 widen() 函数的一个主要理由是，能够编写对任意字符集进行 I/O 和字符串操作的代码，也就是说，使这样的代码相对于字符集是通用的。这意味着 iostream 的实现严重依赖这些设施。通过依赖 <iostream> 和 <string>，用户可以避免大多数对 ctype facet 的直接使用。

提供了 ctype 的 byname 版本（§39.4、§39.4.1）：

```cpp
template<class C>
class ctype_byname : public ctype<C> {
// ...
};
```

