

```cpp
void f(ios_base& str, int base) {
// set basefield
str.setf(base == 8 ? ios_base::oct :
base == 10 ? ios_base::dec :
base == 16 ? ios_base::hex :
ios_base::fmtflags(0), ios_base::basefield);
}
```

表达式 out << setbase(base) 具有类型 basic_ostream<charT, traits>& 和值 out。表达式 in >> setbase(base) 具有类型 basic_istream<charT, traits>& 和值 in。

unspecified setfill(char_type c);

- 5 返回：未指定类型的对象，如果 out 是 basic_ostream<charT, traits>& 类型的对象且 c 的类型为 charT，则表达式 out << setfill(c) 的行为就像调用了 f(out, c)，其中函数 f 定义如下：
```cpp
template<class charT, class traits>
void f(basic_ostream<charT, traits>& str, charT c) {
// set fill character
str.fill(c);
}
```

表达式 out << setfill(c) 具有类型 basic_ostream<charT, traits>& 和值 out。

unspecified setprecision(int n);

- 6 返回：未指定类型的对象，如果 out 是 basic_ostream<charT, traits>& 类型的对象，则表达式 out << setprecision(n) 的行为就像调用了 f(out, n)，或者如果 in 是 basic_istream<charT, traits>& 类型的对象，则表达式 in >> setprecision(n) 的行为就像调用了 f(in, n)，其中函数 f 定义如下：
```cpp
void f(ios_base& str, int n) {
// set precision
str.precision(n);
}
```

表达式 out << setprecision(n) 具有类型 basic_ostream<charT, traits>& 和值 out。表达式 in >> setprecision(n) 具有类型 basic_istream<charT, traits>& 和值 in。

unspecified setw(int n);

- 7 返回：未指定类型的对象，如果 out 是 basic_ostream<charT, traits>& 的实例，则表达式 out << setw(n) 的行为就像调用了 f(out, n)，或者如果 in 是 basic_istream<charT, traits>& 类型的对象，则表达式 in >> setw(n) 的行为就像调用了 f(in, n)，其中函数 f 定义如下：
```cpp
void f(ios_base& str, int n) {
// set width
str.width(n);
}
```

表达式 out << setw(n) 具有类型 basic_ostream<charT, traits>& 和值 out。表达式 in >> setw(n) 具有类型 basic_istream<charT, traits>& 和值 in。

## 30.7.7 扩展操纵器 [ext.manip]

- 1 头文件 <iomanip> 定义了多个函数，这些函数支持提取器和插入器，用于解析和格式化金钱和时间的序列及值。

template <class moneyT> unspecified get_money(moneyT& mon, bool intl = false);

- 2 要求：类型 moneyT 必须是 long double 或 basic_string 模板的特例化（第 24 条）。

- 3 效果：下文描述的表达式 in >> get_money(mon, intl) 的行为如同格式化输入函数（30.7.4.2.1）。

- 4 返回：未指定类型的对象，如果 in 是 basic_istream<charT, traits>& 类型的对象，则表达式 in >> get_money(mon, intl) 的行为就像调用了 f(in, mon, intl)，其中函数 f 定义如下：
```cpp
template <class charT, class traits, class moneyT>
void f(basic_ios<charT, traits>& str, moneyT& mon, bool intl) {
    using Iter = istreambuf_iterator<charT, traits>;
    using MoneyGet = money_get<charT, Iter>;
    ios_base::iostate err = ios_base::goodbit;
    const MoneyGet& mg = use_facet<MoneyGet>(str.getloc());
    mg.get(Iter(str.rdbuf()), Iter(), intl, str, err, mon);
    if (ios_base::goodbit != err)
        str.setstate(err);
}
```

表达式 in >> get_money(mon, intl) 具有类型 basic_istream<charT, traits>& 和值 in。

template <class moneyT> unspecified put_money(const moneyT& mon, bool intl = false);

- 5 要求：类型 moneyT 必须是 long double 或 basic_string 模板的特例化（第 24 条）。

- 6 返回：未指定类型的对象，如果 out 是 basic_ostream<charT, traits>& 类型的对象，则表达式 out << put_money(mon, intl) 的行为如同调用 f(out, mon, intl) 的格式化输出函数（30.7.5.2.1），其中函数 f 定义如下：
```cpp
template <class charT, class traits, class moneyT>
void f(basic_ios<charT, traits>& str, const moneyT& mon, bool intl) {
    using Iter = ostreambuf_iterator<charT, traits>;
    using MoneyPut = money_put<charT, Iter>;
    const MoneyPut& mp = use_facet<MoneyPut>(str.getloc());
    const Iter end = mp.put(Iter(str.rdbuf()), intl, str, str.fill(), mon);
    if (end.failed())
        str.setstate(ios::badbit);
}
```

表达式 out << put_money(mon, intl) 具有类型 basic_ostream<charT, traits>& 和值 out。

template <class charT> unspecified get_time(struct tm* tmb, const charT* fmt);

- 7 要求：参数 tmb 必须是指向 struct tm 类型对象的有效指针。参数 fmt 必须是指向包含 char_traits<charT>::length(fmt) 个元素的 charT 类型对象数组的有效指针。

- 8 返回：未指定类型的对象，如果 in 是 basic_istream<charT, traits> 类型的对象，则表达式 in >> get_time(tmb, fmt) 的行为就像调用了 f(in, tmb, fmt)，其中函数 f 定义如下：
```cpp
template <class charT, class traits>
void f(basic_ios<charT, traits>& str, struct tm* tmb, const charT* fmt) {
    using Iter = istreambuf_iterator<charT, traits>;
    using TimeGet = time_get<charT, Iter>;
    ios_base::iostate err = ios_base::goodbit;
    const TimeGet& tg = use_facet<TimeGet>(str.getloc());
    tg.get(Iter(str.rdbuf()), Iter(), str, err, tmb,
           fmt, fmt + traits::length(fmt));
    if (err != ios_base::goodbit)
        str.setstate(err);
}
```

表达式 in >> get_time(tmb, fmt) 具有类型 basic_istream<charT, traits>& 和值 in。

template <class charT> unspecified put_time(const struct tm* tmb, const charT* fmt);

- 9 要求：参数 tmb 必须是指向 struct tm 类型对象的有效指针，且参数 fmt 必须是指向包含 char_traits<charT>::length(fmt) 个元素的 charT 类型对象数组的有效指针。

- 10 返回：未指定类型的对象，如果 out 是 basic_ostream<charT, traits> 类型的对象，则表达式 out << put_time(tmb, fmt) 的行为就像调用了 f(out, tmb, fmt)，其中函数 f 定义如下：
```cpp
template <class charT, class traits>
void f(basic_ios<charT, traits>& str, const struct tm* tmb, const charT* fmt) {
    using Iter = ostreambuf_iterator<charT, traits>;
    using TimePut = time_put<charT, Iter>;
    const TimePut& tp = use_facet<TimePut>(str.getloc());
    const Iter end = tp.put(Iter(str.rdbuf()), str, str.fill(), tmb,
                            fmt, fmt + traits::length(fmt));
    if (end.failed())
        str.setstate(ios_base::badbit);
}
```

表达式 out << put_time(tmb, fmt) 具有类型 basic_ostream<charT, traits>& 和值 out。

## 30.7.8 带引号操纵器 [quoted.manip]

> [注：带引号操纵器提供带引号字符串（例如 XML 和 CSV 格式）的插入和提取。带引号操纵器可确保字符串内容（即使包含嵌入空格）在通过流 I/O 插入后再提取时保持不变。—— 结束注]

template <class charT>
unspecified quoted(const charT* s,
                   charT delim = charT('"'), charT escape = charT('\\'));
template <class charT, class traits, class Allocator>
unspecified quoted(const basic_string<charT, traits, Allocator>& s,
                   charT delim = charT('"'), charT escape = charT('\\'));

template <class charT, class traits>
 unspecified quoted(basic_string_view<charT, traits> s,
 charT delim = charT('"'), charT escape = charT('\\'));

- 2 返回：未指定类型的对象，如果 out 是 basic_ostream 的实例，其成员类型 char_type 与 charT 相同，且成员类型 traits_type（在第二种和第三种形式中与 traits 相同），则表达式 out << quoted(s, delim, escape) 的行为如同 out 的格式化输出函数（30.7.5.2.1）。这将形成一个字符序列 seq，最初由以下元素组成：

  - (2.1) — delim。
  - (2.2) — s 中的每个字符。如果要输出的字符根据 traits_type::eq 等于 escape 或 delim，则先输出 escape。
  - (2.3) — delim。

设 x 为 seq 中最初的元素个数。然后按照 30.7.5.2.1 的描述为 seq 确定填充，seq 的插入方式就像调用 out.rdbuf()->sputn(seq, n)，其中 n 是 out.width() 和 x 中的较大值，并调用 out.width(0)。表达式 out << quoted(s, delim, escape) 具有类型 basic_ostream<charT, traits>& 和值 out。

template <class charT, class traits, class Allocator>
 unspecified quoted(basic_string<charT, traits, Allocator>& s,
 charT delim = charT('"'), charT escape = charT('\\'));

- 3 返回：未指定类型的对象，满足以下条件：

  - (3.1) — 如果 in 是 basic_istream 的实例，其成员类型 char_type 和 traits_type 分别与 charT 和 traits 相同，则表达式 in >> quoted(s, delim, escape) 的行为就像使用 operator>>(basic_istream<charT, traits>&, charT&)（30.7.4.2.3）从 in 提取以下字符，该操作可能抛出 ios_base::failure（30.5.3.1.1）：

    - (3.1.1) — 如果提取的第一个字符根据 traits_type::eq 等于 delim，则：

      - (3.1.1.1) — 关闭 skipws 标志。
      - (3.1.1.2) — s.clear()
      - (3.1.1.3) — 直到遇到未转义的 delim 字符或 !in，从 in 提取字符并将其追加到 s，但如果遇到 escape，则忽略它并将下一个字符追加到 s。
      - (3.1.1.4) — 丢弃最后的 delim 字符。
      - (3.1.1.5) — 将 skipws 标志恢复为原始值。

    - (3.1.2) — 否则，in >> s。

  - (3.2) — 如果 out 是 basic_ostream 的实例，其成员类型 char_type 和 traits_type 分别与 charT 和 traits 相同，则表达式 out << quoted(s, delim, escape) 的行为与 quoted 函数的 const basic_string<charT, traits, Allocator>& 重载中指定的行为一致。

表达式 in >> quoted(s, delim, escape) 具有类型 basic_istream<charT, traits>& 和值 in。表达式 out << quoted(s, delim, escape) 具有类型 basic_ostream<charT, traits>& 和值 out。

