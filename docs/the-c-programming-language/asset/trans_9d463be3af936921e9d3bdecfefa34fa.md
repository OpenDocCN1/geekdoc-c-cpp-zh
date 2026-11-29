
`sort(v.begin(),v.end(),collate_byname("da_DK")); // sort using character comparison from "da_DK"`

其想法是从程序执行环境中某个具名 `locale`（§39.2.1）中选取标准 `facet` 的一个版本。这意味着，与不需要查询环境的构造函数相比，`byname` 构造函数非常慢。几乎总是先构造一个 `locale`，然后访问其 `facets`，比在程序中的许多地方使用 `byname` facet 更快。因此，从环境中读取一次 `facet`，然后反复使用主内存中的副本，通常是个好主意。例如：

```c++
locale dk ("da_DK");						// read the Danish locale (including all of its facets) once
												// then use the dk locale and its facets as needed

void f(vector<string>& v, const locale& loc)
{
	const collate<char>& col (use_facet<collate<char>>(dk));
	const ctype<char>& ctyp (use_facet<ctype<char>>(dk));
	locale dk1 (loc,&col);				// use Danish string comparison
	locale dk2 (dk1,&ctyp);				// use Danish character classification and string comparison
	sort(v.begin(),v.end(),dk2);
	// ...
}
```

这个 `dk2` locale 将使用丹麦语风格的字符串，但会保留数字的默认约定。

类别的概念提供了一种更简单的方式来操作 `locales` 中的标准 `facets`。例如，给定 `dk` locale，我们可以构造一个 `locale`，它根据丹麦语的规则读取和比较字符串（丹麦语比英语多三个元音），但保留 C++ 中使用的数字语法：

```c++
locale dk_us (locale::classic(),dk,collate<type>);		// Danish letters, American numbers
```

各个标准 `facets` 的介绍中包含更多 `facet` 使用示例。特别是，关于 `collate` 的讨论（§39.4.1）揭示了 `facets` 的许多共同结构方面。标准 `facets` 通常相互依赖。例如，`num_put` 依赖于 `numpunct`。只有当你对各个 `facets` 有详细了解时，才能成功混合和匹配 `facets`，或添加标准 `facets` 的新版本。换句话说，除了简单操作（例如为 `iostreams` 使用 ` imbue()` 以及为 `sort()` 使用 `collate`）之外，`locale` 机制并不打算让新手直接使用。有关 locale 的广泛讨论，请参见 [Langer, 2000]。

单个 `facet` 的设计往往很混乱。原因部分在于 facet 必须反映库设计者无法控制的混乱文化惯例，部分在于 C++ 标准库设施必须与 C 标准库和各种平台特定标准提供的内容保持大致兼容。

另一方面，`locales` 和 `facets` 提供的框架是通用且灵活的。可以设计 `facet` 来保存任意数据，并且 `facet` 的操作可以基于该数据提供任何所需的操作。如果新 `facet` 的行为没有被约定过度约束，其设计可以简单而清晰（§39.3.2）。

### 39.4.1 字符串比较

标准 **collate** facet 提供了比较字符数组的方法：

```cpp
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

    static locale::id id;  // facet identifier object (§39.2, §39.3, §39.3.1)

protected:
    ~collate(); // note: protected destructor

    virtual int do_compare(const C* b, const C* e, const C* b2, const C* e2) const;
    virtual string_type do_transform(const C* b, const C* e) const;
    virtual long do_hash(const C* b, const C* e) const;
};
```

这定义了两个接口：

-   供 **facet** 用户使用的 **public** 接口。
-   供派生 **facets** 实现者使用的 **protected** 接口。

构造函数参数指定由 **locale** 还是用户负责删除该 **facet**。默认值（0）表示“让 **locale** 管理”（§39.3）。

所有标准库 **facets** 共享一种通用结构，因此关于某个 **facet** 的要点可以通过关键函数来概括：

| **collate< C > facet**（§20.4.4.1） |
| :--- |
| `int compare(const C* b, const C* e, const C* b2, const C* e2) const;` |
| `long hash(const C* b, const C* e) const;` |
| `string_type transform(const C* b, const C* e) const;` |

要定义一个 **facet**，请以 **collate** 为模式。要从标准模式派生，只需定义提供该 **facet** 功能的 **do_\*** 版本的关键函数。这里列出了函数的完整声明（而不是使用模式），以提供足够的信息来编写重写的 **do_\*** 函数。示例见 §39.4.1.1。

**hash()** 函数为输入字符串计算哈希值。显然，这对于构建哈希表很有用。

`transform()` 函数生成一个字符串，当它与另一个经过 `transform` 的字符串比较时，结果与直接比较这些字符串相同。也就是说：
`cf.compare(cf.transform(s),cf.transform(s2)) == cf.compare(s,s2)`

`transform()` 的目的是允许优化将某个字符串与许多其他字符串进行比较的代码。这在实现字符串集合中的搜索时很有用。

`compare()` 函数根据为特定 `collate` 定义的规则执行基本字符串比较。它返回：

-   `1` 如果第一个字符串按字典序大于第二个字符串
-   `0` 如果字符串相同
-   `-1` 如果第二个字符串大于第一个

例如：

```cpp
void f(const string& s1, const string& s2, const collate<char>& cmp)
{
    const char* cs1 (s1.data());    // because compare() operates on char[]s
    const char* cs2 (s2.data());

    switch (cmp.compare(cs1,cs1+s1.size(),cs2,cs2+cs2.size())) {
    case 0:       // identical strings according to cmp
                  // ...
                  break;
    case -1:      // s1 < s2
                  // ...
                  break;
    case 1:       // s1 > s2
                  // ...
                  break;
    }
}
```

`collate` 成员函数比较 `C` 的 `[b,e)` 范围，而不是 `basic_string` 或零结尾的 C 风格字符串。特别地，数值为 `0` 的 `C` 被视为普通字符，而不是终止符。

标准库 `string` 对 `locale` 不敏感。也就是说，它根据实现字符集的规则比较字符串（§6.2.3）。此外，标准 `string` 不提供直接指定比较准则的方法（第 36 章）。要执行对 `locale` 敏感的比较，我们可以使用 `collate` 的 `compare()`。例如：

```cpp
void f(const string& s1, const string& s2, const string& name)
{
    bool b {s1==s2};               // compare using implementation's character set values

    const char* s1b (s1.data());   // get start of data
    const char* s1e (s1.data()+s1.size()) // get end of data
    const char* s2b (s2.data());
    const char* s2e (s2.data()+s2.size())
```

```cpp
using Col = collate<char>;
const Col& global (use_facet<Col>(locale()));  // from the current global locale
int i0 (global.compare(s1b,s1e,s2b,s2e));

const Col& my_col (use_facet<Col>(locale("")));  // from my preferred locale
int i1 (my_col.compare(s1b,s1e,s2b,s2e));

const Col& n_col (use_facet<Col>(locale(name)));  // from a named locale
int i2 (n_col.compare(s1b,s1e,s2b,s2e));
```

在表示法上，通过 `locale` 的 `operator()` 间接使用 `collate` 的 `compare()` 可能更方便（§39.2.2）。例如：

```cpp
void f(const string& s1, const string& s2, const string& name)
{
    int i0 = locale()(s1,s2);             // compare using the current global locale
    int i1 = locale("")(s1,s2);           // compare using my preferred locale
    int i2 = locale(name)(s1,s2);         // compare using the named locale
    // ...
}
```

不难想象 `i0`、`i1` 和 `i2` 不同的情况。考虑下面这组来自德语词典的单词：

```
Dialekt, Diät, dich, Dicht, Dichtung
```

按照惯例，只有名词首字母大写，但排序不区分大小写。

区分大小写的德语排序会将所有以 **D** 开头的单词放在 **d** 之前：

```
Dialekt, Diät, Dichtung, dich, Dicht, dichten
```

**ä**（带变音符的 **a**）被视为“一种 **a**”，因此它排在 **e** 之前。然而，在大多数常用字符集中，**ä** 的数值大于 **a** 的数值。因此，`int('a')<int('ä')`，基于数值的简单默认排序给出：

```
Dialekt, Dichtung, Diät, dich, dichten
```

编写一个能按照词典正确排序此序列的比较函数是一项有趣的练习。

#### 39.4.1.1 命名的 `collate`

`collate_byname` 是 `collate` 的一个版本，用于由构造函数字符串参数命名的 `locale`：

```cpp
template<class C>
class collate_byname : public collate<C> {  // note: no id and no new functions
public:
    typedef basic_string<C> string_type;

    explicit collate_byname(const char*, size_t r = 0);  // construct from named locale
    explicit collate_byname(const string&, size_t r = 0);
```
