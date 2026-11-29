
## 第39章 区域设置（Locales）

### 39.4.1 字符串比较

各个标准刻面的介绍中包含更多刻面使用示例。特别是，关于 collate（§39.4.1）的讨论展示了刻面的许多常见结构方面。

标准刻面通常相互依赖。例如，num_put 依赖于 numpunct。只有当你对各个刻面有详细了解时，才能成功地混合和匹配刻面，或添加标准刻面的新版本。换句话说，除了简单操作（例如用于 iostreams 的 imbued() 和用于 sort() 的 collate）之外，区域设置机制并不打算让新手直接使用。有关区域设置的广泛讨论，请参见 [Langer,2000]。

单个刻面的设计往往很混乱。部分原因是刻面必须反映库设计者无法控制的混乱文化惯例，部分原因是 C++ 标准库设施必须与 C 标准库以及各种平台特定标准提供的内容保持大体兼容。

另一方面，区域设置和刻面提供的框架是通用且灵活的。可以设计刻面来保存任何数据，并且刻面的操作可以基于该数据提供任何所需的操作。如果新刻面的行为没有受到惯例的过度约束，其设计可以简单而清晰（§39.3.2）。

标准 collate 刻面提供了比较字符数组的方法：

```
template<class C>
class collate : public locale::facet {
public:
    using char_type = C;
    using string_type = basic_string<C>;
    explicit collate(size_t = 0);
    int compare(const C* b, const C* e, const C* b2, const C* e2) const
    { return do_compare(b,e,b2,e2); }
    long hash(const C* b, const C* e) const
    { return do_hash(b,e); }
    string_type transform(const C* b, const C* e) const
    { return do_transform(b,e); }
    static locale::id id; // facet identifier object (§39.2, §39.3, §39.3.1)
protected:
    ~collate(); // note: protected destructor
    virtual int do_compare(const C* b, const C* e, const C* b2, const C* e2) const;
    virtual string_type do_transform(const C* b, const C* e) const;
    virtual long do_hash(const C* b, const C* e) const;
};
```

这定义了两个接口：

- 供刻面用户使用的公共接口。
- 供派生**刻面**实现者使用的**受保护的**接口。

构造函数参数指定由**区域设置**还是用户负责删除**刻面**。默认值（0）表示“让**区域设置**管理”（§39.3）。

所有标准库**刻面**共享一个通用结构，因此关于**刻面**的要点可以通过关键函数来总结：

### **collate<C> 刻面**（§iso.22.4.4.1）

```
int compare(const C* b, const C* e, const C* b2, const C* e2) const;
long hash(const C* b, const C* e) const;
string_type transform(const C* b, const C* e) const;
```

要定义一个**刻面**，请使用 **collate** 作为模式。要从标准模式派生，只需定义关键函数的 **do_** 版本，以提供**刻面**的功能。这里列出了函数的完整声明（而不是使用模式），以提供足够的信息来编写重写的 **do_** 函数。示例请参见 §39.4.1.1。

**hash()** 函数为输入字符串计算哈希值。显然，这对于构建哈希表很有用。

**transform()** 函数生成一个字符串，当它与另一个经过 **transform()** 处理的字符串进行比较时，会给出与比较原字符串相同的结果。也就是说：

```
cf.compare(cf.transform(s),cf.transform(s2)) == cf.compare(s,s2)
```

transform() 的目的是允许优化将字符串与许多其他字符串进行比较的代码。这在实现字符串集合中的搜索时很有用。

compare() 函数根据为特定 collate 定义的规则执行基本字符串比较。它返回：

- 如果第一个字符串按字典序大于第二个字符串，则返回 1
- 如果字符串相同，则返回 0
- 如果第二个字符串大于第一个字符串，则返回 -1

例如：

```
void f(const string& s1, const string& s2, const collate<char>& cmp)
{
    const char* cs1 {s1.data()};
    // because compare() operates on char[]s
    const char* cs2 {s2.data()};
    switch (cmp.compare(cs1,cs1+s1.size(),cs2,cs2+s2.size())) {
    case 0:
        // identical strings according to cmp
        // ...
        break;
    case -1:
        // s1 < s2
        // ...
        break;
    case 1:
        // s1 > s2
        // ...
        break;
    }
}
```

collate 成员函数比较的是 C 的 [b:e) 范围，而不是 basic_string 或零结尾的 C 风格字符串。特别地，数值为 0 的 C 被视为普通字符，而不是终止符。

标准库 string 对区域设置不敏感。也就是说，它根据实现字符集的规则比较字符串（§6.2.3）。此外，标准 string 不提供直接指定比较标准的方法（第36章）。要进行区域设置敏感的比较，我们可以使用 collate 的 compare()。例如：

```
void f(const string& s1, const string& s2, const string& name)
{
    bool b {s1==s2};
    // compare using implementation's character set values
    const char* s1b {s1.data()};
    // get start of data
    const char* s1e {s1.data()+s1.size()};
    // get end of data
    const char* s2b {s2.data()};
    const char* s2e {s2.data()+s2.size()};
    using Col = collate<char>;
    const Col& global {use_facet<Col>(locale{});};
    // from the current global locale
    int i0 {global.compare(s1b,s1e,s2b,s2e)};
    const Col& my_coll {use_facet<Col>(locale{"''"});};
    // from my preferred locale
    int i1 {my_coll.compare(s1b,s1e,s2b,s2e)};
    const Col& n_coll {use_facet<Col>(locale{name});};
    // from a named locale
    int i2 {n_coll.compare(s1b,s1e,s2b,s2e)};
}
```

从符号表示上，通过 locale 的 operator()（§39.2.2）间接使用 collate 的 compare() 可能更方便。例如：

```
void f(const string& s1, const string& s2, const string& name)
{
    int i0 = locale{}(s1,s2);
    // compare using the current global locale
    int i1 = locale{"''"}(s1,s2);
    // compare using my preferred locale
    int i2 = locale{name}(s1,s2);
    // compare using the named locale
    // ...
}
```

不难想象 i0、i1 和 i2 不同的情况。考虑以下来自德语词典的单词序列：

Dialekt, Di ät, dich, dichten, Dichtung

按照惯例，只有名词大写，但排序不区分大小写。

区分大小写的德语排序会将所有以 D 开头的单词放在 d 之前：Dialekt, Di ät, Dichtung, dich, dichten

ä（变元音 a）被视为“一种 a”，因此它排在 c 之前。然而，在大多数常见字符集中，ä 的数值大于 c 的数值。因此，int(’c’)<int(’ä’)，基于数值的简单默认排序给出：

Dialekt, Dichtung, Di ät, dich, dichten

编写一个能根据词典正确排序此序列的 compare 函数是一项有趣的练习。

### 39.4.1.1 命名 collate

collate_byname 是 collate 的一个版本，用于由构造函数字符串参数命名的区域设置：

```
template<class C>
class collate_byname : public collate<C> {
    // note: no id and no new functions
public:
    typedef basic_string<C> string_type;
    explicit collate_byname(const char*, size_t r = 0); // construct from named locale
    explicit collate_byname(const string&, size_t r = 0);
protected:
    ~collate_byname(); // note: protected destructor
    int do_compare(const C* b, const C* e, const C* b2, const C* e2) const override;
    string_type do_transform(const C* b, const C* e) const override;
    long do_hash(const C* b, const C* e) const override;
};
```

因此，collate_byname 可用于从程序执行环境中命名的区域设置中挑选 collate（§39.4）。在执行环境中存储刻面的一种明显方式是作为文件中的数据。一种不太灵活的替代方案是将刻面表示为 _byname 刻面中的程序文本和数据。

### 39.4.2 数值格式化

数值输出由 num_put 刻面写入流缓冲区（§38.6）来完成。相反，数值输入由 num_get 刻面从流缓冲区读取来完成。num_put 和 num_get 使用的格式由称为 numpunct 的“数值标点”刻面定义。

### 39.4.2.1 数值标点

numpunct 刻面定义内置类型（如 bool、int 和 double）的 I/O 格式：

### numpunct<C> 刻面（§iso.22.4.6.3.1）

```
C decimal_point() const; // E.g., ‘,’
C thousands_sep() const; // E.g., ‘,’
string grouping() const; // E.g., "" meaning “no grouping”
string_type truename() const; // E.g., “true”
string_type falsename() const; // E.g., “false”
```
