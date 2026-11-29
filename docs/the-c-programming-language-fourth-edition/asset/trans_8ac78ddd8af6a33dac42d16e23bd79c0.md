
这（必然）相当底层且高度依赖具体实现。在未仔细阅读系统文档并进行一些实验之前，不要使用 showmanyc()。

## 38.6.1 输出流与缓冲区

ostream 提供了一些操作，用于按照约定（§38.4.2）和显式格式指令（§38.4.5）将各种类型的值转换为字符序列。此外，ostream 还提供了一些直接与其 streambuf 打交道的操作：

```cpp
template<typename C, typename Tr = char_traits<C>>
class basic_ostream : virtual public basic_ios<C,Tr> {
public:
    // ...
    explicit basic_ostream(basic_streambuf<C,Tr> * b);
    pos_type tellp();
    // get current position
    basic_ostream& seekp(pos_type);
    // set current position
    basic_ostream& seekp(off_type, ios_base::seekdir);
    // set current position
    basic_ostream& flush();
    // empty buffer (to real destination)
    basic_ostream& operator<<(basic_streambuf<C,Tr> * b); // write from b
};
```

basic_ostream 的函数会覆盖 basic_ostream 的 basic_ios 基类中的对应函数。

构造 ostream 时需要一个 streambuf 参数，它决定了写入的字符如何处理以及最终去往何处。例如，ostringstream（§38.2.2）或 ofstream（§38.2.1）是通过用合适的 streambuf（§38.6）初始化 ostream 来创建的。

seekp() 函数用于定位 ostream 以便写入。后缀 p 表示这是用于将字符放入流中的位置。除非流附加到定位有意义的东西（例如文件），否则这些函数没有效果。pos_type 表示文件中的字符位置，off_type 表示相对于 ios_base::seekdir 所指示点的偏移。

流位置从 0 开始，因此我们可以把文件看作一个包含 n 个字符的数组。例如：

```cpp
int f(ofstream& fout) // fout refers to some file
{
    fout << "0123456789";
    fout.seekp(8); // 8 from beginning
    fout << '#';
    // add "#" and move position (+1)
    fout.seekp(-4,ios_base::cur); // 4 backward
    fout << '*'; // add '*' and move position (+1)
}
```

如果文件最初为空，我们得到：

01234*67#9

对于普通的 **istream** 或 **ostream**，没有类似的方式对其元素进行随机访问。试图定位到文件开头之前或末尾之后，通常会使流进入 **bad()** 状态（§38.4.4）。然而，某些操作系统具有行为不同的操作模式（例如，定位可能会调整文件大小）。

**flush()** 操作允许用户清空缓冲区，而无需等待溢出。

可以使用 << 将 **streambuf** 直接写入 **ostream**。这主要对 I/O 机制的实现者很方便。

## 38.6.2 输入流与缓冲区

**istream** 提供了一些操作，用于读取字符并将它们转换为各种类型的值（§38.4.1）。此外，**istream** 还提供了一些直接与其 **streambuf** 打交道的操作：

```cpp
template<typename C, typename Tr = char_traits<C>>
class basic_istream : virtual public basic_ios<C,Tr> {
public:
    // ...
    explicit basic_istream(basic_streambuf<C,Tr>* b);
    pos_type tellg();
    // get current position
    basic_istream& seekg(pos_type);
    // set current position
    basic_istream& seekg(off_type, ios_base::seekdir);
    // set current position
    basic_istream& putback(C c);
    // put c back into the buffer
    basic_istream& unget();
    // put back most recent char read
    int_type peek();
    // look at next character to be read
    int sync();
    // clear buffer (flush)
    basic_istream& operator>>(basic_streambuf<C,Tr>* b); // read into b
    basic_istream& get(basic_streambuf<C,Tr>& b, C t = Tr::newline());
    streamsize readsome(C* p, streamsize n);
    // read at most n char
};
```

basic_istream 的函数会覆盖 basic_istream 的 basic_ios 基类中的对应函数。

定位函数的工作方式类似于其 ostream 对应函数（§38.6.1）。后缀 g 表示这是用于从流中获取字符的位置。需要 p 和 g 后缀，因为我们可以创建一个同时派生自 istream 和 ostream 的 iostream，而这样的流需要同时跟踪一个获取位置和一个放入位置。

putback() 函数允许程序将一个字符“放回”istream，使其成为下一个读取的字符。unget() 函数将最近读取的字符放回。遗憾的是，回退输入流并不总是可能的。例如，试图回退到第一个读取字符之前将设置 ios_base::failbit。可以保证的是，在成功读取后你可以回退一个字符。peek() 函数读取下一个字符，并且将该字符留在 streambuf 中，以便可以再次读取。因此，c=peek() 在逻辑上等价于 (c=get(),unget(),c)。设置 failbit 可能会触发异常（§38.3）。

刷新 istream 使用 sync() 完成。这并不总能正确完成。对于某些类型的流，我们不得不从真实源重新读取字符——而这并不总是可能或可取的（例如，对于附加到网络的流）。因此，如果成功，sync() 返回 0。如果失败，它会设置 ios_base::badbit（§38.4.4）并返回 –1。设置 badbit 可能会触发异常（§38.3）。对附加到 ostream 的缓冲区调用 sync() 会将缓冲区刷新到输出。

直接从 streambuf 读取的 >> 和 get() 操作主要对 I/O 设施的实现者有用。

readsome() 函数是一个底层操作，允许用户窥视流以查看是否有任何字符可供读取。当不希望等待输入（例如来自键盘的输入）时，这可能最有用。另见 in_avail()（§38.6）。

## 38.6.3 缓冲区迭代器

在 <iterator> 中，标准库提供了 istreambuf_iterator 和 ostreambuf_iterator，允许用户（主要是某种新 iostream 的实现者）遍历流缓冲区的内容。特别是，这些迭代器被广泛用于 locale facets（第 39 章）。

### 38.6.3.1 istreambuf_iterator

istreambuf_iterator 从流缓冲区读取字符流：

```cpp
template<typename C, typename Tr = char_traits<C>> // §iso.24.6.3
class istreambuf_iterator
    :public iterator<input_iterator_tag, C, typename Tr::off_type ,
        /*unspecified*/, C> {
public:
    using char_type = C;
    using traits_type = Tr;
    using int_type = typename Tr::int_type;
    using streambuf_type = basic_streambuf<C,Tr>;
    using istream_type = basic_istream<C,Tr>;
    // ...
};
```

迭代器基类的 reference 成员未被使用，因此保持未指定。

如果你将 istreambuf_iterator 用作输入迭代器，其效果类似于其他输入迭代器：可以使用 c=*p++ 从输入读取字符流；istreambuf_iterator<C,Tr>（§iso.24.6.3）

| 表达式 | 说明 |
|---|---|
| `istreambuf_iterator p {};` | p 是流结束迭代器；noexcept；constexpr |
| `istreambuf_iterator p {p2};` | 复制构造函数；noexcept |
| `istreambuf_iterator p {is};` | p 是 is.rdbuf() 的迭代器；noexcept |
| `istreambuf_iterator p {psb};` | p 是指向 istreambuf *psb 的迭代器；noexcept |
| `istreambuf_iterator p {nullptr};` | p 是流结束迭代器 |
| `istreambuf_iterator p {prox};` | p 指向 prox 所指定的 istreambuf；noexcept |
| `p.~istreambuf_iterator()` | 析构函数 |
| `c=*p` | c 是 streambuf 的 sgetc() 返回的字符 |
| `p->m` | *p 的成员 m，如果它是一个类对象 |
| `p=++p` | streambuf 的 sbumpc() |
| `prox=p++` | 令 prox 指定与 p 相同的位置；然后 ++p |
| `p.equal(p2)` | p 和 p2 是否都（或都不）处于流结束 |
| `p==p2` | `p.equal(p2)` |
| `p!=p2` | `!p.equal(p2)` |

注意，在比较 istreambuf_iterators 时任何试图取巧的做法都会失败：在输入进行期间，你不能依赖两个迭代器指向同一个字符。

### 38.6.3.2 ostreambuf_iterator

ostreambuf_iterator 将字符流写入 ostream_buffer：

```cpp
template<typename C, typename Tr = char_traits<C>> // iso.24.6.4
class ostreambuf_iterator
    :public iterator<output_iterator_tag, void, void, void, void> {
public:
    using char_type = C;
    using traits_type = Tr;
    using streambuf_type = basic_streambuf<C,Tr>;
```
