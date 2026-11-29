
## regex_token_iterator ($iso.28.12.2)

```
regex_token_iterator p {};
```

p 是序列尾

```
regex_token_iterator p {b,e,pat,x,flags};
```

x 列出要包含在迭代中的 sub_matches 的索引，或 0，表示

> “整个匹配”，或 -1，表示“将每个未匹配的字符序列表示为 sub_match”；

x 可以是 int、initializer_list<int>、const vector<int>& 或 const int (&sub_match)[N]

```
regex_token_iterator p {b,e,pat,x};
```

p 被初始化为

```
{b,e,pat,x,regex_constants::match_default}
```

```
regex_token_iterator p {b,e,pat};
```

p 被初始化为

```
{b,e,pat,0,regex_constants::match_default}
```

```
regex_token_iterator p {q};
```

复制构造函数（无移动构造函数）

```
p.~regex_token_iterator()
```

析构函数：释放所有资源

```
p=q
```

### 复制赋值（无移动赋值）

```
p==q
```

p 是否指向与 q 相同的 sub_match？

```
p!=q !(p==q)
```

```
c=*p
```

c 是当前 sub_match

```
x=p->m x=(*p).m
```

```
++p
```

使 p 指向 p 的模式的下一个出现

```
q=p++ q=p, then ++p
```

x 参数列出要包含在迭代中的 sub_matches。例如（迭代匹配 1 和 3）：

```
void test1()
{
    string input {"aa::bb cc::dd ee::ff"};
    regex pat {R"((\w+)([[:punct:]]+)(\w+)\s*)"};
    sregex_token_iterator end {};
    for (sregex_token_iterator p{input.begin(),input.end(),pat,{1,3}};
         p!=end; ++p)
        cout << *p << "\n";
}
```

这将给出以下输出：

aa
bb
cc
dd
ee
ff

-1 选项基本上颠倒了报告匹配的策略，将每个*不*匹配的字符序列表示为 **sub_match**。这通常称为*标记拆分*（即将字符流拆分为标记），因为当你的模式匹配标记分隔符时，选项 -1 会留下标记。例如：

```
void test2()
{
    string s {"1,2 , 3 ,4,5, 6 7"}; // input
    regex pat {R"(\s*,\s*)"}; // use comma as token separator
    copy(sregex_token_iterator{s.begin(),s.end(),pat,-1},
         sregex_token_iterator{},
         ostream_iterator<string>{cout,"\n"});
}
```

输出为：

1
2
3
4
5
6 7

这也可以等价地使用显式循环编写：

```
void test3()
{
    sregex_token_iterator end{};
    for (sregex_token_iterator p {s.begin(),s.end(),pat,-1}; p!=end; ++p)
        cout << *p << '\n';
}
```

## 37.5 regex_traits

`regex_traits<T>` 表示正则表达式实现者所需的字符类型、字符串类型和 locale 之间的对应关系：

```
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

标准库提供了特化 `regex_traits<char>` 和 `regex_traits<wchar_t>`。

### `regex_traits<C>` 操作（§iso.28.7）

| 操作 | 描述 |
|---|---|
| `regex_traits tr {};` | 构造默认的 `regex_traits<C>` |
| `n=length(p)` | n 是 C 风格字符串 p 中的字符数； |
| `n=char_traits<C>::length();` | 静态 |
| `c2=tr.translate(c)` | c2=c，即无操作 |
| `c2=tr.translate_nocase(c)` | `use_facet<ctype<C>>(getloc()).tolower(c)`；§39.4.5 |
| `s=tr.transform(b,e)` | s 是一个字符串，可用于将 [b:e) 与其他字符串进行比较；§39.4.1 |
| `s=tr.transform_primary(b,e)` | s 是一个字符串，可用于将 [b:e) 与其他字符串进行比较；忽略大小写；§39.4.1 |
| `s=tr.lookup_collatename(b,e)` | s 是名为 [b:e) 的排序元素的字符串名称，或空字符串 |
| `m=tr.lookup_classname(b,e,ign)` | m 是名为 [b:e) 的字符分类的分类掩码的字符串名称；如果 ign==true，则忽略大小写 |
| `m=tr.lookup_classname(b,e)` | m=tr.lookup_classname(b,e,false) |
| `tr.isctype(c,m)` | c 是否被分类为 m？m 是 class_type |
| `i=tr.value(c,b)` | i 是 c 在 b 进制下表示的整数值；b 必须是 8、10 或 16 |
| `loc2=tr.imbue(loc)` | 将 tr 的 locale 设置为 loc；loc2 是 tr 先前的 locale |
| `loc=tr.getloc()` | loc 是 tr 的 locale |

transform 用于在模式匹配实现中生成字符串以进行快速比较。

分类名称是 §37.1.1 中列出的字符分类之一，例如 alpha、s 和 xdigit。

## 37.6 建议

- [1] 对于正则表达式的大多数常规用途，使用 regex；§37.1。
- [2] 可以调整正则表达式表示法以匹配各种标准；§37.1.1，§37.2。
- [3] 默认的正则表达式表示法是 ECMAScript 的表示法；§37.1.1。
- [4] 为了可移植性，使用字符类表示法以避免非标准缩写；§37.1.1。
- [5] 保持克制；正则表达式很容易变成只写语言；§37.1.1。
- [6] 对于除最简单模式之外的所有模式，优先使用原始字符串字面量；§37.1.1。
- [7] 注意，\1 允许你根据先前的子模式来表示子模式；§37.1.1。
- [8] 使用 ? 使模式“懒惰”；§37.1.1，§37.2.1。
- [9] **regex** 可以使用 ECMAScript、POSIX、awk、grep 和 egrep 表示法；§37.2。
- [10] 保留模式字符串的副本，以防需要输出它；§37.2。
- [11] 使用 **regex_search()** 查看字符流，使用 **regex_match()** 查找固定布局；§37.3.2，§37.3.1。

本页故意留空

## 38 I/O 流

> 所见即所得。
>
> – Brian W. Kernighan

- 引言
- I/O 流层次结构
  - 文件流；字符串流
- 错误处理
- I/O 操作
  - 输入操作；输出操作；操纵符；流状态；格式化
- 流迭代器
- 缓冲
  - 输出流与缓冲区；输入流与缓冲区；缓冲区迭代器
- 建议

## 38.1 引言

I/O 流库提供文本和数值的格式化与非格式化缓冲 I/O。

I/O 流设施的定义位于 `<istream>`、`<ostream>` 等中；参见 §30.2。

ostream 将类型化对象转换为字符（字节）流：

类型化值：

字节序列：

'c'

123

ostream

"Somewhere"

(123,45)

流缓冲区

istream 将字符（字节）流转换为类型化对象：

类型化值：

字节序列：

'c'

123

istream

"Somewhere"

(123,45)

流缓冲区

iostream 是一种既可用作 istream 又可用作 ostream 的流。图中的缓冲区是流缓冲区（streambufs；§38.6）。你需要它们来定义从 iostream 到新型设备、文件或内存的映射。对 istream 和 ostream 的操作在 §38.4.1 和 §38.4.2 中描述。

使用库并不需要了解用于实现流库的技术。因此，我仅介绍理解和使用 iostream 所需的一般思想。如果你需要实现标准流、提供新类型的流或提供新的 locale，除了这里介绍的内容外，你还需要一份标准副本、一本好的系统手册以及可运行代码的示例。

流 I/O 系统的关键组件可以图示如下：

ios_base:

**basic_streambuf<>:**

- 与 locale 无关的格式状态
- 缓冲

**basic_ios<>:**

- 实际目标/源
- 依赖 locale 的格式状态
- 流状态
- 字符缓冲区

**basic_iostream<>:**

**locale:**

- 格式化（<<、>> 等）
- 格式信息
- 设置/清理

实线箭头表示“派生自”。虚线箭头表示“指向”。标有 <> 的类是以字符类型为参数并包含 locale 的模板。

I/O 流操作：

- 是类型安全且类型敏感的
- 可扩展（当某人设计新类型时，可以添加匹配的 I/O 流运算符而无需修改现有代码）
- 对 locale 敏感（第 39 章）
- 高效（尽管其潜力并不总能完全发挥）
- 与 C 风格 stdio 互操作（§43.3）
- 包括格式化、非格式化和字符级操作

basic_iostream 基于 basic_istream（§38.6.2）和 basic_ostream（§38.6.1）定义：

```
template<typename C, typename Tr = char_traits<C>>
class basic_iostream :
```
