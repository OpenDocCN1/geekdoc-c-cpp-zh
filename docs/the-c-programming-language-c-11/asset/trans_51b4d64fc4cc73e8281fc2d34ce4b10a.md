

| regex_token_iterator (§iso.28.12.2) | |
|---|---|
| regex_token_iterator p {}; | p 是序列末尾 |
| regex_token_iterator p (b,e,pat,x,flags); | x 列出要包含在迭代中的子匹配索引，或 0（表示“整个匹配”），或 -1（表示“将每个未匹配的字符序列表示为子匹配”）；x 可以是 int、initializer_list<int> 或 const int (&sub_match)[N]，p 使用这些参数初始化 |
| regex_token_iterator p (b,e,pat,x); | (b,e,pat,x,regex_constants::match_default) |
| regex_token_iterator p (b,e,pat); | p 使用 (b,e,pat,0,regex_constants::match_default) 初始化 |
| regex_token_iterator p {q}; | 拷贝构造函数（无移动构造函数） |
| p.~regex_token_iterator() | 析构函数：释放所有资源 |
| p=q | 拷贝赋值（无移动赋值） |
| p==q | p 是否指向与 q 相同的子匹配？ |
| p!=q | !(p==q) |
| c=*p | c 是当前子匹配 |
| x->m | x->(*p).m |
| ++p | 使 p 指向其模式的下一次出现 |
| q=p++ | q=p，然后 ++p |

x 参数列出要包含在迭代中的子匹配。例如（迭代匹配 1 和 3）：

```cpp
void test1()
{
    string input {"aa::bb:cc::dd:ee::ff"};
    regex pat {R"((\w+)([:;]+)?(\w+)?)"};
    sregex_token_iterator end {};
    for (sregex_token_iterator p{input.begin(),input.end(),pat,{1,3}}; p!=end; ++p)
        cout << *p << '\n';
}
```

这将产生以下输出：

- aa
- bb
- cc
- dd
- ee
- ff

-1 选项基本上通过将每个不匹配的字符序列表示为子匹配来反转报告匹配的策略。这通常被称为标记分割（即将字符流拆分为标记），因为当您的模式匹配标记分隔符时，选项 -1 会留下标记。例如：

```cpp
void test2()
{
    string s ("1.2, 3,4,5, 6,7");        // input
    regex pat (R"(\s*[,;]\s*)");         // use comma as token separator
    copy(sregex_token_iterator(s.begin(),s.end(),pat,-1),
         sregex_token_iterator(),
         ostream_iterator<string>(cout,"\n"));
}
```

输出如下：

- 1
- 2
- 3
- 4
- 5
- 6
- 7

这也可以使用显式循环等价地编写：

```cpp
void test3()
{
    sregex_token_iterator end {};
    for (sregex_token_iterator p (s.begin(),s.end(),pat,-1); p!=end; ++p)
        cout << *p << '\n';
}
```

### 37.5 regex_traits

regex_traits<T> 表示字符类型、字符串类型和区域设置之间的对应关系，以满足 regex 实现者的需求：

```cpp
template<class C>
struct regex_traits {
    public:
        using char_type = C;
        using string_type = basic_string<char_type>;
        using locale_type = locale;
        using char_class_type = /* implementation-defined bitmask type */;
        // ... 
    };
```

标准库提供了 regex_traits<char> 和 regex_traits<wchar_t> 的特化版本。

| regex_traits<C> 操作 (§iso.28.7) | |
|---|---|
| regex_traits tr (); | 创建一个默认的 regex_traits<C> |
| n=length(p) | n 是 C 风格字符串 p 中的字符数； |
| m=char_traits<C>::length(); static | m=char_traits<C>::length(); static |
| c2=tr.translate(c) | c2=c，即无操作 |
| c2=tr.translate_nocase(c) | 使用 facet<ctype<C>>(getloc()).tolower(c); §39.4.5 |
| s=tr.transform(b,e) | s 是一个可用于比较 [b,e) 与其他字符串的字符串；§39.4.1 |
| s=tr.transform_primary(b,e) | s 是一个可用于比较 [b,e) 与其他字符串的字符串；忽略大小写；§39.4.1 |
| s=tr.lookup_collatename(b,e) | s 是名为 [b,e) 的排序元素的字符串名称，或空字符串 |
| m=tr.lookup_classname(b,e,ign) | m 是名为 [b,e) 的字符分类的分类掩码的字符串名称；如果 ign==true 则忽略大小写 |
| m=tr.lookup_classname(b,e) | m=tr.lookup_classname(b,e,false) |
| tr.istype(c,m) | c 是否被分类为？m 是 class_type |
| i=tr.value(c,b) | i 是 c 在基数 b 下表示的整数值；b 必须是 8、10 或 16 |
| loc2=tr.imbue(loc) | 将 tr 的区域设置为 loc；loc2 是 tr 的先前区域设置 |
| loc=tr.getloc() | loc 是 tr 的区域设置 |

变换用于在模式匹配实现中生成用于快速比较的字符串。分类名称是 §37.1.1 中列出的字符分类之一，例如 alpha、s 和 xdigit。

### 37.6 建议

- [1] 对于常规正则表达式用途，请使用 regex；§37.1。
- [2] 正则表达式表示法可以调整以匹配各种标准；§37.1.1, §37.2。
- [3] 默认正则表达式表示法是 ECMAScript 的表示法；§37.1.1。
- [4] 为了可移植性，请使用字符类表示法以避免非标准缩写；§37.1.1。
- [5] 要克制；正则表达式很容易成为只写语言；§37.1.1。
- [6] 除最简单的模式外，优先使用原始字符串字面量来表示模式；§37.1.1。
- [7] 请注意，\v 允许您用之前的子模式来表示子模式；§37.1.1。
- [8] 使用 ? 使模式“惰性”；§37.1.1, §37.2.1。
- [9] regex 可以使用 ECMAScript、POSIX、awk、grep 和 egrep 表示法；§37.2。
- [10] 保留模式字符串的副本以防需要输出它；§37.2。
- [11] 使用 regex_search() 查看字符流，使用 regex_match() 查找固定布局；§37.3.2, §37.3.1。

*此页故意留空*

## I/O 流

> 所见即所得。
> - Brian W. Kernighan

- 简介
- I/O 流层次结构
- 文件流；字符串流
- 错误处理
- I/O 操作
  - 输入操作；输出操作；操纵符；流状态；格式化
- 流迭代器
- 缓冲
  - 输出流和缓冲区；输入流和缓冲区；缓冲区迭代器
- 建议

### 38.1 简介

I/O 流库提供文本和数值的格式化和非格式化缓冲 I/O。

I/O 流设施的定义位于 <iostream>、<ostream> 等中；参见 §30.2。

ostream 将类型化对象转换为字符（字节）流：

![](img/998771956065977f4779cce408a47b13_1087_0.png)

istream 将字符（字节）流转换为类型化对象：

![](img/998771956065977f4779cce408a47b13_1088_0.png)

iostream 是既可以充当 istream 也可以充当 ostream 的流。图中的缓冲区是流缓冲区（streambufs；§38.6）。您需要它们来定义从 iostream 到新设备、文件或内存的映射。istream 和 ostream 上的操作在 §38.4.1 和 §38.4.2 中描述。

使用该库不需要了解实现流库所用的技术。因此，我仅介绍理解和使用 iostream 所需的一般概念。如果您需要实现标准流、提供新类型的流或提供新的区域设置，除了这里介绍的内容外，还需要标准副本、一本好的系统手册以及可运行代码的示例。

流 I/O 系统的关键组件可以图形化表示如下：

![](img/998771956065977f4779cce408a47b13_1088_1.png)

实心箭头表示“派生自”。虚线箭头表示“指向”。标记为 <> 的类是按字符类型参数化并包含区域设置的模板。

I/O 流操作：

- 类型安全且类型敏感
- 可扩展（当有人设计新类型时，可以添加匹配的 I/O 流运算符而无需修改现有代码）
- 区域设置敏感（第 39 章）
- 高效（尽管其潜力并不总能完全实现）
- 与 C 风格 stdio 互操作（§43.3）
- 包括格式化、非格式化和字符级操作

`basic_iostream` 基于 `basic_istream`（§38.6.2）和 `basic_ostream`（§38.6.1）定义：

```cpp
template<typename C, typename Tr = char_traits<C>>
class basic_ostream :
public basic_istream<C,Tr>, public basic_ostream<C,Tr> {
public:
    using char_type = C;
    using int_type = typename Tr::int_type;
    using pos_type = typename Tr::pos_type;
    using off_type = typename Tr::off_type;
    using traits_type = Tr;

    explicit basic_ostream(basic_streambuf<C,Tr>* sb);
    virtual ~basic_ostream();

protected:
    basic_ostream(const basic_ostream& rhs) = delete;
    basic_ostream(basic_ostream&& rhs);

    basic_ostream& operator=(const basic_ostream& rhs) = delete;
    basic_ostream& operator=(basic_ostream&& rhs);
    void swap(basic_ostream& rhs);
};
```

模板参数分别指定字符类型和用于操作字符的特性（§36.2.2）。

请注意，未提供拷贝操作：共享或克隆流相当复杂的状态将难以实现且使用成本高昂。移动操作旨在供派生类使用，因此为 `protected`。在不移动其定义派生类（例如 `fstream`）状态的情况下移动 `ostream` 会导致错误。

有三个标准流：

| | 标准 I/O 流 |
|---|---|
| cout | 标准字符输出（通常默认为屏幕） |
| cin | 标准字符输入（通常默认为键盘） |
| cerr | 标准字符错误输出（无缓冲） |
| clog | 标准字符错误输出（缓冲） |
| wcin | cin 的 wistream 版本 |
| wcout | cout 的 wostream 版本 |
| wcerr | cerr 的 wostream 版本 |
| wclog | clog 的 wostream 版本 |

<iosfwd> 中提供了流类型和流对象的前置声明。

