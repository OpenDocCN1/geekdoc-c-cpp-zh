

implements named locale semantics itself by reference to other facets.

## 25.3.1.1.3 类 locale::id

```
namespace std {
class locale::id {
public:
id();
void operator=(const id&) = delete;
id(const id&) = delete;
};
};
```

- 1 类 locale::id 提供区域设置方面接口的标识，用作查找的索引并封装初始化。

- 2 [注意：因为方面被 iostreams 使用，可能在静态构造函数运行期间，它们的初始化不能依赖于编程的静态初始化。一种初始化策略是 locale 在将方面的实例首次安装到区域设置时初始化每个方面的 id 成员。这仅依赖于构造函数运行前静态存储为零（6.6.2）。— 结束注意]

### 25.3.1.2 locale 构造函数和析构函数

```
locale() noexcept;
```

- 1 默认构造：当前全局区域设置的快照。

- 2 效果：构造最后传递给 locale::global(locale&) 的参数的副本，如果已调用；否则，生成的方面具有与 locale::classic() 相同的虚函数语义。[注意：此构造函数常用于接受 const locale& 参数的函数的参数默认值。— 结束注意]

```
locale(const locale& other) noexcept;
```

- 3 效果：构造 other 的副本的 locale。

```
explicit locale(const char* std_name);
```

- 4 效果：使用标准 C 区域设置名称（例如 "POSIX"）构造一个 locale。生成的 locale 实现与该名称关联的定义语义。

- 5 抛出：如果参数无效或为 null，则抛出 runtime_error。

- 6 备注：有效字符串参数值的集合为 "C"、"" 和任何实现定义的值。

```
explicit locale(const string& std_name);
```

- 7 效果：与 locale(std_name.c_str()) 相同。

```
locale(const locale& other, const char* std_name, category);
```

- 8 效果：构造 other 的副本的 locale，但 category 参数标识的方面除外，这些方面改为实现与 locale(std_name) 相同的语义。

- 9 抛出：如果参数无效或为 null，则抛出 runtime_error。

- 10 备注：当且仅当 other 具有名称时，该 locale 才具有名称。

```
locale(const locale& other, const string& std_name, category cat);
```

- 11 效果：与 locale(other, std_name.c_str(), cat) 相同。

```
template <class Facet> locale(const locale& other, Facet* f);
```

- 12 效果：构造一个 locale，包含第一个参数的所有方面，但 Facet 类型的方面除外，并将第二个参数安装为剩余方面。如果 f 为 null，则生成的对象是 other 的副本。

备注：生成的 locale 没有名称。

```
locale(const locale& other, const locale& one, category cats);
```

效果：构造一个 locale，包含第一个参数的所有方面，但实现 cats 的方面除外，这些方面改为从第二个参数合并。

备注：当且仅当前两个参数都有名称时，生成的 locale 才有名称。

```
const locale& operator=(const locale& other) noexcept;
```

效果：创建 other 的副本，替换当前值。

返回：*this。

```
~locale();
```

一个不抛出异常的非虚析构函数。

### 25.3.1.3 locale 成员

```
template <class Facet> locale combine(const locale& other) const;
```

- 1. 效果：构造一个 locale，包含 *this 的所有方面，但 other 中由 Facet 标识的那个方面除外。

- 2. 返回：新创建的 locale。

- 3. 抛出：如果 has_facet<Facet>(other) 为 false，则抛出 runtime_error。

- 4. 备注：生成的 locale 没有名称。

```
basic_string<char> name() const;
```

- 5. 返回：*this 的名称（如果有）；否则，字符串 "*"。

### 25.3.1.4 locale 运算符

```
bool operator==(const locale& other) const;
```

- 1. 返回：如果两个参数是同一个 locale，或者一个是另一个的副本，或者每个都有名称且名称相同，则返回 true；否则返回 false。

```
bool operator!=(const locale& other) const;
```

- 2. 返回：!(*this == other)。

```
template <class charT, class traits, class Allocator>
bool operator()(const basic_string<charT, traits, Allocator>& s1,
const basic_string<charT, traits, Allocator>& s2) const;
```

- 3. 效果：根据 collate<charT> 方面比较两个字符串。

- 4. 备注：此成员运算符模板（因此 locale 本身）满足应用于字符串的比较器谓词模板参数要求（第 28 章）。

- 5. 返回：use_facet<collate<charT>>(*this).compare(s1.data(), s1.data() + s1.size(), s2.data(), s2.data() + s2.size()) < 0

- 6. [示例：字符串向量 v 可以简单地通过（28.7.1，26.3.11）根据 locale loc 中的排序规则进行排序：]

```
std::sort(v.begin(), v.end(), loc);
— end example]
```

### 25.3.1.5 locale 静态成员 [locale.statics]

```
static locale global(const locale& loc);
```

- 1 将全局区域设置设置为其参数。

- 2 效果：导致以后对构造函数 locale() 的调用返回参数的副本。如果参数有名称，则执行 setlocale(LC_ALL, loc.name().c_str())；否则，对 C 区域设置的影响（如果有）由实现定义。除了 locale::global() 之外，没有库函数会影响 locale() 返回的值。[注意：调用 setlocale 时的数据竞争注意事项请参见 25.5。— 结束注意]

- 3 返回：locale() 的先前值。

```
static const locale& classic();
```

- 4 "C" 区域设置。

- 5 返回：实现经典 "C" 区域设置语义的 locale，等效于 locale("C") 的值。

- 6 备注：此 locale、其方面及其成员函数随时间不变。

## 25.3.2 locale 全局 [locale.global.templates]

```
template <class Facet> const Facet& use_facet(const locale& loc);
```

- 1 要求：Facet 是一个方面类，其定义包含 25.3.1.1.2 中定义的公共静态成员 id。

- 2 返回：对 loc 中相应方面的引用（如果存在）。

- 3 抛出：如果 has_facet<Facet>(loc) 为 false，则抛出 bad_cast。

- 4 备注：返回的引用在任何 loc 副本存在期间至少保持有效。

```
template <class Facet> bool has_facet(const locale& loc) noexcept;
```

- 5 返回：如果请求的方面存在于 loc 中，则返回 true；否则返回 false。

## 25.3.3 便捷接口 [locale.convenience]

### 25.3.3.1 字符分类 [classification]

```
template <class charT> bool isprint(charT c, const locale& loc);
template <class charT> bool isspace(charT c, const locale& loc);
template <class charT> bool iscntrl(charT c, const locale& loc);
template <class charT> bool isupper(charT c, const locale& loc);
template <class charT> bool islower(charT c, const locale& loc);
template <class charT> bool isalpha(charT c, const locale& loc);
template <class charT> bool isdigit(charT c, const locale& loc);
template <class charT> bool ispunct(charT c, const locale& loc);
template <class charT> bool isxdigit(charT c, const locale& loc);
template <class charT> bool isalnum(charT c, const locale& loc);
template <class charT> bool isgraph(charT c, const locale& loc);
template <class charT> bool isblank(charT c, const locale& loc);
```

- 1 这些函数中的每一个 isF 都返回表达式的结果：

use_facet<ctype<charT>>(loc).is(ctype_base::F, c)

其中 F 是与该函数对应的 ctype_base::mask 值（25.4.1）。

### 25.3.3.2 转换

### 25.3.3.2.1 字符转换

```
template <class charT> charT toupper(charT c, const locale& loc);
```

- 1 返回：use_facet<ctype<charT>>(loc).toupper(c)。

```
template <class charT> charT tolower(charT c, const locale& loc);
```

- 2 返回：use_facet<ctype<charT>>(loc).tolower(c)。

## 25.4 标准区域设置类别

- 1 每个标准类别都包含一个方面家族。其中一些实现数据的格式化或解析，供标准或用户的 iostream 运算符 << 和 >> 使用，分别作为成员 put() 和 get()。每个此类成员函数都接受一个 ios_base& 参数，其成员 flags()、precision() 和 width() 指定相应数据的格式（30.5.3）。需要使用其他方面的函数会调用其成员 getloc() 来检索其中注入的 locale。格式方面使用字符参数 fill 在必要时填充指定宽度。

- 2 put() 成员不提供错误报告。（OutputIterator 参数的任何失败都可以从返回的迭代器中提取。）get() 成员接受一个 ios_base::iostate& 参数，其值被忽略，但在解析错误时设置为 ios_base::failbit。

- 3 在本节中，未指定一个虚函数是否调用另一个虚函数。

### 25.4.1 ctype 类别

```
namespace std {
class ctype_base {
public:
using mask = see below;

// numeric values are for exposition only.
static const mask space = 1 << 0;
static const mask print = 1 << 1;
static const mask cntrl = 1 << 2;
static const mask upper = 1 << 3;
static const mask lower = 1 << 4;
static const mask alpha = 1 << 5;
static const mask digit = 1 << 6;
static const mask punct = 1 << 7;
static const mask xdigit = 1 << 8;
static const mask blank = 1 << 9;
static const mask alnum = alpha | digit;
static const mask graph = alnum | punct;
};
}
```

- 1 类型 mask 是一种位掩码类型（20.4.2.1.4）。

