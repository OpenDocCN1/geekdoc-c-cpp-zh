

```
void use(istream& is)
{
    io_guard guard(ios_base::badbit);
    // ... use is ...
}
catch (ios_base::badbit) {
    // ... bail out ...
}
}
```

我倾向于使用异常来处理那些我不期望能够从中恢复的 iostream 错误。这通常意味着所有 bad() 异常。

## 38.4 I/O 操作

I/O 操作的复杂性反映了传统、对 I/O 性能的需求以及人类期望的多样性。此处的描述基于常规英文小字符集（ASCII）。不同字符集和不同自然语言的处理方式在第 39 章中有描述。

### 38.4.1 输入操作

输入操作由 istream（§38.6.2）提供，位于 <istream> 中，除了读入字符串的操作；那些位于 <string> 中。basic_istream 主要旨在作为更具体输入类（如 istream 和 istringstream）的基类：

```
template<typename C, typename Tr = char_traits<C>>
class basic_istream : virtual public basic_ios<C,Tr> {
public:
    using char_type = C;
    using int_type = typename Tr::int_type;
    using pos_type = typename Tr::pos_type;
    using off_type = typename Tr::off_type;
    using traits_type = Tr;

    explicit basic_istream(basic_streambuf<C,Tr>* sb);
    virtual ~basic_istream(); // release all resources
class sentry;
protected:
    // move but no copy:
    basic_istream(const basic_istream& rhs) = delete;
    basic_istream(basic_istream&& rhs);
    basic_istream& operator=(const basic_istream& rhs) = delete;
    basic_istream& operator=(basic_istream&& rhs);
    ...
};
```

对于 istream 的用户来说，sentry 类是一个实现细节。它为标准库和用户定义的输入操作提供通用代码。需要首先执行的代码（“前缀代码”）——例如刷新绑定的流——作为 sentry 的构造函数提供。例如：

```
template<typename C, typename Tr = char_traits<C>>
basic_ostream<C,Tr>& basic_ostream<C,Tr>::operator<<(int i)
{
    sentry s(*this);
    if (s) { // check whether all is well for output to start
        setstate(failbit);
        return *this;
    }
    // ... output the int ...
    return *this;
}
```

sentry 由输入操作的实现者使用，而非其用户。

### 38.4.1.1 格式化输入

格式化输入主要由 >>（“输入”、“获取”或“提取”）运算符提供：

| | 格式化输入（§iso.27.7.2.2，§iso.21.4.8.9） |
|---|---|
| `in>>x` | 根据 x 的类型从 in 读入 x；x 可以是算术类型、指针、basic_string、valarray、basic_streambuf，或者用户提供了合适 operator>>() 的任何类型 |
| `getline(in,s)` | 从 in 读取一行到字符串 s |

内置类型“对 istream（和 ostream）是已知的”，因此如果 x 是内置类型，cin>>x 表示 cin.operator>>(x)。如果 x 是用户定义类型，cin>>x 表示 operator>>(cin,x)（§18.2.5）。也就是说，istream 输入是类型敏感的，固有的类型安全，并且可扩展。新类型的设计者可以在不直接访问 iostream 实现的情况下提供 I/O 操作。

如果函数指针是 >> 的目标，则该函数将以 istream 作为参数被调用。例如，cin>>pf 产生 pf(cin)。这是输入操纵符（如 skipws（§38.4.5.2））的基础。输出流操纵符比输入流操纵符更常见，因此该技术在 §38.4.3 中进一步说明。

除非另有说明，istream 操作返回其 istream 的引用，以便我们可以“链式”操作。例如：

```
template<typename T1, typename T2>
void read_pair(T1& x, T2& y)
{
    cin >> c1 >> x >> c2 >> y >> c3;
    if (c1!='{' || c2!=',' || c3!='}') // unrecoverable input format error
        cin.setstate(ios_base::badbit); // set badbit
    throw runtime_error("bad read of pair");
}
```

默认情况下 >> 跳过空白字符。例如：

```
for (int i; cin >> i; )
cout << i << "\n";
```

这将获取一系列由空白字符分隔的正整数，并逐行打印它们。可以使用 noskipws（§38.4.5.2）来禁止跳过空白字符。

输入操作不是虚函数。也就是说，用户不能执行 in->base（其中 base 是类层次结构）并自动将 >> 解析为对适当派生类的操作。但是，一个简单的技术可以实现该行为；参见 §38.4.2.1。此外，可以扩展此类方案以能够从输入流中读取基本上任意类型的对象；参见 §22.2.4。

### 38.4.1.2 非格式化输入

非格式化输入可用于对读取进行更精细的控制，并可能提高性能。非格式化输入的一个用途是实现格式化输入：

| 非格式化输入（§iso.27.7.2.3，§iso.27.7.2.3） | |
|---|---|
| `in.get()` | 从 in 读取一个字符并返回其整数值；文件结束时返回 EOF |
| `in.get(c)` | 从 in 读取一个字符到 c |
| `in.get(p,n,t)` | 从 in 最多读取 n 个字符到 [p:...)；将 t 视为终止符 |
| `in.get(p,n)` | `in.get(p,n,'\n')` |
| `in.getline(p,n,t)` | 从 in 最多读取 n 个字符到 [p:...)；将 t 视为终止符；从 in 中移除终止符 |
| `in.getline(p,n)` | `in.getline(p,n,'\n')` |
| `in.read(p,n)` | 从 in 最多读取 n 个字符到 [p:...) |
| `in.gcount()` | x 是 in 上最近一次非格式化输入操作读取的字符数 |
| `in.putback(c)` | 将 c 放回 in 的流缓冲区 |
| `in.unget()` | 将 in 的流缓冲区回退一个字符，以便下一个读取的字符与前一个字符相同 |
| `in.ignore(n,d)` | 从 in 提取字符并丢弃，直到丢弃了 n 个字符或找到 d（并丢弃） |
| `in.ignore(n)` | `in.ignore(n,traits::eof())` |
| `in.ignore()` | `in.ignore(1,traits::eof())` |
| `in.swap(in2)` | 交换 in 和 in2 的值 |

如果有选择，请使用格式化输入（§38.4.1.1）而不是这些低级输入函数。

当需要从字符组合值时，简单的 get() 很有用。其他 get() 和 getline() 将字符序列读入固定大小区域 [p:...)。它们读取直到达到最大字符数或找到其终止符字符（默认为 '\n'）。它们在写入的字符（如果有）末尾放置一个 0；getline() 如果找到终止符，会将其从输入中移除，而 get() 不会。例如：

```
void f() // low-level, old-style line read
{
    char word[MAX_WORD][MAX_LINE]; // MAX_WORD arrays of MAX_LINE char each
    int i = 0;
    while(cin.getline(word[i++],MAX_LINE,'\n') && i<MAX_WORD)
        ; // do nothing ;
    } // ...
```

对于这些函数，读取终止的原因并不立即明显：

- 我们找到了终止符。
- 我们读取了最大字符数。
- 我们遇到了文件结束。
- 发生了非格式输入错误。

最后两种情况通过查看文件状态（§38.3）来处理。通常，这些情况下的适当操作截然不同。

read(p,n) 在读取的字符后不会向数组写入 0。显然，格式化输入运算符比非格式化输入运算符更易于使用且不易出错。

以下函数依赖于流缓冲区（§38.6）与原始数据源之间的详细交互，仅在必要时使用，并且要非常小心：

| | 非格式化输入（§iso.27.7.2.3） |
|---|---|
| `x=in.peek()` | x 是当前输入字符；x 不会从 in 的流缓冲区中提取，并将是下一个读取的字符 |
| `n=in.readsome(p,n)` | 如果 `rdbuf()->in_avail()==-1`，则调用 `setstate(eofbit)`；否则将 `min(n, rdbuf()->in_avail())` 个字符读入 `[p,...)`；n 是读取的字符数 |
| `x=in.sync()` | 同步缓冲区：`in.rdbuf()->pubsync()` |
| `pos=in.tellg()` | pos 是 in 的 get 指针的位置 |
| `in.seekg(pos)` | 将 in 的 get 指针放置在位置 pos |
| `in.seekg(off,dir)` | 将 in 的 get 指针放置在方向 dir 的偏移量 off 处 |

### 38.4.2 输出操作

输出操作由 ostream（§38.6.1）提供，位于 <ostream> 中，除了写出字符串的操作；那些位于 <string> 中：

```
template<typename C, typename Traits = char_traits<C>>
class basic_ostream : virtual public basic_ios<C,Traits> {
public:
    using char_type = C;
    using int_type = typename Traits::int_type;
    using pos_type = typename Traits::pos_type;
    using off_type = typename Traits::off_type;
    using traits_type = Traits;
```

