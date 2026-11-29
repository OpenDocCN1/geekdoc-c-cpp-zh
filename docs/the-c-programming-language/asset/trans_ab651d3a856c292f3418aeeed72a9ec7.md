

## 38.6.2.1 `basic_iostream`

```cpp
streamsize readsome(C* p, streamsize n); // read at most n char
};
```

`basic_iostream` 的函数会覆盖其 `basic_ios` 基类中的对应函数。

定位函数的工作方式与其 `ostream` 中的对应函数相同（§38.6.1）。`g` 后缀表示该位置用于从流中`获取`字符。之所以需要 `p` 和 `g` 后缀，是因为我们可以创建一个同时派生自 `istream` 和 `ostream` 的 `iostream`，而这样的流需要同时跟踪一个获取位置和一个写入位置。

`pubback()` 函数允许程序把一个字符“放回”`istream`，使其成为下一个被读取的字符。`unget()` 函数则把最近读取的字符放回。遗憾的是，回退输入流并不总是可行的。例如，试图回退到第一个已读取字符之前会设置 `ios_base::failbit`。可以保证的是，在一次成功读取之后你可以回退一个字符。`peek()` 函数读取下一个字符，同时把该字符留在 `streambuf` 中，以便再次读取。因此，`c=peek()` 在逻辑上等价于 `(c=get(),unget(),c)`。设置 `failbit` 可能会触发异常（§38.3）。

刷新 `istream` 使用 `sync()` 完成。这并不总能正确完成。对于某些类型的流，我们不得不从真正的源重新读取字符——而这并不总是可行或可取的（例如，对于连接到网络的流）。因此，`sync()` 成功时返回 0。如果失败，它会设置 `ios_base::badbit`（§38.4.4）并返回 -1。设置 `badbit` 可能会触发异常（§38.5）。对附加到 `ostream` 的缓冲区调用 `sync()` 会把该缓冲区刷新到输出。

直接从 `streambuf` 读取的 `>>` 和 `get()` 操作主要对 `I/O` 设施的实现者有用。

`readsome()` 函数是一个低层操作，允许用户窥视一个流，看看是否有可供读取的字符。当不希望等待输入（比如来自键盘的输入）时，这最为有用。另见 `in_avail()`（§38.6）。

## 38.6.3 **缓冲区迭代器**

在 `<iterator>` 中，标准库提供了 `istreambuf_iterator` 和 `ostreambuf_iterator`，允许用户（主要是某种新 `iostream` 的实现者）遍历流缓冲区的内容。特别地，这些迭代器被 `locale` 刻面广泛使用（第 39 章）。

### 38.6.3.1 **istreambuf_iterator**

`istreambuf_iterator` 从 `istream_buffer` 读取字符流：

```cpp
template<typename T, typename Tr=char, traits<C>> // §10.2.6.3
class Istreambuf_Iterator
    :public Iterator<Input_Iterator_tag, C, typename Tr::off_type, P_unspecifiedP, C> {
public:
    using char_type = C;
    using traits_type = Tr;
    using int_type = typename Tr::int_type;
    using streambuf_type = basic_streambuf<C,Tr>;
    using istream_type = basic_istream<C,Tr>;
    // ...
};
```

*iterator* 基类的 *reference* 成员未被使用，因此保持未指定。

如果你把 *istreambuf_iterator* 用作输入迭代器，其效果与其他输入迭代器相同：可以使用 c==*p++ 从输入中读取字符流：

| **istreambuf_iterator\<C,Tr\>** | **效果** | **备注** |
|---|---|---|
| `istreambuf_iterator p({});` | p 是一个流结束迭代器 | noexcept, constexpr |
| `istreambuf_iterator p(p2);` | 拷贝构造函数 | noexcept |
| `istreambuf_iterator p(is);` | p 是针对 **is.rdbuf()** 的迭代器 | noexcept |
| `istreambuf_iterator p(psb);` | p 是针对 **istreambuf** *psb* 的迭代器 | noexcept |
| `istreambuf_iterator p(nullptr);` | p 是一个流结束迭代器 | |
| `istreambuf_iterator p(prox);` | p 指向 **prox** 所指定的 *istreambuf* | noexcept |
| `p.~istreambuf_iterator()` | 析构函数 | |
| `c=*p` | c 是 *streambuf* 的 *sgetc()* 返回的字符 | |
| `p->m` | **\*p** 的成员 **m**，前提是该对象是类对象 | |
| `p=++p` | *streambuf* 的 *sbumpc()* | |
| `prox=++p` | 令 **prox** 指定与 **p** 相同的位置；然后 **++p** | |
| `p.equal(p2)` | **p** 和 **p2** 是否都（或都不）处于流结束位置 | |
| `p==p2` | p.**equal**(p2) | |
| `p1==p2` | p1.**equal**(p2) | |

注意，在比较 *istreambuf_iterators* 时任何自作聪明的做法都会失败：你不能指望在输入进行过程中两个迭代器指向同一个字符：

### 38.6.3.2 *ostreambuf_iterator*

*ostreambuf_iterator* 把字符流写入 *ostream_buffer*：

```cpp
template<typename C, typename Tr = char_traits<C>> // §10.2.4.6.4
class ostreambuf_iterator
:public iterator<output_iterator_tag, void, void, void, void> {
public:
using char_type = C;
using traits_type = Tr;
using streambuf_type = basic_streambuf<C,Tr>;
using ostream_type = basic_ostream<C,Tr>;
// ...
};
```

从大多数方面看，*ostreambuf_iterator* 的操作都很古怪，但最终效果是：如果你把它用作输出迭代器，其效果与其他输出迭代器相同：可以使用 \*p++=c 把字符流写入输出：

| **ostreambuf_iterator\<C,Tr\>** | **效果** | **备注** |
|---|---|---|
| `ostreambuf_iterator p(os);` | p 是针对 **os.rdbuf()** 的迭代器 | noexcept |
| `ostreambuf_iterator p(psb);` | p 是针对 **ostreambuf** *psb* 的迭代器 | noexcept |
| `p=c` | 如果 `p.failed()`，则调用 `ostreambuf` 的 `sputc(c)` | |
| `*p` | 什么也不做 | |
| `++p` | 什么也不做 | |
| `p++` | 什么也不做 | |
| `p.failed()` | 对 `p` 的 streambuf 调用 `sputc()` 是否已到达 `eof`？ | noexcept |

## 38.7 建议

- [1] 为具有有意义文本表示的值的用户定义类型定义 `<<` 和 `>>`；§38.1、§38.4.1、§38.4.2。
- [2] 正常输出使用 `cout`，错误使用 `cerr`；§38.1。
- [3] 有用于普通字符和宽字符的 `iostreams`，你也可以为任意种类的字符定义 `iostream`；§38.1。
- [4] 标准 I/O 流、文件和 `strings` 都有标准的 `iostreams`；§38.2。
- [5] 不要试图复制文件流；§38.2.1。
- [6] 二进制 I/O 是特定于系统的；§38.2.1。
- [7] 使用前记得检查文件流是否已附加到文件；§38.2.1。
- [8] 优先使用 `ifstreams` 和 `ofstreams`，而不是通用的 `fstream`；§38.2.1。
- [9] 使用 `stringstreams` 进行内存中的格式化；§38.2.2。
- [10] 使用异常来捕获罕见的 `bad()` I/O 错误；§38.3。
- [11] 使用流状态 `fail` 来处理可能可恢复的 I/O 错误；§38.3。
- [12] 添加新的 `<<` 和 `>>` 运算符时，你不需要修改 `istream` 或 `ostream`；§38.4.1。
- [13] 实现 `iostream` 的原语操作时，使用 `sentry`；§38.4.1。
- [14] 优先使用格式化输入，而不是非格式化的低层输入；§38.4.1。
- [15] 输入到 `strings` 不会溢出；§38.4.1。
- [16] 使用 `get()`、`getline()` 和 `read()` 时要小心终止条件；§38.4.1。
- [17] 默认情况下 `>>` 会跳过空白字符；§38.4.1。
- [18] 你可以定义一个 `<<`（或 `>>`），使其根据第二个操作数表现出虚函数的行为；§38.4.2.1。
- [19] 控制 I/O 时优先使用操纵符而不是状态标志；§38.4.3。
- [20] 如果你想混用 C 风格的 I/O 和 `iostream` I/O，使用 `sync_with_stdio(true)`；§38.4.4。
- [21] 使用 `sync_with_stdio(false)` 来优化 `iostreams`；§38.4.4。
- [22] 对用于交互式 I/O 的流使用 `tied()`；§38.4.4。
- [23] 使用 `imbue()` 让 `iostream` 反映 `locale` 的“文化差异”；§38.4.4。
- [24] `width()` 设置仅适用于紧接着的下一次 I/O 操作；§38.4.5.1。
- [25] `precision()` 设置适用于其后的所有浮点输出操作；§38.4.5.1。
- [26] 浮点格式设置（例如 `scientific`）适用于其后的所有浮点输出操作；§38.4.5.2。
- [27] 使用带参数的标准操纵符时，要 `#include <iostream>`；§38.4.5.2。
- [28] 你几乎从不需要 `flush()`；§38.4.5.2。

