

## § 22.3.1

```cpp
class facet;
class id;
typedef int category;
static const category // values assigned here for exposition only
none = 0,
collate = 0x010, ctype = 0x020,
monetary = 0x040, numeric = 0x080,
time = 0x100, messages = 0x200,
all = collate | ctype | monetary | time | messages;
// construct/copy/destroy:
// locale() noexcept;
locale(const locale& other) noexcept;
explicit locale(const char* std_name);
explicit locale(const string& std_name);
explicit locale(const locale& other, const char* std_name, category);
locale(const locale& other, const string& std_name, category);
template <class Facet> locale(const locale& other, Facet* f);
locale(const locale& other, const locale& one, category);
~locale(); // not virtual
const locale& operator=(const locale& other) noexcept;
template <class Facet> locale combine(const locale& other) const;
// locale operations:
basic_string<char> name() const;
bool operator==(const locale& other) const;
bool operator!=(const locale& other) const;
template <class charT, class traits, class Allocator>
bool operator()(const basic_string<charT, traits, Allocator>& s1,
const basic_string<charT, traits, Allocator>& s2) const;
// global locale objects:
static locale global(const locale&);
static const locale& classic();
};
```

1 类 locale 实现一个按 facet 类型索引的类型安全多态 facet 集合。换句话说，facet 具有双重角色：从某一意义上说，它只是一个类接口；同时，它也是 locale 的 facet 集合的一个索引。

2 访问 locale 的 facets 通过两个函数模板，use_facet<> 和 has_facet<>。

3 [示例：一个 iostream 的 operator<< 可能这样实现

```cpp
template <class charT, class traits>
basic_ostream<charT, traits>&
operator<< (basic_ostream<charT, traits>& s, Date d) {
typename basic_ostream<charT, traits>::sentry cerberos(s);
if (cerberos) {
ios_base::iostate err = ios_base::iostate::goodbit;
tm tmbf; d.extract(tmbf);
use_facet< time_put<charT, ostreambuf_iterator<charT, traits> > > (
    s.getloc())::put(s, s.fill(), err, &buf, '*');
s.setstate(err);    // might throw
}
return s;
}
```

237) 注意，在对 put 的调用中，流被隐式转换为 ostreambuf_iterator<charT, traits>。

— 示例结束]

4 在对 use_facet<Facet>(loc) 的调用中，类型参数选择一个 facet，从而使命名类型的所有成员可用。如果 Facet 不在 locale 中，则抛出标准异常 bad_cast。C++ 程序可以使用函数模板 has_facet<Facet>() 检查 locale 是否实现某个特定 facet。用户定义的 facet 可以安装在 locale 中，并与标准 facet 以相同方式使用（22.4.8）。

5 [注意：所有 locale 语义都通过 use_facet<> 和 has_facet<> 访问，但以下情况除外：
— 提供了成员操作符模板 operator() (const basic_string<charT, T, A>&)，以便 locale 可用作标准集合的谓词参数，用于对字符串进行排序。
— 为传统的 ctype 函数（如 isdigit() 和 isspace()）提供了方便的全局接口，因此给定一个 locale 对象 loc，C++ 程序可以调用 isspace(c, loc)。（这有助于升级现有的提取器（27.7.2.2）。）— 注意结束]

6 一旦通过调用 use_facet<> 从 locale 对象获得一个 facet 引用，该引用仍可使用，并且其成员函数的结果可以被缓存和重复使用，只要某个 locale 对象引用该 facet。

7 在对同一 locale 中安装的 facet 对象的 locale facet 成员函数进行连续调用时，返回的结果应当相同。

8 从名称字符串（例如 "POSIX"）或由两个命名 locale 的部分构造的 locale 具有一个名称；其他所有 locale 则没有。命名 locale 可以相互比较相等性；未命名的 locale 仅与其自身（副本）相等。对于未命名的 locale，locale::name() 返回字符串 "*"。

9 整个程序是只有一个全局 locale 对象，还是每个线程有一个全局 locale 对象，由实现定义。实现应为每个线程提供一个全局 locale 对象。如果整个程序只有一个全局 locale 对象，则实现不要求避免对其的数据竞争（17.6.5.9）。

### 22.3.1.1 locale 类型 [locale.types]

### 22.3.1.1.1 类型 locale::category [locale.category]

```cpp
typedef int category;
```

1 有效的类别值包括 locale 成员位掩码元素 collate、ctype、monetary、numeric、time 和 messages，每个元素代表一个单一的 locale 类别。此外，locale 成员位掩码常量 none 被定义为零且不代表任何类别。locale 成员位掩码常量 all 被定义为使表达式
(collate | ctype | monetary | numeric | time | messages | all) == all
为真，并表示所有类别的并集。此外，表达式 (X | Y)，其中 X 和 Y 各代表一个单一类别，表示这两个类别的并集。

2 期望类别参数的 locale 成员函数需要上述定义的类别值之一，或两个或多个此类值的并集。这样的类别值标识一组 locale 类别。每个 locale 类别反过来标识一组 locale facet，包括至少表 81 中所示的那些。

表 81 — locale 类别 facet

| 类别 | 包含的 facet |
| :--- | :--- |
| collate | collate<char>, collate<wchar_t> |
| ctype | ctype<char>, ctype<wchar_t> codecvt<char, char, mbstate_t> codecvt<char16_t, char, mbstate_t> codecvt<char32_t, char, mbstate_t> codecvt<wchar_t, char, mbstate_t> |
| monetary | moneypunct<char>, moneypunct<wchar_t> money_punct<char, true>, money_punct<wchar_t, true> money_get<char>, money_get<wchar_t> money_put<char>, money_put<wchar_t> |
| numeric | numpunct<char>, numpunct<wchar_t> num_get<char>, num_get<wchar_t> num_put<char>, num_put<wchar_t> |
| time | time_get<char>, time_get<wchar_t> time_put<char>, time_put<wchar_t> |
| messages | messages<char>, messages<wchar_t> |

3 对于任何构造的或由 locale::classic() 返回的 locale，以及表 81 中所示的任何 facet Facet，has_facet<Facet>(loc) 为真。每个接受 locale::category 参数的 locale 成员函数都对相应的 facet 集合进行操作。

4 实现必须提供被识别为类别成员的 facet 模板的那些特化，以及表 82 中所示的那些。

5 提供的 facet num_get<charT> 和 num_put<charT> 的成员实现仅对类型 numpunct<charT> 和 ctype<charT> 的 facet F 调用 use_facet<F>(1)，并且对于 locale 1，使用通过在这些函数的 ios_base& 参数上调用成员 getloc() 获得的值。

6 在 facet 声明中，名为 InputIterator 或 OutputIterator 的模板形式参数分别表示满足输入迭代器或输出迭代器要求的参数的所有可能特化（24.2）。名为 C 的模板形式参数表示包含 char、wchar_t 以及任何其他满足字符要求的实现定义字符类型的集合，这些字符类型可用于实例化任何 iostream 组件。名为 International 的模板形式参数表示对 bool 参数的所有可能特化。

### 22.3.1.1.2 类 locale::facet

```cpp
namespace std {
class locale::facet {
protected:
explicit facet(size_t refs = 0);
virtual ~facet();
facet(const facet&) = delete;
void operator=(const facet&) = delete;
};
}
```

表 82 — 必需的特化

| 类别 | 包含的 facet |
| :--- | :--- |
| collate | collate_byname<char>, collate_byname<wchar_t> |
| ctype | ctype_byname<char>, ctype_byname<wchar_t> codecvt_byname<char, char, mbstate_t> codecvt_byname<char16_t, char, mbstate_t> codecvt_byname<char32_t, char, mbstate_t> codecvt_byname<wchar_t, char, mbstate_t> |
| monetary | moneypunct_byname<char, International> money_punct_byname<wchar_t, International> money_get<char, InputIterator> money_put<char, OutputIterator> |
| numeric | numpunct_byname<char>, numpunct_byname<wchar_t> num_get<char, InputIterator>, num_put<char, OutputIterator> |
| time | time_get<char, InputIterator> time_get_byname<char, InputIterator> time_get<wchar_t, InputIterator> time_get_byname<wchar_t, InputIterator> time_put<char, OutputIterator> time_put_byname<char, OutputIterator> time_put<wchar_t, OutputIterator> time_put_byname<wchar_t, OutputIterator> |
| messages | messages_byname<char>, messages_byname<wchar_t> |

1 本节中要求为 facet 的模板参数是声明中名为 Facet 的那些。程序将不是 facet 的类型，或指向 volatile 限定 facet 的类型，作为（显式或推导的）模板参数传递给期望 facet 的 locale 函数，则该程序格式错误。const 限定的 facet 是任何期望 Facet 模板参数的 locale 函数的有效模板实参。

2 构造函数的 refs 参数用于生存期管理。
— 对于 refs == 0，当包含该 facet 的最后一个 locale 对象被销毁时，实现执行 delete static_cast<locale::facet*>(f)（其中 f 是指向 facet 的指针）；对于 refs == 1，实现永远不会销毁该 facet。

3 本节中定义的所有 facet 的构造函数都接受这样的参数，并将其传递给其 facet 基类构造函数。本节中定义的所有一参构造函数都是 explicit 的，防止它们参与自动转换。

4 对于某些标准 facet，一个标准的 "..._byname" 类（从其派生）实现了与 locale(const char*) 构造的同名 locale 的该 facet 等效的虚函数语义。每个这样的 facet 都提供一个接受 const char* 参数（用于命名 locale）和一个 refs 参数（传递给基类构造函数）的构造函数。每个这样的 facet 还提供一个接受 string 参数 str 和一个 refs 参数的构造函数，其效果与使用两个参数 str.c_str() 和 refs 调用第一个构造函数相同。如果某个 facet 没有 "..._byname" 版本，则基类本身通过引用其他 facet 来实现命名 locale 语义。

### 22.3.1.1.3 类 locale::id [locale.id]

```cpp
namespace std {
class locale::id {
```

