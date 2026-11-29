

using Col = collate<char>;

const Col& global (use_facet<Col>(locale{})); // from the current global locale
int i0 (global.compare(s1b,s1e,s2b,s2e));

const Col& my_coll (use_facet<Col>(locale(""))); // from my preferred locale
int i1 (my_coll.compare(s1b,s1e,s2b,s2e));

const Col& n_coll (use_facet<Col>(locale{name})); // from a named locale
int i2 (n_coll.compare(s1b,s1e,s2b,s2e));

}

从记号上讲，通过区域设置的 operator() 间接使用 collate 的 compare() 可能更方便（§39.2.2）。例如：

```
void f(const string& s1, const string& s2, const string& name)
{
 int i0 = locale()(s1,s2); // compare using the current global locale
 int i1 = locale("")(s1,s2); // compare using my preferred locale
 int i2 = locale(name)(s1,s2); // compare using the named locale
 ...
}
```

不难想象 i0、i1 和 i2 不同的情况。考虑一下德语词典中的这组单词：

- Dialekt, Diät, dich, Dichtung

按照惯例，只有名词大写，但排序不区分大小写。
区分大小写的德语排序会将所有以 D 开头的单词放在 d 之前：

- Dialekt, Diät, Dichtung, dich, dichten

ä（变音符号 a）被视为“一种 a”，因此排在 c 之前。但是，在大多数常见字符集中，ä 的数值大于 c 的数值。因此，int('c') < int('ä')，基于数值的简单默认排序结果为：

- Dialekt, Dichtung, Diät, dich, dichten

编写一个按照词典正确排序这组序列的 compare 函数是一个有趣的练习。

## 39.4.1.1 命名的 collate

collate_byname 是 collate 的一个版本，用于由构造函数字符串参数命名的区域设置：

```cpp
template<class C>
class collate_byname : public collate<> { // note: no id and no new functions
public:
    typedef basic_string<C> string_type;
    explicit collate_byname(const char*, size_t tr = 0); // construct from named locale
    explicit collate_byname(const string&, size_t tr = 0);
protected:
    collate_byname(); // note: protected destructor

    int do_compare(const C* b, const C* e, const C* b2, const C* e2) const override;
    string_type do_transform(const C* b, const C* e) const override;
    long do_hash(const C* b, const C* e) const override;
};
```

因此，collate_byname 可用于从程序执行环境中命名的区域设置中选取一个 collate（§39.4）。在执行环境中存储 facet 的一种明显方式是将其作为文件中的数据。一个不够灵活的替代方案是将 facet 表示为 byname facet 中的程序文本和数据。

## 39.4.2 数值格式化

数值输出由 num_put facet 向流缓冲区写入完成（§38.6）。相反，数值输入由 num_get facet 从流缓冲区读取完成。num_put 和 num_get 使用的格式由名为 numpunct 的“数值标点”facet 定义。

### 39.4.2.1 数值标点

numpunct facet 定义了内置类型（如 bool、int 和 double）的 I/O 格式：

| numpunct<char> facet (§iso.22.4.6.3.1) | |
|---|---|
| C decimal_point() const; | 例如，“.” |
| C thousands_sep() const; | 例如，“,” |
| string grouping() const; | 例如，“” 表示“无分组” |
| string_type truename() const; | 例如，“true” |
| string_type falsename() const; | 例如，“false” |

grouping() 返回的字符串中的字符被读作一系列小整数值。每个数字指定一组的位数。字符 0 指定最右侧的组（最低有效位），字符 1 指定其左侧的组，依此类推。因此，“\004\002\003” 描述的数字类似于 123-45-6789（前提是使用 ‘-’ 作为分隔字符）。如果需要，分组模式中的最后一个数字会被重复使用，因此 “\003” 等价于 “\003\003\003”。分组最常见的用途是使大数字更易读。grouping() 和 thousands_sep() 函数为整数和浮点数的整数部分的输入和输出定义了格式。

我们可以通过从 numpunct 派生来定义新的标点样式。例如，我可以定义 facet My_punct，以使用空格将整数值的数字分成三位一组，并使用欧洲风格的逗号作为“小数点”来写入浮点数值：

```cpp
class My_punct : public numpunct<char> {
public:
    explicit My_punct(size_t r = 0) : numpunct<char>(r) { }
protected:
    char do_decimal_point() const override { return ','; } // comma
    char do_thousands_sep() const override { return '_'; } // underscore
    string do_grouping() const override { return "\003"; } // 3-digit groups
};
void f()
{
    cout << "style A: " << 12345678
         << "** " << 1234567.8
         << "** " << fixed << 1234567.8 << '\n';
    cout << defaultfloat; // reset floating format
    locale loc(locale(), new My_punct);
    cout.imbue(loc);
    cout << "style B: " << 12345678
         << "** " << 1234567.8
         << "** " << fixed << 1234567.8 << '\n';
}
```

这将产生：

style A: 12345678 ** 1.23457e+06 ** 1234567.800000
style B: 12,345,678 ** 1,234,567.800000 ** 1,234,567.800000

请注意，imbue() 会在其区域设置中存储其参数的副本。因此，即使该区域设置的原始副本已被销毁，流也可以依赖于已惯用的区域设置。如果 iostream 设置了 boolalpha 标志（§38.4.5.1），则 truename() 和 falsename() 返回的字符串分别用于表示 true 和 false；否则使用 1 和 0。

提供了 numpunct 的一个 _byname_ 版本（§39.4，§39.4.1）：

```cpp
template<class C>
class numpunct_byname : public numpunct<C> {
    ...
};
```

### 39.4.2.2 数值输出

在向流缓冲区写入时（§38.6），ostream 依赖于 num_put facet：

| num_put<C,Out=ostreambuf_iterator<C>> facet (§iso.22.4.2.2) |
|---|
| 将值 v 写入流 s 中缓冲区位置 b |
| Out put(Out b, ios_base& s, C fill, bool v) const; |
| Out put(Out b, ios_base& s, C fill, long v) const; |
| Out put(Out b, ios_base& s, C fill, long long v) const; |
| Out put(Out b, ios_base& s, C fill, unsigned long v) const; |
| Out put(Out b, ios_base& s, C fill, unsigned long long v) const; |
| Out put(Out b, ios_base& s, C fill, double v) const; |
| Out put(Out b, ios_base& s, C fill, long double v) const; |
| Out put(Out b, ios_base& s, C fill, const void* v) const; |

put() 的值是位于最后一个写入的字符位置之后的迭代器。

num_put 的默认特化（用于访问字符的迭代器类型为 ostreambuf_iterator<C> 的那个）是标准区域设置的一部分（§39.4）。要使用 num_put 写入其他位置，必须定义适当的特化。例如，这是一个用于写入字符串的非常简单的 num_put：

```cpp
template<class C>
class String_numput : public num_put<C,typename basic_string<C>::iterator> {
    public:
    String_numput() : num_put<C,typename basic_string<C>::iterator>() { }
};
```

我并不打算让 String_numput 进入区域设置，因此我使用了构造函数参数以保留常规的生命周期规则。预期用法如下：

```cpp
void f(int i, string& s, int pos) // format i into s starting at pos
{
    String_numput<char> f;
    f.put(s.begin()+pos,cout,' '); // format i into s; use cout's formatting rules
}
```

ios_base 参数（此处为 cout）提供有关格式化状态和区域设置的信息。例如：

```cpp
void test(ostream& io)
{
    locale loc = io.getloc();

    wchar_t wc = use_facet<ctype<wchar_t>>(loc).widen(c); // char to C conversion
    string s = use_facet<numpunct<char>>(loc).decimal_point(); // default: '.'
    string false_name = use_facet<numpunct<char>>(loc).falsename(); // default: "false"
}
```

标准 facet（如 num_put<char>）通常通过标准 L/I/O 流函数隐式使用。因此，大多数程序员不需了解它。然而，标准库函数对这些 facet 的使用很有趣，因为它们展示了 I/O 流的工作原理以及 facet 的使用方式。一如既往，标准库提供了有趣的编程技巧示例。

使用 num_put，ostream 的实现者可能会编写：

```cpp
template<class C, class Tr>
basic_ostream<C,Tr>& basic_ostream<C,Tr>::operator<<(double d)
{
    sentry guard(*this); // see §38.4.1
    if (guard) return *this;

    try {
        if (use_facet<num_put<C,Tr>>(getloc()).put(*this,*this,this->fill(),d).failed())
            setstate(badbit);
    }
```

