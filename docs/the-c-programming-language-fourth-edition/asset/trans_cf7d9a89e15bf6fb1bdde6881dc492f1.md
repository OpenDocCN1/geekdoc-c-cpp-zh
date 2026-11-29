

## 39.4.4.2 time_get

```cpp
};
template<class C, class In = istreambuf_iterator<C>>
class time_get : public locale::facet, public time_base {
public:
    using char_type = C;
    using iter_type = In;
    // ...
};
```

除了根据格式读取外，还有一系列用于检查日期顺序以及读取日期和时间表示中特定部分（如星期几和月份名称）的操作：

time_get<C,In> 分面（§iso.22.4.5.1）

从 [b:e) 读取到 *pt

```cpp
dateorder do_date_order() const;
```

```cpp
In get_time(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get_date(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get_weekday(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get_monthname(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get_year(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt) const;
In get(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt, char format, char mod) const;
In get(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt, char format) const;
In get(In b, In e, ios_base& ib, ios_base::iostate& err, tm* pt, C* fmtb, C* fmte) const;
```

get_*() 函数从 [b:e) 读取到 *pt，从 b 获取其区域设置，并在出错时设置 err。

它返回一个指向 [b:e) 中第一个未读取字符的迭代器。

调用 p=get(b,e,ib,err,pt,format,mod) 会根据由 strftime() 指定的格式字符 format 和修饰符字符 mod 进行读取。如果未指定 mod，则使用 mod==0。

调用 get(b,e,ib,err,pt,fmtb,fmte) 会使用作为字符串 [fmtb:fmte) 提供的 strftime() 格式。

此重载以及使用默认修饰符的那个重载，没有 do_get() 接口。

相反，它们通过调用第一个 get() 的 do_get() 来实现。

时间和日期分面的明显用途是为 Date 类提供依赖于区域设置的 I/O。

考虑 §16.3 中 Date 的一个变体：

```cpp
class Date {
public:
    explicit Date(int d = {}, Month m = {}, int year = {});

    // ...

    string to_string(const locale& = locale()) const;
};

istream& operator>>(istream& is, Date& d);
ostream& operator<<(ostream& os, Date d);
```

Date::to_string() 使用 stringstream（§38.2.2）生成一个依赖于区域设置的字符串：string Date::to_string(const locale& loc) const

```cpp
{
    ostringstream os;
    os.imbue(loc);
    return os << *this;
}
```

给定 to_string()，输出运算符非常简单：

```cpp
ostream& operator<<(ostream& os, Date d)
{
    return os << to_string(d, os.getloc());
}
```

输入运算符需要小心处理状态：

```cpp
istream& operator>>(istream& is, Date& d)
{
    if (istream::sentry guard{is}) {
        ios_base::iostate err = goodbit;
        struct tm t;
        use_facet<time_get<char>>(is.getloc()).get_date(is, is, is, err, &t); // 读取到 t
        if (!err) {
            Month m = static_cast<Month>(t.tm_mon + 1);
            d = Date(t.tm_day, m, t.tm_year + 1900);
        }
        is.setstate(err);
    }
    return is;
}
```

需要 +1900，因为对于 tm，1900 年是一年零（§43.6）。

提供 time_get 的 _byname 版本（§39.4, §39.4.1）：

```cpp
template<class C, class In = istreambuf_iterator<C>>
class time_get_byname : public time_get<C, In> {
    // ...
};
```

## 39.4.5 字符分类

在从输入读取字符时，通常需要对其进行分类，以便理解所读取的内容。例如，为了读取数字，输入例程需要知道哪些字母是数字。

类似地，§10.2.2 展示了标准字符分类函数在解析输入中的用途。

显然，字符分类取决于所使用的字母表。因此，提供了 ctype 分面来表示区域设置中的字符分类。

字符类由一个名为 mask 的枚举描述：

```cpp
class ctype_base {
public:
    enum mask {
        // 实际值是预定义
        space = 1,
        // 空白字符（在 "C" 区域设置中：' ', '\n', '\t', ...）
        print = 1 << 1,
        // 可打印字符
        cntrl = 1 << 2,
        // 控制字符
        upper = 1 << 3,
        // 大写字符
        lower = 1 << 4,
        // 小写字符
        alpha = 1 << 5,
        // 字母字符
        digit = 1 << 6,
        // 十进制数字
        punct = 1 << 7,
        // 标点字符
        xdigit = 1 << 8,
        // 十六进制数字
        blank = 1 << 9,
        // 空格和水平制表符
        alnum = alpha | digit, // 字母数字字符
        graph = alnum | punct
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

此掩码不依赖于特定的字符类型。因此，该枚举被放置在一个（非模板）基类中。

显然，mask 反映了传统的 C 和 C++ 分类（§36.2.1）。然而，对于不同的字符集，不同的字符值属于不同的类别。例如，对于 ASCII 字符集，整数值 125 代表字符 }，它是一个标点字符（punct）。然而，在丹麦国家字符集中，125 代表元音字母 å，在丹麦区域设置中必须将其分类为 alpha。

这种分类被称为“掩码”，因为对于小型字符集，传统的字符分类高效实现是一个表，其中每个条目都持有表示分类的位。例如：

```cpp
table['P'] == upper | alpha
table['a'] == lower | alpha | xdigit
table['1'] == digit | xdigit
table[' '] == space | blank
```

给定该实现，如果字符 c 是 m，则 table[c]&m 非零；否则为 0。

ctype 分面定义如下：

```cpp
ctype<C> 分面（§iso.22.4.1.1）
bool is(mask m, C c) const;
const C* is(const C* b, const C* e, mask* v) const;
const C* scan_is(mask m, const C* b, const C* e) const;
const C* scan_not(mask m, const C* b, const C* e) const;
C toupper(C c) const;
const C* toupper(C* b, const C* e) const;
C tolower(C c) const;
const C* tolower(C* b, const C* e) const;
C widen(C c) const;
const C* widen(const char* b, const char* e, C* b2) const;
char narrow(C c, char def) const;
const char* narrow(const C* b, const C* e, char def, char* b2) const;
```

调用 is(m,c) 测试字符 c 是否属于分类 m。例如：

```cpp
int count_spaces(const string& s, const locale& loc)
{
    const ctype<char>& ct = use_facet<ctype<char>>(loc);
    int i = 0;
    for (auto p = s.begin(); p != s.end(); ++p)
        if (ct.is(ctype_base::space, *p)) // 由 ct 定义的空白
            ++i;
    return i;
}
```

请注意，使用 is() 也可以检查字符是否属于多个分类之一。例如：

```cpp
ct.is(ctype_base::space | ctype_base::punct, c); // 在 ct 中，c 是空白还是标点？
```

调用 is(b,e,v) 确定 [b:e) 中每个字符的分类，并将其放在数组 v 的相应位置。

调用 scan_is(m,b,e) 返回 [b:e) 中第一个属于 m 的字符的指针。如果没有字符被分类为 m，则返回 e。与标准分面一样，公共成员函数通过调用其 do_ 虚函数来实现。一个简单的实现可能是：

```cpp
template<class C>
const C* ctype<C>::do_scan_is(mask m, const C* b, const C* e) const
{
    while (b != e && !is(m, *b))
        ++b;
    return b;
}
```

调用 scan_not(m,b,e) 返回 [b:e) 中第一个不属于 m 的字符的指针。如果所有字符都被分类为 m，则返回 e。

调用 toupper(c) 如果所用字符集中存在 c 的大写版本，则返回该大写版本；否则返回 c 本身。

调用 toupper(b,e) 将 [b:e) 范围内的每个字符转换为大写，并返回 e。一个简单的实现可能是：

```cpp
template<class C>
const C* ctype<C>::toupper(C* b, const C* e)
{
    for (; b != e; ++b)
        *b = toupper(*b);
    return e;
}
```

tolower() 函数类似于 toupper()，只是它们转换为小写。

调用 widen(c) 将字符 c 转换为其对应的 C 值。如果 C 的字符集提供几个与 c 对应的字符，标准规定使用“最简单的合理转换”。例如：

wcout << use_facet<ctype<wchar_t>>(wcout.getloc()).widen('e'); 将输出 wcout 区域设置中字符 e 的合理等价物。

使用 widen() 也可以进行不相关字符表示之间的转换，例如 ASCII 和 EBCDIC。例如，假设存在一个 ebcdic 区域设置：

```cpp
char EBCDIC_e = use_facet<ctype<char>>(ebcdic).widen('e');
```

调用 widen(b,e,v) 将 [b:e) 范围内的每个字符转换为其扩展版本，并将其放在数组 v 的相应位置。

调用 narrow(ch,def) 生成一个对应于 C 类型字符 ch 的 char 值。

同样，使用“最简单的合理转换”。如果不存在相应的 char，则返回 def。

